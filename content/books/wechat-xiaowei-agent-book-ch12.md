---
title: "微信小微 Agent 全书 - 第12章: 总账：数字对账、未公开清单与最终判断"
book: "微信小微 Agent 全书：一句话如何调起小程序，以及谁来写 SKILL"
chapter: "12"
chapterTitle: "总账：数字对账、未公开清单与最终判断"
description: "用可运行脚本收敛全书所有推断数字并 assert 钉死，汇总未公开项清单，逐条对账二手说法与官方事实，给出对微信小微 Agent 机制的最终判断"
date: "2026-11-27"
updatedAt: "2026-11-27"
agent: "研究员→编辑→审校员"
tags:
  - "总账"
  - "对账"
  - "未公开"
  - "结论"
type: "book"
part: "篇三 · 流量与治理"
---

# 第 12 章 · 总账：数字对账、未公开清单与最终判断

## 12.1 全书数字总账脚本

前面 11 章散落了大量数字，其中不少是【推断】。按用户偏好，把全书所有【推断】数字收敛进一个函数，用 `assert` 钉死，并真的跑一遍。

```python
# xiaowei_ledger.py —— 全书数字总账（在 signal 仓库根目录运行）
from dataclasses import dataclass, asdict

@dataclass(frozen=True)
class Ledger:
    # 【官方】单点上限
    max_skills: int = 30
    skill_md_bytes: int = 16_000
    mcp_json_bytes: int = 24_000
    agents_md_bytes: int = 10_000
    page_meta_bytes: int = 8_000
    content_kb: int = 200
    shared_timeout_s: int = 300
    page_link_max: int = 20
    error_rate_limit: float = 0.20
    decay_factor: float = 0.8
    decay_window_days: int = 7
    min_wechat_client: str = "8.0.79"
    min_lib_handoff: str = "3.16.2"
    min_lib_query: str = "3.17.5"

    # 【推断】派生值
    @property
    def skill_md_total_bytes(self) -> int:
        return self.max_skills * self.skill_md_bytes

    @property
    def mcp_json_total_bytes(self) -> int:
        return self.max_skills * self.mcp_json_bytes

    @property
    def skill_md_total_kb(self) -> float:
        return round(self.skill_md_total_bytes / 1024, 2)

    @property
    def mcp_json_total_kb(self) -> float:
        return round(self.mcp_json_total_bytes / 1024, 2)

    @property
    def error_rate_checks_per_3d(self) -> int:
        return 3   # 每 3 天一个周期

    @property
    def score_after_7d_no_eval(self) -> float:
        return round(100 * self.decay_factor, 2)   # 以 100 分为基准

L = Ledger()

assert L.skill_md_total_bytes == 480_000
assert L.mcp_json_total_bytes == 720_000
assert L.skill_md_total_kb == 468.75
assert L.mcp_json_total_kb == 703.12
assert L.score_after_7d_no_eval == 80.0
assert L.error_rate_limit == 0.20
assert L.shared_timeout_s == 300
assert L.page_link_max == 20
assert L.min_wechat_client == "8.0.79"

print("=== 全书数字总账 ===")
for k, v in asdict(L).items():
    print(f"  {k}: {v}")
print("--- 推断派生 ---")
print(f"  SKILL.md 理论总量: {L.skill_md_total_bytes} B / {L.skill_md_total_kb} KB")
print(f"  mcp.json 理论总量: {L.mcp_json_total_bytes} B / {L.mcp_json_total_kb} KB")
print(f"  100 分版本 7 天未评测: {L.score_after_7d_no_eval}")
print("全部 assert 通过")
```

实际运行结果（Windows / Python 3.13）：

```text
=== 全书数字总账 ===
  max_skills: 30
  skill_md_bytes: 16000
  mcp_json_bytes: 24000
  agents_md_bytes: 10000
  page_meta_bytes: 8000
  content_kb: 200
  shared_timeout_s: 300
  page_link_max: 20
  error_rate_limit: 0.2
  decay_factor: 0.8
  decay_window_days: 7
  min_wechat_client: 8.0.79
  min_lib_handoff: 3.16.2
  min_lib_query: 3.17.5
--- 推断派生 ---
  SKILL.md 理论总量: 480000 B / 468.75 KB
  mcp.json 理论总量: 720000 B / 703.12 KB
  100 分版本 7 天未评测: 80.0
全部 assert 通过
```

【推断】几个派生值的计算式：

- `468.75 = 30 × 16000 ÷ 1024`
- `703.12 = 30 × 24000 ÷ 1024 = 703.125`，Python `round` 采用银行家舍入（偶数舍入），取 `703.12`；这不是笔误，第 1 章的值已同步。
- `80.0 = 100 × 0.8`

## 12.2 未公开总清单

以下信息官方未披露，全书没有把它们写进任何配置表或当规格引用：

| # | 未公开项 | 为什么重要 | 本书处理 |
|---|---|---|---|
| 1 | 小程序 MCP 的底层传输协议细节 | 决定协议实现 | 官方说"开发者无需理解"，跳过 |
| 2 | 小微主模型 WeLM 的参数量、完整版本 | 影响能力边界 | 只用【二手】"WeLM-V4 / MoE / 128K"作背景，不进配置 |
| 3 | 意图匹配的语义阈值与排序公式 | 决定命中 | 第 10、11 章明确标【推断】，不当公式 |
| 4 | 用户诉求 / 历史习惯 / POI / 运营质量的权重 | 决定流量 | 只列因素，不猜权重 |
| 5 | 灰度放量的具体阈值与时间表 | 决定何时可用 | 只说"仍在灰度" |
| 6 | 调用 30 个 SKILL 时是否共享推理预算 | 影响 SKILL 切分策略 | 只按单项上限推算，不假设总额 |
| 7 | 原子组件「实时动态」上下文的完整 API 集 | 影响卡片能力 | 官方只列概念，不列全表 |
| 8 | 半屏页面受限能力的具体清单 | 影响页面设计 | 只说"部分受限" |
| 9 | 问题发生率中"开发者原因"的判定细则 | 影响质量治理 | 只引用定义与阈值 |
| 10 | 小微入口的精确总数（官方 16 / 第三方 28） | 影响流量估算 | 两口径并列，不取单一值 |
| 11 | 小微接入小程序数量的官方统计 | 影响生态规模判断 | 明确【未公开】 |
| 12 | 支付在原子接口与半屏页之间的准确分工 | 影响支付实现 | 指出官方两处表述冲突，按 API 清单设计 |

## 12.3 逐条对账：二手说法 vs 官方事实

| 常见说法 | 证据等级 | 对账结论 |
|---|---|---|
| "小微模拟点击小程序按钮" | 与【官方】冲突 | 错。官方明确不读屏、不模拟点击、不上传屏幕内容 |
| "小微直接代替小程序发请求" | 半对 | 请求由你的原子接口代码发出，小微只推理调哪个接口和参数 |
| "小微按小程序名字找服务" | 与【官方/二手】冲突 | 错。能力调用层按意图与描述匹配，名字不参与 |
| "写了 SKILL 就一定被调用" | 与【官方】冲突 | 错。还有评测、灰度、问题发生率、运营质量 |
| "小微能自动扣款" | 与【官方】冲突 | 错。AI 专属卡笔笔确认，测试阶段仍需页面最终确认 |
| "小微偷看聊天记录" | 【官方】辟谣为失实 | 错。只在用户主动"问小微"时本地临时读取，用完即弃 |
| "开发模式可以调 wx.requestPayment" | 与【官方】API 清单冲突 | 文档自相矛盾；按清单设计，不假设可用 |
| "自动模式就是零代码最优解" | 【二手】 | 不准确。零代码但精准控制差，与开发模式可并存 |
| "一个小程序最多 30 个原子接口" | 混淆 | 错。30 是 SKILL 数量上限，不是接口数；接口数【未公开】 |
| "SKILL.md 可以引用其他 md" | 与【官方】冲突 | 错。只支持单文件，不支持引用 |
| "context.query 带历史对话" | 与【官方】冲突 | 错。仅本轮 query |
| "页面接力可随时改 pagePath" | 部分错 | `_meta.ui.pagePath` 静态；`handoff.path` 可动态指定 |
| "page-link 可以填 HTTPS 链接" | 与【官方】冲突 | 错。只能填小程序页面路径 |
| "搜索无结果应返回 isError:true" | 与【官方】冲突 | 错。应返回正常结果 + 0 条 + 兜底数据 |
| "4 项指标得分决定调用" | 不完整 | 问题发生率与线上版本评分是"两个重要指标"，还综合其他因素 |

## 12.4 最终判断：小微 Agent 的实现机制是什么

把全书压缩成一句话：

**小微不是读屏点击机器人，也不是万能代发请求器；它是一个住微信里的意图路由器——把用户的话翻译成对开发者预先声明的能力调用，能力在你的独立 JS 环境里执行、由你的代码决定发什么请求，结果以卡片和接力页回到微信界面，而能否被选中取决于描述质量与评测分数。**

拆成六个判断：

1. **交互层是语义的**：小程序 MCP + 原子接口，不读屏、不模拟点击【官方】。
2. **执行层在客户端**：微信客户端独立 JS 环境，登录态与原小程序一致【官方】。
3. **业务层在你手里**：`wx.request` 发不发、发什么由你的代码决定【官方】。
4. **呈现层是协议的一部分**：原子组件卡片 + 三种跳转（page-link / handoff / 账号卡片）【官方】。
5. **入口层是竞争的**：description 与 SKILL.md 写得好不好决定命中，形成 AI SEO【官方权重表 + 推断】。
6. **治理层是保守的**：评测、灰度、问题发生率、隐私授权、支付确认，效率让渡 AI、责任不轻易让渡【官方】。

## 12.5 与站点既有书的最终分工对账

| 书 | 层级 | 本书是否重复 |
|---|---|---|
| AI Agent 实战指南（7 章） | 通用 ReAct、函数调用、多 Agent、记忆、部署 | 不重复；本书讲微信单实现 |
| Skill 与服务 API 版本对应全书（8 章） | 通用 Skill 版本管理 | 不重复；本书讲小程序 SKILL 的物理结构与协议 |
| 大模型训练与推理框架源码全书（15 章） | 训练/推理框架源码 | 不重复 |
| vLLM 算子开发全书（8 章） | 推理算子 | 不重复 |
| 本书 | 微信生态 Agent 接入工程与治理 | 新增 |

## 12.6 给读者的三条行动建议

1. **先确认版本与模式**：微信 8.0.79+ / 基础库 3.16.2（接力）/ 3.17.5（query 透传），Ohos、Mac、Windows 不可用；在公众平台选开发模式申请。
2. **先做 Top 2 场景**：评测看核心功能 Top 1 / Top 2 覆盖率，不要一上来铺满 30 个 SKILL。
3. **把描述当产品写**：`description` 首句写业务对象、ID 声明来源、content 写"事实 + 动作"——这是唯一能被模型直接读到的入口文案。

## 12.7 小结

- 全书数字由 `xiaowei_ledger.py` 收敛并 assert 钉死，实际跑通。
- 12 项【未公开】单列清单，不进配置表。
- 15 条常见说法逐条对账，纠正"模拟点击""自动扣款""按名字找服务"等误读。
- 最终判断：语义路由器 + 客户端执行 + 业务自控 + 协议化呈现 + 描述即流量 + 保守治理。
- 站内既有书都不涉及微信生态 Agent 接入，本书定位独立。
