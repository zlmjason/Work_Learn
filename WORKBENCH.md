# 工作台

> 解决"跳跃式学习"的上下文切换：**每次切主题前读这张表，每次结束写回三行**。
> 主对话只做决策与当前任务；状态写在这里，细节写在各主题的 INDEX。

## 三类学习

三类的完成标准不同：**IP 学习**看到机制与验证点，**书籍学习**建体系，**项目**要交付可演示的闭环。

### A. 模块 IP / 单知识点学习

| 模块 | AURIX TC3xx | ARM Cortex-M7 | 入口 |
|---|---|---|---|
| **QSPI** | 图谱 13 章 + END + APP；MCAL 6 篇；总线章 | 空白 | [HW_Periph_Comm_QSPI_INDEX.md](01_Hardware_硬件层/05_Peripherals/01_Communication/01_SPI/HW_Periph_Comm_QSPI_INDEX.md) |
| **RAM** | 复位/ECC/PROCONRAM/MTU 已整理 | 空白 | [TC3xx_Mem_RAM_INDEX.md](01_Hardware_硬件层/02_Memory/01_RAM/TC3xx_Mem_RAM_INDEX.md) |
| **Flash** | 等待周期/读时序 + 自测 15 题；预取/写缓冲 | 空白（INDEX 待建） | [HW_Mem_Flash_TC3xx_Wait_Cycle_Mechanism.md](01_Hardware_硬件层/02_Memory/02_Flash/HW_Mem_Flash_TC3xx_Wait_Cycle_Mechanism.md) |
| **Core / Trap-Exception** | Trap 8 类 + TIN；现场诊断与 9 个排障剧本（已复核） | 异常模型（已复核修正） | [TriCore 篇](01_Hardware_硬件层/01_Core/01_AURIX_TC3xx/AURIX_TC3xx_Core_Trap_System_Types_Triggers_Handling.md) · [ARM 篇](01_Hardware_硬件层/01_Core/02_ARM_Cortex/ARM_M7_Core_Exception_Model_Types_Entry_Return.md) · [对比篇](01_Hardware_硬件层/01_Core/03_Comparison/Core_Comparison_TriCore_Trap_vs_CortexM7_Exception.md) |
| **Power / 域图** | 供电拓扑、EVR33/EVRC、监控；电源/复位/时钟三域架构图（5 张 SVG） | 空白 | [VDDP3 笔记](01_Hardware_硬件层/03_System/02_Power/HW_Sys_Power_TC3xx_VDDP3_Supply_Network.md) · [域图笔记](01_Hardware_硬件层/03_System/HW_Sys_TC3xx_Power_Reset_Clock_Domains.md) |
| **LIN** | ASCLIN 采样策略（4–16x、1/3 取样、SAMPLEPOINT）+ 交互 HTML；旧 UART 对照 | 空白 | [HW_Periph_Comm_LIN_INDEX.md](01_Hardware_硬件层/05_Peripherals/01_Communication/04_LIN/HW_Periph_Comm_LIN_INDEX.md) |
| **Comm Physical Layer** | 片内 pad + 板级电路 + 实际波形（UART/LIN/I2C/SPI/CAN） | 空白 | [HW_Periph_Comm_Physical_Layer_IO_Circuits.md](01_Hardware_硬件层/05_Peripherals/01_Communication/HW_Periph_Comm_Physical_Layer_IO_Circuits.md) |
| **CAN FD** | From Zero（物理层/电路/经典帧/错误/FAQ）+ S0/S1（NBTP/DBTP、TDC/SSP） | 空白 | [HW_Periph_Comm_CANFD_INDEX.md](01_Hardware_硬件层/05_Peripherals/01_Communication/03_CAN_CANFD/HW_Periph_Comm_CANFD_INDEX.md) |
| **CAN BSW / MCAL** | L0–L4 分层：硬点→收发器→Pad→MCMCAN→MCAL；帧/波形逐位 HTML | NXP FlexCAN（S32K3，M7）对照 L3/L4 | [AUTOSAR_Comm_CANFD_BSW_Layers_INDEX.md](02_Middleware_中间件层/01_AUTOSAR/01_Communication/01_CAN_CANFD/AUTOSAR_Comm_CANFD_BSW_Layers_INDEX.md) |

### B. 书籍系统学习

| 书籍 / 主题 | 进度 | 入口 |
|---|---|---|
| **SoC 设计基础教程** | 路线页 + 第 2 章（处理器子系统）；最后更新 2026-08-23 | [SoC_Book_00_学习路线与问题地图.md](01_Hardware_硬件层/00_SoC_Design_Book_精读/SoC_Book_00_学习路线与问题地图.md) |
| **Cortex-M7 CPU 与总线架构** | 路线已建（S01–S06 + 按需/暂缓两阶段）；素材四份一手规范齐备 | [ARM_M7_Core_CPU_Bus_00_学习路线与问题地图.md](01_Hardware_硬件层/01_Core/02_ARM_Cortex/ARM_M7_Core_CPU_Bus_00_学习路线与问题地图.md) · 素材：`99_Attachments_附件/Processor_Architecture_处理器架构/`、`Bus_Architecture_总线架构/` |
| **The Definitive Guide to ARM Cortex-M3/M4（Yiu 第 3 版）** | 路线已建；DSP/SIMD/FPU 笔记已出，其余主题待补 | [学习路线](01_Hardware_硬件层/01_Core/02_ARM_Cortex/ARM_M3M4_Core_Yiu_00_学习路线与问题地图.md) · [DSP 笔记](01_Hardware_硬件层/01_Core/02_ARM_Cortex/ARM_M3M4_Core_DSP_SIMD_FPU.md) · 解析：`99_Attachments_附件/Processor_Architecture_处理器架构/Definitive_Guide_ARM_Cortex-M3_M4_Yiu/full.md` |
| **计算机组成与设计（RISC-V 版，第 5 版）** | 路线 + V1 图谱 + MinerU 全文（14,928 行 / 740 图） | [全书图谱 HTML](01_Hardware_硬件层/00_Computer_Organization_RISCV_精读/Computer_Organization_RISCV_01_全书图谱.html) · [解析索引](01_Hardware_硬件层/00_Computer_Organization_RISCV_精读/Computer_Organization_RISCV_08_解析索引.md) · [XMind](01_Hardware_硬件层/00_Computer_Organization_RISCV_精读/Computer_Organization_RISCV_02_思维导图.xmind) · 原 PDF 本地不入 git |

### C. 项目学习与实践

| 项目 | 平台 | 状态 | 入口 |
|---|---|---|---|
| **FreeRTOS 移植** | AURIX TC397 + ARM M7 对照 | S0–S9 + SP Port 已定；port / CSA 两篇成稿 | [FreeRTOS_00_总体学习与实践方案.md](02_Middleware_中间件层/02_FreeRTOS/FreeRTOS_00_总体学习与实践方案.md) |
| **AURIX TrapSim 实验** | TC397 TFT + FreeRTOS 工程 | `study/trap-sim` 分支；SYS/MPN 上板通过；ALN/IOPC/OVF/SOVF 待验证 | [AURIX_TC3xx_Core_TrapSim_00_任务跟踪与实验矩阵.md](01_Hardware_硬件层/01_Core/01_AURIX_TC3xx/AURIX_TC3xx_Core_TrapSim_00_任务跟踪与实验矩阵.md) |
| **具身智能视觉随动关节** | TC397 + Jetson Orin Nano Super 8GB | Phase 0 起步（AI Lab 概念热身已编译，待上板） | [Embodied_AI_INDEX.md](03_Application_应用层/01_Embodied_AI_具身智能/Embodied_AI_INDEX.md) · [AI Lab 实验指南](03_Application_应用层/01_Embodied_AI_具身智能/AI_TC397_AI_Lab_线性神经元_训练推理实验指南.md) |

## 实践工程

所有代码实现统一放在外部工程，**仓库只记录结论与现象，不放代码**：

```text
C:\Users\11064\Desktop\TC397_Platform_Jason\ADS\FreeRTOS
```

具身智能项目的代码归属待定（见该项目 INDEX 的待补充）。

## 在研

| 主题 | 类别 | 最近落点 | 下一步 |
|---|---|---|---|
| QSPI | A | 第 7 章触发语义/阈值选型/实现矩阵；第 8 章总线足迹与拓扑图 | ECC 错误路径（PIE/DIE vs SMU alarm）尚未落进章节 |
| RAM | A | §4.4 PROCONRAM 全字段 + §4.4.4 MBIST 联动 + §7.4 MTU 自测 | ARM 列；MTU 错误注入的实践记录 |
| Core / Trap | A | TC3xx Trap 补诊断流程、FCD/FCU 与 9 个场景（已独立复核） | 补 NMI 告警映射和 PIE/DIE 位域 |
| 电源/复位/时钟域图 | A | 5 张 SVG + md 入口；独立复核 18 条已修 | 补上电时序图与二次监控寄存器 |
| LIN | A | 采样策略 + 交互波形；旧 UART 对照 | LIN 帧/调度表；ARM/NXP 对照 |
| 通讯物理层 | A | 跨接口电路/波形总览；待独立复核 | 补实测波形与 Ethernet |
| CAN FD | A | From Zero + S0/S1；两轮独立复核已修（14+7 条） | 按 From Zero 顺序学；S3 message RAM |
| CAN BSW / MCAL | A | L0–L4 HTML + 逐位帧波形；内容/UX 两轮复核已处理（13+10 条） | 补 FlexCAN RM 细节；L5+ 暂缓 |
| FreeRTOS | C | 路线 S0–S9 + SP 系列已定；port/CSA 两篇成稿 | 按 `FreeRTOS_01_学习TODO.md` 取下一支点 |
| AURIX TrapSim | C | `study/trap-sim`；SYS/MPN/ALN_R/ALN_W 上板通过；WORD_HALF_R 已编译待上板 | 烧 WORD_HALF_R/W 验证不 trap；再切 MPN_W/IOPC |
| 具身智能 | C | INDEX 建立，硬件定稿；AI Lab 教学实验在外部工程 `study/ai-lab` 编译通过（待上板）；端侧平台官方资料已入库（约 30 MB） | 按 AI Lab 指南上板观察调试器变量；Phase 0 硬件清单；定 JetPack 6.x 还是 7.x |
| TC397 工具链迁移（ACS+GCC+make） | C | `DOC-001` **已验证**；2026-12-18 用户决定停用 ADS/TASKING 日常链，`master` 已快进合并 `6d569f7`（GCC + Makefile + AI Lab + TrapSim + 自动化脚本 + TCF 调试）；master 构建/烧录/`debug-ai` 全 PASS，板子运行 master 固件 | 日常直接用 `tc397-loop` skill；`aurix-build-analyze` 降级为旧 ADS/TASKING 回退；可选 VS Code F5 验证 |

## 挂起的问题

- QSPI：`SPI_GLOBALCON1_VAL = 0x1700007F` 的 PT1 注释与位域矛盾（不影响 Level 0）
- QSPI：`ERRORFLAGS[8:7]` 的定义与漏检风险
- RAM：ARM 侧 ECC / MPU / 启动初始化的对照列全空

## 最近决策

| 日期 | 决策 |
|---|---|
| 2026-12-18 | **TC397 主分支切到 GCC**：停用 ADS/TASKING 日常链；`master` 合入 AI Lab + TrapSim + GCC 构建/自动化/TCF 调试（`6d569f7`）；主流程用 `tc397-loop` skill |
| 2026-12-17 | 启用 [MCAL/CDD 研发规范](07_Engineering_工程规范/TC3xx_MCAL_CDD_研发流程与交付规范.md)：iLLD+FreeRTOS 类 MCAL+CDD 范围、L1/L2 双轨、设计+验收前置、MISRA C:2012 裁剪、功能分支+人工合并闸门、AI 不自动合入/烧板 |
| 2026-12-13 | TrapSim 用外工程独立分支 `study/trap-sim`；Phase A 安全 trap，Phase B/C 分批，master 不动 |
| 2026-11-30 | 学习与项目分三类：**模块 IP / 单知识点**、**书籍系统学习**、**项目学习与实践** |
| 2026-11-30 | 具身智能硬件定稿：TC397 + Jetson Orin Nano Super 8GB |
| 2026-11-27 | 实践记录放各主题 INDEX；代码放外部工程 `TC397_Platform_Jason` |
| 2026-11-27 | 工作方式：主窗口做决策，子代理补另一平台，状态落 WORKBENCH |
| 2026-11-26 | 技能触发面按"用户原话"写，技能数 19→15 |

## 更新规则

1. 切换主题时：读本文件对应行 → 读该主题 INDEX → 回一句"上次停在哪"
2. 结束时：更新「在研」该行；有新待办写进 INDEX 的「待补充问题」
3. 每条线最多三行状态，细节一律下放到 INDEX
4. 新文档完成：先按 §6.6 取证（`[文档简称] Ch.X.Y（p.N）`），再派独立 agent 做对抗校验，结论写进该 INDEX 的「校验记录」
5. 新主题先归类（A/B/C），再决定产出形态：A 类进 INDEX，B 类进路线页，C 类进项目 INDEX + 实践记录
