# CAN FD S0/S1：帧相位、位时序与 SSP

## 核心问题

CAN FD 相对经典 CAN 到底改了什么？为什么数据段能提速、又为什么需要 SSP？在 AURIX MCMCAN 上，NBTP/DBTP/TDCR 分别管什么？S1 阶段应该先验证哪些点？

## 结论

1. **两套位速率**：仲裁段用 `NBTP`，数据段用 `DBTP`；BRS=recessive 时切到数据段，CRC delimiter 或检测到错误时切回仲裁段。
2. **帧格式变化**：FDF 选 FD/经典帧；RTR 位置改为 RRS；控制段新增 res/BRS/ESI；DLC 9–15 映射到 12/16/20/24/32/48/64 字节；CAN FD 没有远程帧。
3. **CRC 变化**：DLC ≤10（≤16 字节）用 CRC17，DLC >10（≥20 字节）用 CRC21；CRC 域含 4 位 stuff count（3 位 Gray 码 + 偶校验）和固定 stuff 位；CRC delimiter 时切回仲裁位速率。
4. **位时序**：`bit time = (NTSEG1 + NTSEG2 + 3) tq`；`tq = (NBRP+1)` 或 `(DBRP+1)` 个 CAN 时钟；采样点 = `(NTSEG1+2)/(NTSEG1+NTSEG2+3)`（NBTP/DBTP 同理；NTSEG1/NTSEG2 为寄存器编程值，实际段长=编程值+1）。
5. **SSP/TDC**：数据段只有发送端在发；TX→RX 经收发器有环路延迟。TDC 让发送端在 SSP 回采自己的数据；`SSP = 测量延迟 + TDCO`，TDCV 给出实际值；仲裁段 TDC 关闭。
6. **MCMCAN 实现**：M_CAN 节点 + 共享 message RAM；fASYN 供 nominal/fast 位速率，fSYN ≥ fASYN；推荐 fASYN = 80/40/20 MHz。
7. **数据段上限**：ISO 11898-2:2016 下 MCMCAN 支持到 5 Mbit/s；fMCAN=80 MHz 可扩展到 8 Mbit/s，但收发器/拓扑必须支持。

## 背景

经典 CAN 的瓶颈是“仲裁段和数据段同一速率、数据最多 8 字节”。CAN FD 把数据段提速并扩到 64 字节，代价是：帧格式、CRC、位时序、收发器对称性都变复杂。S0/S1 先把“帧相位 + 位时序 + SSP”这三个模型建起来，后面看 message RAM/过滤器才不会散。

## 关键机制

### 1 帧相位：NBTP → DBTP → NBTP

```text
SOF | 仲裁（ID/RRS/IDE） | 控制（FDF/res/BRS/ESI/DLC） | Data（0…64B） | CRC（stuff count + CRC17/21 + FSB + delimiter） | ACK | EOF
        └──────── 仲裁段：NBTP ────────┘   └──────────── 数据段：DBTP（至 CRC delimiter 采样点）────────────┘
```

- FDF=recessive：FD 帧；dominant：经典帧。FDF 位于经典帧保留位（r0/r1）的位置；RTR 位置由 RRS 替代。
- res=dominant 且 BRS=recessive：切换位速率；res=recessive 保留，接收端视为协议异常（PXE）。
- ESI：发送端在帧开始时的错误状态；Error Passive → recessive，否则 dominant。
- 数据段位速率必须 ≥ 仲裁段。

### 2 CRC 与 stuff

| 项目 | 内容 |
|---|---|
| CRC17 | DLC ≤10（≤16 字节）：x¹⁷+x¹⁶+x¹⁴+x¹³+x¹¹+x⁶+x⁴+x³+x+1，init = 10…0 |
| CRC21 | DLC >10（≥20 字节）：x²¹+x²⁰+x¹³+x¹¹+x⁷+x⁴+x³+1，init = 10…0 |
| Stuff count | 4 位：3 位“stuff 位数 mod 8”的 Gray 码 + 1 位偶校验 |
| 固定 stuff 位 | stuff count 前 1 个；stuff count 之后，CRC 域每 4 位后插 1 个（即 stuff count 后紧跟 1 个，随后 CRC 序列每 4 位 1 个）；值取前一位的反 |
| CRC delimiter | 发送该位时切回仲裁位速率；该位长度可变，之后下一个 recessive→dominant 边沿重新同步 |

> ISO 条款：CRC field 见 ISO 11898-1:2015 §10.4.2.6；固定 stuff 位见 §10.5 Frame coding；RRS 见 §10.4.2.3 Arbitration field。条款号来自公开 Linux can-length 补丁与 CiA/ESA 资料；ISO 全本为付费标准，本地未获取全文。

### 3 位时序：NBTP / DBTP

| 寄存器 | 字段 | 作用 |
|---|---|---|
| `NBTP` | NSJW[31:25] / NBRP[24:16] / NTSEG1[15:8] / NTSEG2[6:0] | 仲裁段；复位 0x06000A03（8 MHz → 500 kbit/s） |
| `DBTP` | TDC[23] / DBRP[20:16] / DTSEG1[12:8] / DTSEG2[7:4] / DSJW[3:0] | 数据段；复位 0x00000A33（8 MHz → 500 kbit/s） |
| `TDCR` | TDCO[14:8] / TDCF[6:0] | TDC 偏移与过滤窗 |

```text
tq = (NBRP + 1) 或 (DBRP + 1) 个 CAN 时钟周期
bit time = (NTSEG1 + NTSEG2 + 3) tq
采样点 = (NTSEG1 + 2) / (NTSEG1 + NTSEG2 + 3)
```

NTSEG1/NTSEG2 为寄存器编程值，实际 TSEG1 = NTSEG1 + 1、TSEG2 = NTSEG2 + 1；NBTP/DBTP/TDCR 受 `CCCR.INIT` + `CCE` 保护。

### 4 SSP / TDC

- 数据段只有一个发送端；TX→收发器→总线→RX 的环路延迟可能大于 TSEG1。
- TDC 使能后，发送端在 **SSP** 比较“延迟的 TX 数据”和 RX 数据；错误在下一个常规采样点处理。
- `SSP = 测量 TX→RX 延迟 + TDCO`；TDCV 给出实际值（0…127 mtq）；1 mtq = fASYNi 周期。
- TDC 测量：从 FDF→res 的下降沿开始，到 RX 看到该边沿停止，分辨率 1 mtq。
- 约束：测量延迟 + TDCO < 6 个数据段 bit time，且 ≤127 mtq；TDCF > TDCO 时启用过滤窗。
- 仲裁段 TDC 关闭；数据段到 CRC delimiter 采样点结束。

### 5 时钟与数据段上限

- fASYN 供 nominal/fast 位速率；fSYN ≥ fASYN；推荐 fASYN = 80/40/20 MHz。
- ISO 11898-2:2016 下 MCMCAN 支持到 5 Mbit/s；fMCAN=80 MHz 可扩展到 8 Mbit/s，但收发器不对称/拓扑必须支持。
- ISO 11898-2 的 2/5 Mbit/s 测试条件（公开复述；bit time / recessive 为“连续 5 个显性位后”的接收条件）：2 Mbit/s 时 VCC 4.75–5.25 V、−40…150 °C、RL=60 Ω、CL=100 pF、bit time 500 ns、recessive 400–550 ns；5 Mbit/s 时 VCC 4.85–5.15 V、−40…85 °C、bit time 200 ns、recessive 120–220 ns。

## 图与 HTML

[CANFD_Bit_Timing_SSP.html](../../../../99_Attachments_附件/AURIX_TC3xx/CANFD/CANFD_Bit_Timing_SSP.html)

- 帧相位（NBTP → DBTP → NBTP）；
- 一个 bit 的四段与 NBTP/DBTP 字段；
- SSP/TDC 的延迟与回采；
- 2/5 Mbit/s 条件、寄存器表、S1 验证点。

格式理由：位时序/SSP 需要并排画相位与延迟，HTML 比 md 更适合；页面自包含。

## 应用场景

1. **配置检查**：NBTP/DBTP 的 BRP、TSEG1/2、SJW、采样点；数据段 ≥ 仲裁段。
2. **BRS/SSP 验证**：示波器看 BRS 切换、数据段眼图、TDCV/SSP 是否落在数据位内。
3. **错误注入**：CRC/stuff/固定 stuff 位、FDF/res、BRS、ACK、bus-off；数据段错误看 DLEC。
4. **物理层**：120 Ω 两端、桩线、共模、收发器对称性；5/8 Mbit/s 时尤其敏感。
5. **一致性**：ISO 16845-1/-2 的静态/动态测试；本地无全文，需另取。

## 关联笔记

- [HW_Periph_Comm_Physical_Layer_IO_Circuits.md](../HW_Periph_Comm_Physical_Layer_IO_Circuits.md) —— 通讯物理层电路/波形总览
- [HW_Periph_Comm_CANFD_INDEX.md](HW_Periph_Comm_CANFD_INDEX.md) —— CAN FD 模块索引
- [HW_Periph_Comm_LIN_ASCLIN_Sampling_Strategy.md](../04_LIN/HW_Periph_Comm_LIN_ASCLIN_Sampling_Strategy.md) —— 另一类“采样点”问题
- [AURIX_TC3xx_Manual_Library_Index.md](../../../01_Core/01_AURIX_TC3xx/AURIX_TC3xx_Manual_Library_Index.md) —— 手册索引

## 待补充问题

1. **ISO 全文**：ISO 11898-1:2015 / 11898-2:2016 / 16845-1/-2 全本需购买；当前用 NEN 预览、CiA/ESA、Microchip、Linux 补丁复述，条款号需以正式文本复核。
2. **CAN XL**：与 CAN FD 的边界（2048 字节、PWM 等）未展开。
3. **MCMCAN message RAM/过滤器**：S3 阶段展开（Rx FIFO、Tx buffer/FIFO、过滤器、TEF）。
4. **TTCAN**：ISO 11898-4 的时间触发部分未展开。
5. **实测**：BRS 切换、SSP、5/8 Mbit/s 眼图尚未上台架。

## 校验记录

| 日期 | 方式 | 结论 |
|---|---|---|
| 2026-12-09 | 自查 + MCMCAN 原文 | FDF/res/BRS/ESI、DLC 表、NBTP/DBTP、TDC/SSP 回 Ch40（p.40-24/25/26/27、40-96/97、40-102、40-111/112）。 |
| 2026-12-09 | ISO 公开资料核对 | CRC17/21、stuff count、固定 stuff 位、RRS/帧格式用 CiA/ESA 讲义、Microchip Section 56、Linux can-length 补丁交叉核对；ISO 全本未获取，条款号标注为公开复述。 |
| 2026-12-09 | 独立 agent 复核 | 7 条（错误 2、失准 3、存疑 2）已逐条核实并修正：FSB 规则（stuff count 后紧跟 1 个）、SSP 回程走收发器、SVG 标签越界、控制字段补 ESI/DLC、CRC 标签顺序、75–80% 出处、CRC21 init。 |

## 来源

- CiA/ESA, “CAN FD” presentation: https://indico.esa.int/event/120/contributions/481/attachments/655/701/01_esa_zeltwanger_cia.pdf
- Microchip, Section 56 CAN FD (DS60001549A): https://ww1.microchip.com/downloads/aemDocuments/documents/MCU32/ProductDocuments/ReferenceManuals/Section_56_Controller_Area_Network_with_Flexible_Data_rate_DS60001549A.pdf
- ISO 官方商店（搜索 ISO 11898-1:2015 / 11898-2:2016 / 16845-2:2018；付费）: https://www.iso.org/standards.html
- NEN 官方预览（ISO 11898-1:2015）: https://www.nen.nl/norm/pdf/preview/document/215195/
- NEN 官方预览（ISO 11898-2:2016）: https://www.nen.nl/norm/pdf/preview/document/229166/
- Linux can-length 补丁（引用 ISO 11898-1:2015 §10.4.2.6 / §10.5 / §10.4.2.3）: https://lore.kernel.org/linux-can/20230530144637.4746-3-mailhol.vincent@wanadoo.fr/T/

## 标签

`#CAN` `#CANFD` `#MCMCAN` `#位时序` `#SSP` `#TDC` `#CRC` `#ISO11898`

## Agent 整理记录

- 2026-12-09：建立 S0/S1 问题地图；MCMCAN 原文 + ISO 公开复述交叉核对；HTML 图与笔记同批产出；独立复核 7 条已修。
