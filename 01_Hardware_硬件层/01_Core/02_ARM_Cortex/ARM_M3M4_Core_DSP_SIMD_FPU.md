# ARM Cortex-M3/M4 DSP、SIMD 与 FPU：需求、硬件、软件与趋势

> 主要依据：Joseph Yiu, *The Definitive Guide to ARM® Cortex®-M3 and Cortex®-M4 Processors*, 3rd Edition。
> 本库解析：`99_Attachments_附件/Processor_Architecture_处理器架构/Definitive_Guide_ARM_Cortex-M3_M4_Yiu/full.md`。下文 `Yiu Ch.X（行 N）` 指该书章节与解析稿行号；页码以纸书为准。
>
> 来源标签：**[原书]** 书中的机制/数据；**[解读]** 本库归纳；**[延伸]** 跨平台/市场/趋势，需一手资料验证；**[验证]** 可执行检查点；**[对照]** 跨平台/跨手册对照（TriCore 手册或其它平台）。
>
> 第一次接触 DSP：先读下面的「零基础铺垫」，建立采样、Q 格式、MAC、饱和、SIMD 等直觉，再看「关键机制」。

## 核心问题

Cortex-M3 本来是通用控制 MCU 内核，为什么 Cortex-M4 要额外加一套 DSP 指令和可选 FPU？这些指令解决了什么真实需求、硬件上怎么实现、软件怎么用，以及 2020 年代之后 DSP 能力往哪里走？

## 结论

**[原书]** Cortex-M4 相对 M3 新增 DSP 扩展（ARMv7E-M）：SIMD（2×16-bit / 4×8-bit）、饱和加减、半字 MAC/双 MAC、打包/解包，以及可选的单精度 FPU（FPv4-SP）。它把“MCU + 独立 DSP”两颗芯片的场景压到一颗 M4 上，降低功耗、集成复杂度和系统成本。

**[解读]** 但它不是“完整 DSP”：没有零开销循环、没有多总线并行取数、没有 80-bit 累加器、没有饱和 MAC、没有 8-bit SIMD MAC。M4 的定位是“在通用 MCU 上把常见 DSP 内核（FIR/IIR/FFT/电机控制/传感器融合）跑得够快”，而不是替代 SHARC/C6000 这类专用 DSP。M7 则在同一 ARMv7E-M 指令集上换更强的微架构（6 级双发射、Cache/TCM、FPv5）。

## 背景

**[原书]** 传统 DSP 擅长数学密集算法，但外设、控制、通信弱；MCU 擅长控制和外设，但寄存器少、缺少适合信号处理的指令。音频、视频、测量、工业控制等“连接设备”同时需要两者，过去常见方案是“MCU + DSP”双芯片。Cortex-M4 加 DSP 扩展后，很多场景可以单芯片完成，带来更低功耗、更易集成、更低系统成本（Yiu Ch21.1，行 15572）。

**[原书]** 书的写作背景是 Cortex-M3/M4 时代（第 3 版 2014）。

**[延伸]** 今天 Arm 已推出 Cortex-M55/M85（Helium/MVE）和 Ethos-U microNPU，但 M4 的 DSP 扩展仍是理解“MCU 上的 DSP”最好的基线。

## 零基础铺垫

> 给第一次接触 DSP 的读者：先建立 6 个直觉（采样与实时、Q 格式、MAC/点积、饱和、SIMD/宽累加、算法与硬件对应），再进入后面的机制章节。本节涉及的 TriCore 手册简称与第 6 节相同：`[Arch vol1]` / `[Arch vol2]` / `[TC39x BA-Step Target DS]`，出处见参考来源。

### 0.1 DSP 是什么：从采样说起

**[解读]** DSP 有两个意思：Digital Signal Processing（数字信号处理，一门技术）和 Digital Signal Processor（数字信号处理器，一种芯片）。这里先讲技术本身：**ADC 把连续信号变成一串整数，CPU 反复对这些整数做“乘法 + 加法”，再把结果送回去控制或播放。**

现实里的声音、电流、电压是连续变化的；MCU 只认识整数。中间靠 ADC 做两件事：

1. **采样**：每隔固定时间取一次值。44.1 kHz 音频就是每秒取 44100 个点，每 22.67 μs 取一个点；电机电流环常见 10~20 kHz（20 kHz 即每 50 μs 一次）。
2. **量化**：把电压四舍五入到“格子”里。例如 12-bit ADC、0~3.3 V，一共 0~4095 格，每格约 3.3/4096 ≈ 0.8 mV；读到 2048 大约代表 1.65 V。

所以 ADC 给 MCU 的是“那一刻波形的高度落在第几格”，不是电压本身。16-bit 音频 ADC 把满量程映射成有符号整数 -32768~32767，对应小数 -1.0~+0.99997，这就是下面要讲的 Q15。

**关键推论**：实时 DSP 每一个采样周期内都必须算完，关心的是**最坏情况（WCET）能否按时完成**，不是平均有多快。

### 0.2 定点 Q 格式：用整数“假装”小数

**[解读]** 浮点直观，但早期 MCU 没有 FPU，或者有也费电；而滤波器、电机控制里的数值范围固定，用整数完全够。于是约定：寄存器里存整数，但“把它除以 2 的 n 次方”才是真实小数。小数点位置事先固定，所以叫**定点数**。

Qm.n 命名：1 个符号位 + (m-1) 个整数位 + n 个小数位。

| 类型 | 位宽 | 真实值 = 整数 / 2^n | 范围 |
|---|---:|---:|---|
| `q7_t` | 8-bit | 整数 / 128 | [-1, 1 - 2^-7] |
| `q15_t`（Q15 / Q1.15） | 16-bit | 整数 / 32768 | [-1, 1 - 2^-15] |
| `q31_t`（Q31 / Q1.31） | 32-bit | 整数 / 2^31 | [-1, 1 - 2^-31] |

Q15 的常用值：

| 十六进制 | 有符号整数 | Q15 真实值 |
|---|---:|---:|
| `0x7FFF` | 32767 | +0.99997（最大，接近 +1） |
| `0x4000` | 16384 | +0.5 |
| `0x2000` | 8192 | +0.25 |
| `0x0001` | 1 | +1/32768 |
| `0x0000` | 0 | 0 |
| `0xE000` | -8192 | -0.25 |
| `0x8000` | -32768 | **-1**（不是 -0） |

注意范围**不对称**：能表示 -1，表示不了 +1；最大是 0.99997。这是二进制补码的天然结果，也是很多边界题（例如 `(-1) × (-1)`）的来源。

#### 乘法为什么要移位

加法简单：两个 Q15 整数直接相加，结果还是 Q15（可能溢出，见 0.4）。乘法不同，分母也会相乘：

```text
(Q15 的 a) × (Q15 的 b)
= (Ia / 2^15) × (Ib / 2^15)
= (Ia × Ib) / 2^30
```

所以 Q15 × Q15 的 32-bit 乘积是 **Q2.30**（1 符号 + 1 整数 + 30 小数）。要变回 Q15，需要 `>> 15`；要变成 Q31，需要 `<< 1`。

**手算：0.5 × (-0.25)**

```text
0.5   -> 0.5 × 32768  = 16384   -> 0x4000
-0.25 -> -0.25 × 32768 = -8192  -> 0xE000

整数乘：16384 × (-8192) = -134217728 = -2^27
32-bit 补码：0xF8000000
按 Q2.30 解读：-134217728 / 2^30 = -0.125  ✓

转 Q15（>> 15）：-134217728 / 32768 = -4096 = 0xF000 -> -0.125  ✓
转 Q31（<< 1）：0xF8000000 << 1 = 0xF0000000 = -2^28 -> -2^28 / 2^31 = -0.125  ✓
```

Q2.30 为什么要多 1 个整数位？因为两个 Q15 最大可以乘出 `(-1) × (-1) = +1.0`，而 Q1.31 的范围 [-1, 1) 装不下 +1；Q2.30 的范围 [-2, 2) 装得下。**注意**：本例的 -0.125 在 Q1.31 里也装得下，多一个整数位是为 +1 这种边界准备的。

**[原书]** Cortex-M4 的 `SMMUL` 取 64 位乘积的高 32 位，用于“高 32 位乘法”写法（Yiu Ch21.4.5，行 15996~16019）。**[解读]** Q31 小数乘法正确结果是 `(a × b) >> 31`，而 `SMMUL` 相当于 `>> 32`，少移了 1 位，所以结果约为真值的一半，落在 `[-0.5, +0.5]`（边界 `(-1) × (-1)` 得 +0.5）；补左移 1 位时 `+0.5 << 1 = 0x80000000` 会溢出成 -1，必须饱和到 `0x7FFFFFFF`。很多“滤波器输出小了一半”的 bug 就来自这里。

**[对照]** TriCore 也是 Q15/Q31 定点，但提供专门的 Q 格式指令：`MUL.Q`/`MULR.Q`/`MADD.Q`/`MADDS.Q`/`MADDR.Q` 等；`MUL.Q` 的 `n` 取 0 或 1，`n=1` 就是硬件帮你左移 1 位，`n=0` 保留 2.30 格式（自带 1 个 guard bit）（[Arch vol2] Ch2.4 p.2-8~2-9）。

### 0.3 MAC 与点积：为什么 M3 慢、M4 快

**[解读]** DSP 算法内层几乎都是 `sum += x[i] * y[i];`，这叫**乘加（MAC，Multiply-Accumulate）**：一次乘法加一次加法。一串乘加就是**点积**。

一行 C 代码，CPU 实际要做四件事：读 `x` 并让指针加一；读 `y` 并让指针加一；做 32×32 乘法并累加到 64 位；循环计数、比较、跳回。

**[原书]** Yiu 的 32-bit 点积周期（Ch21.2，行 15580）：

| 步骤 | Cortex-M3 | Cortex-M4 |
|---|---:|---:|
| 读 x + 指针递增 | 2 周期 | 2 周期 |
| 读 y + 指针递增 | 2 周期 | 1 周期（连续 load 流水） |
| 乘加 32×32→64 | 3~7 周期（随数据变化） | 1 周期（单周期 MAC） |
| 循环开销 | 3 周期 | 3 周期 |
| **每元素合计** | **10~18 周期（不固定）** | **7 周期（确定）** |

循环展开 4 次后，4 个元素只付一次循环开销：

```text
M4：4 × (2 + 1 + 1) + 3 = 19 周期 / 4 元素 = 4.75 周期/元素
M3：4 × (2 + 2 + 3~7) + 3 = 31~47 周期 / 4 元素 = 7.75~11.75 周期/元素
```

**[解读]** 最重要的不是平均值，而是**确定性**：M3 的耗时随数据在 3~7 周期间波动，不能保证每元素 1 周期；WCET（最坏执行时间）必须按最坏 7 周期计（下文 2350 周期估算即如此）。M4 固定 1 周期，便于预算。粗略算一笔：假设 100 MHz、44.1 kHz 音频，每样本预算约 22.67 μs（2267 周期），只算 200 抽头 FIR 的内层点积、按前文 32-bit 点积模型统一按展开 4 次的上界估算：M3 约 1550~2350 周期 = 15.5~23.5 μs，最坏略超预算；M4 约 950 周期 = 9.5 μs，预算约为计算时间的 2.4 倍，还剩约 13 μs。Q15 FIR 用 `SMLAD/SMLALD` 双 16×16 MAC 会更快，M4 余量更大。

### 0.4 饱和与回绕：为什么音频会爆音

**[解读]** 普通补码加法装不下就丢掉最高位，叫**回绕（wrap-around）**：像里程表 99999 再加 1 变 00000。**饱和（saturation）**是装不下就停在最大值或最小值：像电梯到顶后按再多也不动。

**手算：Q15 的 `0x7FFF + 0x7FFF`**

```text
0x7FFF = +32767 = +0.99997

整数和：32767 + 32767 = 65534 = 0x1FFFE

回绕（保留低 16 位）：0xFFFE = -2 -> 按 Q15 是 -0.00006
   +0.99997 + 0.99997 本来是 +1.99994，结果变成 -0.00006，符号瞬间翻转
饱和：停在 0x7FFF (+0.99997)，并置饱和标志
```

**[原书]** 音频里响亮正弦波的峰值超过满量程后，回绕让波形从正峰直接跳到负向大值；饱和只是削平波峰（削顶失真），失真程度比回绕轻得多（Yiu Ch21.3，图 21.2）。**[解读]** 这种回绕在听感上是尖锐的“啪”声（爆音）；电机电流环中，正最大突然变负最大可能命令功率级反向，造成过流或抖动。这就是 DSP 指令必须提供饱和的原因。

**饱和标志是粘滞的（sticky）**：置 1 后一直保持，直到软件手动清。

- **[原书] Cortex-M4**：APSR 的 `Q` 位。`QADD`/`QSUB`/`QADD16`/`QADD8`、`SSAT`/`USAT` 等发生饱和时置 `Q=1`，没饱和时不改；指令本身不会清 `Q`，必须写 APSR 清（Yiu Ch5.7.2，行 4586 附近）。好处是一串运算做完查一次 `Q`，就知道中间有没有饱和过。
- **[对照] TriCore**：算术指令可带 `S` 后缀（如 `ADDS`、`MADDS`、`MADDS.Q`、`MADDS.H`）做饱和；`V`/`AV` 表示这一条溢出/“几乎溢出”，**在饱和之前按真实结果计算**；`SV`/`SAV` 是从上次清零以来的粘滞标志，用 `RSTV` 清（[Arch vol2] Ch1.5 p.1-17、Ch2.3.2 p.2-8）。
- **M4 没有饱和 MAC**：想“乘加后再饱和”只能拆成“乘法 + 饱和加”，多 1 周期（Yiu Ch21.3，行 15701）；TriCore 则有 `MADDS`/`MADDS.Q`/`MADDS.H` 等饱和 MAC 指令（[Arch vol2] Ch2.4.5 p.2-9、3.3.2 p.3-431~3-432）。
- **边界坑**：TriCore `8000H × 8000H`（-1 × -1）在 `MUL.Q n=1` 时饱和为 `7FFFFFFF`，正文称“不置溢出标志”；**该规则仅适用于 16×16 乘法，16×32 与 32×32 乘法不做此饱和**（[Arch vol2] Ch2.4.2 p.2-9、`MUL.Q` p.3-280）。但 `MUL.Q` 状态位伪代码用 `AV = result[31] ^ result[30]`，对 32 位结果 `7FFFFFFF` 得 `AV=1`/`SAV` 可能置位（而 V 伪代码得 0）（[Arch vol2] p.3-281~3-282）。若正文“overflow flags”泛指全部溢出标志则与伪代码冲突，若仅指 V/SV 则不冲突——验证时需实测/查勘误确认 AV 行为。

### 0.5 SIMD 与宽累加：一个寄存器装多个数

**[解读]** 32-bit 寄存器可以看成 1 个 32-bit、2 个 16-bit 或 4 个 8-bit：

```text
[ 16-bit #1 | 16-bit #0 ]       或       [ 8#3 | 8#2 | 8#1 | 8#0 ]
```

这就是 **SIMD（Single Instruction Multiple Data，单指令多数据）**：一条指令同时做 2 组 16-bit 或 4 组 8-bit 运算，每个车道（lane）独立计算，进位不串到隔壁。它适合 16-bit 音频、8-bit 像素/RGB 通道、FOC 里成对数据等窄数据场景。

**[原书] Cortex-M4 的打包能力**（Yiu Ch5.7.2，表 5.49~5.53）：

- 2×16-bit / 4×8-bit 打包加减、16/8 位饱和（`QADD16/QADD8` 等）；
- 双 16×16 MAC：`SMLAD`/`SMLADX` 一条指令做两次 16×16 乘法再相加，`SMLAD` 为 1 周期；`SMLALD` 累加到 64 位（周期 🟡 待 TRM 核实）；
- **注意**：M4 没有独立的打包比较指令，逐 lane 比较要靠 `SADD/SSUB` 更新 `GE[3:0]`，再用 `SEL` 按 `GE[3:0]` 逐字节选择（16 位 lane 由 2 个 GE 位共同决定）。

**[对照] TriCore 的打包能力**（[Arch vol2] Ch2.2 p.2-6~2-7、指令表 3.3.2 p.3-429~3-434）：

- 2×16（`.H`）、4×8（`.B`）打包加、减、绝对值、绝对差、最小/最大、比较（[Arch vol2] Ch2.2 p.2-6~2-7、Ch2.5 p.2-11）；打包移位仅半字（`SH.H/SHA.H`）；
- 缺口：**打包饱和只有半字**（`ADDS.H/HU`、`SUBS.H/HU`、`ABSS.H`、`ABSDIFS.H`），没有字节打包饱和加减；打包移位只有 `SH.H/SHA.H`；打包乘法只有 2×16 的 `MUL.H/MULR.H/MULM.H`/`MADD.H` 系列，没有 4×8 打包乘；
- 但 TriCore 有显式的打包比较指令（`EQ.B/EQ.H`、`LT.B/LT.H` 等），比 M4 方便。

**为什么长点积要用 64 位或 guard bits**：

```text
Q15 × Q15 = Q2.30，单个乘积最大约 +1.0（(-1)×(-1)）
N 项累加，和可能到 N 倍，需要多 log2(N) 个整数位：
  3 项：本例系数和为 1 不溢出，但一般 3 项就可能超出 32-bit Q2.30
  202 项：最大约 202，需要约 9 个整数位（含符号），共约 39 位 -> 32 位装不下
  256 项：需要约 40 位
```

- **M4**：用 64 位累加（`SMLAL`/`SMLALD`，结果占 RdLo/RdHi 两个通用寄存器），最后统一右移回 Q15/Q31。代价是 M4 只有 13 个可用通用寄存器，寄存器紧张时溢出到栈。
- **guard bits（保护位）**：把 Qm.n 的整数位 m 加大，多出的整数位就是给中间结果留的余量。Q2.30 比 Q1.31 多 1 个整数位，用来装 +1.0；Q9.7 比 Q1.7 多 8 个 guard bits。
- **TriCore**：`MUL.Q` 不左移时是 2.30（自带 1 个 guard bit）；64 位累加器可把中间结果左移 16 位成 **18.46 格式**，最后用 `DEXTR` + `CLS` 归一化（[Arch vol2] Ch2.4.3 p.2-9、Ch2.1.11 p.2-5）。

### 0.6 常见算法：剥开外壳只有四种动作

**[解读]** FIR、IIR、FFT、PID、FOC、DTMF 这些名字听着多，拆开内核其实只有四种动作：

```text
1. 点积（加权求和）    acc += x[i] * h[i]              -> MAC
2. 反馈（用上次结果）  y[n] = ... + a * y[n-1]         -> MAC + 状态
3. 蝶形（复数乘加）    t = W * b; out1 = a + t; out2 = a - t
4. 小矩阵乘加          d = A * s                       -> MAC + 查表
```

DSP 指令加速的就是这四种动作，外加取数、寻址和循环。

#### FIR：加权移动平均

**[解读]** FIR（有限冲激响应）就是“最近的 N 个输入各乘一个权重，再加起来”：

```text
y[n] = h[0]*x[n] + h[1]*x[n-1] + ... + h[N-1]*x[n-N+1]
```

最近的输入向量与权重向量做一次**点积**；每来一个新样本，窗口滑一格，再做一次 N 项点积。FIR 无反馈，任何系数都稳定；系数对称时有线性相位（Yiu Ch21.5.3）。

**3-tap Q15 手算**：

```text
系数 h = [0.5, 0.25, 0.25]      -> Q15: [16384, 8192, 8192]
输入 x[n]=0.5, x[n-1]=0.25, x[n-2]=-0.25

acc = 16384*16384 + 8192*8192 + 8192*(-8192)
    = 268435456   （Q2.30，即 0.25 × 2^30）
>> 15 得 8192
8192 / 32768 = 0.25
验证：0.5*0.5 + 0.25*0.25 + 0.25*(-0.25) = 0.25  ✓
```

**需要什么硬件**：MAC、宽累加（64 位防溢出）、循环缓冲。M4 没有硬件循环寻址，CMSIS-DSP 用“块 FIFO + 多留 blockSize-1 个位置、每块只搬一次”绕开；TriCore 有硬件循环寻址（[Arch vol1] Ch2.5.5 p.2-9）和零开销循环（[Arch vol2] Ch2.9.3 p.2-18~2-19）。

#### IIR / Biquad：带反馈，稳定性是头号问题

```text
y[n] = b0*x[n] + b1*x[n-1] + b2*x[n-2] + a1*y[n-1] + a2*y[n-2]
```

二阶节（Biquad）每样本 5 次 MAC，高阶滤波器用多个二阶节级联。**为什么有稳定性问题**：反馈让脉冲过去后输出按系数“回响”。一阶简化版 `y[n] = 0.5*x[n] + 0.5*y[n-1]`，输入脉冲后输出 0.5、0.25、0.125……收敛到 0，稳定；把反馈系数改成 1.1，输出 0.5、0.55、0.605……发散。Biquad 看极点是否都在单位圆内，r=1 临界振荡，r>1 发散。

**[原书]** Yiu 的 DTMF 697 Hz 二阶节取 r=0.99，按 CMSIS/书中加号形式系数是 `a1=+1.6906604`、`a2=-0.9801`（对应 MATLAB 标准形式 `a1=-1.6906604`、`a2=+0.9801`）（Yiu Ch22.5.5，行 17388~17389）。**[解读]** `a1=1.69` 已超出 Q15/Q31 的 [-1, 1) 范围，硬塞进 Q15 会饱和出错；定点实现要缩放或用带整数位的 Q 格式，Yiu 的这个例子直接用了 f32。**[原书]** 定点在滤波器增益不超过 1.0 时用 Direct Form I，状态变量不会溢出；浮点常用 Direct Form II Transposed（只 2 个状态）（Yiu Ch21.5.1，行 16465；Ch22.5.4）。它每样本只有 5 次 MAC 但跨样本有依赖，更看重位宽、饱和、状态驻留与低延迟乘加，而不是 SIMD 吞吐。

#### FFT：把信号拆成频率成分

**[解读]** 时域看到的是混在一起的波形，频域回答“每个频率各有多少”。直接算 DFT 要 N² 次复数乘；FFT 用分治把 N 点拆成小蝶形，复杂度降到 (N/2)·log2(N)。基 2 蝶形（DIT 形式）：

```text
t = W * b
out_top = a + t
out_bottom = a - t
```

**4 点 FFT 手算**：x = [1, 2, 3, 4]，按位反转顺序排成 [x0, x2, x1, x3] = [1, 3, 2, 4]，W^1 = -j。

```text
第 1 级（两个 2 点 DFT，无旋转因子）：
  (1, 3): a+b = 4, a-b = -2
  (2, 4): a+b = 6, a-b = -2

第 2 级（合并，奇部乘 W^1 = -j）：
  X[0] = 4 + 6 = 10；              X[2] = 4 - 6 = -2
  X[1] = (-2) + (-j)*(-2) = -2+2j；X[3] = (-2) - (-j)*(-2) = -2-2j

结果 X = [10, -2+2j, -2, -2-2j]，与直接 DFT 一致  ✓
```

**需要什么硬件**：

- **位反转寻址**：原位计算需要按二进制倒序访问（8 点顺序 0,4,2,6,1,5,3,7）。TriCore 有硬件位反转寻址（[Arch vol1] Ch2.5.6 p.2-11）；M4 只能软件重排或查表。
- **访存带宽**：M4 上单个 radix-2 蝶形约 23 周期里 13 周期在访存，瓶颈常常不是乘法而是取数（Yiu Ch21.5.2）。
- **定点防溢出**：每级蝶形幅度可能翻倍，最坏 N 倍；CMSIS 定点版每级右移 1 位（整体缩 1/N）。TriCore 的 `SAV` 粘滞标志可用于 FFT 块缩放：每轮前清，轮后查，若置位则下一轮前统一右移（[Arch vol2] Ch2.4.6 p.2-9）。
- **DIF 与 DIT 别混**：DIT 是“位反转输入、自然序输出”，蝶形为 `t = W*b; out = a ± t`；DIF 是“自然序输入、位反转输出”，蝶形为 `sum = a+b; diff = (a-b)*W`。本文手算用的是 DIT，公式与流程必须配套。

#### PID 与电机 FOC：要的不是吞吐，是确定性

```text
e[n] = target - measured
S[n] = S[n-1] + e[n]
u[n] = Kp*e[n] + Ki*S[n] + Kd*(e[n] - e[n-1])
```

**一步手算**：Kp=2.0，Ki=0.5，Kd=0.1；e[n]=0.5，e[n-1]=0.4，S[n-1]=1.0：

```text
S[n] = 1.0 + 0.5 = 1.5
u[n] = 2.0*0.5 + 0.5*1.5 + 0.1*(0.5 - 0.4)
     = 1.0 + 0.75 + 0.01 = 1.76
```

每周期只有几次乘加，算力需求很小；它和 Biquad 是“近亲”（都是状态 + 反馈 MAC）。

**电机 FOC**：三相电流 ia、ib、ic 先做 Clarke 变换到 αβ 静止坐标系，再做 Park 变换到 dq 旋转坐标系（一种常见等幅值形式）：

```text
Clarke: iα = ia
        iβ = (ia + 2*ib) / sqrt(3)

Park:   id =  iα*cosθ + iβ*sinθ
        iq = -iα*sinθ + iβ*cosθ
```

本质是 2×3、2×2 矩阵乘加加 sin/cos 查表；之后两个 PI 环调节 id、iq，输出 vd、vq，再逆 Park、SVPWM 驱动逆变器。

**为什么控制环挑芯片**：20 kHz 电流环意味着每 50 μs 必须完成 ADC 采样、Clarke/Park、PI、逆 Park、SVPWM 全部计算；100 MHz 主频下总共只有 5000 个周期，而且**最坏情况必须小于预算**——一次抖动超时就会造成电流环相位滞后、振荡甚至失控。所以它看重低中断延迟（M4 零等待内存、取向量与压栈可并行时中断延迟 12 周期，含取指；Yiu Ch8.3.1，行 6405）、确定性周期数、FPU 或 Q31 定点。

#### DTMF 检测：算法选择比堆指令重要

**[原书]** Yiu 在 8 kHz 采样下对比了检测 697 Hz 的三种做法（Ch22.5，行 17174 起）：

| 方法 | 做法 | 开销 | 要点 |
|---|---|---|---|
| FIR (q15) | 202 点带通滤波器 | 202 次 MAC/样本 | Yiu 设计到 201 点已够，因 CMSIS Q15 FIR 要求偶数长度，取整为 202 点（201 阶）；系数最大约 0.019，q7 只剩约 2 LSB，不可用，至少 q15 |
| FFT (q31) | 512 点实数 FFT + 汉宁窗 | 每块 512 点 | 分辨率 8000/512 = 15.625 Hz；697 Hz 在 bin 45（703 Hz），770 Hz 在 bin 49（766 Hz）；一次算出所有频率，但要缓存整块 |
| Biquad (f32) | 1 个二阶节（r=0.99，零点在 DC/Nyquist） | 5 次 MAC/样本 | 比 202 点 FIR 高效约 40 倍，内存远小于 FFT；对 770 Hz 抑制不如 FIR，但够判决 |

**[解读]** 三课：第一，**选对算法比堆指令重要**——Biquad 5 次 MAC vs FIR 202 次，指令优化追不回来 40 倍；第二，**数据类型要匹配数值范围**——q7 失败不是慢，是 0.019 只剩 2 个 LSB，a1=1.69 装不进 Q1.15，得缩放或换 f32；第三，**有权衡**——FFT 能一次看全频，但要攒够 512 点并开窗，延迟和内存更大；单频检测用 Biquad/Goertzel 更划算。

#### CMSIS-DSP：命名怎么读

**[原书]** CMSIS-DSP 是 Arm 免费提供的信号处理/数学库，带全部源码，针对 Cortex-M4 的 DSP 扩展优化过（Ch22.1，行 17112）。命名规则（Ch22.3，行 17146）：

```text
arm_<操作>_<数据类型>
q7 = 8-bit 定点小数，q15 = 16-bit，q31 = 32-bit，f32 = 32-bit 浮点
```

- `arm_dot_prod_q15`：Q15 点积
- `arm_fir_q15`：FIR 滤波器（内部用 64 位累加器和 `SMLALD/SMLALDX`，Ch21.5.3 行 17089~17093）
- `arm_fir_fast_q15`：32 位累加器的快速版（用 `SMLAD/SMLADX`）
- `arm_biquad_cascade_df1_f32`：级联 Biquad，Direct Form I，f32
- `arm_cfft_f32`：复数 FFT；`arm_rfft_init_q31` + `arm_cmplx_mag_q31`：实数 FFT 初始化与求幅值

用法通常是先 init 填结构体，再按 blockSize 调处理函数；滤波器状态跨块自动衔接。初学者先用 CMSIS-DSP 跑出正确结果，再反汇编确认编译器/库是否真的生成了 DSP 指令，比只读文档直观。

### 0.7 硬件与三大平台一眼看懂

**[解读]** 从“为什么快”的角度看硬件，只需要记住六点：

1. **打包 ALU**：32 位加法器在 16/8 位边界切断进位链，一条指令同时做 2 个 16 位或 4 个 8 位加法；代价是 lane 间进位隔离、逐 lane 饱和检测、比较/选择、打包/解包网络。
2. **乘法器 / MAC 阵列**：16×16 乘法器小，32×32 乘法器大；MAC 就是“乘完直接加进累加器”。
3. **饱和检测**：写回前检查是否越界，越界就用多路器选最大值或最小值。
4. **舍入**：多余低位按规则砍掉。TriCore 的定点 `MULR.Q/.H`、`MADDR.Q/.H` 给 32 位中间结果的 bit15 加 1 再丢低 16 位；浮点舍入模式两边 FPU 都有（M4 在 FPSCR；TriCore 在 PSW.RM[25:24]，2 位编码 4 种模式，`UPDFL` 修改，`RFE/RFM` 恢复，`RET` 不恢复）。
5. **FPU**：专门算 IEEE-754 浮点的硬件；M4 是可选协处理器 FPv4-SP（单精度），用前需 `SCB->CPACR` 打开 CP10/CP11（通常 `0x00F00000`），否则触发 UsageFault NOCP（Yiu Ch13.2.3）；TriCore 架构上可选，TC39x 每个 TC1.6.2P 都带全流水单精度 FPU（[TC39x BA-Step Target DS] p.1-1）。
6. **寄存器堆**：M4 的 FPU 有独立 32 个单精度寄存器 S0–S31，加 13 个可用通用整数寄存器共 45 个（Yiu Ch13.2.2/21.4.1）；TriCore 没有独立浮点寄存器，FP 指令直接用 D0–D15，FP 数据随 CSA 上下文保存（[Arch vol1] Ch3.1 p.3-2）。

**平台速览**（完整对照与验证点见第 6 节）：

| 维度 | Cortex-M4 | Cortex-M7 | AURIX TC3xx（TC1.6.2P，TC39x） |
|---|---|---|---|
| 定位 | 控制核 + ARMv7E-M DSP 扩展，3 级流水 | 整数/DSP 指令同 M4；6 级双发射、分支预测、Cache/TCM | 统一 MCU-DSP 核；16/32 位指令，DS 称 super-scalar、2 MAC/周期，TC39x 最多 6 核 300 MHz |
| SIMD/打包 | 2×16、4×8 打包加减，16/8 位饱和；无独立打包比较，靠 GE[3:0]+SEL | 同 M4 的 DSP 指令 | 2×16、4×8 打包加减/比较/最值；饱和仅半字、移位仅 `SH.H/SHA.H`、无 4×8 打包乘；有显式打包比较 |
| MAC/Q 格式 | 32×32→64 乘加 1 周期；`SMLAD` 双 16×16 1 周期；无 `n` 左移选项；无饱和 MAC | 同 M4 | `MUL.Q` 8 种形式（16×16→32 两种、16×32→32/64 四种、32×32→32/64 两种），`n=0/1` 左移；`MULR.Q` 仅 16×16→32 舍入；`MADD.Q/MADDS.Q` 多形式；`MADDR.Q/MADDRS.Q` 仅 16×16→32；有饱和 MAC |
| 循环与寻址 | 无零开销循环（约 3 周期开销）；无循环/位反转寻址，软件实现 | 同 M4；可双发 load | `LOOP` 除首末次外零周期（`LOOPU` 复用零开销硬件，周期待实测）；硬件循环寻址与位反转寻址；配置错触发 ALN/MEM trap |
| FPU/上下文 | 可选 FPv4-SP 单精度；独立 S0–S31；lazy stacking 保持 12 周期，关闭时约 29 周期；未使能触发 NOCP | 可选 FPv5，单精度或单+双精度；其余同 M4 | 架构可选，TC39x 全流水单精度；复用 D0–D15、随 CSA 保存，无 CPACR/lazy stacking；无 `FSQRT`（`QSEED.F` + Newton-Raphson），denormal 按 0；标志在 PSW[31:26] 与 ALU 共用（vol1 p.3-7 表 6 记载不一致，见 6.3/6.4）；FP 异常可触发 CAE（Class 4 TIN 4）；无 FPU 执行 FP 触发 UOPC（Class 2 TIN 2） |

**[对照]** 一句话理解两家 FPU：**M4 把 FPU 当带独立寄存器堆的协处理器**（要 CPACR、FPSCR、lazy stacking）；**TriCore 把浮点直接接到通用数据寄存器**（随 CSA 保存，没有独立 FP 栈帧，但 FP 与整数共享寄存器，FP 标志与 ALU 标志共用 PSW 位）。两边都只有单精度 FPU，都有 4 种 IEEE 舍入模式，也都有各自的特殊值/异常语义（详见 6.3 节）。

### 0.8 先记住这 8 句话

1. ADC 给的是“等间隔采样、量化后的整数序列”；DSP 的核心是反复做乘加（MAC）。
2. Q15 = 整数 / 32768：`0x4000` 是 0.5，`0xE000` 是 -0.25，`0x8000` 是 -1；范围 [-1, 1 - 2^-15)。
3. Q15 × Q15 得 Q2.30：`>>15` 回 Q15，`<<1` 变 Q31；多出的整数位是为了装 `(-1)×(-1)=+1`。
4. 回绕会让 `0x7FFF + 0x7FFF` 从接近 +2 变成 -0.00006（爆音/失控）；饱和钳在 `0x7FFF` 并置标志。
5. M4 的 `Q` 标志粘滞、要手动清；TriCore 的 `V/AV` 看本次、`SV/SAV` 看至今，`RSTV` 清。
6. SIMD 就是把 32 位寄存器当 2×16 或 4×8 用；M4 与 TriCore 宽度同级，但饱和、打包乘法、比较指令各有缺口。
7. 点积周期：M3 未展开 10~18 周期/元素（不确定），M4 7 周期（确定）；展开 4 次后 M3 7.75~11.75、M4 4.75。实时看最坏情况。
8. M4 是“独立 FP 寄存器 + 可选协处理器 + lazy stacking”；TriCore 是“复用 D 寄存器 + CSA 上下文 + PSW 共用标志 + CAE/UOPC”。两者都只有单精度 FPU，都有 4 种 IEEE 舍入模式。

**接下来怎么读**：想理解“为什么需要这些指令”读第 1 节；想知道 M4 新增了什么读第 2、4 节；想看硬件实现读第 3 节；软件与优化读第 5 节；AURIX TC3xx 对照读第 6 节；市场与趋势读第 7、8 节。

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

**[原书]** 两个 N-bit 分数相乘得 2N-bit 结果；M4 的小数乘法省略了左移 1 位，结果落在 `[-1/2, 1/2)`，软件需要记住这个缩放并在算法里补回来（Yiu Ch21.4.2，行 15784）。**[解读]** Yiu 原文写 `[-1/2, 1/2)`，但按 `SMMUL` 实际边界 `(-1) × (-1)` 得 +0.5，应为 `[-0.5, +0.5]`（见 0.2）。这是定点 DSP 最容易错的地方，也是验证的重点。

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
- **追加章节复核（零基础铺垫，2026-12-15）**：独立只读 agent 核查新增 `## 零基础铺垫`，回传 15 条（错误 0、失准 7、存疑 8）。已修复：
  - WCET 表述改为“M3 耗时随数据在 3~7 周期波动，WCET 按最坏 7 周期计”；200 抽头估算注明基于 32-bit 点积模型的上界、Q15 FIR 用双 MAC 更快。
  - 平台表 lazy stacking 改为“保持 12 周期，关闭时约 29 周期”；SMMUL 区间统一为 `[-0.5, +0.5]` 并在 5.2 节注明 Yiu 原文半开区间与 `(-1)×(-1)` 边界。
  - TriCore `8000H×8000H` 补“仅适用于 16×16 乘法，16×32 与 32×32 不做此饱和”，并把 AV/SAV 与 V/SV 的关系改为“手册语义需实测确认”而非直接断言矛盾。
  - 修正 `SEL` 为按 `GE[3:0]` 逐字节选择（16-bit lane 由 2 个 GE 位决定）；TriCore 打包列表移除“移位”并补 Ch2.5 比较出处；补 `[对照]` 标签图例。
  - 修正引用：循环寻址与零开销循环分别引 vol1 Ch2.5.5 / vol2 Ch2.9.3；DTMF 系数出处改 Ch22.5.5 行 17388~17389；DF1 补“增益不超过 1.0”；中断延迟补“零等待内存、取向量与压栈可并行、含取指”；DTMF 202 点注明 201 点已够、因 CMSIS 要求偶数长度取整。
  - 来源标签拆分：SMMUL 饱和/bug、音频听感与电机后果、Biquad 系数超 Q15 范围分析等按 [原书]/[解读] 分开。
- **遗留（零基础铺垫）**：无新增未核实项；TriCore `8000H×8000H` 的 AV/SAV 实际行为仍待实测/勘误。

## 标签

`#ARM` `#Cortex-M3` `#Cortex-M4` `#DSP` `#SIMD` `#FPU` `#CMSIS-DSP` `#MAC` `#Yiu`

## Agent 整理记录

- 2026-12-14：按用户要求建立 M3/M4 Yiu 学习路线，并先完成 DSP/SIMD/FPU 笔记；依据 Yiu 第 3 版 Ch5.7/Ch13/Ch21/Ch22、Arm Cortex-M 对比表与市场报告；完成独立 agent 复核并修复（见校验记录）。
- 2026-12-15：应用户要求增加第 6 节 AURIX TC3xx（TriCore TC1.6.2P）DSP/SIMD/FPU 对照；依据本地 Infineon TC39x Target DS 与 TriCore Architecture vol1/vol2；完成独立 agent 复核并修复 13 条（见校验记录）。
- 2026-12-15：新增「零基础铺垫」章节（0.1~0.8），把采样/Q 格式/MAC/饱和/SIMD/常见算法/平台速览按 DSP 初学者顺序讲一遍；完成独立 agent 复核并修复 15 条（见校验记录）。
