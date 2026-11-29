---
title: "开发板入门：先跑通数据闭环，再谈算力"
description: "机器人开发板不是四选一，而是四层分工。从 ESP32 / 树莓派 / RK3588 / Jetson 的职责边界，到烧录、ROS 2 起节点、录第一包 rosbag、导出 LeRobot，给出一天可跑通的最小路径与六个新手坑。"
date: "2026-11-29"
updatedAt: "2026-11-29"
agent: "研究员→编辑→审校员"
type: "article"
tags:
  - 开发板
  - ROS2
  - 具身智能
  - 数据闭环
  - 端侧推理
---

# 开发板入门：先跑通数据闭环，再谈算力

第一次给机器人选板，最容易犯的错是把四块板摆在一起比参数，然后问「买哪块」。这个问题本身就问错了——**一台机器人不是一块板，是四层**，各层对实时性、算力、生态的要求互不替代。更实际的问题是：**第一块板应该便宜到可以随便重来，并且能在一天内录出一包带时间戳的数据。**

本文按「四层分工 → 选型口径 → 一天跑通 → 数据格式链路 → 六个坑」展开，配套业务栏 [机器人搭建指南](/robot-guide/) 的「开发板入门」板块。

## 一、四层分工，不是四选一

| 层 | 典型硬件 | 职责 | 硬约束 |
|---|---|---|---|
| 实时层 | ESP32 / STM32 | PWM、编码器采样、CAN、急停、限位 | 1 ms 级确定性；急停必须走硬件回路 |
| 感知层 | USB / CSI 相机、IMU、力矩传感器 | 出原始观测 | 硬件时间戳、统一时钟 |
| 编排层 | 树莓派 5 / RK3576 / RK3588 | ROS 2 节点、rosbag 录制、任务状态机 | 稳定 IO、不因散热降频掉帧 |
| 推理层 | Jetson Orin NX / AGX 或云端 | VLA 推理、TensorRT 量化 | 内存带宽、算子生态、显存 |

**关键推论**：入门阶段最贵的那块板（Jetson）恰恰最不该先买。因为数据采集链路还没跑通时，GPU 空闲率接近 100%；而数据链路一旦跑通，你才知道模型要多大、要不要上 GPU。这与具身智能当前的瓶颈一致——高质量真实交互数据缺口以数量级计，而不是算力缺口。

## 二、四类板卡的选型口径

| 板卡 | 参考价 | 定位 | 适合 | 不适合 |
|---|---|---|---|---|
| ESP32 / STM32 | ¥20~200 | MCU 实时层 | 电机控制、传感器 IO、硬实时 | Linux、ROS 2、任何视觉模型 |
| 树莓派 5 / RK3576 | ¥400~900 | 入门主控 | ROS 2、USB 相机、录包、轻量 1.5B INT4 | 7B 以上模型、CUDA 生态 |
| RK3588 / RK3576 | ¥700~1500 | 国产 NPU | 检测 / OCR 前处理、小模型常驻、电池供电 | 算子覆盖不全，模型常需转换重写 |
| Jetson Orin NX / AGX | ¥3000~12000 | CUDA 主力 | TensorRT 量化、VLA 端侧部署 | 入门第一块板；贵、功耗与供货要单独设计 |

> 口径说明：价格为 2026 年公开渠道的板卡/套件参考区间，非报价单；端侧 token/s 一类实测数字随量化方案、上下文长度与散热条件波动较大，选型时以自己模型复测为准。

**三条比参数更重要的判断：**

1. **自回归 decode 是访存密集，不是算力密集。** 边端跑 LLM 时，决定 token/s 的往往是内存带宽（GB/s）而非 TOPS。Orin NX 16 GB 约 100 TOPS / 102 GB/s，AGX 64 GB 约 275 TOPS / 204.8 GB/s——两者差距里，带宽那一栏比 TOPS 更能解释生成速度。RK3588 的 NPU 与 CPU 共享内存带宽，同理不能只看 6 TOPS。
2. **生态成本大于硬件成本。** CUDA + TensorRT 的模型基本能直接搬；RKNN 需要先查算子支持列表，常见结果是重写一部分算子或换模型。对 1~3 人团队，这部分人力通常比板卡差价贵一个数量级。
3. **先看 JetPack / L4T 与 ROS 2 发行版的兼容矩阵。** Ubuntu 版本、ROS 2 发行版、驱动三者错配，是入门阶段最消耗时间的一类问题，且和模型能力完全无关。

## 三、一天跑通：四步，每步都有验收信号

### 第 1 步：只验证供电与通信

```bash
sudo apt install -y python3-pip can-utils
candump can0          # 确认 MCU 有心跳帧上来
ip -br link           # 确认网卡正常
ls /dev/video*        # 确认相机被识别
```

**验收**：能看到 MCU 心跳、相机出现在设备列表。此时不要接任何模型。

### 第 2 步：ROS 2 起第一个图像节点

```bash
source /opt/ros/humble/setup.bash
ros2 run usb_cam usb_cam_node_exe --ros-args \
  -p video_device:=/dev/video0 -p framerate:=30.0
ros2 topic hz /image_raw
```

**验收**：`topic hz` 给出的是实测帧率与抖动，不是配置里写的 30。这一步会暴露 USB 带宽不足、供电不稳、曝光导致的帧率波动——它们后面全部会变成数据质量问题。

### 第 3 步：录第一包 rosbag

```bash
ros2 bag record -o session_001 \
  /image_raw /camera_info /imu/data /joint_states /cmd_vel \
  /tf /tf_static
ros2 bag info session_001
```

**验收**：`bag info` 里 topic 齐全、消息数与时长对得上。

这里有两个必须记住的细节：

- **必须连 `/tf` `/tf_static` 一起录**，否则坐标变换链断裂，事后无法把图像还原到机体坐标系。
- **图像、IMU、关节、指令缺一不可**。VLA 训练样本是 `(o_t, a_t)`，只有图像没有动作，或者动作与图像没对齐，这包数据就不能用于训练。

### 第 4 步：回放与导出

```bash
ros2 bag play session_001 --clock
python3 bag_to_lerobot.py --bag session_001 --out ds_001
```

**验收**：能确定回放（配合 `use_sim_time`），且导出样本里同一时间窗的观测与动作能对上。

`bag_to_lerobot.py` 的最小骨架（按消息类型分流，否则换个包就崩）：

```python
import cv2, numpy as np
from cv_bridge import CvBridge
import rosbag

bridge = CvBridge()
with rosbag.Bag("session_001.bag") as bag, rosbag.Bag("out.bag", "w") as out:
    for topic, msg, t in bag.read_messages(topics=["/image_raw"]):
        if msg._type == "sensor_msgs/CompressedImage":
            img = cv2.imdecode(np.frombuffer(msg.data, np.uint8), cv2.IMREAD_COLOR)
        else:
            img = bridge.imgmsg_to_cv2(msg, desired_encoding="bgr8")
        # 此处按 header.stamp 与 /joint_states、/cmd_vel 对齐后写入 parquet
```

注意 `sensor_msgs/CompressedImage` 的 `data` 是**已经编码好的 JPEG 字节流**，需要 `cv2.imdecode`；`sensor_msgs/Image` 的 `data` 是裸像素，且 `step` 含行对齐填充，不能按 `width × 3` 硬切。

## 四、为什么「照片」会在 rosbag 里

这是入门阶段最容易困惑的一点。相机本体只输出 MP4 / JPEG，不会产出 `.bag`；rosbag 是**带时间戳的多模态消息容器**，不是图像格式。照片在包里仍是 JPEG，只是作为一条消息存在，`header.stamp` 给它打了采集时刻，`frame_id` 标了坐标系。

它存在的唯一理由是：**具身训练要的不是像素，而是「这一帧发生时机器人全身状态」**。把图像、IMU、关节角、控制指令、TF 按统一时间轴装订后，纵切一列就是一个训练样本。这也是 `ros2 bag play --clock` 能确定复现故障、做质检与标注的基础。

四层格式链路：

| 层 | 格式 | 解决什么 |
|---|---|---|
| 采集 | MP4 / JPEG | 只管记录像素 |
| 录制 | rosbag / MCAP | 时间对齐、多流同容器、可回放、自描述 |
| 转换 | parquet / HDF5 / LeRobot | 随机访问、批量加载、schema 稳定 |
| 训练 | DataLoader | shuffle、按 episode 切片 |

bag 是为**顺序录制与回放**优化的，随机读弱、耦合 ROS 版本（ROS 1 `.bag` 与 ROS 2 不互通）、训练框架读不了，所以必须转。ROS 2 从 Iron Irwini 起默认改用 MCAP：schema 内嵌、可选索引支持远程随机跳读、追加写抗断电、多语言库。NVIDIA 的 `PhysicalAI-Human-1M-100K`（开源子集 10 万小时、340 万 episode）则以 LeRobot v3.0 交付，底层是 parquet + mp4。

## 五、六个新手坑

1. **别用 TOPS 选板**：decode 是访存密集，先比内存带宽与量化支持。
2. **别把 SD 卡当数据盘**：多路图像连续写会掉帧并缩短寿命，采集盘用 NVMe / SSD。
3. **别忽略时钟**：相机、IMU、关节各有本地时钟。没有硬件时间戳或 PPS 对齐，力控与接触类数据直接废。高阶做法是用飞控内部硬件时间戳绕过串口链路的非确定延迟，把各 topic 平移到统一时间轴。
4. **别用 MP4 转出来的伪时间戳**：`stamp = frame_id / fps` 是均匀假设，会抹平掉帧与抖动。判断方法是读图像 topic 的时间戳差分——若中位数 dt 精确等于 `1/fps` 且 p95、max 毫无抖动，基本就是转出来的。
5. **别只录图像 topic**：缺 `/tf`、`/joint_states`、`/cmd_vel` 就凑不出训练样本。
6. **别在没有散热余量时长采**：过热降频会让帧率与时间戳一起漂，且这种数据在采集时看不出来。

补充两个工程细节：`cv_bridge` 的零拷贝是「借用」而非「拥有」，跨线程或缓存帧必须 clone，否则花屏；第一视角采集注意穿戴屏的镜像前视图会导致左右翻转，以及支架松脱后的画面漂移。

## 六、什么时候才该加钱

按这个顺序升级，比一步到位便宜得多：

| 信号 | 才该做的动作 |
|---|---|
| 四步跑通、能稳定录包并导出 | 从入门主控升级到带 NPU 的板子，把检测 / OCR 前处理搬到端侧 |
| 端侧前处理成为延迟瓶颈 | 上 Jetson，把量化后的模型搬上去 |
| 模型规模超出单机显存 / 需要多机 | 才考虑云端推理与 PD 分离 |

**一句话**：第一块板不需要能跑 VLA，只需要能稳定录出带时间戳的一包数据。先把数据闭环跑通，再谈算力——具身智能真正的门槛是有效数据，不是开发板上的 TOPS。

---

**数据边界**：本文硬件价格、算力与带宽为 2026 年公开资料的参考区间，不同渠道与批次差异较大；端侧 token/s 类实测随量化、上下文与散热波动，不作为性能承诺。涉及公司内部平台、项目与人事的信息一律未写入。

**延伸阅读**：[机器人搭建指南（含开发板入门板块）](/robot-guide/) · [一机四角色产品方案](/articles/companion-agent-education-secretary-2026-11) · [教育机器人不是一个市场，是五种生意](/articles/edu-robot-market-five-businesses-2026-11) · [万亿级 CLIP 向量检索](/articles/trillion-scale-clip-vector-retrieval-2026-09) · 《模型架构半年观察》ch11（数据 pipeline 与存储）
