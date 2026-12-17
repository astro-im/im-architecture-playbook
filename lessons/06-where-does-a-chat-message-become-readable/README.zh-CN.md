# 端到端加密（E2EE）到底防的是谁？从 TLS 到双棘轮的通俗拆解

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![端到端加密（E2EE）到底防的是谁？从 TLS 到双棘轮的通俗拆解](./assets-zh/cover-16x9.jpg)

> **TL;DR**：TLS 只保护「客户端 ↔ 服务端」的网络传输段，数据包抵达服务端即解密为明文；真正的端到端加密（E2EE）建立在“服务端不可信”的零信任模型上，服务端仅做盲转发与密文存储。工业级 E2EE 绝不能复用静态对称密钥，而是通过 **X3DH 离线异步建链** + **双棘轮（对称棘轮保证前向保密 + DH 棘轮保证泄露自愈）** 实现“一信一钥”与动态演进。

---

## 一、 威胁模型拆解：TLS 1.3 为什么不等于端到端加密？

在 IM 系统架构评审中，最常见的误区是把“传输层安全（TLS）”和“静态存储加密（TDE）”当成了端到端加密。两者的信任边界完全不同：

![TLS 传输加密 vs 端到端加密（E2EE + 双棘轮）](./assets-zh/diagram-1.png)

| 维度 | 传统 TLS + 服务端存储加密 | 端到端加密（E2EE） |
| :--- | :--- | :--- |
| **加密区间** | 客户端 ↔ 服务端网关（两段独立加密） | 发送端设备 ↔ 接收端设备（全程单一密文） |
| **服务端可见性** | 网关终结 TLS 后全程明文可见 | **零知识（Zero-Knowledge）**，仅见路由元信息与密文 |
| **防拖库 / 防内部越权** | 弱（应用拥有密钥，拖库/日志/内存均可泄露） | 强（服务端无解密密钥，全量拖库也无法还原明文） |
| **核心代价** | 无，服务端可做全文搜索、云端漫游、内容审计 | 服务端丧失明文能力，搜索/推送/多端同步均需端侧重构 |

---

## 二、 静态共享密钥的 2 个致命漏洞

若双方仅通过一次 ECDH 协商出固定密钥 `K` 并长期用于 `AES-256-GCM`：

1. **丧失前向保密（Forward Secrecy, FS）**：一旦终端失窃或 `K` 泄露，攻击者可用 `K` 解密此前截获或从服务端获取的**全部历史密文**。
2. **丧失后向保密（Post-Compromise Security, PCS）**：一旦 `K` 泄露，攻击者可静默持续解密**未来所有新消息**，会话无法自愈。

---

## 三、 X3DH：解决 IM 离线异步建链

IM 中收发双方通常不同时在线。X3DH 通过在服务端托管接收方的公钥包（PreKey Bundle），让发送方在接收方离线时也能单方面完成高强度密钥协商。

### 1. PreKey Bundle 结构（示意）

```protobuf
message PreKeyBundle {
  bytes  identity_key       = 1; // IK_B: 长期身份公钥 (Curve25519)
  uint32 signed_prekey_id   = 2;
  bytes  signed_prekey      = 3; // SPK_B: 中期预公钥（如每 7~30 天轮换）
  bytes  signed_prekey_sig  = 4; // Ed25519/XEdDSA 签名: Sign(IK_B_priv, SPK_B)
  uint32 one_time_prekey_id = 5; // 可选：一次性预公钥 ID
  bytes  one_time_prekey    = 6; // OPK_B: 服务端弹出后即删除
}
```

### 2. 发送方本地计算流程

1. 验签：`Verify(IK_B, SPK_B, signed_prekey_sig)`，防止服务端篡改 `SPK_B`。
2. 生成临时密钥对 `(EK_A_priv, EK_A_pub)`。
3. 计算共享秘密 `SK`：
   ```text
   DH1 = X25519(IK_A_priv, SPK_B)
   DH2 = X25519(EK_A_priv, IK_B)
   DH3 = X25519(EK_A_priv, SPK_B)
   DH4 = X25519(EK_A_priv, OPK_B)   // 若存在 OPK_B
   SK  = HKDF-SHA256(salt=0x00*32, ikm=0xFF*32 || DH1 || DH2 || DH3 [|| DH4], info="AstroIM_X3DH_v1")
   ```
4. 立即清除 `EK_A_priv` 与中间 `DH1~4` 内存缓冲；在首条密文消息头中携带 `(IK_A_pub, EK_A_pub, spk_id, opk_id)`。

---

## 四、 双棘轮（Double Ratchet）状态机核心逻辑

建链得到 `SK` 后，会话状态由 **根链（Root Chain）**、**发送链（Sending Chain）**、**接收链（Receiving Chain）** 共同驱动。

### 1. 会话状态结构（伪代码）

```ts
interface RatchetState {
  dhSelf: KeyPair;            // 本端当前 DH 棘轮密钥对
  dhRemote: PublicKey | null; // 对端最新 DH 棘轮公钥
  rootKey: Uint8Array;        // RK (32B)
  chainKeySend: Uint8Array;   // CKs (32B)
  chainKeyRecv: Uint8Array;   // CKr (32B)
  sendCount: number;          // Ns: 当前发送链已发序号
  recvCount: number;          // Nr: 当前接收链已收序号
  prevChainLen: number;       // PN: 上一条发送链的总长度（用于乱序补偿）
  skippedKeys: Map<string, Uint8Array>; // key = `${dhPubHex}:${msgNum}` -> MK
}
```

### 2. 发送一步（对称棘轮推进）

```ts
function ratchetEncrypt(state: RatchetState, plaintext: Uint8Array, aad: Uint8Array) {
  // 单向 KDF：派生本条消息专属密钥 MK，并推进发送链
  const { nextChainKey, messageKey } = kdfCK(state.chainKeySend);
  state.chainKeySend = nextChainKey; // 覆盖旧 CK，保证前向保密

  const header = {
    dhPub: state.dhSelf.pub,
    pn: state.prevChainLen,
    n: state.sendCount++,
  };

  // 使用 AEAD (AES-256-GCM 或 ChaCha20-Poly1305) 加密，并将 header 绑定进 AAD
  const ciphertext = aeadEncrypt(messageKey, plaintext, concat(aad, encodeHeader(header)));
  zeroize(messageKey); // 用后即毁
  return { header, ciphertext };
}
```

### 3. 接收时检测到对端新 DH 公钥（DH 棘轮换钥）

当收到消息头中的 `header.dhPub !== state.dhRemote` 时，触发一次完整的 DH 棘轮步进：
1. 先把上一条接收链里尚未到达的序号（`state.recvCount .. header.pn - 1`）对应的 `MK` 预派生出来存入 `skippedKeys`，防止乱序迟到的旧消息解不开；
2. 用 `DH(state.dhSelf.priv, header.dhPub)` 推进 `rootKey`，得到新的 `chainKeyRecv`；
3. 本端生成新的 `dhSelf` 密钥对，再用 `DH(newDhSelf.priv, header.dhPub)` 推进 `rootKey`，得到新的 `chainKeySend`；
4. 重置 `sendCount = 0, recvCount = 0`。

---

## 五、 工程落地必须守住的 4 个边界

1. **`skippedKeys` 上限与防 DoS**：必须严格限制单次跳跃上限（如 `MAX_SKIP = 1000`）和总缓存条数（如 `2000`）并设 TTL（如 7 天），避免恶意报文伪造 `n = 10_000_000` 把客户端 CPU 和内存打死。
2. **棘轮状态与本地 DB 原子落盘**：每解密一条消息，**消息明文入库 + 棘轮状态更新**必须放在同一个 SQLite 事务中提交。如果明文写了但棘轮没落盘（或反之），App 崩溃重启后就会出现“密钥已前进但消息未保存”或“重复消费同一条链密钥失败”的状态撕裂。
3. **`OPK` 水位监控与优雅降级**：服务端下发 `PreKeyBundle` 时可顺带通知设备端补货；当 `OPK` 为空时允许降级 3-DH，不阻塞建链。
4. **身份指纹核验（Safety Number）**：端到端加密无法靠算法自身防御首次握手时的服务端 MITM，必须提供身份公钥指纹比对机制，并在对端 `IK` 变化时在会话内插入显著安全提示。

---

## 下篇预告

算法跑通只是 E2EE 落地的 20%。真正让业务团队头疼的第一个架构决策是：
> **同一对联系人同时存在“普通云端聊天”和“端到端加密聊天”时，为什么绝对不能共用同一个 `conv_id` 和同一张消息历史表？**

下一篇拆解 **第 2 篇**：《普通聊天与加密会话共存：为什么必须做独立会话 ID 与历史隔离？》。

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
