---
title: "微信小微 Agent 全书 - 第5章: 原子接口：输入输出契约与 isError 的语义"
book: "微信小微 Agent 全书：一句话如何调起小程序，以及谁来写 SKILL"
chapter: "5"
chapterTitle: "原子接口：输入输出契约与 isError 的语义"
description: "详解原子接口的返回值契约、isError 使用边界、content 事实加动作两段式、apiCalls 显式编排、多模态入参与 query 透传"
date: "2026-11-27"
updatedAt: "2026-11-27"
agent: "研究员→编辑→审校员"
tags:
  - "原子接口"
  - "isError"
  - "content"
  - "apiCalls"
type: "book"
part: "篇二 · 开发与接线"
---

# 第 5 章 · 原子接口：输入输出契约与 isError 的语义

## 5.1 返回值契约：五个字段

【官方】原子接口的返回值定义：

| 属性 | 类型 | 必填 | 上限 | 作用 |
|---|---|---|---|---|
| `isError` | boolean | 否（默认 false） | — | 标记本次调用是否失败 |
| `content` | ContentBlock[] | 是 | 200 KB | 返回给 LLM 的文本内容 |
| `structuredContent` | Record | 否 | 200 KB | 返回给 LLM 的结构化数据 |
| `handoff` | HandoffResolver | 否 | — | 接力到小程序页面的数据 |
| `apiCalls` | `{name, arguments}[]` | 否 | — | 显式指定下一步调用的原子接口 |

【官方】`isError`、`structuredContent`、`content` 三个字段的数据会作为 LLM 上下文。`ContentBlock[]` 目前只支持 `TextContent`，即 `{ type: "text", text: string }`。

这里有个容易忽略的点：**`content` 是给模型读的指令，不是给用户看的文案**。用户看到的是模型整合后的回复。把 UI 文案写进 `content` 是错位——第 8 章会把注意力权重表摊开讲。

## 5.2 isError 的边界：什么时候算错

【官方】规则很细，照抄结论：

- `isError: true` 时，`structuredContent` 被忽略（包括不抽取文本混排链接），`content` 常用于异常流程引导。
- `isError: false` 时，`structuredContent` 传给模型理解，`content` 用于流程引导。

适合 `true` 的情况：

1. 下游服务失败：超时、5xx、限流（最好写明多久后可以重试）
2. 参数值不合法：格式错误、超出范围、ID 不存在
3. 业务规则拒绝：没有权限、余额不足、状态不允许
4. 部分失败：批量操作中有几项失败，在 `content` 里写清楚哪些成功、哪些失败

**不该用 `true` 的情况**【官方】：查询正常执行了，只是结果为空（比如搜索没有命中）。这应该返回正常结果，写明"0 条"，不算错误。

【推断】为什么这条如此强调？因为 `isError: true` 会让模型忽略 `structuredContent`，等于把兜底数据一起丢掉。搜索无结果时通常要附"本店热销"兜底，若标 `true` 兜底数据就被吞了。

## 5.3 content 的"事实 + 动作"两段式

【官方】最佳实践给出了反例与正例：

```javascript
// 反例：仅给动作，缺少事实
"接下来请务必为用户展示订单确认卡片。"

// 推荐：事实 + 动作
"已根据所选规格生成订单。请展示订单确认卡片，并用一句话引导用户核对后下单。"
```

【官方】解释：仅有动作没有事实时，模型可能把"展示卡片"理解为"准备调下一步接口"而跳过等待用户确认。

把这条规则做成一个可运行的检查器：

```python
# content_guard.py —— 检查 content 是否含事实锚点
import re

ACTION_WORDS = ["请展示", "请调用", "请引导", "接下来", "务必"]
FACT_MARKERS = ["已", "成功", "失败", "未找到", "共", "条", "元"]

def check_content(text: str) -> list[str]:
    warns = []
    has_action = any(w in text for w in ACTION_WORDS)
    has_fact = any(w in text for w in FACT_MARKERS)
    if has_action and not has_fact:
        warns.append("只有动作没有事实：模型可能跳过确认步骤")
    if len(text) > 200:
        warns.append("content 过长，考虑移到 structuredContent")
    return warns

cases = [
    "接下来请务必为用户展示订单确认卡片。",
    "已根据所选规格生成订单，请展示订单确认卡片并引导用户核对后下单。",
]
for c in cases:
    print(c, "->", check_content(c))
assert check_content(cases[0]), "反例应被检出"
assert not check_content(cases[1]), "正例不应告警"
```

【推断】上面的关键词表是对官方"事实 + 动作两段式"原则的启发式实现，不是平台校验器；真实模型对语义的理解远比关键词匹配灵活，脚本只做粗筛。

## 5.4 失败 / 空结果的三段出口

【官方】失败或空结果分支的 `content` 应包含三件事：

1. 陈述具体事实：把问题原因写清楚，如未在饮品库中匹配到名为"圣诞限定款"的饮品；
2. 给出下一步出口：接下来应该 xxx；
3. 指出不应做的动作：如禁止再重复尝试调用此原子接口。

关键约束：**第 3 条须与第 2 条配对出现，不要只写禁令而不给出口**。这呼应第 4 章的通用写作原则——"只写不要做 X 而不写应做什么，模型会缺少出口"。

WeStore Cafe 的写法：

```javascript
async function searchDrinks({ keyword }) {
  const items = await queryDrinks(keyword)
  if (items.length === 0) {
    return {
      isError: false,
      content: [
        { type: 'text', text:
          '未在本店饮品库找到「圣诞限定款」，已附带本店热销饮品。' +
          '请先告诉用户未找到，并引导用户在热销饮品中挑选。' +
          '不要再以相同关键词重复调用 searchDrinks。'
        }
      ],
      structuredContent: { items: await getHotDrinks(), total: 5 }
    }
  }
  return {
    isError: false,
    content: [{ type: 'text', text: `已找到 ${items.length} 款饮品，请展示饮品卡片供用户选择。` }],
    structuredContent: { items }
  }
}
```

## 5.5 apiCalls：显式指定下一步

【官方】在某些较固定流程中，一次原子接口调用之后要明确触发下一个接口，可显式指定，以减少模型推理耗时。官方示例：

```javascript
wx.modelContext.registerAPI('placeOrder', async ({ skuId, count }) => {
  const loggedIn = await checkUserLogin()
  if (!loggedIn) {
    return {
      isError: false,
      content: [{ type: 'text', text: '用户未登录' }],
      apiCalls: [{ name: 'login', arguments: {} }]
    }
  }
  const order = await createOrder({ skuId, count })
  return {
    isError: false,
    content: [{ type: 'text', text: `订单已创建` }]
  }
})
```

【推断】`apiCalls` 适合"确定性分支"（未登录→必调 login），不适合"需要用户决策"的分支（订单生成→等用户确认支付）。后者应该靠 `content` 的事实描述让模型停下来等待——这正是 5.3 节强调的"事实"锚点的作用。

## 5.6 用户 query 透传：context.query

【官方】基础库 3.17.5+ 支持声明 `_meta.context.query`，由平台直接提供本轮用户原文，无需模型复述。模型生成的业务参数通过第一个参数接收，平台透传通过第二个参数接收。

官方例子：用户说"支付成功后，订单页一直转圈。"

| 数据 | 来源 |
|---|---|
| `args.category = "bug"` | 模型根据需求判断 |
| `context.query = "支付成功后，订单页一直转圈。"` | 平台原样透传 |

```javascript
async function submitFeedback({ category } = {}, context = {}) {
  const query = context.query || ''
  return {
    isError: false,
    content: [{ type: 'text', text: '已输出反馈分类与本轮用户 query' }],
    structuredContent: { category, rawQuery: query }
  }
}
```

【官方】五条注意事项：默认参数兜底（`context = {}`）、读取兜底（`|| ''`）、禁止修改（只读上下文）、声明即使用、desc 写明用途。

【官方】明确边界：`context.query` **不会携带历史对话**，仅包含本轮 query。用户说"换成杭州的"，透传的也只是这句话；结合上轮需求补全的搜索条件仍应通过 `inputSchema` 声明。

## 5.7 输入校验：不要相信模型生成的参数

【官方】最佳实践明确："小程序 AI 生成的参数不保证正确，原子接口需校验类型与有效性（如 `drinkId` 是否存在）。"

【推断】这与标准 function calling 的工程经验一致：模型输出是概率性的，Schema 约束的是格式，不是语义合法性。业务 ID 必须查库确认存在——第 8 章会讲官方更狠的一条建议：ID 类字段要在 description 里显式声明"取自上游接口原值，不要从自然语言推断"。

## 5.8 小结

- 五个返回字段：`isError` / `content` / `structuredContent` / `handoff` / `apiCalls`，前三个进 LLM 上下文。
- `isError: true` 会吞掉 `structuredContent`；搜索空结果不算错误，要保留兜底数据。
- `content` 用"事实 + 动作"两段式，失败分支给"事实 + 出口 + 禁令"三段。
- `apiCalls` 用于确定性下一步；用户决策点靠 `content` 让模型停下。
- `context.query` 是只读的本轮原文（基础库 3.17.5+），不带历史；模型参数必须校验。
