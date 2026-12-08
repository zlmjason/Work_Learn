# ASCLIN（UART / LIN）采样策略：过采样、采样点与三取二

## 核心问题

ASCLIN 接收一个 bit 时到底采几个点？“过采样 16x、踩点、三次”分别对应哪个寄存器？LIN 模式下是否另有一套采样？

## 结论

1. **过采样**：每个 bit 被分成 **4–16 个 tick**，由 `BITCON.OVERSAMPLING` 配置；字段值是 **tick 数 − 1**（16x 写 `0xF`，8x 写 `0x7`；1–3 tick 非法）。
2. **采样点**：位置由 `BITCON.SAMPLEPOINT` 指定。`BITCON.SM = 1` 时取**连续 3 个 tick** 做“三取二”多数表决；`SM = 0` 时只取 **1 个 tick**。
3. **寄存器填的是三取样中的最后一个**：取样 7/8/9 时 `SAMPLEPOINT = 9`，中心是 8。手册称“relevant sample position 8”，不要把 8 写进寄存器。
4. **标准配置**：16x、3 samples、7/8/9（`SAMPLEPOINT=9`）；另一个常见配置是 8x、3 samples、3/4/5（`SAMPLEPOINT=5`）。
5. **采样点默认在 bit 中间**；开漏 LIN 的上升沿慢、下降沿快，导致“0”变长、“1”变短，可把采样点右移到“1”的中心（Figure 437）。
6. **LIN 模式沿用同一套 bit timing**：`FRAMECON.MODE=11B`，break/sync/checksum/超时由 LIN 硬件处理；手册没有给 LIN 专用的采样寄存器。
7. **`IOCR.DEPTH` 不是三取二**：它是另一条输入数字毛刺滤波器（增减计数器），会引入信号延迟。

## 背景

UART/LIN 是异步通信，接收端没有随路时钟，只能在本地过采样时钟上找 bit 中心。三取二是为了在采样点附近抑制窄毛刺；采样点可配是为了适配不同时钟精度，以及开漏半双工带来的边沿不对称。

TC3xx 的 LIN 由 **ASCLIN** 模块实现（另有旧 SCR-UART 也带 LIN 支持）。两者采样能力不同，容易把“16x、三次”记混，所以本文把 ASCLIN 的寄存器语义写清楚，并附交互波形。

## 关键机制

### 1 时钟链：从一个 bit 到 N 个 tick

```text
fA → PRESCALER → 分数分频（NUMERATOR/DENOMINATOR）→ 过采样分频 → fSHIFT（位速率）
```

```text
fPD    = fA / (PRESCALER + 1)
fOVS   = fPD × NUMERATOR / DENOMINATOR
fSHIFT = fOVS / (OVERSAMPLING + 1)
```

依据：Ch36.3.3.1（p.36-24）。

### 2 采样点与三取二

| `BITCON.SM` | 每 bit 取样 | 实际取样 tick | `SAMPLEPOINT` 写什么 |
|---|---|---|---|
| `0B` | 1 | `SP` | 单点位置本身 |
| `1B` | 3 | `SP−2`、`SP−1`、`SP` | 最后一个位置（如 7/8/9 → 9） |

典型配置（Figure 436，p.36-26）：

| 过采样 | 取样数 | 取样 tick | 中心/相关位置 | `SAMPLEPOINT` |
|---|---|---|---|---|
| 16x | 3 | 7 / 8 / 9 | 8 | **9** |
| 8x | 3 | 3 / 4 / 5 | 4 | **5** |
| 16x | 1 | 12 | 12 | **12** |
| 8x | 1 | 4 | 4 | **4** |

约束：`SAMPLEPOINT` 必须小于 `OVERSAMPLING` 字段值（即不能落在最后一个 tick 上）；三取样还要保证 `SP−2 ≥ 0`（由 7/8/9→9 示例推导，手册未明文写下界）。

### 3 LIN 模式

- `FRAMECON.MODE = 11B` 选择 LIN；`FRAMECON.STOP = 1`（LIN 标准 1 位停止位）；LIN 字节不使用 parity。
- LIN 硬件负责 break 产生/检测、sync 字段（`0x55`）、checksum、header/frame/response 超时。
- 采样仍由 `BITCON` 的过采样/采样点/三取二控制；手册没有单独的 LIN 采样配置。
- 初始化顺序：先 `FRAMECON.MODE = INIT`，再配 `PEN=0`、`STOP=1`，最后切 `MODE=LIN`（Ch36.3.7.2/36.3.7.3, p.36-35/38）。
- 依据：Ch36.3.7（p.36-29）、FRAMECON.MODE/STOP/PEN（p.36-67）。

### 4 开漏边沿不对称：采样点为什么可以右移

这里的“采样点”指采样窗口的中心；寄存器值见 §2。

开漏 LIN 的总线波形：上升沿靠上拉电阻，慢；下降沿由驱动器拉低，快。结果是“0”被拉长、“1”被压短。

| 位置 | 名义 bit（1） | 实际总线（1） |
|---|---|---|
| 起点（0→1） | t = 0 | t = t_r（慢升，晚到） |
| 终点（1→0） | t = T | t = T（快降，准点） |
| 高电平宽度 | T | T − t_r（变短） |
| 高电平中心 | T/2 | T/2 + t_r/2（右移） |

“0” bit 相反：低电平宽度 T + t_r，中心同样右移 t_r/2。所以眼睛中心整体右移，而不是只有“1”变窄。

手册建议：

- 默认把采样点放在 bit 中间（时钟不准时余量最大）；
- 若振荡器很准、但边沿很不对称，可把采样点移到 bit 后半段，对准较短的“1”的中心；
- 右移的硬上限是 `SAMPLEPOINT < OVERSAMPLING`（BITCON, p.36-65），不能落在最后一个 tick；工程上还要留出对下一个下降沿的余量。

依据：Ch36.3.3.2（p.36-27）、Figure 437；边界约束见 BITCON（p.36-65）。

### 5 与旧 SCR-UART 的区别

| 项目 | ASCLIN（UART / LIN） | 旧 SCR-UART（第 49 章） |
|---|---|---|
| 过采样 | 4–16x 可配 | 异步模式 1/2/3 固定 16x；模式 0 为 fPCLK/2 |
| 每 bit 取样 | 1 或 3（多数表决） | 手册只对“起始位”写了 2/3 判决 |
| 采样点 | `SAMPLEPOINT` 可配 | 未见可配置采样点描述 |
| LIN | 硬件 break/sync/checksum/超时 | 49.14.6 有 LIN 支持描述 |

依据：Ch49.14.2.2（p.49-261）。

## 交互波形（HTML）

[ASCLIN_Sampling_Waveforms.html](../../../../99_Attachments_附件/AURIX_TC3xx/LIN_Sampling/ASCLIN_Sampling_Waveforms.html)

- 可切换 16x/8x、1/3 samples、拖动 `SAMPLEPOINT`、注入 1-tick 毛刺；
- 实时显示取样 tick、三取二结果、解码字节与是否出错；
- 含三张典型配置小图和开漏边沿不对称示意；
- 另含 §8 SPI 的电气/IO 对照（setup/hold、A/B/C）、§9 UART/LIN 实际电路（典型接法）与 §10 实际波形（过冲/振铃、反射、串扰/地弹、开漏 RC）。

格式选择理由：采样点/取样数/毛刺位置需要联动切换，静态 md 图无法表达；用自包含 HTML + 原生 JS，无外部依赖。

## 应用场景

1. **初始化**：16x、3 samples、`SAMPLEPOINT=9` 是稳妥起点；改波特率后重新核对 `OVERSAMPLING` 与 `SAMPLEPOINT`。
2. **噪声/长线**：保持 3 samples；低过采样（8x）tick 更粗，采样点分辨率下降，抗噪余量更小。
3. **开漏 LIN**：用示波器看上升沿，把中心从 8 逐步右移到 10/11（`SAMPLEPOINT` 9→11/12），比较误码率；边界受 `SAMPLEPOINT < OVERSAMPLING` 约束。
4. **验证**：在采样 tick 附近注入 1-tick 毛刺——三取样应纠正；切单点且毛刺落在 `SAMPLEPOINT` 时应出错。这是验证采样逻辑的最小对照实验。
5. **与旧 UART 区分**：若看到“2/3 判决”的描述，先确认是不是 SCR-UART 的起始位检测，而不是 ASCLIN 的每 bit 三取二。

## 关联笔记

- [HW_Periph_Comm_LIN_INDEX.md](HW_Periph_Comm_LIN_INDEX.md) —— LIN 模块索引
- [HW_Periph_Comm_QSPI_INDEX.md](../01_SPI/HW_Periph_Comm_QSPI_INDEX.md) —— 同为串行通讯的采样/时序对照
- [HW_Periph_Comm_Physical_Layer_IO_Circuits.md](../HW_Periph_Comm_Physical_Layer_IO_Circuits.md) —— 跨接口实际电路与实际波形总览
- [HW_Mem_Flash_TC3xx_Wait_Cycle_Mechanism.md](../../../02_Memory/02_Flash/HW_Mem_Flash_TC3xx_Wait_Cycle_Mechanism.md) —— “物理时间 vs 时钟周期”的另一类时序问题

## 待补充问题

1. **LIN 规范推荐的采样点/容差**：手册只给可配置范围和典型配置，未给 LIN 一致性测试的推荐值；需查 LIN 2.x 规范。
2. **自动波特率检测与采样点的交互**：Ch36.3.8 的 auto-baud 是否受 `SAMPLEPOINT` 影响，未展开。
3. **碰撞检测对采样点/回环延迟的依赖**：Ch36.3.9 只提到 collision detection，未给采样点约束。
4. **旧 UART 的完整采样描述**：Ch49.14.2.2 只明确起始位 2/3 判决，数据位采样点未给可配置描述。
5. **ARM / NXP 对照**：M7 与 S32 的 UART/LIN 过采样与三取二实现待补。

## 校验记录

| 日期 | 方式 | 结论 |
|---|---|---|
| 2026-12-09 | 自查 + 原文核对 | 核对 Ch36.3.3.1/36.3.3.2（p.36-24/25）、Figure 436（p.36-26）、Figure 437（p.36-27）、BITCON（p.36-65）、FRAMECON（p.36-66/67）、Ch36.3.7（p.36-29）、Ch36.3.12（p.36-48）、Ch49.14.2.2（p.49-261）。 |
| 2026-12-09 | 交互逻辑自测 | headless Chrome 跑 5 组：16x/3→0xA5；8x/3→0xA5；16x/1 SP=8→0xA7；16x/1 SP=9→0xA5；8x/1 SP=4→0xA7。毛刺命中单点采样时出错，三取二纠正，符合预期。 |
| 2026-12-09 | 独立 agent 复核 | 10 条（错 1 / 失准 6 / 存疑 3）已逐条处理：HTML 开漏波形反相；中心 8 与 `SAMPLEPOINT=9` 的措辞；边界约束改引 BITCON；补 `PEN=0` 与 INIT→LIN 顺序；FRAMECON 页码改 p.36-66/67；毛刺说明限定默认配置；切过采样时按 1/3 samples 选典型值；`SP−2≥0` 标为推导；旧 UART 限定异步模式 1/2/3。 |
| 2026-12-09 | HTML §8–§10 新增 | 自查 | SPI 电气/IO、UART/LIN 实际电路与实际波形均为工程实践/示意（🟡）；上拉/终端值按典型应用标注，波形非实测，未逐条对照 LIN 规范/收发器手册。 |

## 标签

`#AURIX` `#TC3xx` `#ASCLIN` `#LIN` `#UART` `#采样` `#过采样` `#三取二` `#波形`

## Agent 整理记录

- 2026-12-09：建立。依据 [TC3xx UM part2] Ch36.3.3（p.36-24/25）、Figure 436/437、BITCON/FRAMECON、Ch36.3.7、Ch36.3.12；旧 UART 对照 Ch49.14.2.2。交互 HTML 与笔记同批产出。
- 2026-12-09：按独立复核 10 条修正；重画 HTML 开漏波形（原图总线与 TX 反相），补“名义 vs 实际”对照表与 INIT→LIN 顺序。
- 2026-12-09：HTML 增 §8 SPI 电气/IO 对照（setup/hold、A/B/C）、§9 UART/LIN 实际电路、§10 实际波形（过冲/振铃、反射、串扰/地弹）；QSPI Atlas 第 02 章加电气/IO 展开块，双向互链。
