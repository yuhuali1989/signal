---
title: "从 NPU 到 B300：推理算力天梯，以及 45B 放云端、端侧只留 Agent 的架构论证"
description: "把端侧 NPU、边缘 SoM、数据中心推理卡到 Blackwell Ultra / GB300 NVL72 排成七层天梯，拆开算力、带宽、功耗三个不同量纲；再论证 45B 放云端、机器人只留一个 Agent 的端云协同架构，给出延迟账、频率解耦、可运行状态机、成本与断网降级。"
date: "2026-11-29"
updatedAt: "2026-11-29"
agent: "研究员→编辑→审校员"
type: "article"
tags:
  - 推理算力
  - 端云协同
  - 机器人架构
  - 内存带宽
  - 单位经济
---

# 从 NPU 到 B300：推理算力天梯，以及 45B 放云端的架构论证

两个问题其实是一条链：**先把算力天梯的量纲拆清楚，才知道 45B 该放在哪一层；再按频率解耦切端云，才知道机器人上那个 Agent 到底要做什么。**

## 一、天梯不是一条线，是三个不同量纲

从端侧 6 TOPS 到 B300 的 15 PFLOPS FP4，跨度约 2500 倍——但这个数字几乎没有比较意义，因为：

- 端侧标的是 **INT8 TOPS**，且常混用稀疏口径或 INT4 口径；
- 数据中心标的是 **FP8 / FP4 PFLOPS**，NVIDIA 官方表格默认带稀疏（×2）；
- 两者之间还夹着**内存带宽 GB/s、显存容量 GB、互联、功耗 W、每 token 成本**。

同口径内才可比，跨层只谈数量级。统一按稠密口径，七层大致是：

| 层 | 代表 | 算力（稠密） | 带宽 | 功耗 |
|---|---|---|---|---|
| L0 | ESP32 / STM32 | 无 NPU | — | <1 W |
| L1 | RK3588 / RK3576 / QCS6490 | 6~13 TOPS INT8 | 30~50 GB/s | 2~10 W |
| L2 | Hailo-8 / 10H / AX8850 | 20~40 TOPS INT8/INT4 | 主机共享 | 2.5~15 W |
| L3 | Jetson Orin Nano / NX / AGX | 67 / 157 / 275 TOPS（INT8 稀疏） | 68~205 GB/s | 7~60 W |
| L4 | L4 / A10 / L40S / A100 | 0.12~0.73 PF（BF16/FP8 混口径） | 0.3~2 TB/s | 72~400 W |
| L5 | H100 / H200 SXM | 1.98 PF FP8 | 3.35~4.8 TB/s | 700 W |
| L6 | B200 / B300 | 5 PF FP8 · 10~15 PF FP4 | 8 TB/s | 1.0~1.4 kW |
| L7 | GB300 NVL72 | 1080 PF FP4（72 卡合计） | NVLink 130 TB/s | 132~180 kW |

★**数量级剪刀差**：算力约 2500×，带宽约 200×，功耗约 200×。算力涨得远快于带宽与功耗预算，所以标称算力比从来不等于吞吐比。

## 二、决定速度的是带宽墙，不是 TOPS

推理分两段：**prefill 算力受限，decode 带宽受限**。decode 每生成一个 token 要读一遍权重，算术强度约等于 1，理论上限约等于「带宽 ÷ 权重字节数」：

```python
def decode_ceiling(bw_gbs, params_b, bits=4):
    weights_gb = params_b * bits / 8
    return bw_gbs / weights_gb

# 边缘三卡（W4A16 实测口径）
for name, bw, p, measured in [
    ("RK3588 / 1.5B",  40,    1.5, 16.5),
    ("Orin NX / 7B",  102.4, 7.0, 22.5),
    ("AGX Orin / 14B",204.8,14.0, 24.5),
]:
    c = decode_ceiling(bw, p)
    print(f"{name:18s} 上限 {c:5.1f} tok/s | 实测 {measured:4.1f} | 效率 {measured/c*100:4.0f}%")

print("B300 / 70B FP4:", round(decode_ceiling(8000, 70), 1), "tok/s 单流理论上限")
```

Orin NX 与 AGX 的实测已贴到带宽上限的 78%~84%，再堆 TOPS 也提不了速；RK3588 只跑到 25~40%，差的那部分不是硬件不够，是算子支持、量化校准与 CPU 开销——这是「生态成本大于硬件成本」的量化解释。

最后一行更关键：B300 单流 decode 理论上限约 229 tok/s，和 AGX 的 29 tok/s 只差 8 倍，而标称算力差 1500 倍以上。**数据中心卡真正的价值不在单流更快，而在用大 batch 把一次权重读取摊给几十上百个请求**——这就是 continuous batching、PagedAttention、prefix caching 全部优化的经济学来源。

## 三、B300 的定位最容易被误读

| 指标 | B200 | B300 | 变化 |
|---|---|---|---|
| 显存 | 180 GB HBM3e | 288 GB HBM3e | +60% |
| 带宽 | 8 TB/s | 8 TB/s | **持平** |
| FP8 稠密 | 5 PF | 5 PF | **持平** |
| FP4 稠密 | 10 PF | 15 PF | +50% |
| Attention SFU EX2 | ~5 TeraExp/s | 10.7 | 近翻倍 |
| TDP | 1000 W | 1100 W（风冷）/ 1400 W（液冷） | +10~40% |

增量几乎全落在低精度推理与长上下文 attention 上，带宽和 FP8 一点没动。所以它是「为推理规模化设计的卡」，不是训练峰值卡；主要负载仍在 FP8 训练的话，性价比要重算。

> 口径冲突提示：B200 显存有 180/192 GB 两种口径、B300 有 270/288 GB 两种（官方 GB300 为 288 GB）；H200 官方页 FP8 3958 TF 是**稀疏**值，稠密约 1979 TF。凡引用必须标稠密/稀疏与精度。

## 四、45B 并不「必须」上云

```text
45B FP8 ≈ 45 GB 权重
45B FP4 ≈ 22.5 GB 权重
```

单卡 H200（141 GB）、B300（288 GB）轻松驻留，甚至 AGX Orin 64 GB 跑 FP4 也放得下。**上云的理由不是单机放不下，而是多机共享与弹性**。

★**MoE 显存陷阱**：若这 45B 是 MoE（激活 3B），显存仍按**总参数**算——所有专家权重都得常驻，激活参数只影响计算量，不决定放不放得下。选型要追问 EP 并行度与单卡加载多少专家。长上下文 32K~128K 下 KV cache 会吃掉 30~50% 显存，别按「刚好装下」规划。

与站内调研过的 Higgs Realtime Duplex 对照很有意思：它也是 45B MoE，但把 45B 放在**前台**自己 think / call tools，只按需委派更大后端，理由是「全后台」路线会产生 10s+ 空档、每轮调用成本失控。所以 45B 放前台还是放云端，不是算力问题，是**交互节奏与场景频率**的匹配问题：交流密集型适合前台，任务稀疏型适合云端。

## 五、唯一正确的切法：频率解耦

**云端输出必须是「做什么」，不能是「怎么动」。**

| 层 | 职责 | 时间尺度 | 断网时 |
|---|---|---|---|
| L4 云端 45B | 任务规划、语义理解、工具编排 | 200ms~2s（≤5Hz） | 任务挂起 |
| L3 公网链路 | 流式上行、结果回传、心跳 | RTT 20~100ms，抖动 120~400ms | 超时降级 |
| L2 端侧 Agent | 状态机、上行压缩、结果校验、本地兜底 | 20~50ms | 保守策略接管 |
| L1 机载实时环 | 力矩闭环、平衡、碰撞、急停 | 1ms（1kHz） | 照常保命 |

延迟账拆开看：曝光 + ISP/JPEG 编码 15~40ms、上行与公网 RTT 40~200ms、云端排队 10~100ms、45B TTFT + 生成 200ms 到数秒——**乐观约 100ms，典型 180~250ms，抖动 120~400ms**。1 m/s 的传送带上 100ms 就是 10cm 位置误差。20Hz 控制环只有 50ms 预算，云端往返已超支；所以不是「云端更快一点就能进控制环」，是量级上根本不行，而且公网 RTT 的**方差比均值更致命**。

Tesla Optimus 的做法就是高频控制 1000Hz 端侧、低频决策 10Hz 云端；Gemini Robotics 2.5 进产线的分层也是云侧训练/仿真/数字孪生、边缘侧任务规划、端侧毫秒级运动控制与安全防护。

## 六、端上那个 Agent 不是瘦客户端

六项职责缺一不可：① 硬实时控制环与安全状态机（急停走硬件回路）② 上行压缩（事件触发、遥测降采样、只发结构化状态与关键帧，不推原始视频流）③ 心跳与超时（无响应立即进 DEGRADED）④ 结果校验（云端 goal 先过碰撞、限位、力阈值检查）⑤ 断网降级（本地保守策略库 / 1.5~3B 兜底模型 / 退回安全位）⑥ 本地时钟与云端指令时间戳对齐。

★**断网是默认假设，不是异常**。边缘缓存必须用**版本号而不是 `latest`**，否则队内机器人行为不一致。

```python
from enum import Enum
import time

class S(Enum):
    IDLE=0; LISTENING=1; PLANNING=2; EXECUTING=3; DEGRADED=4; SAFE_STOP=5

class EdgeAgent:
    def __init__(self, cloud, local, rt):
        self.cloud, self.local, self.rt = cloud, local, rt
        self.state = S.IDLE
        self.last_goal_ts = 0.0
        self.timeout = 0.4
        self.policy_version = "v2026.11.29-a"

    def observe(self):
        return {"t": time.time(), "pose": self.rt.pose(),
                "keyframe": self.rt.pick_keyframe(),
                "policy": self.policy_version}

    def on_goal(self, goal):
        if not self.local.validate(goal):       # 碰撞 / 限位 / 力阈值
            self.state, _ = S.SAFE_STOP, self.rt.hold()
            return
        self.rt.set_trajectory(self.local.plan(goal))   # 端侧自己生成轨迹
        self.last_goal_ts, self.state = time.time(), S.EXECUTING

    def tick(self):
        self.rt.step_1khz()                     # 与云端状态无关，无条件执行
        if self.state in (S.PLANNING, S.EXECUTING) and \
           time.time() - self.last_goal_ts > self.timeout:
            self.state, _ = S.DEGRADED, self.local.takeover()
        if self.state == S.DEGRADED and self.cloud.healthy():
            self.state = S.IDLE
```

关键点是 `rt.step_1khz()` 在每一个 tick 里无条件执行。这是「只部署一个 Agent」能成立的全部秘密——**Agent 承载的是编排与安全，不是智能本身**。

## 七、成本账：财务前提是多机共享

按公开云价（H200 约 $5.40/h、B300 约 $9.50/h，2026-10 口径）：

```text
单台机器人独占一份 45B：8h/天 × $5.40 ≈ 310 元/天 ≈ 9300 元/月
100 台共享一份（错峰 + 队列隔离）：≈ 120 元/台/月
```

所以这不是「一台机器人连云」，而是「一支车队连一个推理服务」。它反过来要求会话亲和路由（否则前缀缓存命中率从 82% 掉到 24%）、队列优先级隔离、统一评测口径与按有效任务计价。这与具身变现逻辑里「中期靠单位经济模型可证明性」是同一笔账：云端推理的分子就是共享倍数。

还有个反直觉判断：45B FP4 只需 22.5 GB，**放在厂区或门店的边缘节点**往往比公有云更适合机器人——同城 RTT 20~40ms 更稳、数据不出域、多机共享照样成立。

## 八、三条路线怎么选

| 路线 | 结构 | 成立条件 |
|---|---|---|
| A 纯瘦客户端 | 端上只转发，全部依赖云 | 低频任务、可等待、断网能安全停机、多机共享摊薄成本 |
| **B 频率解耦（推荐）** | 端侧实时环 + 本地 1.5~3B 兜底 + 云端 45B 慢思考 + 异步委派 | 绝大多数场景 |
| C 前台 45B | 45B 放近端边缘服务器，云只做更大后端委派 | 交流密集、要求自然打断、对断网敏感 |

B 与 A 的差别只有一块板和一个小模型，却换来断网可用、可打断，以及云端调用次数大幅下降。**如果只加一样东西，加本地兜底模型，不加算力。**

---

**一句话**：从 6 TOPS 到 15 PFLOPS 是约 2500 倍算力跨度，但只有约 200 倍带宽和功耗预算；prefill 吃算力、decode 吃带宽。45B 放云端没问题，问题在于端侧不放东西——云端负责「做什么」且只进 ≤5Hz 规划环，端侧那个 Agent 必须自带实时控制、超时降级、结果校验与本地兜底；财务上靠多机共享而非单机独占。

**数据边界**：硬件规格、云价、延迟数字取自 2026 年公开资料与工程复盘，不同渠道与批次差异较大，仅作量级参考，不作为性能承诺或报价单。涉及公司内部平台、项目与人事的信息一律未写入。

**延伸阅读**：[开发板入门：先跑通数据闭环](/articles/dev-board-starter-kit-2026-11) · [vLLM V1 源码级拆解](/articles/vllm-v1-source-code-architecture-2026-11) · [具身智能的长短期变现](/articles/embodied-ai-monetization-three-curves-2026-11) · 《大模型训练与推理框架源码全书》ch10–13
