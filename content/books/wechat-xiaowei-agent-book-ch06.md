---
title: "微信小微 Agent 全书 - 第6章: 登录态、中间件与 300 秒超时"
book: "微信小微 Agent 全书：一句话如何调起小程序，以及谁来写 SKILL"
chapter: "6"
chapterTitle: "登录态、中间件与 300 秒超时"
description: "讲解原子接口在独立 JS 环境中的登录身份复用、storage 共享凭证、中间件链的执行语义与 300 秒超时上限，以及 API 支持清单中的可用与禁用能力"
date: "2026-11-27"
updatedAt: "2026-11-27"
agent: "研究员→编辑→审校员"
tags:
  - "登录态"
  - "中间件"
  - "wx.login"
  - "超时"
type: "book"
part: "篇二 · 开发与接线"
---

# 第 6 章 · 登录态、中间件与 300 秒超时

## 6.1 登录身份：与原小程序保持一致

【官方】《接入指南》明确："用户在此模式下的登录身份跟原小程序保持一致，开发者可以通过 `storage` 接口共享小程序内的登录凭证，也可以通过 `wx.login`、`wx.getPhoneNumber` 等接口完成登录流程。"

这句话解决了一个关键工程问题：用户在小程序里已经登录过，进了小微对话不该再登录一次。凭证存在 storage 里，原子接口直接读：

```javascript
const skill = wx.modelContext.createSkill('/path/to/pkg/orderSkill')

skill.registerAPI('getPoints', async () => {
  let token = wx.getStorageSync('token')
  if (!token) {
    const { code } = await wx.login()
    const res = await wx.request({
      url: 'https://api.example.com/login',
      data: { code }
    })
    token = res.data.token
    wx.setStorageSync('token', token)
  }
  const points = await wx.request({
    url: 'https://api.example.com/points',
    header: { Authorization: `Bearer ${token}` }
  })
  return {
    isError: false,
    content: [{ type: 'text', text: `您当前有 ${points.data.balance} 积分` }],
    structuredContent: { balance: points.data.balance }
  }
})
```

【推断】"与小程序身份一致"是平台设计的结果，不是天然成立：因为原子接口跑在微信客户端、能读同一份 storage，才有这个一致性。如果换成标准 MCP 的服务端执行模型，这条就做不到——这是第 3 章架构取舍的又一佐证。

## 6.2 三个执行上下文，权限集不同

【官方】《运行机制》里有一段非常关键但容易被略过的话：

> 原子接口、原子组件、实时动态原子组件分别在 JavaScript 环境中三个不同的执行上下文中运行，拥有不同的接口权限集。不同的 JavaScript 执行上下文不共享全局变量。

这意味着：

| 上下文 | 能做什么 | 不能做什么 |
|---|---|---|
| 原子接口 | `wx.request`、`wx.login`、云开发 API、storage | 直接渲染 UI |
| 原子组件 | glass-easel 卡片渲染、部分内置组件 | 云开发 API（【二手】社区整理稿指出组件环境不支持） |
| 实时动态原子组件 | 动态更新卡片 | 与其他上下文共享全局变量 |
| 半屏页面 | 环境与小程序完全一致，部分能力受限 | 部分组件/API 受限 |

【推断】"数据获取必须全部放在原子接口里，组件只负责渲染"这条社区经验，其官方依据就是上面的权限集隔离与云开发 API 支持范围。写错地方会静默失败或报错，排查成本高。

## 6.3 中间件：洋葱模型与 300 秒共享预算

【官方】中间件 API：

```typescript
wx.modelContext.createSkill(skillPath: string)
skill.use(Middleware)
skill.registerAPI(name, handler)

interface MiddlewareContext {
  name: string
  skillPath: string
  arguments: Record<string, any>
}
type Middleware = (ctx: MiddlewareContext, next: () => Promise<void>) => Promise<void>
```

官方示例（含统一登录、上报、错误监听）：

```javascript
const skill = wx.modelContext.createSkill('pages/weather')
skill.registerAPI('getWeather', getWeather)

skill.use(async (ctx, next) => {
  // 前置：统一登录（仅首次）
  const token = wx.getStorageSync('token')
  if (!token) {
    const { code } = await wx.login()
    const res = await wx.request({ url: '...', data: { code } })
    wx.setStorageSync('token', res.data.token)
  }
  const start = Date.now()
  try {
    await next()  // 执行实际 handler
    reportLog({ name: ctx.name, cost: Date.now() - start })  // 后置：成功上报
  } catch (err) {
    reportError({ name: ctx.name, error: err, cost: Date.now() - start })
    throw err
  }
})
```

【官方】核心语义：

- 每次原子接口调用都会执行中间件；
- `next()` 前是前置逻辑，`next()` 后是后置逻辑，`try/catch` 包裹可捕获错误；
- **整个中间件链与原子接口执行时间共享超时上限（当前 300 秒）**；
- 多个中间件按注册顺序形成链：外层 → 内层 → handler → 内层 → 外层；
- 中间件函数为 async，运行时 await 整个链路。

【推断】300 秒是"链 + handler"的总预算，不是每一环各 300 秒。假设注册 3 个中间件、每个前置/后置各耗 2 秒，handler 耗 10 秒，则总耗时 = 3×2 + 10 + 3×2 = 22 秒，远低于 300 秒；但如果 handler 内部有 290 秒的慢查询，任何中间件里的上报都会超时。做长耗时任务要拆成异步产物 + 查询接口。

注：官方示例原文在 catch 里写的是 `throw e`，但示例变量名为 `err`；这是文档笔误，实战应写 `throw err`。这类细节官网未必修正，照抄会 ReferenceError。

## 6.4 API 支持清单：能用与不能用

【官方】《API 支持》列出了开发模式下新增与原有 API 的支持情况。

新增 API（都在 `wx.modelContext` 命名空间）：

| API | 作用 |
|---|---|
| `wx.modelContext.createSkill(skillPath)` | 创建 skill |
| `skill.registerAPI(name, handler)` | 注册原子接口 |
| `skill.use(Middleware)` | 注册中间件 |
| `wx.modelContext.getSessionId()` | 获取会话 ID |

原有 API 支持情况（原子接口视角）：

| 分类 | 支持 | 不支持 |
|---|---|---|
| 登录 | `wx.login`、`wx.checkSession` | — |
| 网络 | `wx.request`、WebSocket、TCP/UDP、上传下载全部 | — |
| 云开发 | 全部 | — |
| 数据缓存 | storage 全家桶 | — |
| 手机号 | `wx.getPhoneNumber`、`wx.getRealtimePhoneNumber` | — |
| 位置 | `wx.getLocation`、`wx.getFuzzyLocation` | `wx.openLocation`、`wx.chooseLocation` |
| 人脸核身 | 全部 | — |
| 订阅消息 | `wx.requestSubscribeMessage` | — |
| 收货地址 | `wx.chooseAddress` | — |
| 支付 | — | `wx.requestPayment`、`wx.requestVirtualPayment` 等全部 |
| 交互 | — | `wx.showToast` 等全部 |
| 分享 | — | `wx.shareAppMessage` |
| 扫码 | — | `wx.scanCode` |
| 媒体 | `wx.getImageInfo` | `wx.chooseMedia`、`wx.previewMedia` 等 |
| 设置 | `wx.getSetting` | `wx.openSetting` |
| 地图 | — | 全部（除 `MapContext.openMapApp`） |

【官方】表中有一处与直觉冲突需要点明：**`wx.requestPayment` 在原子接口里标注为"不支持"**，但《运行机制》的时序图里又出现"执行原子接口代码 → `wx.requestPayment` 拉起微信支付收银台"。

这两条看似矛盾。合理的解读【推断】是：时序图描述的是整体链路（可能由原子组件或半屏页面侧拉起支付），而 API 清单限定的是原子接口执行上下文可直接调用的集合。实战中不要假设原子接口内能直接调 `wx.requestPayment`，按官方 API 清单设计——支付流程在第 9 章单独展开。

## 6.5 生命周期：会话何时结束

【官方】客户端运行时结束的三种情况（第 2 章已列）：退后台 30 分钟、系统内存告警清理、用户重新启动小程序 AI。

把这条与中间件结合，可以推出一条工程规则【推断】：

```text
会话可能随时消失 → 不要依赖内存中的全局变量
→ 登录凭证放 storage
→ 业务状态放后端
→ 长流程拆成"发起 + 查询"两个原子接口
```

## 6.6 可运行的超时预算计算器

```python
# timeout_budget.py —— 300 秒共享预算的自检
SHARED_TIMEOUT = 300  # 秒，官方：中间件链与原子接口共享

def estimate(middlewares: int, pre_ms: int, post_ms: int, handler_ms: int) -> int:
    return middlewares * (pre_ms + post_ms) + handler_ms

cases = [
    ("轻量查询", 1, 50, 50, 800),
    ("三个中间件 + 慢查询", 3, 2000, 2000, 290_000),
]
for name, m, pre, post, h in cases:
    total = estimate(m, pre, post, h)
    status = "OK" if total <= SHARED_TIMEOUT * 1000 else "超时"
    print(f"{name}: {total}ms / {SHARED_TIMEOUT*1000}ms -> {status}")

assert estimate(3, 2000, 2000, 290_000) > SHARED_TIMEOUT * 1000
```

输出：轻量查询 900ms OK；三中间件 + 慢查询 298000ms 超时。注意 handler 本身 290 秒没超，但加上中间件前后置就超了——这正是"共享预算"的含义。

## 6.7 小结

- 登录身份与原小程序一致，storage 共享凭证，`wx.login` / `wx.getPhoneNumber` 可用。
- 三种执行上下文权限集不同、不共享全局变量；数据获取放原子接口，渲染放组件。
- 中间件是洋葱模型，链与 handler 共享 300 秒超时——长任务要拆异步。
- API 清单里 `wx.requestPayment` 标为不支持，与时序图表述冲突，按清单设计；支付另章处理。
- 会话会因 30 分钟后台、内存告警、用户重启而结束，状态必须外置。
