# LIN 模块索引（AURIX TC3xx）

## 核心问题

TC3xx 的 LIN 由哪个模块实现？采样、帧格式、错误处理分别由哪些硬件负责？和 ARM / NXP 的 UART-LIN 怎么对照？

## 结论

1. **ASCLIN 是 TC3xx 的 LIN 主模块**：支持 UART / LIN / SPI；LIN 模式有 break、sync、checksum、header/frame/response 超时等硬件支持。
2. **采样策略**：4–16 tick/bit 可配；`BITCON.SM` 选 1 或 3 个采样；三取样是“三取二”多数表决；`SAMPLEPOINT` 填三取样中的最后一个位置。详见 [采样策略笔记](HW_Periph_Comm_LIN_ASCLIN_Sampling_Strategy.md)。
3. **旧 SCR-UART 也带 LIN 支持**，但采样能力不同：异步模式 1/2/3 固定 16x（模式 0 为 fPCLK/2），手册只对起始位写了 2/3 判决，未见可配置采样点。不要把两者混为一谈。
4. **LIN 模式沿用 ASCLIN 的 bit timing**；`FRAMECON.MODE=11B`，没有独立的 LIN 采样寄存器。

## 背景

`04_LIN/` 之前只有 `.gitkeep`，没有笔记。这次从“ASCLIN 采样策略”切入，先建立模块入口；LIN 协议层（帧、调度表、诊断）后续按需展开。

## 关键机制

### 1 ASCLIN 的四类 LIN 事务

| 事务 | 方向 | 硬件支持 |
|---|---|---|
| TxH | 主 → 从 | break 产生、sync `0x55`、ID 发送 |
| TxR | 主/从 | 字节数、checksum 产生 |
| RxH | 从 ← 主 | 可选 auto-baud、break 检测、header 超时 |
| RxR | 主/从 | 字节数、checksum 校验、response 超时 |

依据：Ch36.3.7（p.36-29）。

### 2 平台对照（采样能力）

| 能力 | AURIX TC3xx ASCLIN | ARM Cortex-M7 | NXP S32 |
|---|---|---|---|
| 过采样 | 4–16x 可配 | 待补 | 待补 |
| 每 bit 取样 | 1 或 3（多数表决） | 待补 | 待补 |
| 采样点 | `SAMPLEPOINT` 可配 | 待补 | 待补 |
| LIN 硬件 | break/sync/checksum/超时 | 待补 | 待补 |
| 旧 UART | SCR-UART：异步模式 1/2/3 固定 16x（模式 0 为 fPCLK/2）；起始位 2/3 | — | — |

> 空格即缺口；ARM/NXP 两列需查各自参考手册后补，不凭印象填。

## 文件清单

| 文件 | 内容 | 格式理由 |
|---|---|---|
| [HW_Periph_Comm_LIN_ASCLIN_Sampling_Strategy.md](HW_Periph_Comm_LIN_ASCLIN_Sampling_Strategy.md) | ASCLIN 采样策略、寄存器语义、验证要点 | md：结论与引用需长期迭代 |
| [ASCLIN_Sampling_Waveforms.html](../../../../99_Attachments_附件/AURIX_TC3xx/LIN_Sampling/ASCLIN_Sampling_Waveforms.html) | 过采样/采样点/三取二交互波形 | HTML：参数联动、毛刺注入需要交互 |

## 应用场景

- 新项目 bring-up：先配 16x / 3 samples / `SAMPLEPOINT=9`，用示波器确认 bit 中心。
- 噪声/长线：保持三取样；比较 16x 与 8x 的误码率。
- 开漏 LIN：根据上升沿把采样点右移到缩短后的“1”中心，避免采到“1”的边沿或下一 bit。
- 验证：1-tick 毛刺 + 单点/三点对照，证明采样逻辑生效。

## 关联笔记

- [HW_Periph_Comm_LIN_ASCLIN_Sampling_Strategy.md](HW_Periph_Comm_LIN_ASCLIN_Sampling_Strategy.md) —— 采样策略与交互波形
- [HW_Periph_Comm_QSPI_INDEX.md](../01_SPI/HW_Periph_Comm_QSPI_INDEX.md) —— 串行通讯时序对照
- [WORKBENCH.md](../../../../WORKBENCH.md) —— 工作台登记

## 待补充问题

1. LIN 协议层：帧结构、PID、调度表、诊断帧（0x3C/0x3D）未展开。
2. ARM Cortex-M7 与 NXP S32 的 UART/LIN 采样实现待查手册补表。
3. LIN 2.x 规范对采样点/时钟容差的推荐值未核对。
4. ASCLIN 的 auto-baud（Ch36.3.8）与碰撞检测（Ch36.3.9）对采样点的约束未展开。
5. 旧 SCR-UART 的 LIN 支持（Ch49.14.6）与 ASCLIN 的差异未逐项对照。

## 校验记录

| 日期 | 方式 | 结论 |
|---|---|---|
| 2026-12-09 | 自查 + 原文核对 | 采样结论已回 Ch36.3.3/36.3.7/BITCON/FRAMECON；旧 UART 对照 Ch49.14.2.2。 |
| 2026-12-09 | 交互逻辑自测 | HTML 5 组配置解码结果符合预期（三取二纠正、单点踩毛刺出错）。 |
| 2026-12-09 | 独立 agent 复核 | 10 条（错 1 / 失准 6 / 存疑 3）已修：HTML 开漏波形反相、中心 8 与 `SAMPLEPOINT=9` 混用、边界约束引用、补 `PEN=0` 与 INIT→LIN、FRAMECON 页码、单点典型值、旧 UART 模式 0 限定。 |

## 标签

`#AURIX` `#TC3xx` `#LIN` `#ASCLIN` `#UART` `#采样` `#通讯`

## Agent 整理记录

- 2026-12-09：建立 LIN 模块索引；首篇为 ASCLIN 采样策略，附交互 HTML。
- 2026-12-09：按独立复核 10 条修正；HTML 开漏波形重画，笔记补“名义 vs 实际”对照表。
