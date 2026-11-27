---
title: "微信小微 Agent 全书 - 第9章: 支付、授权与隐私：不模拟点击的另一面"
book: "微信小微 Agent 全书：一句话如何调起小程序，以及谁来写 SKILL"
chapter: "9"
chapterTitle: "支付、授权与隐私：不模拟点击的另一面"
description: "讲解 AI 专属卡、支付仍需用户确认的机制、requestAgentPrivacyAuthorization 授权卡片、双重授权与不读屏不模拟点击的隐私叙事，以及 2026-09-15 隐私争议的事实边界"
date: "2026-11-27"
updatedAt: "2026-11-27"
agent: "研究员→编辑→审校员"
tags:
  - "AI专属卡"
  - "隐私授权"
  - "支付"
  - "双重授权"
type: "book"
part: "篇三 · 流量与治理"
---

# 第 9 章 · 支付、授权与隐私：不模拟点击的另一面

## 9.1 为什么 Agent 支付必须重新设计

传统小程序支付链路是"用户点按钮 → 拉起收银台 → 输密码"。Agent 场景里"一句话下单"会把资金操作压缩到模型推理里，风险陡增。微信给出的答案是三层：

| 层 | 机制 | 证据 |
|---|---|---|
| 产品层 | AI 专属卡：主账隔离、余额自主、笔笔确认 | 【官方】微信支付 2026-06-17 推出 |
| 交互层 | 支付仍需用户点击进入小程序页面最终确认 | 【官方】测试阶段实测口径 |
| 协议层 | 支付类 API 在原子接口执行环境受限 | 【官方】API 支持清单 |

【官方】微信支付于 2026-06-17 推出"专为 AI 智能体支付场景设计的 AI 专属卡"，采用主账隔离、余额自主、笔笔确认等安全机制。

【官方】但测试阶段，调用小程序服务（如点外卖）后，付款仍可能需要用户点击进入小程序页面进行最终确认。

【推断】三层叠加的含义：平台并不打算让 Agent 完全自主花钱。"AI 专属卡"给智能体一个受限的钱包，而不是把主账户全权交出去；"笔笔确认"和"页面最终确认"把人在回路保留下来。这与第 3 章"不模拟点击"是同一哲学：**效率让渡给 AI，责任不轻易让渡**。

## 9.2 支付 API 的清单困境

【官方】《API 支持》明确列出原子接口**不支持**：

- `wx.requestPayment`
- `wx.requestVirtualPayment`
- `wx.verifyPaymentPassword`
- `wx.requestJointPayment`
- `wx.openPublicServicePayment`
- 微信支付分相关 `wx.openBusinessView businessType=wxpayScoreUse / wxpayScoreEnable`
- 城市服务 `wxCityWxpayAuth`、`wxpayPapayIndex` 等

【官方】《运行机制》时序图里又出现"原子接口代码 → `wx.requestPayment` 拉起收银台"这一步。两处冲突已在第 6 章指出。

工程结论【推断】：按清单设计——把支付拆成"原子接口创建预支付订单 → 半屏页面或小程序页面拉起收银台 → 查询支付状态"三段。官方 demo 的时序本身就是这么画的（创建订单、创建预支付订单、查询支付状态三个第三方服务节点），拉起收银台的那一步未必由原子接口的 JS 上下文直接发起。

## 9.3 隐私授权卡片：requestAgentPrivacyAuthorization

【官方】原子接口可调用 `wx.requestAgentPrivacyAuthorization` 传入协议列表，向用户展示授权卡片；用户点协议名可查看详情，同意后与小程序原有隐私授权链路对齐。

```typescript
declare namespace wx {
  function requestAgentPrivacyAuthorization(
    options?: AgentAuthOptions,
  ): Promise<AgentAuthResult>
}
```

参数结构：

| 类型 | 字段 | 必填 | 说明 |
|---|---|---|---|
| `AgentAuthOptions` | `privacyAgreements` | 是 | 需用户同意的协议列表 |
| | `success` / `fail` / `complete` | 否 | 回调 |
| `AgentPrivacyAgreement` | `name` | 是 | 卡片展示的协议名称 |
| | `path` | 是 | 协议详情页路径，可含 query/hash |
| `AgentAuthResult` | `authorized` | — | true 同意；false 拒绝或取消 |

官方示例：

```javascript
skill.registerAPI('loginByPhone', async () => {
  const { authorized } = await wx.requestAgentPrivacyAuthorization({
    privacyAgreements: [
      { name: '用户服务协议', path: 'pages/protocol/user-service' },
      { name: '隐私政策', path: 'pages/protocol/privacy' }
    ]
  })
  if (!authorized) {
    return {
      isError: true,
      content: [{ type: 'text', text: '隐私授权未通过' }]
    }
  }
  // 同意后再调用 wx.getPrivacySetting，此时 res.needAuthorization = false
})
```

【官方】两条注意：数组顺序即协议展示顺序；在小微中隐私协议页面以**半屏**形式打开。

【推断】这里 `isError: true` 用得对——授权被拒是流程中断，没有需要保留的结构化数据，与第 5 章"空结果不算错误"并不矛盾。

## 9.4 双重授权与三条隐私承诺

【官方】小微调用小程序服务基于"双重授权的标准协议"。结合微信团队 2026-09-15 的公开回应，可以拼出边界：

| 承诺 | 原文要点 | 工程含义 |
|---|---|---|
| 信息不越权 | 小微能接触的信息不会超过用户本人可查看的范围；已删除的朋友圈不会被看到 | 权限模型跟随用户身份 |
| 推荐有依据 | 基于公众号、视频号的关注/浏览/互动数据做问题推荐，遵循同一原则 | 内容信号可用，但不越界 |
| 聊天记录用完即弃 | 只在聊天场景用户主动发起"问小微"时从客户端本地临时读取最近聊天信息，分析总结后原始记录不保存 | 不做全量常驻读取 |

【官方】微信方面称网传"直接读取聊天记录""偷看所有隐私"的帖子失实；记忆与个性化服务支持用户在设置中手动关闭。

【推断】"不读屏、不模拟点击、不上传屏幕内容"与上面的权限承诺是同一件事的两面：前一句讲**执行方式**（不靠视觉回放），后一句讲**数据边界**（不越权读取）。把它们割裂开看，就会误以为"不模拟点击"只是技术优化，其实它同时是隐私架构的一部分。

## 9.5 隐私事件时间线（证据分层）

| 时间 | 事件 | 证据等级 |
|---|---|---|
| 2026-06-20 | 小微开启小范围灰度 | 【官方】 |
| 2026-09-09 | 鸿蒙版 8.0.21 灰度"文章/贴图选段问小微"入口，后暂时收回 | 【二手】 |
| 2026-09-15 | "微信 AI 隐私"冲上热搜；微信员工@客村小蒋发文回应 | 【官方】 |
| 2026-11-18 | 业绩会披露日活 3000 万 | 【官方】 |

【推断】时间线说明：隐私争议发生在灰度中期（6 月上线 → 9 月争议 → 11 月规模披露），平台随后继续放量，说明"用完即弃 + 权限跟随"的解释被接受，但用户侧仍应自行检查设置中的记忆开关。

## 9.6 授权流程自检脚本

```python
# auth_flow_self_check.py —— 把授权链路做成可验证的状态机
from dataclasses import dataclass

@dataclass
class AuthFlow:
    privacy_shown: bool = False
    agreed: bool = False
    need_auth: bool = True
    payment_confirmed: bool = False

def login_by_phone(flow: AuthFlow, user_agrees: bool) -> str:
    flow.privacy_shown = True
    flow.agreed = user_agrees
    if not user_agrees:
        return "isError: true，隐私授权未通过"
    flow.need_auth = False
    return "授权完成，可调用 wx.getPrivacySetting（needAuthorization=false）"

def pay(flow: AuthFlow, user_confirms: bool) -> str:
    if not user_confirms:
        return "停在确认页，不扣款"
    flow.payment_confirmed = True
    return "笔笔确认完成，进入支付"

f = AuthFlow()
print(login_by_phone(f, False))
print(login_by_phone(f, True))
print(pay(f, False))
print(pay(f, True))
assert f.payment_confirmed and not f.need_auth
```

【推断】状态机是对【官方】授权卡片语义与"付款需用户最终确认"口径的工程化表达；真实支付实现还涉及预支付订单、状态查询等后端步骤（第 6 章时序图）。

## 9.7 小结

- AI 专属卡：主账隔离、余额自主、笔笔确认，是 Agent 支付的受限钱包【官方】。
- 原子接口不支持 `wx.requestPayment` 等全部支付 API【官方】，与时序图表述冲突，按清单设计。
- `wx.requestAgentPrivacyAuthorization` 展示授权卡片，同意后对齐小程序原有隐私链路，协议页半屏打开。
- 双重授权 + 不读屏/不模拟点击/不上传屏幕 + 信息不越权 + 聊天记录用完即弃，构成完整隐私叙事。
- 敏感操作保留人在回路：效率让渡 AI，责任不轻易让渡。
