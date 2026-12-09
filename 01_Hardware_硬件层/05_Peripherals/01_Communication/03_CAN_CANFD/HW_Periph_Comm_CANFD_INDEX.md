# CAN FD 模块索引（AURIX TC3xx）

## 核心问题

TC3xx 的 CAN FD 由哪个模块实现？MCMCAN 与 Bosch M_CAN、NXP FlexCAN 的边界在哪？S0–S5 的学习路线怎么落到可验证的点？

## 结论

1. **MCMCAN 是 TC3xx 的 CAN/CAN FD 模块**：内部是 Bosch M_CAN 节点 + 共享 message RAM + 中断压缩/时钟控制；支持 ISO 11898-1、CAN FD 64 字节、ISO 11898-4 TTCAN。
2. **先 From Zero，再 S0/S1**：From Zero 建立“差分/显性/隐性/120Ω/收发器/经典帧/错误处理”的直觉；S0/S1 再进 FDF/res/BRS/ESI、DLC 表、CRC17/21 + stuff count、NBTP/DBTP、TDC/SSP。
3. **MCMCAN 能力**：最多 4 个 CAN 节点；每个 M_CAN 节点 2 个 Rx FIFO、最多 64 个专用 Rx Buffer、32 个 Tx Buffer、可配置 Tx FIFO/Queue/Tx Event FIFO；message RAM 由多个 M_CAN 共享。
4. **时钟**：fASYN 供 nominal/fast 位速率，fSYN ≥ fASYN；推荐 fASYN = 80/40/20 MHz。
5. **数据段上限**：ISO 11898-2:2016 下 5 Mbit/s；fMCAN=80 MHz 可扩展到 8 Mbit/s，但收发器/拓扑必须支持。

## 背景

`03_CAN_CANFD/` 之前只有 `.gitkeep`。这次按“S0 问题地图 → S1 位时序/SSP → S2 帧/CRC → S3 控制器 → S4 验证 → S5 项目/AUTOSAR”推进；先落 S0/S1，避免直接陷进 message RAM 寄存器。

## 关键机制

### 1 MCMCAN 结构

```text
Host CPU/DMA → MCMCAN 用户接口（时钟/中断/BPI）
                    ├─ M_CAN node 0 ─┐
                    ├─ M_CAN node 1  ├─ 共享 Message RAM
                    ├─ M_CAN node 2  │   （Rx FIFO / Tx Buffer / 过滤器 / TEF）
                    └─ M_CAN node 3 ─┘
```

依据：Ch40.1/40.2（p.40-2/3）、Ch40.3.1.1（p.40-5）。

### 2 平台对照

| 能力 | AURIX TC3xx MCMCAN | NXP FlexCAN（S32K） | Bosch M_CAN |
|---|---|---|---|
| 协议 | ISO 11898-1/-4，CAN FD 64B | 待补 | CAN FD 参考实现 |
| 节点数 | 最多 4 | 待补 | 单节点 IP |
| 消息存储 | 共享 message RAM | 待补 | 共享 RAM 接口 |
| Rx 结构 | 每节点 2×Rx FIFO + 专用 Rx Buffer | 待补 | Rx FIFO/Buffer |
| Tx 结构 | 每节点 Tx Buffer/FIFO/Queue/TEF | 待补 | Tx Buffer/FIFO/Queue |
| 过滤器 | 标准/扩展 ID，范围/掩码 | 待补 | 标准/扩展过滤器 |
| 时钟 | fASYN/fSYN | 待补 | — |

> 空格即缺口；NXP/FlexCAN 列需查 S32K 参考手册后补，不凭印象填。

## 文件清单

| 文件 | 内容 | 格式理由 |
|---|---|---|
| [HW_Periph_Comm_CANFD_From_Zero.md](HW_Periph_Comm_CANFD_From_Zero.md) | 从零：物理层、电路、经典帧、错误、FD 变化、位时序、SSP、FAQ | md：学习路径与结论 |
| [CANFD_From_Zero.html](../../../../99_Attachments_附件/AURIX_TC3xx/CANFD/CANFD_From_Zero.html) | 从零版图文 + 18 条“为什么”FAQ | HTML：电路/波形/拓扑并排 |
| [HW_Periph_Comm_CANFD_S0_S1_Problem_Map.md](HW_Periph_Comm_CANFD_S0_S1_Problem_Map.md) | **进阶**：帧相位、CRC/stuff、NBTP/DBTP、SSP/TDC、S1 验证点 | md：进阶结论与出处 |
| [CANFD_Bit_Timing_SSP.html](../../../../99_Attachments_附件/AURIX_TC3xx/CANFD/CANFD_Bit_Timing_SSP.html) | **进阶**：帧相位/位时序/SSP 图 + 寄存器表 | HTML：相位与延迟并排 |

## 应用场景

- 新项目 bring-up：先配 NBTP/DBTP，确认 BRS 切换与采样点，再接 120Ω/收发器。
- 验证：BRS、FDF/res、CRC/stuff、SSP/TDCV、bus-off、DLEC。
- 与 LIN/SPI 对照：CAN FD 是差分+仲裁，LIN 是单线开漏，SPI 是同步推挽；采样/终端模型不同。

## 关联笔记

- [HW_Periph_Comm_CANFD_From_Zero.md](HW_Periph_Comm_CANFD_From_Zero.md) —— 从零主笔记
- [HW_Periph_Comm_CANFD_S0_S1_Problem_Map.md](HW_Periph_Comm_CANFD_S0_S1_Problem_Map.md) —— 进阶 S0/S1
- [AUTOSAR_Comm_CANFD_BSW_Layers_INDEX.md](../../../../02_Middleware_中间件层/01_AUTOSAR/01_Communication/01_CAN_CANFD/AUTOSAR_Comm_CANFD_BSW_Layers_INDEX.md) —— AUTOSAR CAN BSW L0–L4 分层与逐位帧波形
- [HW_Periph_Comm_Physical_Layer_IO_Circuits.md](../HW_Periph_Comm_Physical_Layer_IO_Circuits.md) —— 通讯物理层电路/波形
- [HW_Periph_Comm_LIN_INDEX.md](../04_LIN/HW_Periph_Comm_LIN_INDEX.md) —— LIN 对照
- [WORKBENCH.md](../../../../WORKBENCH.md) —— 工作台登记

## 待补充问题

1. S2 帧/CRC 细化：CRC 域逐位、stuff count 表、固定 stuff 位位置。
2. S3 控制器：message RAM 布局、Rx FIFO/Tx Buffer、过滤器、TEF、中断。
3. S4 验证：ISO 16845-1/-2、VH6501、眼图、BRS/SSP。
4. S5 AUTOSAR：Can/CanIf/CanTp/CanSm。
5. NXP FlexCAN / Bosch M_CAN 对照列。
6. ISO 11898 全本与 ISO 16845 全本需购买/公司订阅。

## 校验记录

| 日期 | 方式 | 结论 |
|---|---|---|
| 2026-12-09 | 自查 + MCMCAN 原文 | MCMCAN 特性、时钟、FDF/BRS/ESI、NBTP/DBTP、TDC/SSP 回 Ch40；From Zero 的物理层/经典帧/错误处理用 ISO 公开复述交叉核对。 |
| 2026-12-09 | ISO 公开资料核对 | CRC17/21、stuff count、固定 stuff 位用 CiA/ESA + Microchip + Linux 补丁复述；ISO 全本未获取。 |
| 2026-12-09 | 独立 agent 复核 | From Zero 14 条（错误 2、失准 8、存疑 4）+ S0/S1 7 条（错误 2、失准 3、存疑 2）已逐条核实并修正；关键修正见两篇笔记的校验记录。 |

## 标签

`#CAN` `#CANFD` `#MCMCAN` `#M_CAN` `#ISO11898` `#通讯`

## Agent 整理记录

- 2026-12-09：建立 CAN FD 模块索引；新增 From Zero（物理层/电路/经典帧/错误/FAQ），S0/S1 作为进阶。
