# Android / iOS / C++ 跨端密文互解：Tink 与 AAD 绑定踩坑实录

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![Android / iOS / C++ 跨端密文互解：Tink 与 AAD 绑定踩坑实录](./assets-zh/cover-16x9.jpg)

> **TL;DR**：跨端 E2EE 联调中 90% 的 `AEADBadTagException` 都不是算法写错，而是栽在 **Tink 默认 5 字节前缀**、**各端 API 对 Nonce/Ciphertext/Tag 的拼接差异**、以及 **用 JSON 拼接 AAD 导致的序列化不一致** 上。工程落地必须钉死三件事：**显式 Raw Wire Format**、**大端长度前缀的 Canonical AAD**、以及 **三端 CI 共享黄金测试向量（Golden Vectors）**；中长期建议将密码学核心下沉为单一 C++/Rust 内核。

---

## 一、 跨端密文互解的核心规范：显式 Wire Format

不同平台的密码学库默认行为差异极大，跨端协议绝不能依赖某个 SDK 的默认封装格式，而必须在字节层面钉死统一的传输包结构：

![Android / iOS / C++ 跨端密文互解与 AAD 绑定协议](./assets-zh/diagram-1.png)

推荐的跨端统一 Wire Format（以 AES-256-GCM 为例）：

```text
Offset   Size       Field
0        1 byte     wire_version (固定 0x01)
1        12 bytes   nonce (96-bit CSPRNG 随机值或确定性唯一 Nonce)
13       N bytes    ciphertext (与明文等长)
13+N     16 bytes   auth_tag (128-bit GCM 认证标签)
```

---

## 二、 5 个高频跨端踩坑点与排查对照表

| 踩坑点 | 典型现象 | 根因 | 工程解法 |
| :--- | :--- | :--- | :--- |
| **1. Tink 5 字节前缀** | Android Tink 加密，iOS/C++ 解密直接报 Tag 校验失败 | Tink 默认 `AES256_GCM` 模板在密文前加了 `0x01 + 4B key_id` | 改用 **`AES256_GCM_RAW`**（`OutputPrefixType.RAW`），或全端统一 Tink Keyset |
| **2. Nonce/Tag 分体差异** | 同密钥同 IV 下密文长度差 12B 或 16B | Java `Cipher` 不带 IV；iOS `CryptoKit.combined` 带 IV+Tag；OpenSSL 三者完全分离 | 显式按 `ver(1) \|\| nonce(12) \|\| ct(N) \|\| tag(16)` 编解码 |
| **3. JSON 拼 AAD** | 同端自解成功，跨端必定验签失败 | Gson / Swift `JSONSerialization` / `nlohmann::json` 的 Key 排序、空格、转义不一致 | 禁用 JSON 做 AAD，改用 **长度前缀二进制 Canonical AAD** |
| **4. 字符串拼接边界碰撞** | 存在被恶意构造字段绕过语义绑定的风险 | 用 `conv_id + ":" + sender_id` 拼接，字段内含 `:` 导致歧义 | 每个变长字段前强制加 `uint32_be` 字节长度 |
| **5. 字符编码与空值** | 含中文/Emoji 或空明文时特定端崩溃 | 非 UTF-8 编码、或 `null` vs `byte[0]` 处理不一致 | 全端强制 UTF-8；AAD 必非空；空缓冲传 0 长度非空切片 |

---

## 三、 关键代码实战

### 1. Android (Google Tink) 正确选用 RAW 模板

```kotlin
import com.google.crypto.tink.Aead
import com.google.crypto.tink.InsecureSecretKeyAccess
import com.google.crypto.tink.KeysetHandle
import com.google.crypto.tink.aead.AesGcmKey
import com.google.crypto.tink.aead.AesGcmParameters
import com.google.crypto.tink.util.SecretBytes

fun createRawAesGcmAead(rawKey32Bytes: ByteArray): Aead {
    // 关键：NO_PREFIX 对应 RAW 输出，不附加 Tink 5 字节头部
    val params = AesGcmParameters.builder()
        .setKeySizeBytes(32)
        .setIvSizeBytes(12)
        .setTagSizeBytes(16)
        .setVariant(AesGcmParameters.Variant.NO_PREFIX)
        .build()

    val key = AesGcmKey.builder()
        .setParameters(params)
        .setKeyBytes(SecretBytes.copyFrom(rawKey32Bytes, InsecureSecretKeyAccess.get()))
        .build()

    val handle = KeysetHandle.newBuilder()
        .addEntry(KeysetHandle.importKey(key).withFixedId(1).makePrimary())
        .build()

    return handle.getPrimitive(Aead::class.java)
}
```
此时 `aead.encrypt(plaintext, canonicalAad)` 输出严格等于 `nonce(12B) || ciphertext || tag(16B)`，前面再拼 1 字节 `0x01` 版本号即可与 iOS `CryptoKit.AES.GCM.SealedBox(combined:)` 无缝互解。

### 2. Canonical AAD 规范化编码（C++ / Swift / Kotlin 严格一致）

```cpp
#include <cstdint>
#include <string>
#include <vector>

static void appendU16BE(std::vector<uint8_t>& out, uint16_t v) {
    out.push_back(static_cast<uint8_t>((v >> 8) & 0xFF));
    out.push_back(static_cast<uint8_t>(v & 0xFF));
}

static void appendLenPrefixed(std::vector<uint8_t>& out, const std::string& utf8) {
    uint32_t len = static_cast<uint32_t>(utf8.size());
    out.push_back(static_cast<uint8_t>((len >> 24) & 0xFF));
    out.push_back(static_cast<uint8_t>((len >> 16) & 0xFF));
    out.push_back(static_cast<uint8_t>((len >> 8) & 0xFF));
    out.push_back(static_cast<uint8_t>(len & 0xFF));
    out.insert(out.end(), utf8.begin(), utf8.end());
}

std::vector<uint8_t> buildCanonicalAAD(
    uint16_t protoVer,
    const std::string& convId,
    const std::string& senderId,
    const std::string& msgId
) {
    std::vector<uint8_t> aad;
    aad.reserve(2 + 12 + convId.size() + senderId.size() + msgId.size());
    appendU16BE(aad, protoVer);
    appendLenPrefixed(aad, convId);
    appendLenPrefixed(aad, senderId);
    appendLenPrefixed(aad, msgId);
    return aad;
}
```

### 3. 黄金测试向量（Golden Test Vector）CI 守门

在公共协议仓库中提交 `e2ee_vectors_v1.json`，强制 Android / iOS / C++ 单元测试在每次 PR 中校验：
```json
{
  "case": "aes256gcm_raw_canonical_aad_v1",
  "proto_ver": 1,
  "conv_id": "e2ee:1001:2002:9f8a",
  "sender_id": "1001",
  "msg_id": "cli_01J9X...",
  "key_hex": "000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f",
  "nonce_hex": "a1b2c3d4e5f60708090a0b0c",
  "plaintext_utf8": "Hello 星轨 E2EE 🔒",
  "expected_aad_hex": "...",
  "expected_wire_hex": "..."
}
```
只要任何一端修改了依赖库版本或编码细节，CI 第一时间直接拦截，彻底杜绝线上“安卓发、苹果解不开”的事故。

---

## 四、 架构演进建议：收口为单一可信内核

如果团队同时维护 Android、iOS、Windows、macOS 四端以上，强烈建议在二期把 E2EE 协议栈（X3DH + 双棘轮 + AAD + 分片加密）统一收口为 **单一 C++ 或 Rust Core 库**：
* 密码学状态机只写一次、只审计一次；
* 彻底消灭跨语言行为漂移；
* 敏感密钥内存擦除（`OPENSSL_cleanse` / `zeroize`）比在带 GC 的 JVM/ART 托管堆里可靠得多。

---

## 下篇预告

文本消息跨端互解打通后，下一个绕不开的工程深水区是 **大文件传输**：
> **500MB 的加密视频上传到一半断网，怎么安全断点续传？怎么防并发分片覆盖写坏密文？接收方怎么用 HTTP Range 实现边下边解、秒开预览？**

下一篇拆解 **第 09 篇**：《加密大文件断点续传怎么做？分片密文、防覆盖与 Range 边下边解》。

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
