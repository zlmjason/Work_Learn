# CAN / CAN FD 从零：物理层、电路、协议、位时序

## 核心问题

完全不懂 CAN 的人，怎么从“两根线”开始，理解显性/隐性、120Ω、收发器、仲裁、错误处理，再过渡到 CAN FD 的 64 字节、BRS、CRC17/21 和 SSP？

## 结论

1. **CAN 是差分、多主、广播总线**：没有主机/从机；谁都能在空闲时发；冲突靠 ID 仲裁，显性 0 赢，低 ID 优先。
2. **物理层看 H−L 差分**：显性（0）差分约 1.5–3 V（RL 50–65 Ω；45–50 Ω 时 1.4–3 V，典型 2 V），隐性（1）约 −120…+12 mV（RL=60 Ω）；两端各 120Ω、中间节点不加终端（SN55HVD233-SP §10.2.1/12.1.2，引 ISO 11898-2）。
3. **MCU 不能直接接总线**：必须经 CAN 收发器，把单端 TXD/RXD 变成差分 H/L，并提供显性驱动、接收和防护。
4. **经典 CAN 帧**（标准数据帧）：SOF、仲裁（ID+RTR）、控制（IDE/r0/DLC）、数据 0–8B、CRC15、ACK、EOF；扩展帧另有 SRR/IDE、r1/r0，远程帧无数据段（DLC 表示请求长度）；位填充保证边沿；ACK 由接收端驱动。
5. **错误处理**：TEC/REC 决定 error-active / error-passive / bus-off；bus-off 是保护，不是芯片坏。
6. **CAN FD 的变化**：64 字节、FDF/res/BRS/ESI、RRS 替代 RTR、无远程帧、CRC17/21 + stuff count + 固定 stuff 位、数据段可切速。
7. **位时序**：一个 bit 分 Sync/Prop/Phase1/Phase2；`bit time=(NTSEG1+NTSEG2+3)tq`；采样点 `(NTSEG1+2)/(NTSEG1+NTSEG2+3)`（NTSEG1/NTSEG2 为寄存器编程值，实际段长=编程值+1）；数据段用 DBTP。
8. **SSP/TDC**：高速数据段（位时间接近/短于环路延迟）时，发送端在 SSP 回采自己的数据补偿收发器环路延迟；`SSP=测量延迟+TDCO`，仲裁段关闭；测量从 FDF→res 下降沿开始，数据段到 CRC delimiter 采样点结束。
9. **上手顺序**：先 500 kbit/s 经典帧，再 FD 64B 不切速，再 BRS 2 Mbit/s，最后 5 Mbit/s；不要一上来就 5 Mbit/s。

## 背景

之前的 S0/S1 笔记假设读者已经懂经典 CAN，直接讲 FDF/BRS/CRC/SSP，对小白太超前。这份从“两根线为什么能抗干扰”开始，把物理层、电路、经典帧、错误处理、FD 变化、位时序、SSP 串成一条线；S0/S1 保留为进阶对照。

## 关键机制（摘要）

### 1 物理层

| 状态 | 逻辑 | H−L | 谁驱动 |
|---|---|---|---|
| 显性 dominant | 0 | 约 2 V | 收发器主动驱动 |
| 隐性 recessive | 1 | 约 0 V | 收发器释放；内部输入偏置定共模（约 VCC/2），终端使 H−L≈0 |

- 差分抗共模噪声/地偏移；双绞线减小环路。
- 两端各 120Ω；中间节点不加；桩线尽量短。

### 2 电路

```text
MCU CAN TX/RX ↔ 收发器 TXD/RXD ↔ CAN_H/CAN_L ↔ 总线（两端 120Ω）
```

- 收发器不是可选；MCU 没有差分驱动/12V 耐受。
- 分裂终端 2×60Ω + 电容（如 4.7nF）可选；TVS/共模电感按需。

### 3 经典帧与错误

- 帧（标准数据帧）：SOF / 仲裁 / 控制 / 数据 0–8B / CRC15 / ACK / EOF；扩展帧另有 SRR/IDE、r1/r0；远程帧无数据段（DLC 表示请求长度）。
- 仲裁：显性 0 赢，低 ID 优先；输的节点退出重发。
- 位填充：连续 5 个相同位插 1 个相反位；填充错→Stuff Error。
- 错误计数：TEC/REC；<128 active，≥128 passive，>255 bus-off；bus-off 等 128×11 隐性位恢复。

### 4 CAN FD

- 64 字节；DLC 9–15 映射 12/16/20/24/32/48/64。
- FDF=recessive → FD；res=dominant 且 BRS=recessive → 切数据段；CRC delimiter/错误切回。
- CRC17（≤16B）/ CRC21（≥20B）+ stuff count（3 位 Gray + 偶校验）+ 固定 stuff 位；无远程帧。
- 数据段用 DBTP；高速数据段用 SSP/TDC 补偿收发器环路延迟（TDCF > TDCO 才启用过滤窗；测量从 FDF→res 下降沿开始，数据段到 CRC delimiter 采样点结束）。

## 图与 HTML

[CANFD_From_Zero.html](../../../../99_Attachments_附件/AURIX_TC3xx/CANFD/CANFD_From_Zero.html)

- 多节点拓扑、显性/隐性波形、收发器+终端电路、实际波形；
- 经典帧/仲裁、错误状态、CAN FD 帧对比；
- 位时序四段、SSP/TDC、MCMCAN 结构、上手顺序、18 条“为什么”FAQ、术语表。

格式理由：物理层/电路/波形需要并排画，HTML 比 md 更适合；页面自包含。

## 学习路径

1. 先读 HTML §0–§3：两根线、显性/隐性、120Ω、收发器电路、实际波形。
2. §4–§5：经典帧、仲裁、错误处理。
3. §6：CAN FD 改了什么。
4. §7–§8：NBTP/DBTP、采样点、SSP/TDC。
5. §9–§10：MCMCAN 结构、上手顺序。
6. 有基础后读 [S0/S1 进阶笔记](HW_Periph_Comm_CANFD_S0_S1_Problem_Map.md)。

## 应用场景

- **第一次接触 CAN**：按 HTML §0–§3 建立“差分/显性/隐性/120Ω/收发器”的直觉，再读 §4–§6。
- **台架 bring-up**：先 500 kbit/s 经典帧，再 FD 64B 不切速，再 BRS 2 Mbit/s，最后 5 Mbit/s。
- **故障定位**：完全收不到先查 H/L、120Ω、收发器供电；偶发错误查终端/桩线/共地/采样点；只有长帧错查 CRC/stuff/BRS/SSP。
- **与 LIN/SPI 对照**：CAN 是差分+仲裁；LIN 是单线开漏；SPI 是同步推挽。三者的“采样/终端”模型不同。

## 关联笔记

- [HW_Periph_Comm_CANFD_S0_S1_Problem_Map.md](HW_Periph_Comm_CANFD_S0_S1_Problem_Map.md) —— 进阶：帧相位/位时序/SSP
- [HW_Periph_Comm_CANFD_INDEX.md](HW_Periph_Comm_CANFD_INDEX.md) —— CAN FD 模块索引
- [HW_Periph_Comm_Physical_Layer_IO_Circuits.md](../HW_Periph_Comm_Physical_Layer_IO_Circuits.md) —— 通讯物理层电路/波形
- [HW_Periph_Comm_LIN_INDEX.md](../04_LIN/HW_Periph_Comm_LIN_INDEX.md) —— LIN 对照

## 来源

- TI TCAN1042-Q1 数据手册: https://www.ti.com/lit/ds/symlink/tcan1042-q1.pdf
- TI SN55HVD233-SP 数据手册: https://www.ti.com/lit/ds/symlink/sn55hvd233-sp.pdf
- CiA/ESA CAN FD 讲义: https://indico.esa.int/event/120/contributions/481/attachments/655/701/01_esa_zeltwanger_cia.pdf
- Microchip Section 56: https://ww1.microchip.com/downloads/aemDocuments/documents/MCU32/ProductDocuments/ReferenceManuals/Section_56_Controller_Area_Network_with_Flexible_Data_rate_DS60001549A.pdf
- Linux can-length 补丁（ISO 条款号）: https://lore.kernel.org/linux-can/20230530144637.4746-3-mailhol.vincent@wanadoo.fr/T/
- ISO 官方商店（11898-1/-2、16845-2 全本付费）: https://www.iso.org/standards.html

## 证据等级

- ✅ **手册/数据手册/公开规范复述**：MCMCAN Ch40；TI TCAN1042-Q1（总线电平 §7.7、环路延迟 §7.8）；TI SN55HVD233-SP（120Ω/40m/0.3m/30 节点 §10.2.1/12.1.1、隐性共模偏置 §9.3.3、分裂终端 §12.1.2）；CiA/ESA、Microchip、Linux can-length 补丁（CRC/stuff/条款号）。
- 🟡 **工程经验**：采样点 75–80%（75% 有 MCMCAN 复位值依据，80% 属工程经验）、速率×长度 ≤50（适用于 >100 m 总线）、典型电压示意、分裂终端选型；需按网络实测。
- ❓ **未获取全文**：ISO 11898-1/-2、ISO 16845-2 全本（付费）；当前用公开预览/复述，正式条款需购买或公司订阅。

## 待补充问题

1. **ISO 全文**：11898-1/-2、16845 全本付费；当前用公开复述，条款需正式文本复核。
2. **经典 CAN 帧细节**：远程帧、扩展帧、错误帧逐位图未展开。
3. **MCMCAN message RAM/过滤器**：S3 阶段展开。
4. **CAN XL**：与 FD 的边界未展开。
5. **实测**：500k/2M/5M 的 H/L 与差分眼图尚未上台架。

## 校验记录

| 日期 | 方式 | 结论 |
|---|---|---|
| 2026-12-09 | 自查 + MCMCAN 原文 | FDF/res/BRS/ESI、DLC、NBTP/DBTP、TDC/SSP 回 Ch40；经典帧/错误处理用 ISO 公开复述交叉核对。 |
| 2026-12-09 | 数据手册核对 | 总线电平范围/共模/环路延迟回 TI TCAN1042-Q1；120Ω、40m/0.3m/30 节点、分裂终端回 TI SN55HVD233-SP（引 ISO 11898-2）。 |
| 2026-12-09 | ISO 公开资料核对 | CRC17/21、stuff count、固定 stuff 位用 CiA/ESA + Microchip + Linux 补丁复述；ISO 全本未获取。 |
| 2026-12-09 | 独立 agent 复核 | 14 条（错误 2、失准 8、存疑 4）已逐条核实并修正：250 kbit/s→200 m 与 >100 m 规则、仲裁冲突位改 ID9、帧表补扩展/远程、位时序改用 NTSEG1/NTSEG2、电压表补负载条件、隐性共模改内部偏置、MCMCAN node 2、SSP 回程走收发器、TDC 必要性、5 V 差分表述、TDC 约束补全、capability 改 per node、分裂终端引文与电容值、终端桩线位置。 |

## 标签

`#CAN` `#CANFD` `#从零` `#物理层` `#位时序` `#SSP` `#MCMCAN` `#ISO11898`

## Agent 整理记录

- 2026-12-09：建立从零版；补 18 条“为什么”FAQ、物理层/电路/经典帧/错误处理，保留 S0/S1 为进阶；独立复核 14 条已修。
