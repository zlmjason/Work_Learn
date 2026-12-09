# AUTOSAR CAN BSW 分层索引：从硬点到 MCAL

## 核心问题

CAN 从板级硬点电路到 AUTOSAR MCAL，中间到底跨了几层？每一层的输入/输出契约是什么？在 IFX MCMCAN 与 NXP FlexCAN 上，MCAL 的 Controller/HTH/HRH/HOH 分别落到什么硬件对象？帧协议每一位在总线上是什么波形？

## 结论

1. **本次按 5 层建（L0–L4）**：L0 总线/终端/防护 → L1 收发器 → L2 MCU IO/Pad → L3 CAN 控制器 IP → L4 MCAL Can Driver。L5 及以上（CanIf/PduR/CanTp/COM）暂不展开，只保留边界。
2. **L4 是 MCAL 终点**：Can Driver 把 L3 的控制器/邮箱包装成 Controller、HTH、HRH；CanIf 通过 HOH 映射到 HTH/HRH。
3. **平台对照用 IFX MCMCAN 与 NXP FlexCAN**：MCMCAN 以共享 message RAM + Rx FIFO/Rx Buffer/Tx Buffer/FIFO/TEF 为核心；FlexCAN 以 MB + Rx FIFO + 掩码为核心。
4. **帧协议拆到 bit**：经典标准/扩展数据帧、远程帧、错误帧、过载帧、CAN FD 标准/扩展帧都给出字段顺序、位数、逐位表和波形；FD 的 stuff count/FSB/CRC17/21 单独说明。
5. **证据分级**：MCMCAN/TI 数据手册/ISO 公开复述为 ✅；AUTOSAR SWS 与 FlexCAN 具体寄存器为 🟡（本地无全文/具体 RM）；ISO 全本为 ❓（付费）。

## 背景

之前的 [HW_Periph_Comm_CANFD_From_Zero.md](../../../../01_Hardware_硬件层/05_Peripherals/01_Communication/03_CAN_CANFD/HW_Periph_Comm_CANFD_From_Zero.md) 解决了“CAN 是什么、帧怎么发、BRS/CRC/SSP 是什么”；但“硬点电路 → MCAL”的接口链没有展开。`CAN_BSW.pptx`（77 页）正文主要覆盖 CAN/CAN FD 协议，BSW 只在封面写了 `CANDR → CANIF → PDUR → COM`，不足以作为 L4/L5 的依据。本索引把 L0–L4 单独抽出，并以 MCMCAN/FlexCAN 为例。

## 关键机制

### 1 五层边界

| 层 | 这一层做什么 | 对上/对下契约 | 平台落点 |
|---|---|---|---|
| L0 总线/终端/防护 | 差分传输、120Ω、桩线、ESD/共模/地 | H/L 差分、共模、Z0≈120Ω | 线束/连接器/终端 |
| L1 收发器 | 单端 TXD/RXD ↔ 差分 H/L | VOD、loop delay、对称性、共模 | TI TCAN1042 / SN55HVD233 等 |
| L2 MCU IO/Pad | 引脚电平/驱动/ESD/复用 | TXD/RXD 数字时序 | IFX Port；NXP SIUL2 |
| L3 CAN 控制器 | 位流 ↔ 帧；过滤/存储/中断 | 寄存器、message RAM/MB、中断 | IFX MCMCAN；NXP FlexCAN |
| L4 MCAL Can | 用 AUTOSAR API 管控制器 | Controller / HTH / HRH / HOH | AUTOSAR Can Driver/CanTrcv |

### 2 L4 对象链

```text
CanIf HOH → Can Driver HTH/HRH → MCMCAN Tx/Rx Buffer/FIFO 或 FlexCAN Tx/Rx MB
```

- **HOH**：CanIf 看到的硬件对象句柄。
- **HTH/HRH**：Can Driver 内部的发送/接收硬件对象句柄。
- **Controller**：一个 CAN 控制器实例（MCMCAN node / FlexCAN 实例）。

### 3 帧与波形

HTML 的「帧与波形」节按帧类型切换，给出：

- 经典标准/扩展数据帧：SOF、ID、RTR、IDE、r0/r1、DLC、Data、CRC15、CRC delimiter、ACK slot/delimiter、EOF、IFS。
- 标准/扩展远程帧：RTR=1、无数据段、DLC 表示请求长度。
- 主动/被动错误帧、过载帧：6 位标志 + 8 位界定符。
- CAN FD 标准/扩展帧：RRS/FDF/res/BRS/ESI、DLC 9–15、CRC 域（stuff count + FSB + CRC17/21 + delimiter）、ACK、EOF。
- FD CRC21 域放大：4 位 stuff count + 7 个 FSB + 21 位 CRC + delimiter。
- 每个 bit 的编号、字段、值和说明；波形为 H−L 差分示意。

## 文件清单

| 文件 | 内容 | 格式理由 |
|---|---|---|
| [AUTOSAR_Comm_CANFD_BSW_Layers_Atlas.html](AUTOSAR_Comm_CANFD_BSW_Layers_Atlas.html) | L0–L4 分层图谱 + 帧/波形逐位查看器 | 需要章节切换、帧类型切换和 SVG 波形，HTML 比 md 合适；自包含 |

## 应用场景

- **台架 bring-up**：按 L0→L4 顺序定位“无波形/无 ACK/长帧错/过滤器不收/Tx confirmation 不来”。
- **MCAL 配置评审**：检查 HOH→HTH/HRH 映射、NBTP/DBTP、过滤器、Rx FIFO/MB、Tx 完成事件。
- **帧协议核对**：逐位对照标准/扩展/远程/错误/过载/FD 帧；检查 stuff count/FSB/CRC 域。
- **平台对照**：MCMCAN 的 message RAM/FIFO 与 FlexCAN 的 MB/FIFO 落点差异。

## 关联笔记

- [HW_Periph_Comm_CANFD_From_Zero.md](../../../../01_Hardware_硬件层/05_Peripherals/01_Communication/03_CAN_CANFD/HW_Periph_Comm_CANFD_From_Zero.md) —— CAN/CAN FD 从零
- [HW_Periph_Comm_CANFD_S0_S1_Problem_Map.md](../../../../01_Hardware_硬件层/05_Peripherals/01_Communication/03_CAN_CANFD/HW_Periph_Comm_CANFD_S0_S1_Problem_Map.md) —— 帧相位/位时序/SSP
- [HW_Periph_Comm_CANFD_INDEX.md](../../../../01_Hardware_硬件层/05_Peripherals/01_Communication/03_CAN_CANFD/HW_Periph_Comm_CANFD_INDEX.md) —— 硬件 CAN FD 模块索引
- [AURIX_TC3xx_Manual_Library_Index.md](../../../../01_Hardware_硬件层/01_Core/01_AURIX_TC3xx/AURIX_TC3xx_Manual_Library_Index.md) —— 手册索引
- [AUTOSAR_Comm_SPI_MCAL_Config_Explorer.html](../03_SPI/AUTOSAR_Comm_SPI_MCAL_Config_Explorer.html) —— 另一类 MCAL 配置链参考

## 待补充问题

1. **L5+ 暂缓**：CanIf/PduR/CanTp/COM 的 HOH/L-PDU/TP 细节未展开。
2. **FlexCAN 具体 RM**：S32K 实例的 MB 数量、Rx FIFO 深度、CTRL1/CBT/FDCBT/FDCTRL 位域需按具体 RM 核对。
3. **AUTOSAR SWS 全文**：Can Driver/CanIf SWS 的 API 版本差异、可选 API、DET 检查项需按项目使用的 R4.x 版本核对。
4. **ISO 全本**：ISO 11898-1/-2、16845 全本付费；当前用公开复述。
5. **实测**：MCMCAN/FlexCAN 的 2/5 Mbit/s 眼图、TDCV、bus-off 恢复尚未上台架。

## 校验记录

| 日期 | 方式 | 结论 |
|---|---|---|
| 2026-12-10 | 自查 + MCMCAN 原文 | L0–L4 边界、NBTP/DBTP/TDCR/CCCR、40.4.6 message RAM（p.40-159…165+）、Rx/Tx 页索引已回 Ch40；帧字段/位序用 ISO 公开复述交叉核对。 |
| 2026-12-10 | HTML/JS 自检 | HTML 解析通过；2 段内联脚本 `node --check` 通过；9 个 `data-view` 与 section 对齐；10 个 `data-frame` 与 `FRAME_DEFS` 对齐；本地链接可解析。 |
| 2026-12-10 | 独立 agent 复核（内容） | 13 条（错误 5、失准 6、存疑 2）：12 条修正（经典帧补 STUFF、4.7nF 改示例值、ACK error 删过滤器根因、Message RAM 40.4.6 p.40-159…165+、Rx FIFO/Rx Buffer 40.3.2.4.2/4.3、中断压缩 p.40-6…10、3.3V 共模 1.65V、PDISC/PDR、CRC21 bitCount/相对位序、CRC21 init 标待核）；1 条（&gt;100m 规则）经 TI SN55HVD233-SP §10.2.2 p.22 原文复核，保留并补引文。 |
| 2026-12-10 | 独立 agent 复核（UX） | 10 条（错误 2、失准 3、存疑 5）已修：正文默认全部折叠、`?frame=` 深链切到 frames 并回写 URL、SVG 横向滚动 + 字段表补充窄字段、加深 amber/red/green/muted 对比度、nav `aria-current`/tab `aria-pressed`、hashchange/降级、`prefers-reduced-motion`、移动端 sticky 导航。 |

## 标签

`#CAN` `#CANFD` `#AUTOSAR` `#MCAL` `#MCMCAN` `#FlexCAN` `#BSW` `#帧协议` `#逐位波形`

## Agent 整理记录

- 2026-12-10：建立 L0–L4 分层图谱与逐位帧波形；按用户要求只展开到 MCAL，L5+ 暂缓；平台例子改为 IFX MCMCAN + NXP FlexCAN；内容/UX 两轮独立复核共 23 条已复核（22 修，1 条保留并补证）。
