---
title: "微信小微 Agent 全书 - 第4章: SKILL 解剖：目录、声明与三条硬门槛"
book: "微信小微 Agent 全书：一句话如何调起小程序，以及谁来写 SKILL"
chapter: "4"
chapterTitle: "SKILL 解剖：目录、声明与三条硬门槛"
description: "逐层拆解 SKILL 的物理结构，包括 app.json 的 agent 字段、独立分包要求、AGENTS.md 全局提示词、SKILL.md 与 mcp.json 的字节上限和 30 个 SKILL 的数量限制"
date: "2026-11-27"
updatedAt: "2026-11-27"
agent: "研究员→编辑→审校员"
tags:
  - "SKILL"
  - "独立分包"
  - "mcp.json"
  - "AGENTS.md"
type: "book"
part: "篇二 · 开发与接线"
---

# 第 4 章 · SKILL 解剖：目录、声明与三条硬门槛

## 4.1 SKILL 是什么颗粒度

【官方】SKILL 是"完成特定场景任务的完整能力封装"。一个小程序可封装多个 SKILL，每个 SKILL 包含：业务说明（`SKILL.md`）、模型可调用能力的声明（`mcp.json`）、原子接口与原子组件的实现。

用 WeStore Cafe 举例，不是一个"咖啡 SKILL"包打天下，而是按场景切成：

| SKILL 名 | 覆盖场景 | 包含原子接口 |
|---|---|---|
| `orderSkill` | 点单下单 | `searchDrinks`、`confirmOrder`、`payOrder` |
| `memberSkill` | 会员与积分 | `getPoints`、`redeemCoupon` |
| `orderQuerySkill` | 订单查询 | `listOrders`、`getOrderStatus` |

【推断】为什么这么切？从官方"一个小程序最多声明 30 个 SKILL"和"模型按 SKILL 描述选能力"反推：切得太粗，描述必然含糊，模型不知道什么时候该调；切得太细，30 个上限很快用完，且跨接口业务规则散落。经验粒度是"一个用户意图族 = 一个 SKILL"，但这不是官方规范。

## 4.2 目录结构：固定五件套

【官方】每个 SKILL 的物理结构：

```text
|-- path/to/pkg/weatherSkill
|   |-- SKILL.md      # 业务说明，只支持单文件，不支持引用其他 md，最大 16000 字节
|   |-- mcp.json      # 模型可调用能力声明，最大 24000 字节
|   |-- apis/         # 原子接口代码实现（否，仅作为建议的固定目录）
|   |-- components/   # 原子组件实现
|   |-- index.js      # 注册当前 SKILL 涉及的所有原子接口
```

官方表格里 `apis/` 标为"否，仅作为建议"，`SKILL.md` / `mcp.json` / `index.js` 是"是，固定目录结构"。实战中照官方 demo 摆放最省事。

## 4.3 app.json 的 agent 字段

【官方】SKILL 必须封装在一个**独立分包**里，一个独立分包可放多个 SKILL，且需要全局开启按需注入 `lazyCodeLoading`。

```json
{
  "lazyCodeLoading": "requiredComponents",
  "subPackages": [
    {
      "root": "path/to/pkg",
      "independent": true,
      "pages": []
    }
  ],
  "agent": {
    "skills": [
      {
        "name": "orderSkill",
        "description": "咖啡饮品点单：搜索饮品、确认订单、发起支付",
        "path": "path/to/pkg/orderSkill"
      },
      {
        "name": "memberSkill",
        "description": "会员积分与优惠券兑换",
        "path": "path/to/pkg/memberSkill"
      }
    ],
    "instruction": "path/to/AGENTS.md",
    "pageMetadata": "path/to/page-meta.json"
  }
}
```

字段解释：

| 字段 | 必填 | 上限 | 作用 |
|---|---|---|---|
| `agent.skills[].name` | 是 | — | SKILL 名称 |
| `agent.skills[].description` | 是 | — | 给模型看的简要说明，决定命中 |
| `agent.skills[].path` | 是 | — | SKILL 分包路径，绝对路径 |
| `agent.instruction` | 否 | 10000 字节 | 全局提示词 AGENTS.md 的路径 |
| `agent.pageMetadata` | 否 | 8000 字节（page-meta.json） | 账号卡片用的页面元数据 |

## 4.4 全局提示词 AGENTS.md

【官方】全局提示词用来整体说明此模式下的服务范围、背景知识、行为逻辑和回答风格，引导小程序 AI 生成"猜你想问"；多个 SKILL 之间的关联关系也写在这里，帮助模型选择合适的 SKILL。文件最大 10000 字节，`instruction` 字段目前非必填。

【推断】AGENTS.md 与 SKILL.md 的分工：前者是"整店告示"（我们提供什么、各能力之间怎么配合），后者是"柜台操作手册"（这个场景怎么跑）。把跨 SKILL 的规则写在 SKILL.md 里，模型只有调用该 SKILL 时才看得到，容易漏——这一点官方文档在最佳实践里明确说过："把跨多接口的业务规则写到单个接口的 description：仅在调用该接口时生效，其他接口决策时模型读不到。"

## 4.5 三条硬门槛：数量、字节、分包

把分散在各处的硬限制集中成一表，排期前先核对：

| 门槛 | 数值 | 证据 | 后果 |
|---|---|---|---|
| SKILL 数量 | ≤ 30 个 | 【官方】 | 超出要合并语义 |
| SKILL.md | ≤ 16000 字节 | 【官方】 | 写不下不能靠堆字数，得挑高权重位置 |
| mcp.json | ≤ 24000 字节（剔除 outputSchema 与空白后计算） | 【官方】 | 补 page-link 标记一般不额外占额 |
| AGENTS.md | ≤ 10000 字节 | 【官方】 | 全局规则要精炼 |
| page-meta.json | ≤ 8000 字节 | 【官方】 | 页面元数据要挑重点 |
| 分包形态 | `independent: true` | 【官方】 | 现有分包策略要重排 |
| 按需注入 | `lazyCodeLoading: requiredComponents` | 【官方】 | 需全局开启 |

【图注】社区整理稿还提到"客户端 iOS/Android 微信 ≥ 8.0.79、基础库 3.16.2/3.17.5、开发者工具 Nightly"这组环境门槛；这些数字在官方文档正文也能逐条找到，已按【官方】记入第 1 章。

## 4.6 mcp.json 的字段全貌

【官方】`mcp.json` 包含所有原子接口的 Schema 声明，`inputSchema` 与 `outputSchema` 遵循 JSON Schema 规范：

| 属性 | 必填 | 说明 |
|---|---|---|
| `name` | 是 | 标识符，与 `index.js` 中导出的原子接口函数名一致 |
| `description` | 是 | 原子接口功能描述 |
| `inputSchema` | 是 | 入参，需为对象格式 |
| `outputSchema` | 建议填 | `structuredContent` 对应的 schema |
| `_meta.ui.pagePath` | 否 | 页面接力目标页 |
| `_meta.context.query` | 否 | 本轮用户原文透传（基础库 3.17.5+） |

多模态输入用 `format` 标记：

```json
{
  "name": "EditPhoto",
  "description": "帮用户 P 图",
  "inputSchema": {
    "type": "object",
    "properties": {
      "imagePath": {
        "type": "string",
        "description": "本地图片路径",
        "format": "image"
      }
    },
    "required": ["imagePath"]
  }
}
```

【官方】用户发送的图片/文件会传给对应字段；`format` 取 `image` 或 `file`。

## 4.7 门槛检查脚本（可运行）

把三条硬门槛做成 CI 守卫，写完 SKILL 先跑一遍：

```python
# skill_budget_guard.py —— 在小程序项目根目录运行
import json
from pathlib import Path

LIMITS = {
    "SKILL.md": 16_000,
    "mcp.json": 24_000,
    "AGENTS.md": 10_000,
    "page-meta.json": 8_000,
}

def mcp_effective_bytes(raw: str) -> int:
    """官方口径：mcp.json 剔除 outputSchema 字段及空白、换行后计算。"""
    data = json.loads(raw)
    def strip_output_schema(obj):
        if isinstance(obj, dict):
            return {k: strip_output_schema(v) for k, v in obj.items() if k != "outputSchema"}
        if isinstance(obj, list):
            return [strip_output_schema(x) for x in obj]
        return obj
    compact = json.dumps(strip_output_schema(data), ensure_ascii=False, separators=(",", ":"))
    return len(compact.encode("utf-8"))

def check(root: Path):
    problems = []
    app = json.loads((root / "app.json").read_text(encoding="utf-8"))
    skills = app.get("agent", {}).get("skills", [])
    if len(skills) > 30:
        problems.append(f"SKILL 数量 {len(skills)} 超过 30 个上限")
    for name, limit in LIMITS.items():
        for p in root.rglob(name):
            size = mcp_effective_bytes(p.read_text(encoding="utf-8")) if name == "mcp.json" \
                   else len(p.read_text(encoding="utf-8").encode("utf-8"))
            if size > limit:
                problems.append(f"{p} 有效字节 {size} 超过 {limit}")
            print(f"{p}: {size}/{limit} B")
    return problems

# 自检：构造一个超长 SKILL.md 验证守卫会报错
import tempfile
with tempfile.TemporaryDirectory() as d:
    root = Path(d)
    (root / "app.json").write_text('{"agent":{"skills":[]}}', encoding="utf-8")
    (root / "SKILL.md").write_text("x" * 16_001, encoding="utf-8")
    errs = check(root)
    assert any("超过 16000" in e for e in errs), errs
    print("守卫自检通过：", errs)
```

【推断】脚本里的 `mcp_effective_bytes` 是对官方"除去所有 outputSchema 字段及空格、换行符后再计算"这句口径的工程化实现；JSON 字段顺序、中文转义方式可能影响精确字节数，上线前以微信开发者工具的提示为准。

## 4.8 小结

- SKILL = 一个场景的完整能力封装，含 SKILL.md + mcp.json + 原子接口/组件 + index.js。
- 必须放在 `independent: true` 的独立分包，开启 `lazyCodeLoading`。
- 三条硬门槛：≤30 个 SKILL、SKILL.md ≤16000 B、mcp.json ≤24000 B（剔除 outputSchema 与空白），另有 AGENTS.md 10000 B、page-meta.json 8000 B。
- 门槛检查脚本可直接进 CI，避免写完才发现超限。
