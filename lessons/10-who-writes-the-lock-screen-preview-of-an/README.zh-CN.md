# 消息都端到端加密了，手机锁屏通知栏的离线推送预览怎么防泄密？

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![消息都端到端加密了，手机锁屏通知栏的离线推送预览怎么防泄密？](./assets-zh/cover-16x9.jpg)

> **TL;DR**：E2EE 系统中，APNs / FCM / 厂商推送通道均位于信任边界之外，服务端绝不允许下发任何明文正文或敏感元数据。工业级解法是 **盲推（Blind Push）+ 设备端本地扩展解密**：iOS 借助 `UNNotificationServiceExtension (NSE)` + App Groups / Keychain Access Group 在本地解密改写通知（严守 24MB 内存、30s 超时与跨进程 SQLite 棘轮锁）；Android 海外走 FCM Data Message 本地解密，国内厂商通道坚持脱敏占位不降级明文；遇到锁屏/首次解锁前密钥不可用或超时，一律**安全降级（Fail-Safe Fallback）**为“您有一条新加密消息”。

---

## 一、 信任边界：为什么推送通道是 E2EE 最隐蔽的泄密口？

离线推送必须经过第三方平台（Apple APNs、Google FCM、国内手机厂商推送网关）。如果服务端为了通知栏预览把消息明文或明文发件人塞进推送 Payload，会产生两重破坏：
1. 违背 E2EE 零知识前提（服务端根本不应持有明文）；
2. 聊天内容与完整社交元数据暴露在不可信第三方推送日志中。

![E2EE 离线推送零泄密架构（盲推 + 本地扩展解密）](./assets-zh/diagram-1.png)

---

## 二、 盲推 Payload 设计（服务端零明文）

服务端向 APNs / FCM 下发时，只携带**唤醒指令**或**密文信封**（不带任何明文文案与明文发件人）：

```json
{
  "aps": {
    "mutable-content": 1,
    "alert": {
      "title": "星轨IM",
      "body": "您有一条新的加密消息"
    },
    "sound": "default"
  },
  "e2ee_meta": {
    "conv_hash": "9f86d081884c",
    "msg_id": "srv_908172635",
    "inline_cipher_b64": "<可选：短消息可直接内联 <= 2KB 密文，省一次回源请求>"
  }
}
```
> 注意：`aps.alert.body` 默认填写的就是**安全降级文案**。如果 NSE 因内存超限、超时、或设备尚未首次解锁而未执行成功，系统自动展示的就是这条零泄密占位文案，天然具备 Fail-Safe 特性。

---

## 三、 iOS NSE 本地解密核心实现与 4 个工程红线

### 1. 关键代码骨架（Swift）

```swift
import UserNotifications

final class NotificationService: UNNotificationServiceExtension {
    private var contentHandler: ((UNNotificationContent) -> Void)?
    private var bestAttemptContent: UNMutableNotificationContent?

    override func didReceive(
        _ request: UNNotificationRequest,
        withContentHandler contentHandler: @escaping (UNNotificationContent) -> Void
    ) {
        self.contentHandler = contentHandler
        self.bestAttemptContent = (request.content.mutableCopy() as? UNMutableNotificationContent)
        guard let content = bestAttemptContent else {
            contentHandler(request.content)
            return
        }

        // 1. 若设备处于首次解锁前（Before First Unlock），Keychain 密钥不可读，直接安全降级
        guard SharedKeychain.isVaultAccessible() else {
            contentHandler(content)
            return
        }

        // 2. 通过文件锁与主 App 互斥，防止双进程并发推进同一条双棘轮导致状态撕裂
        InterProcessLock.withFileLock(name: "e2ee_ratchet.lock") {
            do {
                let decrypted = try E2eeCoreBridge.decryptPushPayload(userInfo: content.userInfo)
                // 3. 按用户本地隐私档位决定通知栏展示粒度
                switch LocalPrivacySettings.lockScreenPreviewMode() {
                case .hidden:
                    content.title = "星轨IM"
                    content.body = "您有一条新的加密消息"
                case .senderOnly:
                    content.title = decrypted.senderDisplayName
                    content.body = "发来一条加密消息"
                case .full:
                    content.title = decrypted.senderDisplayName
                    content.body = decrypted.plaintextPreview
                }
            } catch {
                // 任意异常均保持默认脱敏文案，绝不抛出未处理明文或错误堆栈
            }
        }
        contentHandler(content)
    }

    override func serviceExtensionTimeWillExpire() {
        // 30s 超时前强制回调安全降级文案
        if let contentHandler = contentHandler, let content = bestAttemptContent {
            contentHandler(content)
        }
    }
}
```

### 2. iOS NSE 必须死守的 4 条红线

| 红线 | 具体约束 | 工程对策 |
| :--- | :--- | :--- |
| **内存上限 24MB** | 超限立刻被系统 `SIGKILL`，无崩溃日志 | NSE 只链接轻量 C++/Swift 密码内核，严禁引入主 App UI/图片大库 |
| **多进程棘轮并发** | 主 App 切前台与 NSE 同时解密同一会话会导致棘轮失步 | SQLite 开 `WAL` 模式 + `flock` 跨进程文件锁 + `INSERT OR IGNORE` 幂等 |
| **密钥访问级别** | Keychain 若设为 `kSecAttrAccessibleWhenUnlocked` 会导致锁屏后台解密失败 | 加密推送所需的本地数据库密钥需使用 `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` |
| **超时兜底** | 弱网下拉取密文容易耗尽 30s 窗口 | 优先内联短密文（≤2KB）省去 RTT；回源请求强制设短超时（如 8s） |

---

## 四、 Android 端分层策略：FCM 透传 vs 国产厂商通道

1. **FCM 通道（海外 / GMS 设备）**：
   服务端仅发送纯 `data` 负载（不带 `notification` 字段）且设置 `priority: "high"`，唤醒 `FirebaseMessagingService.onMessageReceived()` 后，在本地用 Android Keystore 保护的密钥解密并调用 `NotificationManager.notify()` 弹出本地通知（同时遵守 `Notification.VISIBILITY_PRIVATE` 锁屏隐藏敏感内容设置）。
2. **国产厂商系统通道（华为/小米/OPPO/vivo/荣耀）**：
   App 被彻底清理时，厂商通道通常直接由系统代弹通知，无法执行业务解密代码。**安全铁律**：严禁为兼容厂商通道而在服务端降级明文推送！一律下发固定脱敏文案（“您有一条新的加密消息”），点开 App 后再瞬间拉取解密。

---

## 五、 锁屏隐私与防旁窥检查清单

- [ ] 服务端推送接口代码审计：确认对 `CONV_TYPE_E2EE_*` 绝对禁止读取或拼接明文字段；
- [ ] 默认开启“锁屏隐藏正文预览”或遵循系统 `When Unlocked` 策略；
- [ ] 本地通知不写入未加密的磁盘日志文件，不向第三方统计/崩溃上报 SDK 泄露通知正文；
- [ ] 用户开启“清除所有加密记录”或退出登录时，同步调用系统 API 清空通知中心已展示的加密通知残留（`removeAllDeliveredNotifications` / `NotificationManager.cancelAll()`）。

---

## 全系列回顾

至此，《IM 端到端加密（E2EE）工程实战》5 篇连载圆满收官：
1. **《端到端加密（E2EE）到底防的是谁？从 TLS 到双棘轮的通俗拆解》**
2. **《普通聊天与加密会话共存：为什么必须做独立会话 ID 与历史隔离？》**
3. **《Android / iOS / C++ 跨端密文互解：Tink 与 AAD 绑定踩坑实录》**
4. **《加密大文件断点续传怎么做？分片密文、防覆盖与 Range 边下边解》**
5. **《消息都端到端加密了，手机锁屏通知栏的离线推送预览怎么防泄密？》**（本篇）

欢迎收藏全套专题，你在 E2EE 实战中还遇到过哪些棘手问题？评论区见！

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
