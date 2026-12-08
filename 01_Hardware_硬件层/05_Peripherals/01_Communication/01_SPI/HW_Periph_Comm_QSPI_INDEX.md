# QSPI 索引：AURIX 与 ARM 的对照学习入口

## 核心问题

同一条 SPI/QSPI 事务，在 AURIX TC3xx 和 ARM Cortex-M7 上分别怎么实现？哪些是**通用契约**（任何平台都必须满足），哪些是**平台特色**（换平台就要重学）？

## 结论

AURIX QSPI 的本质是"**命令队列 + 移位引擎**"：软件把 C（配置）/D（数据）按地址写进同一个 FIFO，硬件按顺序解释。它的平台特色集中在六处：

1. 两层配置：BACON 逐帧、ECON 驻留（通道 8–15 复用 ECON0–7）
2. 三级分频：TPER → TQ → TQz
3. 采样点可编程：A/B/C 三段
4. FIFO 触发是**边沿**语义（跌破/超过阈值），不是电平
5. 片选由移动计数器托管，可跨多个 block 保持
6. CPU 与 DMA 都是 SPB 的**直接主设备**，访问 QSPI 不经过任何桥

ARM 列目前全空，待补——这正是本索引要推动的下一件事。

## 背景

QSPI 是三条学习主线里做得最深的一条：硬件图谱、AUTOSAR MCAL 实现、总线行为三块都有独立材料。把它作为模板，可以复制到 RAM 和 FreeRTOS 的跨平台对照上。

## 关键机制

### 平台对照表

| 概念 | AURIX TC3xx QSPI | ARM Cortex-M7 | 共性与差异 |
|---|---|---|---|
| 队列模型 | C/D 混合 FIFO，类型由地址决定 | 待补 | 待判定 |
| 配置层次 | BACON 逐帧 / ECON 驻留 | 待补 | 待判定 |
| 时钟生成 | TPER → TQ → TQz 三级 | 待补 | 待判定 |
| 采样点 | A/B/C 三段可编程 | 待补 | 待判定 |
| FIFO 深度与模式 | 4 格；TXFM/RXFM 三种中断模式 | 待补 | 待判定 |
| 触发语义 | 边沿（跌破/超过阈值） | 待补 | 待判定 |
| 片选 | 16 路 SLSO + 移动计数器 | 待补 | 待判定 |
| 数据模式 | Short / Long / Continuous / XXL / MC | 待补 | 待判定 |
| 错误模型 | 9 个 ERRORFLAGS + PT1/PT2 | 待补 | 待判定 |
| 总线连接 | CPU/DMA 为 SPB 直接主设备 | 待补 | 待判定 |

> 填不出右列就是缺口。每次补一行，都要写清"是契约相同、还是实现不同"。

### 当前进度

| 块 | 状态 | 落点 |
|---|---|---|
| 硬件图谱 | 13 章 + END + APP | `HW_Periph_Comm_QSPI_Study_Atlas.html` |
| 总线行为 | 第 08 章（25 beat、5 周期等待、竞争预算、拓扑图） | 同上 |
| MCAL 实现 | 需求模型 / 概念映射 / Level 0 / Level 1-2 / 配置 / 调试 | `AUTOSAR_Comm_SPI_MCAL_01..06.md` |
| 场景伪代码 | 10 种 FIFO 补给场景 | `HW_Periph_Comm_QSPI_10_Scenarios_Register_Pseudocode.md` |
| 架构工程页 | 17K 单页 | `HW_Periph_Comm_QSPI_Hardware_Architecture_Engineering.html` |
| 电气/IO 与采样 | 第 02 章新增“电气/IO”展开块 | 同上 |
| ARM 对照 | **未开始** | — |

## 应用场景

### 实践记录

代码统一在外部工程，本表只记录**做了什么、看到什么、结论是什么**：

```text
C:\Users\11064\Desktop\TC397_Platform_Jason\ADS\FreeRTOS
```

| 日期 | 平台 | 做了什么 | 现象 | 结论 |
|---|---|---|---|---|
| — | — | 待填 | — | — |

## 关联笔记

**QSPI 本体**

- [HW_Periph_Comm_QSPI_Study_Atlas.html](HW_Periph_Comm_QSPI_Study_Atlas.html) — 硬件图谱（主入口）
- [HW_Periph_Comm_QSPI_Hardware_Architecture_Engineering.html](HW_Periph_Comm_QSPI_Hardware_Architecture_Engineering.html) — 架构工程页
- [HW_Periph_Comm_QSPI_10_Scenarios_Register_Pseudocode.md](HW_Periph_Comm_QSPI_10_Scenarios_Register_Pseudocode.md) — 寄存器级伪代码

**AUTOSAR MCAL 侧**

- [AUTOSAR_Comm_SPI_MCAL_01_Requirement_Model.md](../../../../../02_Middleware_中间件层/01_AUTOSAR/01_Communication/03_SPI/AUTOSAR_Comm_SPI_MCAL_01_Requirement_Model.md)
- 同目录 02–06 篇 + `AUTOSAR_Comm_SPI_MCAL_Config_Explorer.html`

**相邻但不同主题（SafeSPI）**

- [HW_Periph_Comm_SafeSPI_Origin_Background_13K_MCU_Support_Analysis.md](HW_Periph_Comm_SafeSPI_Origin_Background_13K_MCU_Support_Analysis.md)

## 待补充问题

1. ARM Cortex-M7 侧 QSPI/SPI 的对照列（触发语义、FIFO、片选）
2. `ERRORFLAGS[8:7]` 的定义与漏检风险
3. `SPI_GLOBALCON1_VAL = 0x1700007F` 的 PT1 注释与位域矛盾
4. MCAL Level 1/2 的实机验证（当前工程只用到 Level 0）
5. 正文里的 ECC 错误路径（PIE/DIE vs SMU alarm）尚未并入第 08 章

## 校验记录

| 日期 | 范围 | 方式 | 结论 |
|---|---|---|---|
| 2026-11-27 | 本索引的结论与对照表 | 自查 | **未做独立校验**；AURIX 列取自已发布的图谱与 MCAL 笔记，ARM 列全空 |

## 标签

`#QSPI` `#SPI` `#AURIX` `#ARM` `#跨平台对照` `#索引`

## Agent 整理记录

- 2026-11-27：建立。作为 WORKBENCH 三条主线之一的入口；AURIX 列按现有材料填充，ARM 列留空待补。
