---
title: "微信小微 Agent 全书 - 第3章: 不是模拟点击：小程序 MCP 协议解剖"
book: "微信小微 Agent 全书：一句话如何调起小程序，以及谁来写 SKILL"
chapter: "3"
chapterTitle: "不是模拟点击：小程序 MCP 协议解剖"
description: "论证小微采用语义级协议调用而非模拟点击，对比小程序 MCP 与标准 MCP 的差异，并给出从意图到原子接口的映射实例"
date: "2026-11-27"
updatedAt: "2026-11-27"
agent: "研究员→编辑→审校员"
tags:
  - "小程序 MCP"
  - "MCP"
  - "function calling"
  - "语义调用"
type: "book"
part: "篇一 · 认知与机制"
---

# 第 3 章 · 不是模拟点击：小程序 MCP 协议解剖

## 3.1 三条独立证据链

"小微到底是不是模拟点击"这个问题，不能靠单一来源下定论。三条独立证据链交叉验证：

**证据链一：官方安全口径。**【官方】小微调用小程序服务基于双重授权的标准协议，采取不读屏、不模拟点击、不上传屏幕内容的交互模式。2026-09-15 微信团队回应隐私争议时重申：小微能接触的信息不会超过用户本人可查看的信息范围；聊天记录只在用户主动发起"问小微"时从客户端本地临时读取，用完即弃。

**证据链二：官方运行机制。**【官方】微信客户端与小程序 AI 后台"基于小程序 MCP 完成交互"，客户端运行时执行开发者提供的原子接口，后台发起原子接口调用指令。协议层的存在本身就是对"回放手势"方案的否定——如果靠坐标点击，就没有接口 Schema、没有参数填充、没有独立 JS 环境这一整套东西。

**证据链三：开发者可见的配置面。**【官方】开发者要写 `mcp.json` 声明每个原子接口的 `name`、`description`、`inputSchema`、`outputSchema`，要在 `index.js` 里 `skill.registerAPI('name', handler)`。这些声明的直接消费者是模型的推理模块，不是 UI 自动化引擎。

三条链指向同一结论：**小微不是在屏幕上找按钮点，而是把你小程序的业务能力"拆成零件"，通过协议按语义调用。**

## 3.2 小程序 MCP 与标准 MCP 的差异

【官方】微信开放文档的原话是："小程序 MCP 是向小程序 AI 暴露可调用能力的一套协议，**与标准 MCP 不同**，小程序 MCP 适应于小程序开发的特点，开发者只需要按设计提供完整的 SKILL 实现。"

差异逐条拆开：

| 维度 | 标准 MCP | 小程序 MCP |
|---|---|---|
| 服务对象 | 任意 MCP 客户端 | 特指小程序 AI（小微） |
| 能力封装单位 | tool / resource / prompt | SKILL → 原子接口 + 原子组件 |
| 声明位置 | 服务端返回的 tools/list | 小程序分包里的 `mcp.json` |
| 执行环境 | 第三方服务器进程 | 微信客户端独立 JS 环境 |
| 登录身份 | 需自带鉴权 | 与原小程序一致，storage 共享凭证 |
| UI 呈现 | 由客户端自定 | 原子组件卡片 + 页面接力 |
| 传输 | stdio / HTTP SSE 等 | 协议细节【未公开】，开发者无需理解 |

【推断】为什么微信要造一套自己的 MCP 而不是直接用标准 MCP？从上面表格反推：标准 MCP 的 tool 跑在第三方服务器，拿不到微信客户端的登录态、storage、`wx.login`、以及 glass-easel 渲染通道。小程序 MCP 把执行点搬进客户端独立环境，才能做到"登录身份与原小程序一致"这一条。这是架构取舍的推断，不是官方说法。

## 3.3 从一句话到一次接口调用：WeStore Cafe 实例

看"来杯冰美式，少糖"如何映射成对 `orderDrink` 的调用。

第一步，`mcp.json` 声明接口（【官方】结构，内容为本例编写）：

```json
{
  "apis": [
    {
      "name": "orderDrink",
      "description": "下单一杯饮品。当用户明确要购买某款饮品时使用；仅咨询价格时不要用本接口。",
      "inputSchema": {
        "type": "object",
        "properties": {
          "drinkId": {
            "type": "string",
            "description": "饮品唯一标识，取自 searchDrinks 返回的 drinkId 原值，不要从用户自然语言推断"
          },
          "sugarLevel": {
            "type": "string",
            "enum": ["全糖", "少糖", "无糖"],
            "description": "糖度。用户说『少糖』填『少糖』；未提及则不要填，先向用户确认"
          }
        },
        "required": ["drinkId"]
      },
      "outputSchema": {
        "type": "object",
        "properties": {
          "orderId": { "type": "string" },
          "amount": { "type": "number" }
        }
      }
    }
  ]
}
```

第二步，模型读声明做两件事：选哪个接口（靠 `description`）、怎么填参数（靠 `inputSchema.description`）。"冰美式"需要先经 `searchDrinks` 拿到 `drinkId`，"少糖"直接映射成枚举值。

第三步，客户端执行注册过的 handler：

```javascript
const skill = wx.modelContext.createSkill('/path/to/pkg/orderSkill')

skill.registerAPI('orderDrink', async ({ drinkId, sugarLevel }, context = {}) => {
  const token = wx.getStorageSync('token')
  if (!token) {
    return {
      isError: false,
      content: [{ type: 'text', text: '用户未登录' }],
      apiCalls: [{ name: 'login', arguments: {} }]
    }
  }
  const res = await wx.request({
    url: 'https://api.example.com/order',
    method: 'POST',
    data: { drinkId, sugarLevel }
  })
  return {
    isError: false,
    content: [{ type: 'text', text: '已生成订单，请核对后支付' }],
    structuredContent: { orderId: res.data.orderId, amount: res.data.amount }
  }
})
```

【推断】注意 `apiCalls` 的用法：它显式指定下一步调用哪个原子接口，减少模型推理耗时（【官方】文档确认这个字段存在且用途如此）。这又是一个"协议而非点击"的证据——在点击方案里，没有"显式指定下一步工具调用"这种概念。

## 3.4 为什么"代替小程序发请求"也只说对了一半

上一轮问答里用户问："是模拟点击，还是直接代替小程序发请求？"现在可以给精确答案：

- **不是**小微替你发请求。请求由**你的原子接口代码**在客户端独立环境里发出（`wx.request` 或云函数）。小微只负责推理出"该调哪个接口、参数是什么"。
- **也不是**你自己在页面里埋的那段请求代码直接被复用。原子接口运行环境与小程序运行环境不同，全局变量不共享，你需要按开发模式重新实现或复用业务逻辑层。
- **准确说法**：小微通过协议调用你注册的能力，你的能力在你的运行环境里决定发不发请求、发什么请求。控制权在你手里，调用权由模型判断。

## 3.5 与通用 Agent 框架的对照

| 概念 | 通用 Agent（如 LangChain / function calling） | 小微 |
|---|---|---|
| 工具声明 | JSON Schema 函数签名 | `mcp.json` 的 `apis[]` |
| 工具选择 | 模型读 description | 模型读 description，且受注意力权重影响 |
| 工具执行 | 你的服务端进程 | 微信客户端独立 JS 环境 |
| 结果回灌 | tool message | `content` + `structuredContent` |
| 多步编排 | Agent 自行规划 | `SKILL.md` 业务流程 + `apiCalls` |
| 呈现 | 由你的前端决定 | 原子组件卡片 + 页面接力 |

【推断】把这套对照看明白，就能理解为什么站内《AI Agent 实战指南》不足以覆盖小微：通用框架里"呈现"是应用层的事，小微把呈现也纳入了协议（原子组件、接力页），因此它更像一个"带 UI 协议的 Agent 平台"，而不是纯工具调用框架。

## 3.6 可运行的最小 Schema 校验器

协议的价值在于可校验。写一个最小校验器，检查 `mcp.json` 是否满足声明要求：

```python
# validate_mcp_schema.py —— 对照官方必填字段的最小校验
import json
from pathlib import Path

REQUIRED_API_FIELDS = {"name", "description", "inputSchema"}

def validate(mcp_path: Path):
    data = json.loads(mcp_path.read_text(encoding="utf-8"))
    errors = []
    for i, api in enumerate(data.get("apis", [])):
        for field in REQUIRED_API_FIELDS:
            if field not in api:
                errors.append(f"apis[{i}] 缺少必填字段 {field}")
        schema = api.get("inputSchema", {})
        if schema.get("type") != "object":
            errors.append(f"apis[{i}].inputSchema.type 必须为 object")
        if "properties" not in schema:
            errors.append(f"apis[{i}].inputSchema 缺少 properties")
    return errors

# 自检：用一个故意缺字段的样本验证校验器确实会报错
sample = Path("sample-mcp.json")
sample.write_text(json.dumps({"apis": [{"name": "orderDrink"}]}), encoding="utf-8")
errs = validate(sample)
print("校验错误：", errs)
assert any("缺少必填字段 description" in e for e in errs)
sample.unlink()
```

【官方】三个必填字段来自《接入方式》3.1 节的表格（`outputSchema` 是建议填，非必填）。

## 3.7 小结

- "不模拟点击"有三条独立证据：官方安全口径、协议层运行机制、开发者可见的配置面。
- 小程序 MCP 与标准 MCP 不同，关键差异在执行环境与登录身份。
- 请求由你的原子接口发出，不由小微代发；控制权在你，调用权由模型判断。
- 小微是"带 UI 协议的 Agent 平台"——呈现层也被纳入协议设计。
