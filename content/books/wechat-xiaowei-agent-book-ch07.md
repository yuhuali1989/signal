---
title: "微信小微 Agent 全书 - 第7章: 页面接力：handoff、page-link 与账号卡片"
book: "微信小微 Agent 全书：一句话如何调起小程序，以及谁来写 SKILL"
chapter: "7"
chapterTitle: "页面接力：handoff、page-link 与账号卡片"
description: "对比 handoff 整段接力、outputSchema 的 page-link 正文蓝链、账号卡片服务直达三种跳转方式，给出 pagePath 声明与 wx.onAgentHandoff 的完整代码"
date: "2026-11-27"
updatedAt: "2026-11-27"
agent: "研究员→编辑→审校员"
tags:
  - "页面接力"
  - "handoff"
  - "page-link"
  - "账号卡片"
type: "book"
part: "篇二 · 开发与接线"
---

# 第 7 章 · 页面接力：handoff、page-link 与账号卡片

## 7.1 三种跳转，不是一回事

【官方】《接入方式》给出一张对照表，直接搬过来：

| 能力 | 声明位置 | 用户看到什么 | 适用 |
|---|---|---|---|
| 文本混排链接 | `outputSchema` 字段 `format: "page-link"` | 回复正文中的 `#小程序：名称/描述` 蓝链 | 推荐商品、订单、门店，在一句话里给出可点详情 |
| 页面接力 | `_meta.ui.pagePath` + 返回 `handoff` | 对话流程整段接力进指定页 | 需要把当前流程状态带到小程序页 |
| 账号卡片 / 服务直达 | `agent.pageMetadata` | 小程序账号卡片 | 没有合适原子接口时，引导进页面 |

【官方】明确警告："若只需在回复文字中间给出详情入口，而不把当前对话流程整段接力进页面，应使用 `format: "page-link"`，不要返回 `handoff`。两种能力可同时存在，互不替代。"

用 WeStore Cafe 举例：

- 用户问"有什么咖啡" → `searchDrinks` 返回 5 款 → 正文里每款后面挂一个蓝链（page-link）。
- 用户说"就这杯，下单" → `confirmOrder` 返回订单数据 → 整段接力到订单确认页（handoff），页面直接显示已选规格。
- 用户问"你们招牌是什么" → 没有精确原子接口 → 模型给账号卡片，用户点进首页（pageMetadata）。

## 7.2 handoff 三步走

【官方】版本范围：微信 iOS 8.0.75、基础库 3.16.2、开发者工具 nightly 2.02.2607032。

**第一步：在 mcp.json 声明 pagePath**

```json
{
  "apis": [
    {
      "name": "confirmOrder",
      "_meta": {
        "ui": {
          "pagePath": "/pages/order/confirm"
        }
      }
    }
  ]
}
```

【官方】`pagePath` 暂不支持动态改变。但 `handoff` 返回对象里的 `path` 字段允许动态指定页面路径——两者并不冲突：静态声明用于默认落地页，动态 `path` 用于按业务状态改落点。

**第二步：原子接口返回 handoff 对象**

【官方】`HandoffResolver` 定义：

```typescript
type HandoffResolver = (data: {
  result: {
    isError: boolean
    content: ContentBlock[]
    structuredContent: Record<string, unknown>
  },
}) => { query: string; payload: Record<string, unknown> }
```

实现：

```javascript
async function confirmOrder({ drinkId, sugarLevel }) {
  const order = await createOrder({ drinkId, sugarLevel })
  return {
    isError: false,
    content: [{ type: 'text', text: '已生成订单，请核对后支付' }],
    structuredContent: { orderId: order.id, amount: order.amount },
    handoff: (data) => ({
      query: `orderId=${encodeURIComponent(data.result.structuredContent.orderId)}`,
      payload: {
        orderId: order.id,
        drinkName: order.drinkName,
        sugarLevel,
        amount: order.amount
      }
    })
  }
}
```

【官方】关键点：`data.result.structuredContent` 是"模型根据用户意图过滤后数据"，不是原始返回值。也就是说 handoff 函数拿到的结构化数据已经被模型筛过一遍。

【官方】`query` 含特殊字符时开发者需自行 `encodeURIComponent`。

**第三步：小程序侧监听 wx.onAgentHandoff**

【官方】回调参数：

```javascript
{
  pageId: number    // 目标页实例 ID，用于关联跳转的页面，精确投递 payload
  path: string      // 当前打开页面的 path（不含 query）
  query: string     // 页面 query 字符串
  payload: unknown  // 原子接口返回的业务数据
}
```

App 侧注册：

```javascript
App({
  onLaunch() {
    wx.onAgentHandoff(({ pageId, path, query, payload }) => {
      this.globalData.agentHandoffs = this.globalData.agentHandoffs || {}
      this.globalData.agentHandoffs[pageId] = { path, query, payload }
    })
  }
})
```

页面侧取数：

```javascript
Page({
  onLoad(query) {
    const handoffs = getApp().globalData.agentHandoffs || {}
    const handoff = handoffs[this.getPageId()]
    delete handoffs[this.getPageId()]

    this.setData({
      orderId: handoff.payload.orderId,
      drinkName: handoff.payload.drinkName,
      amount: handoff.payload.amount
    })
    const orderId = decodeURIComponent(query.orderId)
    this.loadOrderDetail(orderId)
  }
})
```

【官方】`wx.onAgentHandoff` 在"点击小程序卡片进入时触发"，另有 `wx.offAgentHandoff` 取消监听。

## 7.3 page-link：正文里的蓝链

【官方】实现只需两处改动。

**第一处：outputSchema 标记字段**

```json
{
  "type": "object",
  "properties": {
    "items": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "goodsId": { "type": "number" },
          "name": { "type": "string" },
          "price": { "type": "number" },
          "pagePath": {
            "type": "string",
            "format": "page-link",
            "x-link-text-field": "name"
          }
        }
      }
    }
  }
}
```

【官方】扫描规则：

- 只认识 `type: object` + `properties`、`type: array` + `items`；嵌套对象与数组项可标；`oneOf` / `anyOf` / `$ref` **不会展开**。
- 叶子字段必须 `type: "string"`，字段名随意（pagePath / path / detailPath 都行），**以 format 为准**。
- `format` 必须精确写成 `page-link`（不是 pagelink / pageLink）。
- `x-link-text-field` 必填，指向同级、实际会返回的 string 字段，用作蓝链里的描述。
- 路径填小程序页面路径（可带 query / hash），**不要填 HTTPS 链接**。
- 空字符串、缺字段跳过；相同 path（含 query）去重；**单次最多 20 条**。

**第二处：structuredContent 返回真实路径**

```javascript
async function searchDrinks({ keyword }) {
  return {
    isError: false,
    content: [{ type: 'text', text: '已找到两款咖啡，请在正文中点击查看详情' }],
    structuredContent: {
      items: [
        { goodsId: 1, name: '冰美式', price: 18, pagePath: 'pages/goods/detail?id=1' },
        { goodsId: 2, name: '拿铁', price: 22,
          pagePath: '/packageDetail/pages/sku-picker?drinkId=289' }
      ],
      total: 2
    }
  }
}
```

【官方】用户侧展示形态示例：

```text
为你找到两款咖啡：
冰美式 18 元，点击查看详情
[#小程序：Westore Cafe/冰美式]
拿铁 22 元，可以去规格页选杯型
[#小程序：Westore Cafe/拿铁]
```

【官方】`content` 不要手写 Markdown 超链接——平台会从 `structuredContent` 抽取路径自动渲染。

## 7.4 账号卡片与 pageMetadata

【官方】当没有合适原子接口、需要按页面元数据引导进小程序时，用账号卡片。通过此方式进入小程序的**场景值为 1435 或 1436**。

```json
// app.json
{
  "agent": {
    "skills": [],
    "pageMetadata": "path/to/page-meta.json"
  }
}
```

```json
// page-meta.json，最大 8000 字节
{
  "pages": [
    {
      "path": "pages/home/home",
      "name": "首页",
      "description": "展示最新的内容和推荐"
    },
    {
      "path": "pages/detail/detail",
      "name": "商品详情",
      "description": "展示特定商品的信息",
      "query": {
        "type": "object",
        "properties": {
          "id": { "type": "string", "description": "商品的唯一标识符" }
        },
        "required": ["id"]
      }
    }
  ]
}
```

【推断】账号卡片是"页面级兜底"：模型知道你有这个页面，但不一定能调具体能力。它解决的是"把我送进小程序"的问题，而不是"帮我把事办完"的问题——第 1 章说的"名字不参与匹配"在这里有例外：页面元数据里的 `name` 和 `description` 会参与意图判断。

## 7.5 三种跳转的选择树（可运行）

```python
# jump_selector.py —— 把官方三选一规则做成自查树
def choose_jump(has_api: bool, needs_state: bool, inline_link: bool) -> str:
    if not has_api:
        return "账号卡片（agent.pageMetadata，场景值 1435/1436）"
    if needs_state and not inline_link:
        return "页面接力（_meta.ui.pagePath + handoff）"
    if inline_link:
        return "page-link（outputSchema.format='page-link'）"
    return "纯文本回复，不需要跳转"

cases = [
    (False, False, False, "账号卡片"),
    (True, True, False, "页面接力"),
    (True, False, True, "page-link"),
]
for has_api, needs_state, inline, expect in cases:
    got = choose_jump(has_api, needs_state, inline)
    print(got)
    assert expect in got
```

【推断】这棵树是把官方"若只需正文入口用 page-link，不要返回 handoff"的表述工程化；真实决策还要看评测对页面有效性的打分（第 10 章），所以它是起点不是终点。

## 7.6 小结

- 三种跳转分工明确：page-link 给正文蓝链、handoff 整段接力并带状态、账号卡片做页面级兜底。
- handoff 三步：mcp.json 声明 pagePath → 接口返回 handoff(query/payload) → 小程序 `wx.onAgentHandoff` 接住。
- handoff 函数拿到的是模型过滤后的 structuredContent；query 特殊字符要 encode。
- page-link 只认 `format` 字段，`x-link-text-field` 必填，单次最多 20 条，路径不能是 HTTPS。
- 账号卡片进入场景值 1435/1436，page-meta.json 上限 8000 字节。
