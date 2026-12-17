# IM 消息为什么会丢？拆解弱网下的 ACK 确认与可靠重传机制

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![IM 消息为什么会丢？拆解弱网下的 ACK 确认与可靠重传机制](./assets-zh/cover-16x9.jpg)

> **TL;DR**：TCP 只保证两个内核缓冲区之间的字节流可靠，既不知道业务进程死没死，也救不了弱网下的半开连接（Half-Open）。工业级 IM 要做到消息不丢，必须把链路切分成**上行可靠 + 下行可靠**两段，严格落实：**发送端本地先落盘 → 服务端持久化后回 `SERVER_ACK` → 客户端指数退避重传 → 接收端落盘后回 `CLIENT_ACK`**，并以重连后的**增量拉取补洞（Pull）**作为终极兜底。

---

## 一、 先打破一个最常见的误区：用了 TCP，为什么还会丢消息？

很多刚接手 IM 系统的工程师都会有这个疑问：“底层已经是 TCP / WebSocket 了，TCP 自带序列号、校验和、超时重传，按理说不会丢包，为什么线上还是有用户反馈消息发着发着就丢了？”

核心原因在于：**TCP 保证的是传输层（网卡内核缓冲区之间）的可靠，而不是业务层的可靠。** 线上最常撞见两类经典翻车：

### 1. 进程崩溃与“假送达”
客户端调用 `send()` 把字节写进本机 Socket 缓冲区，对端操作系统内核收到后自动回了一个 TCP ACK，客户端网络层认为发送成功。但就在下一毫秒，对端的 IM 网关进程 OOM 崩溃，或者业务服务在写入数据库前超时重启——**TCP 层认为成功了，但这条消息连数据库都没进，凭空蒸发。**

### 2. 弱网半开连接（Half-Open Connection）
用户拿着手机走进电梯、地铁隧道或切换 Wi-Fi/5G，网络瞬间中断，客户端根本来不及发 `FIN/RST` 挥手包。
此时服务端眼里这条连接依然是 `ESTABLISHED`（假在线）。如果此时有人给该用户发消息，服务端会照常把数据写进这个僵尸 Socket——**消息全部掉进网络黑洞**，直到几十秒后心跳超时，服务端才意识到对端早已失联。

> **顺便避一个坑**：不要指望操作系统自带的 `TCP Keepalive` 来探活。Linux 默认 `tcp_keepalive_time` 是 **2 小时**，而且很多移动运营商 NAT 网关会在几分钟内静默回收空闲映射表，必须由**应用层自己做心跳探活**（例如 30s~60s 级双向 Ping/Pong + 连续超时断连）。

---

## 二、 拆解全链路：一条 IM 消息最容易丢失的 4 个环节

把一条消息从发出到对方看见的完整路径画出来，漏洞集中在 4 个节点：

![IM 消息最容易丢失的 4 个环节](./assets-zh/diagram-1.png)

| 丢消息节点 | 典型触发场景 | 如果没兜底的后果 |
| :--- | :--- | :--- |
| **① 上行丢失** | 弱网丢包、半开连接、发包瞬间 App 被系统强杀 | 发送方以为发了，服务端根本没收到 |
| **② 服务端内部丢失** | 网关先回 ACK 再异步丢进 MQ，结果 MQ 积压或消费者宕机 | 发送方显示发送成功，但历史记录永久缺失 |
| **③ 下行丢失** | 接收方假在线，服务端往僵尸连接里盲推 | 服务端以为推了，接收方永远看不见 |
| **④ 接收端本地丢失** | 网络层收到包，还没写入本地 SQLite 前 App 闪退 | 内存态丢失，重启后该条消息消失 |

---

## 三、 工程解法：三段式应用层 ACK + 指数退避重传

解决思路很纯粹：**把端到端长链路切分成「上行可靠」和「下行可靠」两个独立闭环，用“持久化落盘成功”作为回复 ACK 的唯一条件。**

![三段式应用层 ACK 与可靠重传闭环](./assets-zh/diagram-2.png)

下面把每一段在工程代码里怎么落地拆清楚。

---

### 1. 协议层最小报文定义（示意）

不管是 Protobuf 还是 JSON，上行和 ACK 至少要带齐这几个核心字段：

```protobuf
// 1. 客户端上行发送
message SendMsgReq {
  string client_msg_id = 1; // 客户端全局唯一 ID（UUID/Snowflake），重传时必须保持不变
  string conv_id       = 2; // 会话 ID
  int32  msg_type      = 3; // 消息类型
  bytes  payload       = 4; // 消息体
}

// 2. 服务端落库后的确认回包
message ServerAck {
  string client_msg_id = 1; // 用于发送方匹配本地 SENDING 记录
  string server_msg_id = 2; // 服务端生成的全局消息 ID
  int64  seq           = 3; // 会话内单调递增序列号
  int64  server_time   = 4; // 服务端落库时间
}

// 3. 接收端本地落盘后的确认回包
message ClientAck {
  string conv_id       = 1;
  string server_msg_id = 2;
  int64  seq           = 3;
}
```

---

### 2. 发送端：先写本地 DB，再走网络发送

用户点“发送”那一刻，**绝不能直接调网络发包**。正确顺序是：
1. 生成全局唯一的 `client_msg_id`；
2. 先同步写入客户端本地 SQLite，状态设为 `SENDING`；
3. 立即刷新 UI 上屏（显示发送中转圈），再交给异步发送队列发包。

本地消息表核心字段示例：

```sql
CREATE TABLE local_messages (
  client_msg_id TEXT PRIMARY KEY,      -- 发送前生成，重传不变
  server_msg_id TEXT,                  -- 收到 SERVER_ACK 后回填
  conv_id       TEXT NOT NULL,
  seq           INTEGER DEFAULT 0,     -- 收到 SERVER_ACK 后回填
  status        INTEGER NOT NULL,      -- 0: SENDING, 1: SENT, 2: FAILED
  retry_count   INTEGER DEFAULT 0,
  next_retry_at INTEGER DEFAULT 0,     -- 下次重试时间戳(ms)
  payload       BLOB NOT NULL,
  created_at    INTEGER NOT NULL
);
```

这样哪怕下一毫秒 App 闪退，冷启动时只要扫一遍 `status = SENDING` 的记录，就能无缝继续重传或标记失败，绝不会把用户辛辛苦苦打的字弄丢。

---

### 3. 发送端重传：为什么必须用「指数退避 + 抖动」？

如果发出 `SendMsgReq` 后 3 秒没收到 `SERVER_ACK`，就需要重传。但千万别写 `while(true) sleep(1s)` 死循环硬撞：一旦服务端短暂抖动或弱网批量恢复，几百万客户端在同一秒集体疯狂重试，直接触发**惊群效应**把刚恢复的服务端再次打挂。

标准工程写法：**有限次指数退避 + 随机抖动（Jitter）**，并且每次重传**必须复用同一个 `client_msg_id`**：

```ts
const RETRY_DELAYS_MS = [2000, 4000, 8000]; // 最多自动重传 3 次

async function sendWithRetry(msg: LocalMessage) {
  for (let attempt = 0; attempt <= RETRY_DELAYS_MS.length; attempt++) {
    try {
      const ack = await transport.sendAndWaitAck(
        { client_msg_id: msg.client_msg_id, conv_id: msg.conv_id, payload: msg.payload },
        /* timeoutMs = */ 3000
      );
      // 收到 SERVER_ACK：原子更新本地状态与 seq
      await localDb.markSent(msg.client_msg_id, ack.server_msg_id, ack.seq);
      return;
    } catch (err) {
      if (attempt === RETRY_DELAYS_MS.length) break;
      // 加入 ±20% 随机抖动，打散重传尖峰
      const jitter = Math.floor(RETRY_DELAYS_MS[attempt] * (0.8 + Math.random() * 0.4));
      await sleep(jitter);
    }
  }
  // 超过上限仍失败：落盘 FAILED，UI 显示红色感叹号交由用户手动重发
  await localDb.markFailed(msg.client_msg_id);
}
```

---

### 4. 服务端铁律：「先持久化，后回 `SERVER_ACK`」

为了把接口延迟压低，很多团队会忍不住在网关层收到消息就直接回 `SERVER_ACK`，然后异步丢进 Kafka/RabbitMQ 慢慢写库。

**在 IM 场景下，这是绝对的架构红线。** 只要异步队列丢失、消费失败或主从切换丢数据，发送方界面上已经显示“发送成功”，实际上消息彻底蒸发，事后排查连日志都对不上。

正确顺序必须是：
1. 鉴权 + 校验会话成员关系；
2. 分配会话内单调递增 `seq`；
3. **同步写入持久化存储成功**；
4. 立刻向发送方回 `SERVER_ACK`（此时上行闭环完成）；
5. 异步触发向接收方所有在线端的 `PUSH` 下发。

---

### 5. 下行推送与终极兜底：Push 负责快，Pull 负责准

接收端收到 `PUSH` 后，同样要**先写入本地 SQLite 成功，再回传 `CLIENT_ACK`**（防止刚收到包未落盘就闪退）。

服务端如果在超时窗口内（如 5s）没收到 `CLIENT_ACK`：
* 可在连接仍存活时做 1~2 次重推；
* 若连续无响应，主动判定该连接可能已半开，触发心跳探测或直接断开释放资源；
* **终极铁律**：在复杂的移动网络下，**永远不要指望单靠 Push（推送）做到 100% 不丢**。Push 的职责是“在线时低延迟送达”，而真正的 100% 必达，必须靠客户端每次断线重连/切前台时，拿着本地最大 `seq` 向服务端做**增量拉取与缺口补洞（Pull）**来兜底。

---

## 四、 落地前必查的 4 个边界细节

1. **未登录/断网时点发送怎么办？** 依然先落本地 DB（`SENDING`），进待发队列；等重连认证通过后按顺序 flush，不要直接报错拒发。
2. **手动点红色感叹号重发时，要换 `client_msg_id` 吗？** 绝对不要换！复用原 `client_msg_id`，才能保证即便上一次其实服务端已落库，服务端也能识别为同一条消息。
3. **多端同时在线时，服务端怎么算送达？** 按 `(user_id, device_id)` 维度独立跟踪下行推送，A 设备回了 `CLIENT_ACK` 不代表 B 设备收到了。
4. **群聊大群也每条做 `CLIENT_ACK` 吗？** 千人大群如果每条消息都回单条 `CLIENT_ACK` 会产生 ACK 风暴，工程上通常会改用**批量水位确认（Batch Watermark ACK）**或**读扩散（写信箱/只推轻量通知，客户端主动按 `seq` 批量拉取）**。

---

## 下篇预告

看完这篇，细心的同学一定已经发现了那个紧随其后的新问题：

> **如果服务端其实已经落库成功了，只是 `SERVER_ACK` 在弱网半路丢了，客户端触发超时重传再发了一次——群里是不是就会出现两条一模一样的消息？**

这就是本专题 **第 2 篇** 要彻底拆解的内容：《一重传就出现两条一样的消息？IM 幂等去重的工程实现》。

*(本文为《IM 可靠消息工程实战》第 1 篇。你在做 IM 或长连接系统时，还踩过哪些奇葩的丢消息坑？欢迎在评论区一起交流。)*

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
