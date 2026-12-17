# 普通聊天与加密会话共存：为什么必须做独立会话 ID 与历史隔离？

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![普通聊天与加密会话共存：为什么必须做独立会话 ID 与历史隔离？](./assets-zh/cover-16x9.jpg)

> **TL;DR**：普通会话的核心诉求是“多端云端漫游 + 服务端检索”，而 E2EE 会话的核心诉求是“零知识转发 + 设备绑定密钥 + 本地隔离销毁”。强行复用同一个 `conv_id` 和历史表，必然导致漫游斑马线、增量 `seq` 撕裂、搜索/摘要污染和棘轮重置连带故障。工程上必须实行**独立 `conv_id` 命名空间 + 独立服务端投递队列 + 独立客户端本地密文表 + AAD 绑定防串台**的双轨隔离架构。

---

## 一、 为什么不能只在普通会话里加一个 `is_encrypted` 字段？

在已有成熟 IM 架构上叠加 E2EE，最诱人的偷懒方案是在原有消息结构里加一个 `bool is_encrypted = true` 开关。但在真实生产环境中，这会立刻暴露出 4 类结构性冲突：

![普通会话与加密会话双轨隔离架构](./assets-zh/diagram-1.png)

| 冲突维度 | 复用同一 `conv_id`（开关模式）的典型故障 | 独立 `conv_id` 双轨隔离模式 |
| :--- | :--- | :--- |
| **云端漫游与换机** | 新设备拉取历史出现“明文 + 无法解密密文”交错斑马线，`sync_seq` 难以推进 | 普通会话正常漫游；加密会话独立生命周期，新设备重新建链，零污染 |
| **服务端索引与摘要** | 业务层到处写 `if (is_encrypted)`，漏判即导致密文进 ES 索引或摘要串台 | 服务端按会话类型路由到不同 Pipeline，加密轨道彻底剥离索引与摘要逻辑 |
| **棘轮重置 / 失步** | 重置加密会话易误伤普通消息本地缓存、置顶与 `seq` 连续性校验 | 加密会话可独立归档/重建新 `e2ee_conv_id`，不影响普通聊天 |
| **彻底清除与合规** | `DELETE WHERE is_encrypted=1` 产生 `seq` 空洞，重连补洞易把密文重新拉回 | 加密轨道服务端仅做离线暂存（ACK 即删），本地可直接物理清空独立表 |

---

## 二、 工程落地：双轨隔离数据模型与协议设计

### 1. 会话 ID 命名空间与类型定义

在协议层强制区分会话类型，且 `conv_id` 自带隔离前缀，杜绝跨轨误路由：

```protobuf
enum ConversationType {
  CONV_TYPE_UNKNOWN   = 0;
  CONV_TYPE_C2C       = 1; // 普通单聊（支持云端漫游）
  CONV_TYPE_GROUP     = 2; // 普通群聊
  CONV_TYPE_E2EE_C2C  = 3; // 端到端加密单聊（严格隔离）
}

message ConversationMeta {
  string           conv_id     = 1; // 普通: "c2c:1001:2002" | 加密: "e2ee:1001:2002:<session_uuid>"
  ConversationType conv_type   = 2;
  uint32           e2ee_epoch  = 3; // 加密会话代数，重建时递增或换新 uuid
  string           peer_device = 4; // 单设备绑定型 E2EE 可显式绑定对端 device_id
}
```

### 2. 客户端 SQLite 独立表设计

将普通消息表与加密消息表彻底分离，确保加密消息与棘轮状态处于同一事务域：

```sql
-- 1. 加密会话元信息与双棘轮状态表（位于本地加密库 SQLCipher 中）
CREATE TABLE e2ee_sessions (
  e2ee_conv_id     TEXT PRIMARY KEY,
  peer_uid         TEXT NOT NULL,
  peer_device_id   TEXT NOT NULL,
  peer_identity_pk BLOB NOT NULL,      -- 用于检测对端身份密钥变更
  ratchet_state    BLOB NOT NULL,      -- 序列化后的双棘轮状态
  status           INTEGER NOT NULL,   -- 0: INIT, 1: ACTIVE, 2: ARCHIVED
  updated_at       INTEGER NOT NULL
);

-- 2. 加密会话独立消息表（与普通 messages 表完全隔离）
CREATE TABLE e2ee_messages (
  client_msg_id    TEXT PRIMARY KEY,
  server_msg_id    TEXT UNIQUE,
  e2ee_conv_id     TEXT NOT NULL,
  seq              INTEGER NOT NULL,   -- 仅在该 e2ee_conv_id 内单调递增
  sender_uid       TEXT NOT NULL,
  plaintext_body   BLOB NOT NULL,      -- 解密后仅存本机加密库，绝不回传云端
  msg_status       INTEGER NOT NULL,
  created_at       INTEGER NOT NULL
);

CREATE INDEX idx_e2ee_msg_conv_seq ON e2ee_messages(e2ee_conv_id, seq);
```

### 3. 原子解密与落盘事务（防止状态撕裂）

客户端收到一条加密消息推送时，必须在**同一个本地数据库事务**中完成以下三步：
1. 读取 `e2ee_sessions.ratchet_state`，验证 AAD（必须包含 `e2ee_conv_id`），执行双棘轮解密；
2. 将解密后的业务明文写入 `e2ee_messages`（利用 `INSERT OR IGNORE` 做幂等防重）；
3. 更新 `e2ee_sessions.ratchet_state` 并提交事务，**提交成功后才向服务端回传 `CLIENT_ACK`**。

```ts
async function onReceiveEncryptedPush(pkt: EncryptedPushPacket) {
  let ackReady = false;
  await encryptedDb.transaction(async (tx) => {
    // 1. 幂等检查：已处理过的消息直接跳过，防止重复推进棘轮报错
    if (await tx.existsMessage(pkt.server_msg_id)) {
      ackReady = true;
      return;
    }
    const session = await tx.getSession(pkt.e2ee_conv_id);
    // 2. 强制将 e2ee_conv_id 绑定进 AAD，防止跨会话密文重放
    const aad = buildCanonicalAAD(pkt.e2ee_conv_id, pkt.sender_uid, pkt.client_msg_id, pkt.proto_ver);
    const { plaintext, nextState } = doubleRatchetDecrypt(session.ratchet_state, pkt.header, pkt.ciphertext, aad);

    // 3. 同一事务内原子写入明文与新棘轮状态
    await tx.insertE2eeMessage({ ...pkt, plaintext_body: plaintext });
    await tx.updateRatchetState(pkt.e2ee_conv_id, nextState);
    ackReady = true;
  });

  if (ackReady) {
    await transport.sendClientAck(pkt.e2ee_conv_id, pkt.server_msg_id, pkt.seq);
  }
}
```

---

## 三、 服务端离线投递策略：暂存即焚（Store-and-Forward）

与普通会话的“永久/长期云端历史表”不同，加密会话在服务端应退化为**设备级密文信箱**：
1. 服务端为每个 `(e2ee_conv_id, target_device_id)` 维护独立单调递增 `seq`；
2. 消息写入密文信箱后立即给发送方回 `SERVER_ACK` 并尝试在线推送；
3. 接收设备解密落盘并回传 `CLIENT_ACK` 后，服务端即可将该条密文标记为已投递并定期（或立即）物理清理；
4. 若接收设备长期离线（如超过 30 天），按过期策略清理密文信箱，避免服务端堆积无主密文。

---

## 四、 边界场景 Checklist

1. **同一联系人同时有两个会话入口，搜索结果怎么处理？**
   云端搜索接口严格过滤 `CONV_TYPE_E2EE_C2C`；客户端本地搜索时，分别检索普通库与加密库，并在 UI 上明确标注来源会话的加密锁标识。
2. **多设备 E2EE 如何平滑演进？**
   即便未来从“单设备绑定”升级到“多设备同步”，依然保持 `e2ee_conv_id` 独立，仅将发送端逻辑扩展为遍历对端（及己方其他）已认证设备列表，分别用各自棘轮加密后批量投递（Client-side Fan-out）。
3. **黑名单与风控联动**：拉黑关系挂在 `uid` 层，对普通与加密轨道同时生效；消息内容审核则因零知识原则无法在服务端对密文执行，需改由客户端举报时由用户主动提交经签名校验的解密证据包。

---

## 下篇预告

会话隔离的骨架搭好后，接下来就是真正让客户端工程师掉头发的硬核战场：
> **Android (Java/Kotlin)、iOS (Swift)、桌面/底层核心 (C++) 三端都要实现同一套加密与解密，用 Google Tink + AAD 绑定时，为什么经常出现“本端能解、对端验签直接失败”？**

下一篇拆解 **第 08 篇**：《Android / iOS / C++ 跨端密文互解：Tink 与 AAD 绑定踩坑实录》。

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
