# TC3xx 电源域 / 复位域 / 时钟域 架构图

## 核心问题

TC3xx 的电源域、复位域、时钟域各自边界在哪？三者之间到底是谁决定谁？哪些"看起来合理"的说法其实是错的？

## 结论

1. **电源域**：`VEXT → EVR33 → VDDP3/VDDFL3`（3.3 V，Flash）；`VEXT → EVRC → VDD`（1.25 V，内核）；PAD 由 **VEXT**（及 VFLEX/VEBU）供电，不是 VDDP3；`VDDM/VAREFx` 为独立模拟域；`VEVRSB` 为常电待机域。拓扑由 `HWCFG[2:1]` 在上电 ramp-up 时锁存，运行中不可切换；VDDP3 目标值可由 `EVRTRIM` 设定/微调，默认 SSW 写入。
2. **复位域**：POR **生成** Debug 与 System；System **生成** Application；Module Reset 独立，不在包含链上。冷 POR 与热 POR 的差别不在"多复位了哪些类型"，而在 **RAM 是否保留**（DSPR/PSPR/LMU）、**Cache 是否有效**（热/冷都 invalidated，冷为 uninitialized）、**EVR/PMS 是否被复位**（仅冷）。
3. **时钟域**：全片只有**两个 PLL**——System PLL（`fPLL0`）与 Peripheral PLL（输出 `fPLL1/fPLL2`）。CCU 接收 `fPLL0`、`fPLL1/2`、`fBACK`、`fOSC0`，分频后送到"系统与计算块"和"应用块"。**`fBACK` 无独立使能/关闭位，可经 `CCUCON0.CLKSEL=00B` 或 `SYSPLLCON0.INSEL=00B` 选为源，且不受任何复位影响**。
4. **跨域关系**：电源监控（STBYR/SWD/EVRC/EVR33）产生冷 POR；System/POR 会复位 PLL 与 CCU 配置，Application Reset 不影响时钟源；RCU 内部完成复位检测与同步（Figure 66）。Table 243 将 XTAL 与 PLL 合并标 X，而 Ch10.3.1.4 称非上电复位不影响 OSC，二者存在表述张力（见待补充 7）。
5. **三条常见错误说法**（本文档据此纠偏）：
   - ❌ "复位释放后时钟才启动"——`fBACK` 常驻，PLL 也可在复位释放前运行；复位影响的是**时钟配置**，不是"有没有时钟"。
   - ❌ "冷 POR 包含热 POR，所以冷 POR 复位更多类型"——两者都生成 Debug+System+Application；差别在 RAM/cache 与 EVR/PMS（Table 243）。
   - ❌ "VDDP3 跌到 2.6 V 硬件会自动切 CFLASH"——Cranking 必须由软件写 `DMU_HF_CCONTROL.CRANKING=11B`（见 Flash 笔记）。

## 背景

电源、复位、时钟是"芯片能不能起来"的三条根，但手册把它们分散在 Ch9（RCU）、Ch10（Clocking）、Ch11（PMS）。单独看每一章都能懂，合起来却容易把因果关系搞反：例如把"复位会清 CCU 配置"说成"复位释放后才有时钟"，或把 Cranking 当成硬件自动行为。

这组图的用途是建立**边界感**：先看清域边界与依赖方向，再回各章查细节。图中每一条跨域箭头都能落到手册章节；画不出的地方留"待补充"，不靠"看起来合理"补线。

## 关键机制

### 1 电源域

- 五种供电方案（Table 283 a/d/e/h；e 含 3.3 V 单源与 5 V+3.3 V 外部两个变体）：5 V 单源（EVR33+EVRC）、5 V+外部 1.25 V（EVR33 工作、EVRC 关）、3.3 V 单源（EVR33 关、EVRC 工作）、5 V+外部 3.3 V、全外部（两个 EVR 都关）。
- VDDP3 供 Flash；PAD 由 VEXT（及 VFLEX/VEBU）供电。
- 监控分两级：一次 VEXT/VDDP3/VDD 欠压 → 冷 PORST；二次 VEXT/VDDP3/VDD/VEVRSB/VDDM/VDDPD 阈值可编程 → 中断/SMU。二次监控**不改变**复位类型。
- 与 Flash 的耦合：VDDP3 低至 2.6 V（cranking 档）时 `tPF(max)` 从 30 ns 变 60 ns（Table 3-70），必须由软件进入 Cranking 模式并改用 `CFLASH/CECC`。

### 2 复位域

- **生成关系**（不是集合包含）：
  - POR（冷/热）→ Debug Reset + System Reset
  - System Reset → Application Reset
  - Module Reset 独立，仅作用于模块自身
- **触发映射**（Table 242/244）：
  - 冷 POR（特定、不可配）：STBYR、SWD、EVRC、EVR33
  - PORST：热 POR，或延长冷 POR
  - 可配置（RSTCON）：ESR0/ESR1、SMU（含 WDT 超时）、STMx、软件
  - 特定：CB0→System、CB1→Debug、CB3→Application
  - JTAG/OCDS：Table 242/244 未给类型；JTAG 复位域由 TRST 单独控制，具体按 OCDS 章（❓未验证）
- **影响矩阵**（Table 243）：
  - Application Reset 不影响 Flash/JTAG/OCDS/MCDS/fBACK/OSC-PLL/EVR
  - System/POR 会复位 XTAL/PLL 与 Flash
  - 只有 Cold POR 复位 EVR/PMS，并使 CAN/DSPR/PSPR/LMU/Cache 内容不可信
- **Warm vs Cold**：热复位在系统已运行、供电稳定时触发，DSPR/PSPR/LMU 内容可靠；Cache 仍被 invalidate。冷复位在首次上电或掉电时触发，RAM/cache 均为 uninitialized，内容不可信。
- **Debug Reset 例外**：常规下 Debug Reset 只由专用触发源请求，不能经 RSTCON 选择；但 OCDS disabled 时，每次 Application Reset 也会 assert DebugReset（p.9-8）。

### 3 时钟域

- **源**：OSC（晶体或外部时钟）输出 `fOSC0`；POR（冷/热）后 OSC 默认关闭，需 SSW/启动代码配置；Application/Debug Reset 不影响 OSC（System Reset 与 Table 243 的表述张力见待补充 7）。`fBACK` 无独立使能/关闭位，仅可选择为源，精度低于晶体。
- **PLL**：System PLL（P/N/K2 分频、DCO 失锁检测、OSC WDT）与 Peripheral PLL（输出 `fPLL1/fPLL2`）。任一 PLL 失锁会**同时**切到 `fBACK`。
- **CCU**：`CCUCON0…11`，配置寄存器带安全触发器（Safety Flip-Flops）；建议只由一个 CPU 配置。
- **两个功能块**：
  - 系统与计算块：CPU/DMA、总线、时钟/复位/电源、中断、定时器、Ethernet/SENT/PSI5、调试
  - 应用块：ADC、抖动敏感接口（ERAY/HSCT/QSPI/MSC/ASCLIN/MCAN/I2C/EBU）；`fADAS` 供 SPU/RIF，不属该块成员
- **约束**（Table 280 + CCUCON0 + Ch10.5.1.1）：`fSRI:fSPB=1:n`（推荐 2/3）；`fSRI:fFSI=1:n`（n≤3）；`fFSI2=fSRI`（CCUCON0.FSI2DIV 仅 01B，p.10-32）；`fSRI:fBBB=1:n`（n≤2，且 fBBB≥fSPB 见 p.10-26）；`fADAS:fSRI=1:n`（n≤2）。

### 4 跨域关系

```text
电源 ──(监控触发冷 POR)──▶ 复位 ──(System/POR 复位 PLL/CCU)──▶ 时钟
  ▲                                                                    │
  └──────────────(CCU/复位配置受电源域与复位域约束)───────────────────┘
```

- 电源决定"能不能复位、复位阈值"；复位决定"时钟配置是否重来"；时钟决定"复位同步与各模块节拍"。
- `fBACK` 是跨域枢纽：不受任何复位影响，PLL 失锁与低功耗场景都靠它兜底。

## 图清单

| 图 | 文件 | 内容 | 格式理由 |
|---|---|---|---|
| 图 0 | [TC3xx_Domain_00_Overview.svg](../../99_Attachments_附件/AURIX_TC3xx/Domain_Diagrams/TC3xx_Domain_00_Overview.svg) | 三域总览与跨域规则 | SVG：矢量、可缩放、文本可检索 |
| 图 1 | [TC3xx_Domain_01_Power.svg](../../99_Attachments_附件/AURIX_TC3xx/Domain_Diagrams/TC3xx_Domain_01_Power.svg) | 供电路径、拓扑、监控 | SVG：线条与标注需精确排版 |
| 图 2 | [TC3xx_Domain_02_Reset.svg](../../99_Attachments_附件/AURIX_TC3xx/Domain_Diagrams/TC3xx_Domain_02_Reset.svg) | 复位生成关系 + 触发映射 | SVG：层级图 + 表格混排 |
| 图 2b | [TC3xx_Domain_02b_Reset_Impact.svg](../../99_Attachments_附件/AURIX_TC3xx/Domain_Diagrams/TC3xx_Domain_02b_Reset_Impact.svg) | Table 243 影响矩阵 | SVG：矩阵对齐要求高 |
| 图 3 | [TC3xx_Domain_03_Clock.svg](../../99_Attachments_附件/AURIX_TC3xx/Domain_Diagrams/TC3xx_Domain_03_Clock.svg) | 时钟源、PLL、CCU、两个功能块 | SVG：拓扑与汇流关系 |

PNG 预览（同名 `.png`）用于不支持 SVG 的场合。源生成脚本在 `D:\Share\TC3xx_域图\gen_domains.py`，不纳入仓库；需要改图时改脚本后重新渲染，避免手改 SVG 与图注脱节。

## 应用场景

1. **硅前验证**：用三域交叉场景设计用例——低压 + 冷/热复位 + 切频 + Cranking，检查复位源、时钟配置与 Flash 等待周期是否一致。
2. **硅后 bring-up**：先测电源轨与监控，再验复位源与复位类型，最后测时钟与 CCU 分频；顺序反了会把电源问题误判成时钟问题。
3. **硬件设计检查**：核对 `HWCFG[2:1]` 接法、EVR33/EVRC 外部元件、PORST/ESR0/ESR1 上拉与滤波、VDDM 去耦，以及 PAD 供电是否来自 VEXT/VFLEX/VEBU（不是 VDDP3）。
4. **软件启动代码**：按 Table 243 判断 RAM 是否需重建、Cache 是否已 invalidate；按"先改 Flash 等待周期、再改时钟"的顺序切频；低功耗退出后重配时钟与等待周期；不要用 `EVRTRIM` 做运行中动态调压。
5. **验证框架衔接**：这三张图是横向"系统"域（电源/复位/时钟）的边界事实，可直接作为 SR 的输入；对应 TR/TP 见 [VF_00_架构总览.md](../../06_Verification_验证体系/00_Framework/VF_00_架构总览.md)。

## 关联笔记

- [HW_Mem_Flash_TC3xx_Wait_Cycle_Mechanism.md](../02_Memory/02_Flash/HW_Mem_Flash_TC3xx_Wait_Cycle_Mechanism.md) —— Cranking、VDDP3 与 Flash 等待周期的耦合
- [HW_Sys_Power_TC3xx_VDDP3_Supply_Network.md](02_Power/HW_Sys_Power_TC3xx_VDDP3_Supply_Network.md) —— VDDP3 专题
- [HW_Mem_Flash_TC3xx_Wait_Cycle_Mechanism_自测.md](../02_Memory/02_Flash/HW_Mem_Flash_TC3xx_Wait_Cycle_Mechanism_自测.md) —— Q10 启停工况诊断
- [VF_00_架构总览.md](../../06_Verification_验证体系/00_Framework/VF_00_架构总览.md) —— 验证框架横向/纵向划分

## 待补充问题

1. **上电时序**：VEXT/VDDP3/VDD 的 ramp 顺序、PORST 释放条件与时序参数未画；Ch11.2.1 有文字描述，需补时序图。
2. **二次监控寄存器**：具体位域、默认阈值与可编程范围未落图，待按 Ch11 寄存器表补。
3. **RCU 复位同步时钟源**：Figure 66 只标"Reset detection and synchronization"，未明示使用哪个时钟；图中未画箭头，避免臆测。
4. **PLL 输出上限的型号差异**：图只画结构，`fPLL1/fPLL2` 的具体上限按型号数据手册核对。
5. **待机/低功耗交互**：STBYR、SCR、WUT 与复位域、时钟域的完整交互未展开。
6. **JTAG 复位域**：由 TRST 单独控制，图中只标注，未展开 OCDS 细节；JTAG/OCDS 触发的复位类型未在 Table 242/244 给出。
7. **OSC 本体是否随 System Reset 复位**：Table 243 把 "XTAL Oscillator, PLLs" 合并标 `X`；Ch10.3.1.4（p.10-9）称 "During and after any other reset the oscillator is not affected"。两处存在表述张力，需按具体型号/章节进一步确认。
8. **EVRTRIM 的默认值与锁状态**：`SLCK/LCK` 默认状态、SSW 从 CFS 写入的目标值、应用修改后的影响面，需按型号核对。

## 校验记录

| 日期 | 对象 | 方式 | 结论 |
|---|---|---|---|
| 2026-12-08 | 本文与 5 张图 | 自查 + 原文逐条核对 | 修正初稿 4 处：PLL 数量 3→2；Debug Reset 不在包含链上；fBACK 应直接进 CCU；矩阵 SRAM 行改为 Table 243 原始分类（CAN/DSPR/PSPR/LMU/Cache 分开）。 |
| 2026-12-08 | 本文与 5 张图 | 独立 agent 复核 | 18 条（错 3 / 失准 11 / 存疑 4）。已逐条核实并修正：VDDP3 有 `EVRTRIM` 而非"不能调压"；PAD 由 VEXT 供电而非 VDDP3；冷/热 Cache 表述；供电方案 3→5；Table 280 引用拆分；PLL 输入补 SYSCLK；图 3 的依据页号；矩阵 DSPR/PSPR/LMU 拆行；Debug Reset 的 OCDS 例外；JTAG 类型标 ❓；SPU/RIF 归块删除。OSC 复位表述冲突保留为待补充 7。 |

## 标签

`#AURIX` `#TC3xx` `#电源域` `#复位域` `#时钟域` `#架构图` `#SVG` `#系统`

## Agent 整理记录

- 2026-12-08：建立。依据 [TC3xx UM part1] Ch9.1.2（p.9-3～9-5）、Table 242（p.9-4）、Table 243（p.9-5/9-6）、Table 244（p.9-8）、Figure 66（p.9-7）、Ch10.3.1.4（p.10-9）、Ch10.3.2（p.10-10）、Ch10.4（p.10-10～10-13）、Ch10.5（p.10-24～10-29）、Table 279/280、Ch11.1（p.11-2）、Ch11.2.1 / Table 283（p.11-3/11-4）；[TC39xB DS] Table 3-3。
- 2026-12-08：初稿四张 SVG 经 headless Chrome 渲染检查，修复标注遮挡与错误箭头；后拆出 2b 影响矩阵。
- 2026-12-08：按独立复核 18 条修正；新增 VDDP3 的 `EVRTRIM` 与 PAD 供电归属修正，5 张图同步重渲染。
