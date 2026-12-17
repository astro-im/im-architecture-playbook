# 加密大文件断点续传怎么做？分片密文、防覆盖与 Range 边下边解

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![加密大文件断点续传怎么做？分片密文、防覆盖与 Range 边下边解](./assets-zh/cover-16x9.jpg)

> **TL;DR**：对大文件做单次整文件 AES-GCM 加密会导致双倍磁盘占用、无法断点防损坏、且必须全量下载后才能验证末尾 16B Tag。工业级 E2EE 文件传输必须采用 **固定明文步长的分片 AEAD 密文模型**：通过 `HKDF(file_master_key, file_salt)` + 确定性 `ChunkNonce(prefix || chunk_idx || is_last)` 实现零 Nonce 碰撞与防重排/防截断；上传端持久化 `upload_session` + 分片哈希幂等防覆盖；下载端利用固定步长 `C = P + 16` 直接通过 `HTTP Range` 实现**按片校验、边下边解与断点续下**。

---

## 一、 为什么不能对大文件做单次整文件 AES-GCM？

| 痛点 | 整文件单次 AES-GCM | 固定步长分片 AEAD（Streaming AEAD） |
| :--- | :--- | :--- |
| **内存与磁盘** | 需先生成完整密文临时文件，双倍空间占用 | 仅需 1~2 个分片缓冲（如 4MB~8MB），流式读写 |
| **断点续传** | 任意字节错乱或重传覆盖均导致最终 Tag 失效，全量重来 | 按 `chunk_idx` 独立加密与校验，断网仅重传未完成分片 |
| **边下边解 / Seek** | 必须下完 100% 拿到末尾 16B Tag 才能安全解密 | 任意分片自带 16B Tag，支持 `HTTP Range` 随机定位秒解 |
| **防截断与防乱序** | 依赖整文件单 Tag | `chunk_idx` + `is_last` 绑定进 Nonce 与 AAD，逐片防篡改 |

![加密大文件分片断点续传与 Range 边下边解流程](./assets-zh/diagram-1.png)

---

## 二、 核心密码学设计：分片密钥、Nonce 与 AAD

### 1. 文件级密钥与分片 Nonce 派生

设明文分片大小 `P = 4 MB`（`4,194,304` bytes），每片 AES-256-GCM 密文长度固定为 `C = P + 16`（最后一片为 `P_last + 16`）。

```text
1. 发送端为该文件随机生成：
   file_master_key = CSPRNG(32 bytes)
   file_salt       = CSPRNG(32 bytes)

2. 通过 HKDF-SHA256 一次派生出对称加密密钥与 7 字节 Nonce 前缀：
   okm          = HKDF-SHA256(ikm=file_master_key, salt=file_salt, info="AstroIM_FileChunk_v1", len=39)
   file_enc_key = okm[0..32]   // 32B AES-256 key
   nonce_prefix = okm[32..39]  // 7B 文件专属随机前缀

3. 第 i 个分片（0 <= i < total_chunks）的确定性 12 字节 Nonce：
   is_last      = (i == total_chunks - 1) ? 0x01 : 0x00
   chunk_nonce  = nonce_prefix(7B) || uint32_be(i)(4B) || is_last(1B)

4. 第 i 个分片的 Canonical AAD：
   chunk_aad    = uint16_be(1) || len_prefixed(file_id) || uint32_be(i) || is_last(1B)
```

> **安全边界**：`uint32_be(i)` 支持最多 `2^32` 个分片（按 4MB/片算上限达 16 PB），且绝不复用 Nonce；`is_last` 同时绑入 Nonce 与 AAD，彻底阻断中间人截断末尾分片或调换分片顺序。

---

## 三、 上传端断点续传与防并发覆盖

### 1. 本地持久化上传状态表

```sql
CREATE TABLE e2ee_file_uploads (
  upload_id        TEXT PRIMARY KEY,
  local_path       TEXT NOT NULL,
  file_size        INTEGER NOT NULL,
  file_mtime       INTEGER NOT NULL,    -- 校验本地源文件是否被中途修改
  file_master_key  BLOB NOT NULL,       -- 续传必须复用，严禁重新生成
  file_salt        BLOB NOT NULL,
  chunk_size       INTEGER NOT NULL,
  total_chunks     INTEGER NOT NULL,
  uploaded_bitmap  BLOB NOT NULL,       -- 位图记录已完成分片
  oss_object_key   TEXT NOT NULL,
  status           INTEGER NOT NULL,    -- 0: UPLOADING, 1: COMPLETED, 2: FAILED
  updated_at       INTEGER NOT NULL
);
```

### 2. 防覆盖与幂等上传机制

1. **同一任务单实例锁**：客户端按 `(conv_id, local_path)` 互斥，避免重复触发并发上传同一文件。
2. **分片级校验与幂等**：上传分片 `i` 时携带 `x-chunk-index: i` 与 `Content-MD5`（密文分片 MD5）；若服务端/OSS 已收到该 `upload_id` 的分片 `i` 且 ETag 一致，直接返回 `200 OK` 幂等跳过，**禁止用不同内容覆盖已落盘分片**。
3. **原子合并不可变对象**：全部分片完成后调用 `CompleteMultipartUpload`，服务端校验分片总数与总密文长度 `plaintext_size + total_chunks * 16` 无误后生成只读不可变对象，返回确认。
4. **元信息走双棘轮**：最后将 `oss_object_key`、`file_master_key`、`file_salt`、`plaintext_size`、`chunk_size`、`file_id` 通过正常的 E2EE 文本通道发送给对端。

---

## 四、 下载端：HTTP Range 精准映射与边下边解

因为密文偏移与明文分片号存在严格的线性映射：

```ts
const TAG_LEN = 16;

function getCipherRangeForChunk(chunkIdx: number, chunkSize: number, totalPlainSize: number) {
  const cipherChunkSize = chunkSize + TAG_LEN;
  const totalChunks = Math.ceil(totalPlainSize / chunkSize);
  const totalCipherSize = totalPlainSize + totalChunks * TAG_LEN;

  const start = chunkIdx * cipherChunkSize;
  const end = Math.min((chunkIdx + 1) * cipherChunkSize - 1, totalCipherSize - 1);
  return { start, end, isLast: chunkIdx === totalChunks - 1 };
}

async function downloadAndDecryptChunk(meta: FileMeta, chunkIdx: number, fd: FileHandle) {
  const { start, end, isLast } = getCipherRangeForChunk(chunkIdx, meta.chunkSize, meta.plaintextSize);
  // 1. 发起精准 HTTP Range 请求
  const cipherChunk = await httpGetRange(meta.downloadUrl, start, end);

  // 2. 派生该片确定性 Nonce 与 AAD，立即验签解密
  const nonce = buildChunkNonce(meta.noncePrefix, chunkIdx, isLast);
  const aad = buildChunkAAD(meta.fileId, chunkIdx, isLast);
  const plaintext = aes256GcmDecrypt(meta.fileEncKey, nonce, cipherChunk, aad);

  // 3. 按明文精准偏移写入本地目标文件，并更新本地位图
  await fd.write(plaintext, 0, plaintext.length, chunkIdx * meta.chunkSize);
  await localDb.markChunkDownloaded(meta.fileId, chunkIdx);
}
```

### 工程收益
* **真断点续下**：下载到一半断网，重启后仅扫描 `downloaded_bitmap` 中为 `0` 的分片发起 Range 请求，零重复流量；
* **视频边下边播（Seek）**：本地起一个轻量 Loopback HTTP Server（或 iOS `AVAssetResourceLoaderDelegate` / Android ExoPlayer 自定义 `DataSource`），把播放器的明文字节区间请求实时翻译成对应 `chunkIdx` 的加密分片 Range 拉取与内存解密，大视频秒开且全程零明文落盘（或仅落加密缓存）。

---

## 下篇预告

走到这里，链路加密、会话隔离、跨端互解、加密大文件都已闭环。最后一篇我们直面端到端加密在移动端最容易漏风的一环：
> **消息全程端到端加密，手机锁屏退后台时，怎么通过 APNs / FCM / 厂商通道发离线推送，同时既不向第三方推送服务器泄密，又能让用户在锁屏通知栏安全看到消息预览？**

下一篇拆解本专题收官篇 **第 10 篇**：《消息都端到端加密了，手机锁屏通知栏的离线推送预览怎么防泄密？》。

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
