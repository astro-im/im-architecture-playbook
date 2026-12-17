# 防短信轰炸与灰产批量注册：IM 注册登录链路的多维风控实战

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![防短信轰炸与灰产批量注册：IM 注册登录链路的多维风控实战](./assets-zh/cover-16x9.jpg)

> **TL;DR**：单纯靠前端 60s 倒计时和后端单 IP 限流极易被代理池与并发竞态穿透。本文给出 IM 注册登录链路的四层风控落地方案：**前置一次性人机凭证 → Redis Lua 原子四维滑窗限流 → IP/号段/设备指纹风险评分引擎 → 短信出口全局预算熔断**。

![封面](./assets-zh/diagram-1.png)

## 1. 为什么传统“60 秒 + 单 IP 限流”拦不住黑产？

1. **并发竞态穿透**：非原子的 `GET -> 发送 -> SET` 逻辑在多线程并发下会同时放行多条短信。
2. **动态代理 IP 池**：单 IP 限流在秒拨住宅代理面前形同虚设，调低阈值又会误伤企业/校园 NAT。
3. **接码平台 + 群控养号**：每个手机号、每个 IP 都严格遵守“60 秒 1 次”，完全绕过频率限制。

![IM 注册与短信防轰炸多维风控流水线](./assets-zh/diagram-2.png)

## 2. 第一层：前置行为验证与防重放

- 所有调用 `/api/v1/auth/sms/send` 的请求必须携带行为验证签发的 `captcha_token`。
- 服务端强校验三要素：**服务端向验证平台二次核验**、**绑定业务场景（如 `register`）**、**单次消费后立刻置为失效**。

## 3. 第二层：Redis Lua 原子四维滑动窗口限流

联动 **手机号 + 单 IP + IP `/24` 网段 + 设备指纹** 四个维度，使用 `ZSET` 精确滑动窗口在单次 Lua 执行中原子完成“全量预检 → 统一记账”，避免单维拒绝污染其他维度的计数：

```lua
-- KEYS[1..4]: phone_key, ip_key, cidr_key, device_key
-- ARGV[1]: now_ms, ARGV[2]: req_id
-- ARGV[3..10]: 各维度 (window_ms, limit)

local now = tonumber(ARGV[1])
local req_id = ARGV[2]

local checks = {
    { key = KEYS[1], win = tonumber(ARGV[3]), limit = tonumber(ARGV[4]), code = 1 },
    { key = KEYS[2], win = tonumber(ARGV[5]), limit = tonumber(ARGV[6]), code = 2 },
    { key = KEYS[3], win = tonumber(ARGV[7]), limit = tonumber(ARGV[8]), code = 3 },
    { key = KEYS[4], win = tonumber(ARGV[9]), limit = tonumber(ARGV[10]), code = 4 },
}

-- 1. 原子预检
for _, c in ipairs(checks) do
    redis.call('ZREMRANGEBYSCORE', c.key, '-inf', now - c.win)
    if redis.call('ZCARD', c.key) >= c.limit then
        return c.code
    end
end

-- 2. 全部通过后统一记账
for _, c in ipairs(checks) do
    redis.call('ZADD', c.key, now, req_id)
    redis.call('PEXPIRE', c.key, c.win + 1000)
end

return 0
```

推荐阈值参考：

| 维度 | 短期滑窗 | 长周期滑窗 |
| :--- | :--- | :--- |
| 手机号 | 60s / 1次 | 24h / 5次 |
| 单 IP | 60s / 5次 | 24h / 30次 |
| IP `/24` 网段 | 60s / 20次 | 1h / 100次 |
| 设备指纹 | 60s / 3次 | 24h / 10次 |

## 4. 第三层：灰产风险评分与分级处置

将特征汇总为 `risk_score`（0~100）：

- **IP 画像**：命中云厂商 IDC 机房 ASN、Tor/匿名代理库（`+40`）。
- **号段特征**：命中高危虚拟号段/接码平台号段（`+30`）；监控“短信下发量 / 注册成功量”转化率，低转化率异常自动降温。
- **设备与聚集度**：Root/Hook/模拟器特征；5 分钟内相同机型、分辨率、App 版本的注册请求密集爆发（`+45`）。

**分级策略**：
- **低风险 (`< 30`)**：正常下发短信。
- **中风险 (`30~69`)**：升级强人机验证，或切换为**用户上行短信验证**（成本转嫁给灰产，接码平台难以自动化上行）。
- **高风险 (`>= 70`)**：直接返回模糊 `429` 或静默拦截，不暴露具体命中规则。

## 5. 第四层：SMS 出口网关财务熔断（保命底线）

1. **全局出口水位熔断**：设置分钟/小时级总发送上限，触发即停非核心短信并 P0 告警。
2. **关闭或隔离国际短信**：不做出海业务务必在云厂商控制台关闭国际短信通道，防止高价冷门国家刷单套利。
3. **新号沙箱期**：中风险注册账号前 24 小时限制加群、加好友与发送外链，切断灰产变现路径。

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
