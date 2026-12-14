# ARM Cortex-M3/M4 DSP、SIMD 与 FPU：需求、硬件、软件与趋势

> 主要依据：Joseph Yiu, *The Definitive Guide to ARM® Cortex®-M3 and Cortex®-M4 Processors*, 3rd Edition。
> 本库解析：`99_Attachments_附件/Processor_Architecture_处理器架构/Definitive_Guide_ARM_Cortex-M3_M4_Yiu/full.md`。下文 `Yiu Ch.X（行 N）` 指该书章节与解析稿行号；页码以纸书为准。
>
> 来源标签：**[原书]** 书中的机制/数据；**[解读]** 本库归纳；**[延伸]** 跨平台/市场/趋势，需一手资料验证；**[验证]** 可执行检查点。

## 核心问题

Cortex-M3 本来是通用控制 MCU 内核，为什么 Cortex-M4 要额外加一套 DSP 指令和可选 FPU？这些指令解决了什么真实需求、硬件上怎么实现、软件怎么用，以及 2020 年代之后 DSP 能力往哪里走？

## 结论

**[原书]** Cortex-M4 相对 M3 新增 DSP 扩展（ARMv7E-M）：SIMD（2×16-bit / 4×8-bit）、饱和加减、半字 MAC/双 MAC、打包/解包，以及可选的单精度 FPU（FPv4-SP）。它把“MCU + 独立 DSP”两颗芯片的场景压到一颗 M4 上，降低功耗、集成复杂度和系统成本。

**[解读]** 但它不是“完整 DSP”：没有零开销循环、没有多总线并行取数、没有 80-bit 累加器、没有饱和 MAC、没有 8-bit SIMD MAC。M4 的定位是“在通用 MCU 上把常见 DSP 内核（FIR/IIR/FFT/电机控制/传感器融合）跑得够快”，而不是替代 SHARC/C6000 这类专用 DSP。M7 则在同一 ARMv7E-M 指令集上换更强的微架构（6 级双发射、Cache/TCM、FPv5）。

## 背景

**[原书]** 传统 DSP 擅长数学密集算法，但外设、控制、通信弱；MCU 擅长控制和外设，但寄存器少、缺少适合信号处理的指令。音频、视频、测量、工业控制等“连接设备”同时需要两者，过去常见方案是“MCU + DSP”双芯片。Cortex-M4 加 DSP 扩展后，很多场景可以单芯片完成，带来更低功耗、更易集成、更低系统成本（Yiu Ch21.1，行 15572）。

**[原书]** 书的写作背景是 Cortex-M3/M4 时代（第 3 版 2014）。

**[延伸]** 今天 Arm 已推出 Cortex-M55/M85（Helium/MVE）和 Ethos-U microNPU，但 M4 的 DSP 扩展仍是理解“MCU 上的 DSP”最好的基线。

## 关键机制

### 1. 需求从哪来：为什么 MCU 要抢 DSP 的活

典型 DSP 负载：

| 场景 | 典型算法 | 数据形态 | 关键需求 |
|---|---|---|---|
| 电机控制 | FOC、PID、Park/Clarke 变换 | 16-bit 定点 | 快乘加、饱和、确定性 |
| 音频 | FIR、IIR/Biquad、FFT、DTMF | 16-bit 采样 / Q15 | MAC、SIMD、低延迟中断 |
| 传感器融合 | 滤波、矩阵、最小二乘 | 16/32-bit、float | MAC、精度、寄存器 |
| 工业/测量 | 相关、卷积、峰值检测 | 16/32-bit | 吞吐、确定性 |
| 图像/视频（简化） | 绝对值差、像素运算 | 8-bit 多通道 | 4×8-bit SIMD |
| 物联网/可穿戴 | 语音前端、振动分析 | 16-bit/float | 低功耗、单芯片 |

**[原书]** 音频 ADC 常见 16-bit 或更低，图像像素常是 8-bit 多通道（RGB）；处理器内部数据通路是 32-bit，所以可以“一个 32-bit 寄存器塞 2 个 16-bit 或 4 个 8-bit”，这就是 SIMD 的数据基础（Yiu Ch5.7.1，行 4532）。

**[原书] 一个直观的算例：点积** `z = Σ x[k]·y[k]`（Ch21.2，行 15580）：

```text
Cortex-M3 内层循环（每元素）：
  xx = *x++;           2 cycles
  yy = *y++;           2 cycles
  sum += xx * yy;      3~7 cycles（32×32→64 乘法/累加很慢）
  loop 开销            3 cycles
  合计                 10~18 cycles / 元素（数据相关）

Cortex-M4：
  xx = *x++;           2 cycles
  yy = *y++;           1 cycle（连续 load 流水）
  sum += xx * yy;      1 cycle（单周期 32×32→64 MAC）
  loop 开销            3 cycles
  合计                 7 cycles / 元素（确定性）

循环展开 4 次：
  M4 ≈ 4.75 cycles / 元素
  M3 ≈ 7.75~11.75 cycles / 元素
```

**[解读]** 这就是 DSP 扩展的“大优势”：不是频率更高，而是**每元素指令数和周期数下降**，并且从“数据相关 3–7 周期”变成确定性 1 周期——对实时 DSP 的峰值负载（peak load）和 WCET 分析非常关键。

### 2. Cortex-M4 到底加了什么

**[原书]** M4 相对 M3 新增（Yiu Ch5.7.1，行 4532；Ch21.4，行 15723）：

1. **SIMD**：2×16-bit 或 4×8-bit 打包加减/交换/选择。
2. **饱和运算**：`QADD/QSUB/QDADD/QDSUB`，以及带 SIMD 的 `QADD16/QSUB16/QADD8/QSUB8`。
3. **更多乘法和 MAC**：16×16→32、16×16→64、双 16×16 MAC、32×32→64 单周期 MAC、取乘积高 32 位的 `SMMUL` 等。
4. **打包/解包**：`PKHBT/PKHTB`、`SXTAB16/UXTAB16` 等。
5. **可选 FPU**：单精度 FPv4-SP，32 个单精度寄存器 S0–S31。
6. **硬件除法**：`SDIV/UDIV` 是 ARMv7-M 基础特性（M3/M4 都有），不是 M4 DSP 扩展独有。

**[原书]** ARMv7E-M = ARMv7-M + DSP 扩展；M4 的 DSP 扩展与 ARM9E 的 DSP 扩展源级兼容，但不是二进制兼容（Yiu Ch5.7.1，行 4532）。

### 3. 硬件怎么实现

#### 3.1 32-bit 数据通路“分时复用”

- **[原书]** 32-bit 寄存器可以看成 1×32、2×16 或 4×8；SIMD 指令在同一个 32-bit 数据通路上并行处理多个 lane（Yiu Ch5.7.1/5.7.2）。
- **[解读]** 硬件需要：打包 ALU（lane 间进位隔离）、lane 饱和检测、lane 比较/选择（`SEL`）、符号/零扩展与打包网络。
- **GE 标志**：部分 SIMD 指令更新 `GE[3:0]`，配合 `SEL` 做逐 lane 选择（Yiu Ch5.7.2 表 5.49/5.53）。
- **Q 标志**：饱和发生时置位，且**不会自动清零**，需要写 APSR 手动清（Yiu Ch5.7.2，行 4586）。这是软件验证的常见坑。

#### 3.2 乘法/乘加单元（MAC）

- **[原书]** M4 的 `SMULL/SMLAL`（32×32→64）是 **1 周期**，M3 是 3–7 周期；`SMLAD/SMLALD` 是双 16×16 MAC；`SMMUL/SMMLA` 返回 64-bit 乘积的高 32 位（Yiu Ch21.4.5，行 15887–16275；Ch5.7.3，行 4600）。其中 Yiu 明写 `SMLAD` 为 M4 1 周期（行 16157）；`SMLALD` 一节未标周期（行 16191），标 🟡 待 Cortex-M4 TRM 指令时序表核实。
- **[解读]** 硬件上需要一个 32×32（或可拆成双 16×16）的乘法阵列 + 64-bit 累加器 + 前导/舍入逻辑；双 MAC 是在一个周期内并行做两次 16×16 乘法再把结果相加，面向 FIR/点积。
- **累加宽度**：M4 只有 32-bit 通用寄存器和 64-bit 结果（占两个寄存器）；没有 SHARC 那种 80-bit 带 16 guard bits 的专用累加器。长点积需要软件管理精度/溢出（Yiu Ch21.3，行 15642 提到 SHARC 的 80-bit MRF 和 guard bits）。

#### 3.3 饱和与溢出

- **[原书]** 饱和把溢出结果钳位到最大值/最小值，而不是二进制补码回绕；对音频/控制波形，回绕会产生严重失真，饱和只是轻微削波（Yiu Ch21.3，行 15642，图 21.2）。
- **限制**：M4 只有饱和加减，**没有饱和 MAC**；饱和 MAC 要拆成“乘法 + 饱和加”，多 1 周期（Yiu Ch21.3，行 15642；Ch21.4.7，行 16429）。
- **[解读]** 对 32-bit 长累加，软件要么用 64-bit `SMLAL`，要么缩小中间结果/分块累加，避免溢出。

#### 3.4 FPU：可选的单精度协处理器

- **[原书]** M4 的 FPU 是 **FPv4-SP**（单精度），基于 IEEE 754-2008，但不是完整实现：不支持双精度计算、浮点取余、把浮点数舍入为整数形式的浮点值（`VRINT` 系列，FPv5 才有）、二进制/十进制转换等（Yiu Ch13.2.1，行 9818）。注意 `VCVT/VCVTR` 的浮点↔整数转换是支持的（ARMv7-M ARM A2.5、A7.7.228）。
- **寄存器**：32 个 32-bit 单精度寄存器 S0–S31；可作为 16 个双字寄存器对使用；与 13 个可用通用整数寄存器合计给编译器 45 个寄存器（Yiu Ch21.4.1，行 15731；Ch13.2.2）。
- **协处理器模型**：CP10/CP11；使用前必须通过 `SCB->CPACR` 的 CP10/CP11 位使能（通常 `0x00F00000`）；`__FPU_PRESENT` 置 1（Yiu Ch5.7.5，行 4630；Ch13.2.3）。
- **流水线**：FPU 与整数流水线共享取指，但译码/执行分开；多数 FP 指令 1–2 周期，`VMLA/VFMA` 3–4 周期，`VDIV/VSQRT` 14 周期（Yiu Ch21.4.5，行 16275）。
- **Fused MAC**：`VFMA` 只做一次舍入，精度略好；`VMLA` 两次舍入。**[原书]** 优化时有时拆成独立 `VMUL`+`VADD` 并交错调度，可做到 2 周期/组，反而快于 3–4 周期的 MAC（Yiu Ch21.4.6，行 16389）。
- **低延迟中断与 lazy stacking**：默认 `FPCCR.ASPEN=1`、`LSPEN=1`；异常入口只为 S0–S15/FPSCR 预留栈空间，真正使用 FPU 时才压栈；因此异常延迟保持 12 周期（零等待内存），没有 lazy stacking 时要压 25 个寄存器，延迟升到约 29 周期（Yiu Ch13.2.6/13.2.7/13.3.1）。
- **FPSCR**：舍入模式（RN/RP/RM/RZ）、FZ/DN/AHP、累计异常标志 IOC/DZC/OFC/UFC/IXC/IDC（Yiu Ch13.2.5，表 13.4）。

#### 3.5 与“完整 DSP”的差距

| 能力 | Cortex-M4 DSP 扩展 | 传统 DSP（以 SHARC 为例，Yiu Ch21.3） |
|---|---|---|
| 单周期乘加 | ✅（32×32→64、双 16×16） | ✅ |
| 并行取两个操作数 | ❌（load/store 顺序执行，连续 load 1 周期） | ✅ 多总线/多存储块 |
| 零开销循环 | ❌（循环开销约 3 周期，需要展开） | ✅ `DO ... UNTIL` |
| 宽累加器/guard bits | ❌（32/64-bit） | ✅ 80-bit MRF，16 guard bits |
| 饱和 MAC | ❌（拆成乘 + 饱和加） | ✅ |
| 8-bit SIMD MAC | ❌（只能用 16-bit） | 视具体 DSP |
| 循环/位反转寻址 | ❌（软件实现） | ✅ 专用地址生成器 |
| 专用加速器 | 有限 | FIR/IIR/FFT/重采样硬件加速器 |
| 典型功耗 | 低（MCU 级） | 高（VLIW、多端口 SRAM、宽指令） |

**[解读]** 这张表解释了“为什么 M4 不是完整 DSP，但足够好”：它用通用 MCU 的低功耗、低中断开销、C 友好和单芯片集成，换取了传统 DSP 的一部分吞吐峰值。

### 4. 指令家族速查

| 类别 | 代表指令 | 作用 | 周期/备注 |
|---|---|---|---|
| 32-bit 乘/乘加 | `SMULL`、`SMLAL`、`UMULL`、`UMLAL` | 32×32→64 乘/累加 | M4 1 周期；M3 3–7 |
| 16-bit 双 MAC | `SMLAD`、`SMLALD`、`SMUAD`、`SMLSD` | 两个 16×16 乘加 | SMLAD 为 M4 1 周期；SMLALD 🟡 待 TRM 核实 |
| 32-bit 高字乘 | `SMMUL`、`SMMLA`、`SMMLS`、`SMMULR` | 取 64-bit 乘积高 32 位；q31 小数乘 | M4 1 周期 |
| 16-bit SIMD 加减 | `SADD16`、`SSUB16`、`QADD16`、`QSUB16`、`SASX/SSAX` | 2×16-bit 并行加减/饱和 | M4 1 周期 |
| 8-bit SIMD 加减 | `SADD8`、`SSUB8`、`QADD8`、`QSUB8`、`USAD8/USADA8` | 4×8-bit 并行；绝对差和 | M4 1 周期 |
| 32-bit 饱和 | `QADD`、`QSUB`、`QDADD`、`QDSUB`、`SSAT`、`USAT` | 32-bit 饱和/钳位 | Q 标志置位；`SSAT/USAT` 为 M3/M4 共有（ARMv7-M 基础），非 M4 独有 |
| 16-bit 饱和 | `SSAT16`、`USAT16` | 2×16-bit 饱和 | Q 标志置位 |
| 打包/解包 | `PKHBT`、`PKHTB`、`SXTB16`、`UXTB16` | 半字打包、扩展 | 配合 SIMD |
| 硬件除法 | `SDIV`、`UDIV` | 32-bit 有符号/无符号除法 | M3/M4 都有 |
| FPU 加减乘 | `VADD.F32`、`VSUB.F32`、`VMUL.F32` | 单精度运算 | 1–2 周期 |
| FPU MAC | `VMLA.F32`、`VFMA.F32` | 乘加/融合乘加 | 3–4 周期 |
| FPU 除法/开方 | `VDIV.F32`、`VSQRT.F32` | 除法/平方根 | 14 周期 |

> 指令细节与更完整列表见 Yiu Ch21.4.5（行 15887 起）、Ch5.7（行 4532 起）以及附录 B 的 DSP 指令图。

### 5. 软件怎么用

#### 5.1 三条路径：C 代码 / idiom / intrinsic

**[原书]**（Yiu Ch21.4.5，行 15887）：

1. **标准 C 直接映射**：例如 32-bit 加法、部分乘法。
2. **编译器 idiom**：预定义 C 片段，编译器识别后映射成单条指令，例如 `REV16`、`SMMUL` 的高 32 位乘法写法（`(int32_t)(((int64_t)x * y) >> 32)`）。
3. **intrinsic**：没有合适 C 写法时使用，如 `__QADD`、`__SADD16`、`__QADD16`、`__SMLAD`、`__SMLALD`、`__SSAT`、`__SSAT16`、`__USAD8`。

```c
/* 32-bit 饱和加：intrinsic */
int32_t z = __QADD(x, y);

/* 双 16-bit 饱和加：SIMD intrinsic */
int32_t z = __QADD16(x, y);

/* 双 16-bit 乘加：x、y 各含 2 个 16-bit */
uint32_t acc = __SMLAD(x, y, acc);

/* 双 16-bit 乘加，64-bit 累加 */
uint64_t acc = __SMLALD(x, y, acc);

/* 加载 4 个 8-bit 或 2 个 16-bit 到 int32_t */
int32_t v = *__SIMD32(pSrc)++;
*__SIMD32(pDst)++ = v;
```

#### 5.2 定点与 Q 格式

**[原书]** 分数数据类型定义见 Yiu Ch21.4.1（行 15731 起），分数运算与 Qm.n 说明见 Ch21.4.2（行 15784 起）：

- `q7_t`：8-bit 有符号，1 符号位 + 7 小数位，范围 `[-1, 1 - 2^-7]`。
- `q15_t`：16-bit，1 符号 + 15 小数，范围 `[-1, 1 - 2^-15]`。
- `q31_t`：32-bit，1 符号 + 31 小数，范围 `[-1, 1 - 2^-31]`。
- `q63_t`：64-bit 累加/结果。
- Qm.n：1 符号 + (m-1) 整数 + n 小数；整数位可作 guard bits。

**[原书]** 两个 N-bit 分数相乘得 2N-bit 结果；M4 的小数乘法省略了左移 1 位，结果落在 `[-1/2, 1/2)`，软件需要记住这个缩放并在算法里补回来（Yiu Ch21.4.2，行 15784）。这是定点 DSP 最容易错的地方，也是验证的重点。

#### 5.3 CMSIS-DSP 库

**[原书]** CMSIS-DSP 是 Arm 免费提供的优化库，分类包括（Yiu Ch22.1，行 17112）：基础数学、快速数学、复数数学、滤波器、矩阵、变换、电机控制、统计、支持函数、插值。对 8/16/32-bit 整数和 32-bit float 分别提供函数。

命名规则（Yiu Ch22.3，行 17146）：

```text
arm_<OP>_<DATATYPE>

q7  = 8-bit  fractional
q15 = 16-bit fractional
q31 = 32-bit fractional
f32 = 32-bit floating point

例：arm_dot_prod_q15、arm_fir_q31、arm_biquad_cascade_df1_f32、arm_cfft_f32
```

> 注：Yiu 解析稿 Ch22.3 把 `q7` 误写成 “16 bit fractional”（OCR/原书笔误），实际 `q7_t` 是 8-bit；以 Ch21.4.1 的类型表为准。

**[原书] 例子：DTMF 解码**（Yiu Ch22.5，行 17174）：同一个 697 Hz 检测，分别用 FIR（q15）、FFT（q31）、Biquad（float）实现；Biquad 用 1 个二阶节即可检测单频，比 202 点 FIR 约高效 40 倍。说明“选对算法 + 用对数据类型”比单纯堆指令更重要。

#### 5.4 FPU 使能与上下文

```c
/* 使能 CP10/CP11 全访问（通常放在 SystemInit） */
SCB->CPACR |= (0xFu << 20);

/* 编译器选项（GCC 示例） */
/* -mfpu=fpv4-sp-d16 -mfloat-abi=hard */
```

- **FPCCR.ASPEN/LSPEN** 默认 1：异常入口自动/惰性保存 S0–S15 与 FPSCR；只有 ISR 真正用 FPU 时才压栈（Yiu Ch13.2.6/13.2.7）。
- **CONTROL.FPCA** 标记当前上下文是否用过 FPU；异常返回时根据 `EXC_RETURN[4]` 决定恢复长/短帧（Yiu Ch13.3.1）。
- **FPSCR** 控制舍入模式、FZ/DN、累计异常标志；不同任务的 FPSCR 在上下文切换时保存/恢复（Yiu Ch13.2.5/13.2.8）。
- **验证点**：FPU 未使能就执行 FP 指令会触发 UsageFault（NOCP）；ISR 使用 FPU 时检查 lazy stacking 是否按预期触发；比较 RN/RP/RM/RZ 四种舍入结果；检查 IOC/DZC/OFC/UFC/IXC 标志。

#### 5.5 优化策略（Yiu Ch21.4.6，行 16359）

- **成组 load/store**：M4 第一条 load/store 2 周期，后续连续 1 周期；N 条连续 load/store ≈ N+1 周期。
- **看反汇编**：确认编译器真的生成了 `SMLAD/SMLAL/QADD16`，而不是一堆单条指令或栈溢出。
- **打开优化**：原书以 Keil MDK 为例，Level 2 为默认，最高为 Level 3（`-O3`）；但 `-O3` 可能重排 load/store 反而变慢，需要实测（Yiu Ch21.4.6，行 16383–16387）。
- **循环展开**：把 3 周期循环开销摊薄；注意寄存器压力。
- **聚焦内层循环**：外层优化收益被内层放大。
- **内联小函数**：减少调用开销。
- **数寄存器**：只有 13 个通用寄存器；不够就溢出到栈。
- **选合适精度**：64-bit 累加更准但占两个寄存器；32-bit 更快但可能溢出。
- **FPU MAC 调度**：`VMLA` 3–4 周期；拆成 `VMUL`+`VADD` 并交错可做到 2 周期/组（Yiu Ch21.4.6，行 16389）。

### 6. AURIX TC3xx 对照：TriCore TC1.6.2P 的 DSP/SIMD/FPU

> 手册简称：`[TC39x BA-Step Target DS]` = *TC39x 32-Bit Single-Chip Microcontroller BA-Step — Target Data Sheet / Target Specification* V0.6（2017-09，Preliminary，每页标注 Confidential / NDA Required；正式文件名不是 "TC39xB Data Sheet"）；`[Arch vol1]` / `[Arch vol2]` = *TriCore TC1.6.2 Core Architecture Manual* vol1 / vol2 V1.2.2（2020-01-15）。三份 PDF 在本地 `D:\TriCore_Manunal\TC3xx_UserManual\`，不入库；引用为印刷页码。

#### 6.1 定位与 TC39x 实现

- **[TC39x BA-Step Target DS] Ch1（p.1-1）**：TC39x 有 6 个 32-bit super-scalar TriCore CPU（TC1.6.2P），每个核明确列出 "Fully integrated DSP capabilities"、"Multiply-accumulate unit able to sustain 2 MAC operations per cycle"、"Fully pipelined Floating point unit (FPU)"，最高 300 MHz。这是预发布 Target Specification（非正式量产版 Data Sheet），摘要没有给流水线级数和单条指令的周期数（🟡 需 TC39x TRM/实测）。
- **[Arch vol1] Ch1.1.1（p.1-1~1-2）**：TriCore 是统一的 32-bit MCU-DSP 架构，16/32-bit 指令、多数指令单周期、零开销循环、带可选饱和的双 16×16 单周期 MAC 单元、可选 FPU/MMU、SIMD 打包运算（2×16-bit 或 4×8-bit）。
- **[解读]** 与 Cortex-M4 的“通用 MCU + DSP 扩展”定位不同，TriCore 从 ISA 起就把 DSP 当一等公民：DSP 寻址模式（循环/位反转）、零开销循环、Q 格式乘加、打包运算和 FPU 都是架构层特性；M4 是在 ARMv7-M 控制核上补了一套 DSP 扩展和独立 FPU 协处理器。TC39x 又把 6 个带 FPU 的 TC1.6.2P 做成多核，这一点 M4 单核无法直接对比。

#### 6.2 DSP / SIMD / MAC 能力对照

| 能力 | AURIX TC3xx（TC1.6.2P，TC39x） | Cortex-M4 | 出处/备注 |
|---|---|---|---|
| 指令宽度/流水线 | 16/32-bit 混合；DS 称 super-scalar | Thumb-2（16/32-bit）；3 级 | TriCore 卷 1 1.1.1（p.1-1）；Yiu 行 1965 |
| 打包 SIMD 加减/比较 | 2×16-bit（`.H`）、4×8-bit（`.B`）的 ADD/SUB/ABS/ABSDIF/MIN/MAX/EQ/LT/SH 等；移位仅打包半字 `SH.H/SHA.H`，无字节打包移位 | 2×16-bit / 4×8-bit 打包加减、比较 | vol2 Ch2.2（p.2-6~2-7）；[原书] Yiu Ch5.7.2 |
| 打包饱和运算 | `ADDS.H/HU`、`SUBS.H/HU`、`ABSS.H`、`ABSDIFS.H`——**只有半字，无字节打包饱和加减** | 16-bit 与 8-bit 均有（`QADD16/QSUB16/QADD8/QSUB8` 等） | vol2 Ch2.2（p.2-7）、指令表 3.3.2（p.3-429~3-434） |
| 打包乘法/MAC | 2×16-bit Q 格式并行乘：`MUL.H`、`MULR.H`、`MULM.H`、`MADD.H`、`MADDR.H`、`MADDM.H`、`MADDSU.H` 等（含饱和/舍入/多精度变体）；**无 4×8-bit 打包乘** | 双 16×16 MAC（`SMLAD/SMLADX`、`SMUAD`）；无 8-bit 打包乘 | vol2 Ch2.4.8（p.2-10）、3.3.2（p.3-431~3-432） |
| 32-bit 乘/乘加与 64-bit 累加 | `MUL/MADD/MSUB` 及其饱和/无符号变体，目标寄存器可为 `D[n]`（32-bit）或 `E[n]`（64-bit 偶奇寄存器对） | `SMULL/SMLAL/UMULL/UMLAL`（32×32→64）；无饱和 MAC | vol2 Ch2.1.3（p.2-2）、`MADD`（p.3-187） |
| Q 格式小数乘 | Q15（1.15）/ Q31（1.31）；`MUL.Q` 支持 16×16（→32）、16×32、32×32→32/64 共 8 种形式，`n=0/1` 可选左移 1 位；`MULR.Q` 仅 16×16→32 舍入；`MADD.Q/MADDS.Q` 覆盖 16×16、16×32、32×32 的 32/64-bit 累加，`MADDR.Q/MADDRS.Q` 仅 16×16→32 舍入 | 用 `SMULL/SMMUL` + 软件移位实现；硬件无 `n` 左移选项 | vol2 Ch2.4（p.2-8~2-9）、2.4.7（p.2-10）；`MUL.Q`（p.3-280~3-281）、`MULR.Q`（p.3-289）、`MADD.Q`（p.3-194 起）、`MADDR.Q`（p.3-209） |
| 累加精度/guard bits | 左移 0 得 2.30 格式（32-bit 累加自带 1 个 guard bit）；64-bit 累加器把中间结果左移 16 位得 18.46 格式，再用 `DEXTR` + `CLS` 归一化 | 只有 32-bit 通用寄存器与 64-bit 结果，软件管理精度 | vol2 Ch2.4.3（p.2-9）、Ch2.1.11 `DEXTR`（p.2-5） |
| 特殊值/舍入 | `8000H×8000H` 在 `n=1` 时饱和为 `7FFFFFFFH`，不置溢出标志；`MULR.Q/.H`、`MADDR.Q/.H` 用“加 1 到 bit15”做舍入 | 无硬件 Q 左移饱和规则 | vol2 Ch2.4.2（p.2-9）、2.4.4（p.2-9） |
| 饱和度/标志 | 大多数算术/DSP 指令有 `S` 饱和版本（`ADDS/MADDS/MADDS.Q/MADDS.H` 等）；`V/AV` 在饱和**前**计算，`SV/SAV` 为粘滞位；`SAV` 可用于 FFT 块缩放 | `QADD/QSUB` 饱和 + 粘滞 `Q` 标志；**无饱和 MAC** | vol2 Ch1.5（p.1-17）、2.3.2（p.2-8）、2.4.5~2.4.6（p.2-9）；Yiu Ch5.7.2 / Ch21.3 |
| 零开销循环 | `LOOP` / `LOOPU`：除首末次外迭代零周期；`JNEI/JNED` 带自增/自减比较跳转 | ❌ 循环开销约 3 周期，需手动展开 | vol2 Ch2.9.3（p.2-18~2-19）；Yiu Ch21.2 |
| DSP 寻址模式 | load/store 支持循环寻址（偶/奇地址寄存器对给出基址 B、长度 L、索引 I，post-increment 自动回绕）和位反转寻址（FFT）；另有绝对、基址+短/长偏移、前/后自增共 7 种模式 | ❌ 无循环/位反转寻址，软件实现 | vol1 Ch2.5.5（p.2-9）、2.5.6（p.2-11）；vol2 Ch2.10（p.2-19~2-20） |
| 除法 | 非原子除法：`DVINIT`（及 `.U/.B/.BU/.H/.HU` 变体）初始化 + 若干 `DVSTEP`（每步 8 位商）+ `DVADJ`，保持中断延迟可控 | `SDIV/UDIV` 硬件除法（M3/M4 都有） | vol2 Ch2.1.4（p.2-2）；Yiu Ch5.6.3 |

**[解读]** 粗略看两者 SIMD 宽度同级（都是 32-bit 寄存器里塞 2×16 或 4×8），但 TriCore 的差异化在于：**硬件零开销循环 + 循环/位反转寻址 + 饱和 Q 格式 MAC + 64-bit/guard-bit 累加 + 饱和 MAC**；Cortex-M4 的强项是**单周期 32×32→64 MAC、更大的通用寄存器堆（含 FPU 的 32 个 S 寄存器）、更简单的低功耗单核 MCU 生态**。拿 M4 的“SIMD 宽度”和 TriCore 比数字接近，拿“DSP 内核效率”比 TriCore 更完整。

#### 6.3 FPU 对照：TriCore FPU vs Cortex-M4 FPv4-SP

| 维度 | TriCore TC1.6.2P FPU（TC39x） | Cortex-M4 FPv4-SP |
|---|---|---|
| 是否可选 | 架构上可选；TC39x 每个 TC1.6.2P 都带 Fully pipelined FPU（[TC39x BA-Step Target DS] p.1-1） | 可选协处理器（M4F） |
| 精度 | 仅 IEEE-754 单精度；双精度 ❌ | 仅单精度；双精度 ❌ |
| 寄存器模型 | **无独立浮点寄存器堆**，FP 指令直接用通用数据寄存器 `D[0..15]`；FP 数据随 fast context switch 自动保存/恢复（vol1 Ch3.1 p.3-2） | 32 个独立单精度寄存器 `S0–S31`；需 CPACR 使能 CP10/CP11 |
| 上下文保存 | 无 FPCA/lazy stacking：FP 值就在 `D0–D15`，随普通 upper/lower context（CSA）保存；中断自动保存 upper context（含 D8–D15），D0–D7 由软件保存 | `FPCCR.ASPEN/LSPEN` lazy stacking；异常入口预留 S0–S15+FPSCR 空间，ISR 用 FPU 才压 25 个寄存器（12 ↔ 约 29 周期） |
| 指令集 | `ADD.F/SUB.F/MUL.F/DIV.F`、`MADD.F/MSUB.F`（融合 MAC，单次舍入）、`CMP.F`、`QSEED.F`（平方根倒数初值，需 Newton-Raphson 迭代求 sqrt，**无 FSQRT**）、`UPDFL`；转换 `ITOF/UTOF/FTOI/FTOU/FTOQ31/Q31TOF` 及 `FTOIZ/FTOUZ/FTOQ31Z`、`FTOHP/HPTOF`（半精度转换） | `VADD/VSUB/VMUL/VDIV.F32`、`VMLA/VFMA`、`VSQRT.F32`、`VCVT`、`VCMP` 等；无 `VRINT`（FPv5 才有） |
| 舍入模式 | PSW.RM[25:24] 2 位编码、4 种 IEEE 舍入模式（00/01/10/11）；由 `UPDFL` 改写；`RFE/RFM` 恢复，`RET` **不恢复**（vol1 Ch9.3 p.9-6） | FPSCR 舍入模式位 |
| 异常标志 | PSW[31:26]，与 ALU 标志共用：bit31=FS（非粘滞，最近一条 FP 指令是否异常）、30=FI、29=FV、28=FZ、27=FU、26=FX（粘滞）；**ALU 指令会覆盖这些位**；`UPDFL` 清除（vol1 Ch9.4 p.9-7~9-8）。⚠ 手册内部不一致：vol1 Ch3.7 表 6（p.3-7）只列 C/V/SV/AV/SAV（bit31:27）、把 [26:24] 标为 Reserved；此处按 Ch9.4 表 16 与 UPDFL（vol2 p.3-426）的 FPU 定义记录 | FPSCR 累计异常标志 IOC/DZC/OFC/UFC/IXC/IDC |
| 异常/trap 行为 | 可选异步 Trap：`FPU_TRAP_CON` 的 FIE/FVE/FZE/FUE/FXE 使能后，FP 异常触发 CAE（Class 4 TIN 4，异步，调试用）；异常指令结果不存 FP 寄存器，只要异步 trap 响应前目的寄存器未被覆盖，结果就留在该目的寄存器；`FPU_TRAP_CON.TST` 置位期间抑制后续捕获，写 TCL 清除；捕获 PC/opcode/SRC1~3 在 `FPU_TRAP_*` 寄存器（vol1 Ch9.5 p.9-10、9.6 p.9-11~9-16） | FP 异常主要体现为 FPSCR 标志；未使能 FPU 执行 FP 指令触发 UsageFault（NOCP） |
| 特殊值/限制 | 非规格化数（denormal）在算术运算中按带符号 0 处理，仅 `CMP.F` 单独给 denormal 指示位；NaN 结果固定为 7FC00000H（部分非法运算有专用 quiet NaN 码）；余数不能用 FPU 指令实现（多次舍入问题）；fused MAC 单次舍入，与 `MUL.F`+`ADD.F` 结果可不同；无 FPU 时 FP 指令触发 UOPC（Class 2 TIN 2）（vol1 Ch9.1 p.9-1、9.2.2~9.2.5 p.9-2~9-4、Ch9.4 表 17 p.9-8~9-9；vol1 Ch6.3.3 p.6-7） | FPv4-SP 限制见前文（无双精度/余数/VRINT 等） |

**[解读]** 两者最本质的差异在架构接口：**M4 把 FPU 当作带独立寄存器堆的协处理器**，所以需要 CPACR 使能、FPCCR 状态和 lazy stacking 来控制中断延迟；**TriCore 把浮点运算直接接到通用 D 寄存器**，不引入独立的 FP 上下文和异常返回帧，因此没有 lazy stacking 问题，但 FP 与整数共享 16 个数据寄存器（不是 13+32 的分离寄存器池），寄存器压力更直接，且 FP 异常标志会与 ALU 标志互相覆盖。

#### 6.4 验证工程师要抓的点（TriCore 侧）

1. **FPU 存在性与陷阱差异**：TC39x 的 TC1.6.2P 带 FPU；若换到未实现 FPU 的 TriCore 配置，FP 指令触发 **UOPC（Class 2 TIN 2）**，不是 Cortex-M 的 UsageFault NOCP（[Arch vol1] Ch9.1 p.9-1、Ch6.3.3 p.6-7）。
2. **PSW 标志复用**：`C/V/SV/AV/SAV`（PSW[31:27]）与 `FS/FI/FV/FZ/FU/FX`（PSW[31:26]）共用位。执行 FPU 指令后插入 ALU 指令会覆盖 FPU 异常标志；判断“最近一条 FP 指令是否异常”看非粘滞的 `PSW.FS`（bit31），清标志用 `UPDFL`（[Arch vol1] Ch9.4 p.9-7~9-8；[Arch vol2] `UPDFL` p.3-426）。注意 vol1 Ch3.7 表 6（p.3-7）把 [26:24] 标为 Reserved、与上述 FPU 定义不一致，验证时需以芯片实测/勘误确认真实行为。
3. **舍入模式恢复路径**：`PSW.RM[25:24]` 由 `UPDFL` 修改；`RFE/RFM` 恢复舍入模式，**`RET` 不恢复**——函数调用内改舍入模式后直接 `RET` 会污染调用者，验证任务切换/函数返回时要专门覆盖（[Arch vol1] Ch9.3 p.9-6）。
4. **浮点特殊值语义**：denormal 在算术运算中被替换为带符号 0（仅 `CMP.F` 报告 denormal）；NaN 结果固定为 quiet NaN；`MADD.F/MSUB.F` 单次舍入 vs `MUL.F`+`ADD.F` 两次舍入的差异；余数不能靠 FPU 指令序列保证 IEEE 结果（[Arch vol1] Ch9.2.2~9.2.5 p.9-2~9-4、Ch9.2.7 表 14 p.9-5）。
5. **FPU 异步 CAE 陷阱**：使能 `FPU_TRAP_CON.FIE/FVE/FZE/FUE/FXE` 后异常触发 Class 4 TIN 4；`TST=1` 时后续异常不再捕获，必须写 `TCL` 清；陷阱是异步、调试用，异常指令结果不存 FP 寄存器，trap 响应前目的寄存器未被覆盖则保留该结果（[Arch vol1] Ch9.5 p.9-10、Ch9.6 p.9-11~9-16）。
6. **饱和/Q31 边界**：`8000H×8000H` 在 `MUL.Q n=1` 时饱和为 `7FFFFFFFH` 且不置溢出标志；`V/AV` 在饱和前计算；`SV/SAV` 粘滞，用 `RSTV` 清；FFT 块缩放利用 `SAV` 判断是否右移（[Arch vol2] Ch2.4.2 p.2-9、Ch2.4.6 p.2-9、Ch1.5 p.1-17）。
7. **循环寻址本身就是 ALN 来源**：循环缓冲区起始地址必须 64-bit 对齐、长度是访问数据宽度的整数倍、索引 `I < L`，否则触发 **ALN trap**；对 peripheral space 做循环寻址触发 **MEM trap**（[Arch vol1] Ch2.5.5 p.2-10）。这和 TrapSim 目前做的普通 `LD.W`/`ST.W` 半字对齐 ALN 是同一 Trap 类的不同来源，验证 ALN 处理程序时值得单独造例。
8. **FP 上下文与中断**：TriCore 没有独立 FP 寄存器，FP 数据就在 `D0–D15`；中断自动保存 upper context（含 `D8–D15`），`D0–D7` 属 lower context，由 ISR/调用约定自行保存（[Arch vol1] Ch3.1 p.3-2、Ch4 Tasks and Functions（Ch4.1 Context Types，p.4-1））。因此不存在 M4 那种“异常入口是否压 FP 寄存器”的 lazy stacking 分支，但 ISR 用 FP 时要按普通 C 调用约定检查 lower context 保存。

### 7. 市场格局：谁是“DSP 龙头”

**[延伸]** “最厉害”要分赛道，没有单一 vendor 在所有 DSP 领域都第一。按 2025–2026 年公开市场报告与产品线：

| 赛道 | 代表龙头 | 代表产品/生态 | 说明 |
|---|---|---|---|
| 传统嵌入式/实时控制 DSP | **Texas Instruments（TI）** | C2000（FOC/数字电源）、C6000/C66x、C7x | 长期是嵌入式可编程 DSP 的代名词；C2000 在电机/电源控制极强 |
| 高端音频/工业/仪器 DSP | **Analog Devices（ADI）** | SHARC、SHARC-FX、ADSP-2156x | 浮点音频/工业信号处理强，常与高精度 ADC/DAC 配套 |
| 移动/汽车/物联网 SoC DSP | **Qualcomm** | Hexagon DSP（Snapdragon） | 出货量巨大，但 DSP 集成在 SoC/调制解调器里，不单独披露 DSP 收入 |
| DSP IP 授权 | **CEVA**、**Cadence Tensilica** | CEVA-X/SensPro；HiFi/Vision/ConnX | 不卖离散 DSP 芯片，卖 IP 给 SoC 厂商；CEVA 累计出货量很大 |
| MCU 的 DSP 扩展 | **Arm** | Cortex-M4/M7/M55/M85 + CMSIS-DSP | 不是离散 DSP，但把 DSP 能力铺到海量 MCU；M4/M7 是本书主角 |
| 其他 | NXP、ST、Infineon、Renesas、Microchip（dsPIC） | 各家 DSP/MCU 混合产品 | 汽车/工业/家电等垂直市场 |

**[延伸] 市场数据（口径不同，仅作量级参考）**：Mordor Intelligence / Research and Markets 估算 2025 年全球 DSP 市场约 **26.9 亿美元**，2026–2031 年 CAGR 约 3.1%；多核 DSP 占 2025 年收入约 64.3%，亚太约占 48.2%（中国占晶圆需求 25% 以上）。不同报告口径差异大，且多数厂商不单独披露 DSP 收入，不能把某个数字当成“份额排名”铁证。❓ 以上数字为公开报告转引，未取得报告原文逐项核实（报告名见参考来源）。

**[解读] 如果只能给一个名字**：**传统嵌入式可编程 DSP 的龙头是 TI**；但“DSP 最强”已分层——ADI 在高端音频/工业，Qualcomm 在移动 SoC，CEVA/Cadence 在 DSP IP，Arm 在 MCU DSP 扩展与生态。

### 8. 未来趋势（2020s–2030s）

**[延伸]** 以下为趋势判断，不是 Yiu 第 3 版（2014）的内容：

1. **从 DSP 指令到向量扩展（Helium/MVE）**：Arm Cortex-M55/M85 引入 Helium（M-Profile Vector Extension），128-bit 向量、lane 数更多，CMSIS-DSP 支持；🟡 M85 据 Arm 公开资料还带 6 级双发射、TrustZone、PACBTI（本地无 M85 TRM，待核）。M4 的 2×16/4×8 SIMD 是“窄 SIMD”，Helium 是“宽向量”。
2. **DSP 与 AI/NPU 融合**：Cortex-M55/M85 + Ethos-U microNPU；TI C7x 带矩阵乘加（MMA）；Qualcomm Hexagon 集成 tensor 加速；CEVA/Cadence 的 DSP IP 加 AI 引擎。未来 MCU/SoC 是“控制核 + DSP/向量 + NPU”的异构组合。
3. **RISC-V 的 P 扩展与 RVV**：RISC-V P（packed SIMD）和 V（vector）扩展在嵌入式/汽车领域推进；开放 ISA 可能改变 DSP IP 格局，但生态/工具链仍在成熟。
4. **浮点与定点并存**：FP16/BF16、单/双精度 FPU、fused MAC 继续增强；但电机/电源/音频大量场景仍用 Q15/Q31 定点，因为功耗/面积/确定性。
5. **存储与带宽成为瓶颈**：SIMD/向量越宽，越需要 TCM、多 bank SRAM、AXI/DMA 喂数据；M7 的 Cache/TCM、M55/M85 的 TCM 都是这个方向。没有带宽，算力只是纸面。
6. **功能安全与信息安全**：汽车/工业 DSP 需要 lockstep、ECC、ASIL D、TrustZone/信息安全；DSP 算法要可验证、可追溯（模型在环/软件在环）。
7. **工具链与模型化**：CMSIS-DSP、MATLAB/Simulink、自动向量化、DSP/ML 库（如 CMSIS-NN）；算法工程师与嵌入式工程师的边界在模糊。
8. **专用加速器回潮**：FIR/IIR/FFT/雷达/电机控制等固定算法用硬件加速器卸载，DSP 核负责调度和灵活部分；这与 SHARC 当年的“专用硬件加速块”思路类似，只是今天以 SoC 子系统形式出现。

## 应用场景

- **电机控制/FOC**：M4 的 16-bit SIMD、饱和加减、单周期 MAC 适合 Park/Clarke、PID、电流环。**[延伸]** TI C2000 是电机/电源控制领域常见的专用 DSP 平台，M4 适合中低端单芯片方案（无本地一手出处）。
- **音频/语音**：FIR/IIR/Biquad/FFT；CMSIS-DSP 的 `arm_fir_q15`、`arm_biquad_cascade_df1_f32`、`arm_cfft_f32`。
- **传感器融合/运动跟踪**：矩阵最小二乘、滤波；M4F 单精度 FPU 减少定点缩放工作。
- **工业/物联网**：振动分析、峰值检测、相关；低功耗 + 单芯片。
- **验证工程师**：用点积/滤波/FFT 对比 M3 vs M4 周期；检查 Q 标志、饱和、FPU 异常/舍入、lazy stacking；对照 CMSIS-DSP 结果。

## 关联笔记

- [ARM Cortex-M3/M4 学习路线与问题地图](ARM_M3M4_Core_Yiu_00_学习路线与问题地图.md)
- [ARM M7 CPU 与总线路线](ARM_M7_Core_CPU_Bus_00_学习路线与问题地图.md)
- [ARM M7 异常模型](ARM_M7_Core_Exception_Model_Types_Entry_Return.md)
- [ARM M7 FAULTMASK](ARM_M7_Core_FAULTMASK_Hardware_Mechanism_Use_Cases.md)
- [TriCore vs Cortex-M7 异常对比](../03_Comparison/Core_Comparison_TriCore_Trap_vs_CortexM7_Exception.md)
- [AURIX TC3xx 内核手册整理](../01_AURIX_TC3xx/AURIX_TC3xx_Core_Manual_Detailed_Mermaid.md)
- [AURIX TC3xx TrapSim 实验矩阵](../01_AURIX_TC3xx/AURIX_TC3xx_Core_TrapSim_00_任务跟踪与实验矩阵.md)
- [WORKBENCH](../../../WORKBENCH.md)

## 待补充问题

1. M4 与 M7 的 DSP/FPU 差异：M7 的 FPv5 单/双精度、6 级双发射、Cache/TCM 对 DSP 的实际收益（需 M7 TRM + 实测）。
2. M3/M4 的具体芯片是否带 FPU、几 region MPU、bit-band 是否保留（回各家 TRM）。
3. CMSIS-DSP 当前版本与 Yiu 第 22 章（2014）在函数命名/数据类型上的差异（如 `arm_math.h` 拆分、Helium 支持）。
4. Cortex-M55/M85 Helium 与 M4 DSP 扩展的定量对比（DMIPS/MHz、CoreMark、DSP 内核周期）。
5. 市场数据口径：DSP 市场报告 2025/2026 的统计边界（是否含 DSP IP、AI DSP、手机 SoC）。
6. 实测：在 M4 板卡上跑 FIR/Biquad/FFT，对比 CMSIS-DSP 与手写 C 的周期/精度。
7. TriCore 侧：TC39x 的 DSP/FPU 指令周期数与流水线行为（DS 摘要未给，需 TC39x TRM 或上板实测）；FTOHP/HPTOF 在各 TC3xx 派生型号是否实现；TriCore 编译器（TASKING/HighTec）对 Q 格式与 SIMD 的自动向量化/内建函数支持。

## 参考来源

- Joseph Yiu, *The Definitive Guide to ARM® Cortex®-M3 and Cortex®-M4 Processors*, 3rd Edition；本库解析：`99_Attachments_附件/Processor_Architecture_处理器架构/Definitive_Guide_ARM_Cortex-M3_M4_Yiu/full.md`（Ch5.7 / Ch13 / Ch21 / Ch22）。
- Arm, *Arm Cortex-M Processor Comparison Table v3*：`99_Attachments_附件/Processor_Architecture_处理器架构/Arm_Cortex-M_Comparison_Table_v3.pdf`（p.1，M3/M4/M7 的 DSP 扩展、硬件除法、MPU region、Cache/TCM、DMIPS/MHz、CoreMark/MHz；表中无流水线与中断延迟字段）。
- Arm, *Cortex-M7 Processor Technical Reference Manual*（DDI 0489F）与 *Cortex-M7 Devices Generic User Guide*（DUI 0646C）：`99_Attachments_附件/Processor_Architecture_处理器架构/Cortex-M7_TRM_DDI0489F/full.md`、`.../Cortex-M7_DGUG_DUI0646C/full.md`（流水线、MACC、FPU、bit-band 兼容性说明）。
- Arm, *ARMv7-M Architecture Reference Manual*（DDI 0403E）：`99_Attachments_附件/Processor_Architecture_处理器架构/ARMv7-M_Architecture_Reference_Manual_DDI0403E/full.md`（A2.5 行 1070–1092 FPv4-SP/FPv5 特性；A7.7.228 行 18257–18266 `VCVT/VCVTR` 编码）。
- Research and Markets / Mordor Intelligence, *Digital Signal Processor - Market Share Analysis, Industry Trends & Statistics, Growth Forecasts (2026–2031)*：https://www.researchandmarkets.com/reports/5601172/digital-signal-processor-market-share（市场数据口径，仅作量级参考）。
- Infineon, *TC39x 32-Bit Single-Chip Microcontroller BA-Step — Target Data Sheet / Target Specification* V0.6, 2017-09, Preliminary（页眉标注 Confidential / NDA Required；本地：`D:\TriCore_Manunal\TC3xx_UserManual\TC39xB_DS.pdf`）：Ch1 Summary of Features（p.1-1）TC1.6.2P 的 DSP、双 MAC/周期、FPU、300 MHz。注意这是预发布目标规格，不是正式 Data Sheet。
- Infineon, *TriCore TC1.6.2 Core Architecture Manual vol1* V1.2.2, 2020-01-15（本地：`D:\TriCore_Manunal\TC3xx_UserManual\TC3xx Architecture vol1.pdf`）：Ch1.1.1 特性、Ch2 寻址模式（循环/位反转）、Ch3 GPR 与 FP 寄存器模型、Ch6 UOPC、Ch9 FPU。
- Infineon, *TriCore TC1.6.2 Core Architecture Manual vol2（Instruction Set）* V1.2.2, 2020-01-15（本地：`D:\TriCore_Manunal\TC3xx_UserManual\TC3xx Architecture vol2.pdf`）：Ch2 指令集概览（打包、DSP、乘加、循环、load/store）、Ch3.2 FPU 指令（p.3-403 起）、Ch3.3 指令汇总表（p.3-428 起）。

## 校验记录

- **核对对象**：`ARM_M3M4_Core_DSP_SIMD_FPU.md`（同时对 `ARM_M3M4_Core_Yiu_00_学习路线与问题地图.md` 的章节/行号映射做了核查）。
- **证据源**：Yiu 第 3 版 `full.md`；ARMv7-M Architecture Reference Manual `full.md`；Cortex-M7 TRM DDI0489F / DGUG DUI0646C `full.md`；Arm Cortex-M Processor Comparison Table v3。
- **独立复核**：2026-12-14 由只读 agent 对抗性核查，回传 18 条（错误 4、失准 10、存疑 4）。
- **已修复**：
  - FPU 不支持项：把“浮点转整数”改为“把浮点数舍入为整数形式的浮点值（VRINT，FPv5 才有）”，并注明 `VCVT/VCVTR` 浮点↔整数转换是支持的（ARMv7-M ARM A2.5、A7.7.228）。
  - `SMMUL` 表述：由“高半字乘法”改为“取 64-bit 乘积高 32 位”；编译器 idiom 由 `SMULL` 改为 `SMMUL`。
  - `SSAT/USAT` 标注为 M3/M4 共有；`q7_t` 等类型表出处改为 Ch21.4.1（类型）/ Ch21.4.2（运算）。
  - 应用场景中的 C2000 断言标为 **[延伸]**；[原书] 段落中 2014 年后的 Helium/NPU 内容拆为 [延伸]；`-O2/-O3` 改为原书的 Keil Level 2（默认）/ Level 3（`-O3`）。
  - 市场数据标注 ❓ 未取得报告原文；M85 规格标注 🟡 待核；`SMLALD` 周期标注 🟡 待 M4 TRM 核实；参考来源补齐报告名、M7 TRM/DGUG 与 ARMv7-M ARM 路径。
  - 路线文档：bit-band 改指 Ch6.7（行 4989）；SysTick 改指 Ch9.5（行 7036）；8 region 改指 Ch4.4.1；流水线出处改为 Yiu 行 1965 + M7 DGUG 行 239/TRM 行 378/407；bit-band 改为 M3/M4 可选、M7 不支持（M7 TRM §2.3.1 行 983）；M7 中断延迟标 🟡 待核。
- **遗留**：M7 中断延迟周期数 🟡；`SMLALD` 单周期 🟡（待 Cortex-M4 TRM）；M85 规格 🟡（待 M85 TRM）；市场报告数字 ❓（待报告原文）。
- **追加章节复核（AURIX TC3xx 对照，2026-12-15）**：独立只读 agent 对照本地 `TC39xB_DS.pdf`、`TC3xx Architecture vol1/vol2.pdf` 核查新增第 6 节，回传 13 条（错误 2、失准 9、存疑 2）。已修复：
  - `MULR.Q` 仅支持 16×16→32、`MADDR.Q/MADDRS.Q` 仅 16×16→32 舍入（`MUL.Q/MADD.Q/MADDS.Q` 才有多形式），表格与页码已拆分修正。
  - `PSW.RM[25:24]` 由“四位编码”改为“2 位编码、4 种模式”。
  - 引用修正：Table 17 归 Ch9.4（p.9-8~9-9）；Ch4 名称改为 Tasks and Functions（Ch4.1 Context Types p.4-1）；CAE 结果措辞改为“不存 FP 寄存器，trap 响应前目的寄存器未被覆盖则保留”；`LOOPU` 页码补 p.2-19；Yiu 除法改引 Ch5.6.3、粘滞 Q 补 Ch5.7.2；`SH` 仅打包半字 `SH.H/SHA.H`；`MULR`/`MADDR` 助记符补 `.Q/.H`；FPU_TRAP 寄存器页码补到 p.9-16。
  - 存疑项处理：Infineon 文档正名为 *TC39x BA-Step Target Data Sheet / Target Specification* V0.6（Preliminary，含 Confidential/NDA 标注）；记录手册矛盾——vol1 Ch3.7 表 6（p.3-7）把 PSW[26:24] 标 Reserved，与 Ch9.4 表 16 / UPDFL（vol2 p.3-426）的 FPU 标志定义不一致，已在两处标注。
- **遗留（AURIX 节）**：TC39x 流水线级数/指令周期 🟡（DS 为预发布目标规格且未给出）；`FTOHP/HPTOF` 在各 TC3xx 派生型号的实现情况 🟡。

## 标签

`#ARM` `#Cortex-M3` `#Cortex-M4` `#DSP` `#SIMD` `#FPU` `#CMSIS-DSP` `#MAC` `#Yiu`

## Agent 整理记录

- 2026-12-14：按用户要求建立 M3/M4 Yiu 学习路线，并先完成 DSP/SIMD/FPU 笔记；依据 Yiu 第 3 版 Ch5.7/Ch13/Ch21/Ch22、Arm Cortex-M 对比表与市场报告；完成独立 agent 复核并修复（见校验记录）。
- 2026-12-15：应用户要求增加第 6 节 AURIX TC3xx（TriCore TC1.6.2P）DSP/SIMD/FPU 对照；依据本地 Infineon TC39x Target DS 与 TriCore Architecture vol1/vol2；完成独立 agent 复核并修复 13 条（见校验记录）。
