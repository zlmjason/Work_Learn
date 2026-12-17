# 具身智能视觉随动关节：项目索引

## 核心问题

如何把已有的 **AURIX TC3xx + PMSM + FreeRTOS** 能力，扩展成一条真实的"**端侧视觉 AI + Linux/ROS2 + 实时控制 MCU**"感知—决策—执行闭环？

## 结论

1. **项目形态**：单自由度视觉随动关节。摄像头固定在旋转关节上，人移动改变画面目标位置，电机转动又改变视角——形成真实的物理闭环，而不是"推理完打印结果"。
2. **职责边界**：AI 决定"想做什么"，MCU 决定"能不能做、怎样稳定做、异常时怎么办"。**MCU 保有本地安全否决权**。
3. **硬件选型（2026-11-30 确定）**：
   - 实时控制：**AURIX TC397**（+ FreeRTOS）
   - 端侧 AI：**NVIDIA Jetson Orin Nano Super 8GB**
   - 取代路线文档中"Jetson 或 RK3588"的待定表述。
4. **路线**：Phase 0–6，2026.10–2027.05。每阶段只增加一个主要能力，并设明确"出口"；上一阶段没闭环不进下一阶段。
5. **最终演示**：正常跟随、状态可视、目标丢失、通信中断、非法命令，再加一次**平台迁移**（Windows → ARM64 端侧）。

## 背景

这是 `03_Application_应用层` 的第一个真实项目，也是把前面三条主线（FreeRTOS / QSPI / RAM）与内核知识落到"可演示系统"上的出口。

现有路线页：[embodied-ai-tc3xx-ros2-roadmap.html](embodied-ai-tc3xx-ros2-roadmap.html)（2025-10-26，39K）。

## 关键机制

### 1. 系统分层

```text
视觉传感（摄像头，后续可加 IMU）
   ↓
端侧 AI 平台（Jetson Orin Nano Super 8GB）
   检测 · 跟踪 · 目标生成 · 系统编排
   ↓  目标位置 / 速度 / 转矩
TC397 + FreeRTOS
   命令校验 · 轨迹约束 · 实时闭环 · WDG · 故障降级
   ↓  PWM / 电流指令
逆变器 + PMSM（编码器 / 电流 / 温度反馈）
   ↓
机械结构带动摄像头 → 改变下一帧视角（物理闭环）
```

### 2. 职责对照（本项目的"两平台"）

| 维度 | AURIX TC397 | Jetson Orin Nano Super 8GB |
|---|---|---|
| 时间属性 | 硬实时、确定性 | 软实时、允许抖动 |
| 主要职责 | 位置/速度/电流闭环、FOC、限幅、保护 | 检测、跟踪、目标生成、ROS2 编排 |
| 输出 | PWM、故障状态、关节状态 | 目标角度/速度/转矩、任务指令 |
| 安全角色 | **最终安全权**：越界拒绝、超时停机、故障降级 | 失效时 MCU 仍能进安全状态 |
| 失效影响 | 关节失控（必须被保护） | 失去目标，MCU 按策略停车/回中 |

### 3. 通信契约（Phase 2 的出口）

路线文档要求的最小机制：

```text
命令：目标量 + 序号 + 时间戳 + CRC
状态：角度 / 电流 / 温度 / 故障码 / 心跳
保护：心跳超时 → 安全停机；非法目标 → 限幅或拒绝
```

接口选型（CAN / 串口 / Ethernet）尚未定，见待补充。

### 4. 阶段路线

| 阶段 | 时间 | 主要能力 | 出口 |
|---|---|---|---|
| Phase 0 | 2026.10–11 | 确定边界与硬件条件 | 电机可安全驱动；框图与接口边界确定 |
| Phase 1 | 2026.11–12 | TC397 实时执行层 | 无上位机也能稳定控制、受控停止、报告故障 |
| Phase 2 | 2027.01 | Windows 上位机协同 | 电脑给目标、TC397 执行并反馈；断开后安全停机 |
| Phase 3 | 2027.02 | Linux 与 ROS2 系统化 | ROS2 能看状态、发目标、诊断通信 |
| Phase 4 | 2027.03 | 视觉闭环与具身应用 | 目标移动时关节自主跟随并保持居中 |
| Phase 5 | 2027.04 | 迁移到端侧 AI 平台 | 同一应用在 Orin Nano 上运行，TC397 侧稳定 |
| Phase 6 | 2027.05 | 工程验证与包装 | 延迟/抖动报告、长跑、故障注入、演示视频 |

## 应用场景

### 实践记录

代码工程**待定**（默认沿用外部工程，见 WORKBENCH）；记录只写"做了什么 / 现象 / 结论"：

| 日期 | 阶段 | 做了什么 | 现象 | 结论 |
|---|---|---|---|---|
| 2026-12-17 | Phase 0 / AI 概念热身 | 将 GPT 生成的 `TC397_AI_Lab.zip`（线性神经元训练/推理）集成到外部工程 `study/ai-lab` 分支（从 master 切出，commit `6a7896c`），补详细中文注释；ADS/TASKING headless clean build + 链接分析 | 主机 GCC 测试 PASS；第 1 轮 w=5,b=5,预测 8.75°，第 20 轮 w≈19.94,b≈10.00,预测≈24.95°；ADS 编译 0 error/0 warning，生成 ELF 3,357,040 B / HEX 62,260 B；链接分析 41 通过/1 警告/0 失败 | 教学实验已可烧板；按 [实验指南](AI_TC397_AI_Lab_线性神经元_训练推理实验指南.md) 上板验证调试器现象，实测结果待补 |

Phase 0 需要先产出的清单：

- TC397 开发板型号与调试环境
- 逆变器 / 编码器 / 电流采样 / 通信接口 / 机械结构
- 第一版命令与状态接口

## 关联笔记

- [embodied-ai-tc3xx-ros2-roadmap.html](embodied-ai-tc3xx-ros2-roadmap.html) — 项目主文档（架构 + 路线）
- [TC397 AI Lab：线性神经元训练与推理实验指南](AI_TC397_AI_Lab_线性神经元_训练推理实验指南.md) — 零基础 AI 概念热身实验（外部工程 `study/ai-lab` 分支）
- [TC397 线性神经元 vs DeepSeek-V4.1-Flash-1214 框图对照](AI_TC397_AI_Lab_vs_DeepSeek_V41Flash_1214.html) — 视觉化对比当前实验与大模型的概念框图（大模型部分为公开资料汇总，标 § 待核实）
- **端侧平台资料**：[Jetson Orin Nano Super 8GB 资料清单](../../99_Attachments_附件/Jetson_Orin_Nano_Super_8GB/MANIFEST.md) — 官方 datasheet、载板规范、用户指南、L4T r36.5.2 / r39.2.2 开发者指南（2026-12-01 抓取）
- FreeRTOS 路线：[FreeRTOS_00_总体学习与实践方案.md](../../02_Middleware_中间件层/02_FreeRTOS/FreeRTOS_00_总体学习与实践方案.md)
- TC397 实时侧基础：[TC3xx_Mem_RAM_INDEX.md](../../01_Hardware_硬件层/02_Memory/01_RAM/TC3xx_Mem_RAM_INDEX.md)、[HW_Periph_Comm_QSPI_INDEX.md](../../01_Hardware_硬件层/05_Peripherals/01_Communication/01_SPI/HW_Periph_Comm_QSPI_INDEX.md)
- 异常处理（故障降级要用）：[AURIX_TC3xx_Core_Trap_System_Types_Triggers_Handling.md](../../01_Hardware_硬件层/01_Core/01_AURIX_TC3xx/AURIX_TC3xx_Core_Trap_System_Types_Triggers_Handling.md)

## 待补充问题

1. 上位机↔TC397 的物理接口：CAN / 串口 / Ethernet，选哪个？带宽与延迟预算多少？
2. TC397 开发板具体型号（TC397 TFT Kit 还是自研板），调试器用哪个？
3. 电机、逆变器、编码器、电流采样的具体型号与参数（Phase 0 出口）
4. Jetson Orin Nano Super 8GB 的接口（USB 摄像头 / GbE）与推理后端（TensorRT）版本
5. 本项目的代码仓库归属：沿用 `TC397_Platform_Jason` 还是新建工程？
6. 路线文档中"Windows 起步"是否保留，还是直接从 Linux/ROS2 开始

## 校验记录

| 日期 | 范围 | 方式 | 结论 |
|---|---|---|---|
| 2026-11-30 | 本索引 | 自查 | 内容取自路线页（**该页未做独立技术复核**）；硬件选型来自用户 2026-11-30 口述 |

## 标签

`#具身智能` `#应用层` `#AURIX` `#TC397` `#Jetson` `#Orin-Nano` `#ROS2` `#PMSM` `#项目索引`

## Agent 整理记录

- 2026-11-30：建立。架构与阶段内容抽取自 `embodied-ai-tc3xx-ros2-roadmap.html`；硬件选型（TC397 + Jetson Orin Nano Super 8GB）来自用户当日确认，覆盖原文档的"Jetson 或 RK3588"待定项。
