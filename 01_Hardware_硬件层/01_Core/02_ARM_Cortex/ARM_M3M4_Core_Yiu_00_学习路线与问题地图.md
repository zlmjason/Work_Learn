# ARM Cortex-M3/M4 精读（Joseph Yiu 第 3 版）学习路线与问题地图

> 书：Joseph Yiu, *The Definitive Guide to ARM® Cortex®-M3 and Cortex®-M4 Processors*, 3rd Edition。
>
> 本库解析：`99_Attachments_附件/Processor_Architecture_处理器架构/Definitive_Guide_ARM_Cortex-M3_M4_Yiu/full.md`（1.8 MB，含图片；源 PDF 106 MB 本地保留，不入 git）。
>
> 定位：把“关键词”变成“机制笔记 + 验证点”，不是把目录抄一遍。

## 核心问题

如何用 Yiu 这本书把 Cortex-M3/M4 的特性（Thumb-2、AMBA 总线、OS 支持、MPU、bit-band、硬件除法、SIMD/MAC/饱和运算、可选 FPU）组织成可检索、可验证的机制笔记，而不是散落的关键词？

## 结论

按 **6 个主题**聚合，而不是一个关键词一篇：

1. `ARM_M3M4_Core_DSP_SIMD_FPU.md`（已建）：DSP 扩展、SIMD、MAC、饱和运算、可选 FPU。
2. `ARM_M3M4_Core_MPU.md`（待建）：8 region、权限、MemManage fault、与 M7 16 region 对照。
3. `ARM_M3M4_Core_OS_Support.md`（待建）：SysTick、MSP/PSP、特权级、OS 支持特性。
4. `ARM_M3M4_Core_Thumb2_ISA.md`（待建）：16/32-bit Thumb-2、硬件除法、指令编码/调用约定。
5. `ARM_M3M4_Core_Memory_Bus_BitBand.md`（待建）：AMBA AHB-Lite、流水线总线、bit-band 别名、存储器映射。
6. `ARM_M3M4_Core_LowPower.md`（待建）：sleep/WFI/WFE、低功耗特性。

已有 M7 笔记（异常模型、FAULTMASK、CPU/总线路线）作为对照复用；M3/M4 专属差异写在新笔记里，不重复造轮子。

## 关键机制

- **关键词聚合**：一个机制一篇，不按章节/术语碎片化；例如 SIMD + MAC + 饱和 + FPU 合成“DSP/SIMD/FPU”。
- **证据链**：每篇笔记的断言落到 `Yiu Ch.X（full.md 行号）` + `ARMv7-M ARM/TRM`，并区分原书/解读/延伸。
- **平台对照**：每篇固定 M3 / M4 / M7 三列，先写差异再写验证点。
- **验证闭环**：每个机制挂 1–3 个可执行检查（如 FPU CPACR 使能、CMSIS-DSP 结果比对、MPU 越界 fault）。

## 背景

Yiu 的书是 M3/M4 的经典参考，覆盖从架构、指令集、异常、低功耗、OS 支持、MPU 到 DSP/CMSIS-DSP 的完整链路。当前库里的 M7 笔记已经覆盖异常、FAULTMASK、流水线/总线对比；M3/M4 的 DSP、MPU、SysTick/shadow SP、bit-band、低功耗还缺系统笔记。本书解析稿已在附件目录，可按章节/行号直接引用。

## 关键词 → 章节 → 笔记映射

| 关键词 | Yiu 章节（full.md 行号） | 归入笔记 | 优先级 |
|---|---|---|---|
| Thumb-2 ISA、16/32-bit 指令、硬件除法 | Ch5（3109 起）；Ch3（1924 起） | `ARM_M3M4_Core_Thumb2_ISA.md` | 高 |
| SIMD、fast MAC、saturating arithmetic、optional FPU | Ch21（15531/15568 起）；Ch22（17095 起）；Ch5.7（4532 起）；Ch13（9563 起） | `ARM_M3M4_Core_DSP_SIMD_FPU.md` | 高（已建） |
| AMBA pipelined bus、bit-band | Ch6（4794 起：6.2 存储器映射 4816、6.3 总线 4836、6.7 bit-band 4989） | `ARM_M3M4_Core_Memory_Bus_BitBand.md` | 中 |
| MPU | Ch11（8227 起）；Ch4.4.1 提及 8 region（2768 起，行 2782） | `ARM_M3M4_Core_MPU.md` | 高 |
| SysTick、shadowed stack pointer、OS support | Ch10（7356 起）；Ch9.5 SysTick（7036 起）；Ch8 异常（6244 起） | `ARM_M3M4_Core_OS_Support.md` | 高 |
| Sleep mode、low power | Ch9（6893 起） | `ARM_M3M4_Core_LowPower.md` | 中 |
| NVIC、exceptions、fault handling | Ch7（5339）、Ch8（6244）、Ch12（9397） | 复用/扩写 [ARM_M7_Core_Exception_Model...](ARM_M7_Core_Exception_Model_Types_Entry_Return.md) | 已有 |

## 平台对照（先填框架，写笔记时逐项核实）

| 特性 | Cortex-M3 | Cortex-M4 | Cortex-M7 | 备注 |
|---|---|---|---|---|
| 架构 | ARMv7-M | ARMv7E-M（DSP） | ARMv7E-M（DSP） | M4/M7 多 DSP 扩展 |
| 流水线 | 3 级单发射 | 3 级单发射 | 6 级双发射 + 分支预测 | Yiu 行 1965；M7 DGUG 行 239、M7 TRM 行 378/407（Arm 对比表无此字段） |
| 硬件除法 | ✅ | ✅ | ✅ | M3/M4 都有 |
| SIMD/MAC/饱和 | ❌（仅基础） | ✅ DSP 扩展 | ✅ DSP 扩展 | 见 DSP 笔记 |
| FPU | ❌ | 可选 FPv4-SP（单精度） | 可选 FPv5（单/双精度） | M4F/M7 可选 |
| Cache/TCM | 无 | 无（标准核） | I/D Cache + TCM | 见 Arm 表 |
| MPU | 8 region | 8 region | 可选 0/8/16 region | M7 见 M7 TRM 行 472；细则待 MPU 笔记核实 |
| bit-band | 可选（M3 r2p1 起，以芯片 TRM 为准） | 可选（所有版本，以芯片 TRM 为准） | ❌ | Yiu 6.7.1 行 5076；M7 TRM §2.3.1 行 983 |
| 中断延迟 | 12 cycles | 12 cycles | 🟡 待核 | M3/M4 见 Yiu 行 2191（零等待内存）；本地 M7 TRM/DGUG 未给具体周期数 |

## 学习顺序

1. **先建框架**：本路线 + 已有 M7 异常笔记。
2. **高优先**：MPU → OS Support → Thumb-2 → DSP（已建）→ Memory/Bus/Bit-band → Low Power。
3. 每篇固定结构：核心问题、结论、机制、M3/M4/M7 对照、验证点、引用（Yiu 章节 + full.md 行号 + ARMv7-M ARM/TRM）。
4. 每篇完成后做一次独立复核，记录在笔记的「校验记录」。

## 应用场景

- **FreeRTOS/RTOS 移植**：MSP/PSP、SysTick、异常入口、FPU lazy stacking。
- **功能安全/MPU 验证**：region 权限、MemManage fault、栈越界、任务隔离。
- **DSP/电机/音频验证**：M4 SIMD/MAC/饱和、FPU 异常与舍入、CMSIS-DSP 结果比对。
- **读手册能力**：把 Yiu 的章节与 ARMv7-M ARM、Cortex-M3/M4 TRM 对照。

## 关联笔记

- [DSP / SIMD / FPU 笔记](ARM_M3M4_Core_DSP_SIMD_FPU.md)
- [ARM M7 CPU 与总线路线](ARM_M7_Core_CPU_Bus_00_学习路线与问题地图.md)
- [ARM M7 异常模型](ARM_M7_Core_Exception_Model_Types_Entry_Return.md)
- [ARM M7 FAULTMASK](ARM_M7_Core_FAULTMASK_Hardware_Mechanism_Use_Cases.md)
- [TriCore vs Cortex-M7 异常对比](../03_Comparison/Core_Comparison_TriCore_Trap_vs_CortexM7_Exception.md)
- [WORKBENCH](../../../WORKBENCH.md)

## 待补充问题

1. M3/M4/M7 的 MPU region 数、属性位与 fault 行为差异（M7 可选 0/8/16 region）。
2. M4 FPU 的 FPv4-SP 与 M7 FPv5 单/双精度差异与异常模型。
3. SysTick 在 M3/M4 的时钟源、重装/计数寄存器与 FreeRTOS tick 配置。
4. 每篇笔记的 ARMv7-M ARM/TRM 页码。
5. 本书第 3 版（2014）与后续 Cortex-M55/M85/Helium 的演进差异。
6. M7 中断延迟（零等待内存）具体周期数待查 M7 TRM/应用笔记。

## 标签

`#ARM` `#Cortex-M3` `#Cortex-M4` `#Yiu` `#精读` `#MCU验证`

## Agent 整理记录

- 2026-12-14：建立 M3/M4 Yiu 书学习路线与关键词地图；先落 DSP/SIMD/FPU 笔记，其余按优先级逐步补。
