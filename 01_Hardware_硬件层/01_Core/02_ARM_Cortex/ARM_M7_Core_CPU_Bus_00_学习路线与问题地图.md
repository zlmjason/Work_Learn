# Cortex-M7 CPU 与总线架构：目的驱动型学习路线

> 按 `purpose-driven-book-study` 技能建立（B 类"书籍系统学习"线）。
> 素材是**四份一手规范**（M7 TRM、M7 DGUG、ARMv7-M ARM、AMBA AXI4），不是一本教科书。引用格式 `[简称] Ch.X.Y`。

一句话主线：**一条 load/store 走哪条路、被什么属性管、在总线上变成什么事务**——M7 上的"慢""丢""乱"三类现象，全部挂在这条线上。

## 核心问题

这条线要回答三个问题，顺序不能反：

1. **同一次访存，为什么延迟和确定性差一个数量级？**
   TCM、Cache、非缓存 AXI、AHB 外设四条路的物理差异是什么？谁可预测、谁只是吞吐高？
2. **数据什么时候只在 Cache 里？**
   linefill、write-back、store buffer、speculative read 各自制造什么可见性窗口？DMA 与 CPU 共享缓冲区时，谁负责 clean/invalidate，什么时候必须 bypass？
3. **一次读写在总线上到底长什么样？**
   五通道握手、burst、ID、outstanding、response 各自约束什么？多主竞争时谁先走、带宽怎么预算？

**为什么现在学**：A 类（QSPI / RAM）的 ARM 列全空，C 类 FreeRTOS 的 M7 侧缺总线与 Cache 视角。这三块空白的根因是同一个——没建立"核内路径 + 总线事务"的统一模型。

**不解决的问题**：AXI5/CHI 等新一代一致性互连、ACE 多核一致性（S08 暂缓）、Trace 与 CoreSight 深入（另有 Debug 线）、FPU/DSP 指令级细节、SoC 物理实现（时序收敛/后端）。

## 结论

1. **主干用 TRM，不用二手教材。** Yiu 的《Definitive Guide》讲 M3/M4，**没有 Cache 章**（全书 "cache" 仅 34 次，M3/M4 本就没有 L1 Cache），只能做概念铺垫；M7 的 Cache/写缓冲/TCM 行为必须以 TRM 为准。
2. **顺序必须是 路径 → 属性 → 缓存 → AXI → 实现 → 互连。** 先读 AXI 协议会学成"握手背得很熟，但不知道自己代码里哪次访问变成了 burst"。
3. **总线协议用 IHI0022E（AXI3/AXI4/AXI4-Lite + ACE），不能用 IHI0022L。** L 版 Issue J 起已删除 AXI3/AXI4/ACE 内容、改为 AXI5 线，且把 Master/Slave 改称 Manager/Subordinate——拿它读 M7 的 AXIM 会得到术语与特性都对不上的结论。
4. **最小可用集合是 S01–S03 + S05**：能定位"慢/丢/乱"到具体一级、能写对 Cache 维护序列、能解释 BusFault 来源。S04 是 S05 的支撑，S06 是带宽预算的延伸。
5. **这条线的最终产出不是"读懂 AXI"，是一张定位表**：现象 → 疑点层级 → 用哪个寄存器/哪条实验证伪。

## 背景

`99_Attachments_附件` 里 M7 相关材料 2025-09 就入库了，但一直只有零散笔记（异常模型、FAULTMASK、流水线对照），没有成体系的学习路线。WORKBENCH 的 B 类行登记为"资料已入库、路线文档未建"——本文档补的就是这一行。

材料都是 MinerU 解析产物（`full.md` + `images/`），与 PDF 原件同目录存放；**引用页码时以 PDF 手册页码为准，`full.md` 行号只用于定位**。

## 关键机制

### 1. 素材清单与分级

| 简称 | 文件 | 角色 | 证据等级 | 读法 |
|---|---|---|---|---|
| **[CM7-TRM]** | `Processor_Architecture_处理器架构/Cortex-M7_TRM_DDI0489F/`（DDI0489F，r1p2） | 核内实现与接口：组件块、存储器系统、AXIM/AHB/TCM、Cache、MPU | 一手厂商规范；大量"实现定义/可选" | **精读** Ch1、2、5、6；支撑 Ch3、7、14 |
| **[CM7-DGUG]** | `.../Cortex-M7_DGUG_DUI0646C/`（DUI0646C） | 软件视角：内存模型、异常模型、SCB、Cache 维护操作 | 一手 Arm 文档，但**面向"某颗实现"生成**，实现定义项随芯片变 | **精读** 2.2、2.4、4.8；支撑 4.3、4.6 |
| **[ARMv7-M]** | `.../ARMv7-M_Architecture_Reference_Manual_DDI0403E/`（DDI0403E） | 架构语义权威：内存类型与属性、访存顺序、屏障、独占访问、Cache 抽象 | 一手架构规范（规范性语言） | **精读** A3.4、A3.5、A3.7、A3.8、B2.2 |
| **[AXI4]** | `Bus_Architecture_总线架构/AMBA_AXI_ACE_Protocol_IHI0022E/`（IHI0022E） | 总线协议：五通道、握手、burst、ID 与顺序、response、QoS | 一手协议规范 | **精读** A1–A5；支撑 A6、A8.1、B1；暂缓 A7、A9、Part C |
| **[AXI5-L]** | `Bus_Architecture_总线架构/AMBA_AXI_Protocol_IHI0022L/`（IHI0022L） | AXI5 线规范 | 一手协议规范，**与 M7 不匹配** | **暂缓**，仅作版本对照 |
| **[Yiu]** | `.../Definitive_Guide_ARM_Cortex-M3_M4_Yiu/`（3rd ed.） | 概念铺垫：M3/M4 的存储器映射、总线接口、异常 | 二手教材，无 Cache 章 | **支撑读**（按需翻，不作结论依据） |
| 已有笔记 | 见「关联笔记」 | 复用与校验对象 | 二级整理 | 按阶段核对，不重复造 |

**版本边界（已核实）**：

- M7 实现 ARMv7E-M；AXIM 接口符合 **AMBA 4 AXI**；AHBP 是 **AMBA 3 AHB-Lite** 的变体——`[CM7-TRM] Ch1.4.1–1.4.2（p.1-13）`
- AXIM 是**单一 64 位宽接口**，承载取指、Cache linefill/eviction、非缓存 Normal、Device/SO 访问——`[CM7-TRM] Ch5.5（p.5-8）`
- `[AXI5-L]` Issue J（2023-03）起删除 AXI3/AXI4/AXI4-Lite/ACE 内容，新增 AXI5 系列——`[AXI5-L] Release Information`

### 2. 依赖链

```text
S01 访存路径        哪里有存储、一次访问走哪条线
   ↓
S02 属性与保护      Normal / Device / SO + MPU：能不能缓存、能不能合并、能不能重排
   ↓
S03 缓存与写缓冲    数据何时可见 ──→ DMA 一致性（QSPI / RAM 的 ARM 列直接受益）
   ↓
S04 AXI4 事务       总线上一次读写长什么样（五通道 / burst / ID / response）
   ↓
S05 M7 的 AXIM      实现约束：属性信号、ID、burst 生成、错误 → BusFault
   ↓
S06 互连与预算      多主仲裁、QoS、带宽延迟预算
   ├── S07（按需）AHB-Lite 与外设访问
   └── S08（暂缓）ACE 与多核一致性
```

### 3. 阶段表

| 阶段 | 核心问题 | 依据 | 深度 | 验证方式 | 出口（产出） | 接口到哪条线 |
|---|---|---|---|---|---|---|
| **S01** | 一次 load/store 能走哪几条路？谁确定？ | `[CM7-TRM]` Ch1.2、1.3、2.4（p.2-5）、5.1、5.5 首段、5.6 首段、5.8（p.5-36） | 精读 | 同一操作分别落在 DTCM / ITCM / 可缓存区 / 非缓存区 / AHBP 外设，用 DWT CYCCNT 测周期差 | 路径表 + 确定性排序（含 AURIX 对照列） | RAM、QSPI 的 ARM 列 |
| **S02** | 谁决定"能不能缓存、能不能合并、能不能重排"？ | `[ARMv7-M]` A3.5（A3.5.1–A3.5.7）、A3.6、A3.7；`[CM7-TRM]` Ch5.4、Ch6（p.6-2）；`[CM7-DGUG]` 2.2、4.6 | 精读 | 故意把外设区配成 Normal cacheable，观察丢写/读旧值；再对照 Device + DSB 的正确序列 | 属性 → 行为矩阵（缓存/合并/重排/原子性） | AUTOSAR OS 保护、FreeRTOS MPU 移植 |
| **S03** | 数据什么时候只在 Cache 里？谁负责维护？ | `[CM7-TRM]` Ch5.9（p.5-41，含 5.9.1–5.9.4）、5.2、5.3、Ch14；`[ARMv7-M]` A3.8、B2.2（B2.2.1–B2.2.9）；`[CM7-DGUG]` 4.8 | 精读 | DMA 四组对照：无维护 / 仅 clean / 仅 invalidate / clean+invalidate；再看 speculative read 打到 FIFO 的后果 | **DMA 一致性 checklist** | RAM 的 ECC/DMA 场景、QSPI 收发缓冲 |
| **S04** | 一次 AXI 事务怎么握手？burst/ID/response 各约束什么？ | `[AXI4]` A1、A2、A3（A3.2.1 握手、A3.3.1 通道依赖、A3.4）、A5（A5.1 ID、A5.3 顺序） | 精读 | 手画四类事务时序：单拍写、增量 burst 读、outstanding 读、错误响应；与 AXI4-Lite（B1）对比差异 | ASCII 时序图 + 事务属性表 | —（支撑 S05） |
| **S05** | M7 实际怎么用 AXI？错误怎么变成异常？ | `[CM7-TRM]` Ch5.5（5.5.1–5.5.7）、5.6、5.7、2.5（p.2-8）；`[AXI4]` A3.4.4；`[CM7-DGUG]` 2.4 | 精读 | 访问非法地址，看 CFSR/BFAR 是否为 imprecise；再看 exclusive 失败路径 | M7 ↔ AXI 映射表 + 故障链图 | FreeRTOS 移植（BusFault 处理） |
| **S06** | 多主多从时谁先走？带宽怎么算？ | `[AXI4]` A5.3.5、A6、A8.1（QoS）；SoC 书 Ch4（框架）；自建 TC3xx SRI/SPB 对照 | 支撑读 | 用 QSPI 第 8 章的总线足迹方法，算一次 DMA 突发对 CPU 的挤占 | 带宽/延迟预算模板 | QSPI 第 8 章方法论 |
| **S07**（按需） | 外设寄存器访问为什么比 TCM 慢一个量级？ | `[CM7-TRM]` Ch5.6、5.7；AHB-Lite 规范 ❓未入库 | 支撑读 | 对照 AHBP 传输时序与 AHBS 仲裁 | 外设访问时序笔记 | AUTOSAR MCAL 外设访问 |
| **S08**（暂缓） | 多核共享数据靠什么保持一致？ | `[AXI4]` Part C（C1、C2、C5、C7、C8、C14） | 暂缓 | — | 触发条件：上 R52/A 核多核共享或 NXP S32 域控 | 多核专题 |

### 4. 每阶段的抓手（避免读成"章节复述"）

- **S01 的判定标准**：能对着任意一行 C 代码说出它走哪条路，以及这条路能不能被高速缓存/被缓冲。判不出来就是没学会。
- **S02 的关键区分**：**属性**（架构定义，决定行为）与 **MPU 配置**（实现给你的设置手段）是两层，不要混为一谈；`[ARMv7-M]` A3.5 定义类型，`[CM7-TRM]` Ch6 只讲 MPU 怎么配。
- **S03 的核心因果**：写命中 Cache → 只在 Cache 里（Write-Back）→ 只有 eviction 才上总线 → DMA 读外部存储拿到旧值。这条链是所有"数据不一致"故障的母题。speculative read 是另一条独立风险：接口可能被读、且错误被忽略——`[CM7-TRM]` Ch5.8（TCM 接口明确不适合 FIFO 类读敏感设备）。
- **S04 的边界**：规范说"必须/不得"，实现说"我支持到什么程度"。两者冲突时以实现文档为准，但要记录差异。
- **S05 的落点**：AXI 的 `SLVERR/DECERR` 如何映射成 BusFault，以及**什么时候是异步的**——这决定了现场能否定位。
- **S06 的方法**：先画拓扑（谁连谁），再算每级的宽度与频率，最后给每类主设备的带宽配额；不画拓扑直接谈带宽都是猜。

### 5. 观测与验证手段

| 手段 | 能回答什么 | 前提 |
|---|---|---|
| DWT CYCCNT + 循环计数 | 同一操作的周期差（路径对比） | 核内计数器，无需外部设备 |
| Cache 维护 API（CMSIS `SCB_CleanDCache*` / `InvalidateDCache*`） | 维护序列是否生效 | 芯片实现了 D-Cache |
| 反汇编 + map | 编译器是否生成了预期宽度的访问、是否对齐 | 工具链 |
| 故障注入（非法地址、错属性、关 Cache） | 故障链与精确性 | 可复现的最小工程 |
| 总线 Trace（ETM/TPIU） | 真实事务序列 | ❓需要芯片引出 Trace，多数评估板不具备 |

## 应用场景

这条线不是独立的知识收藏，四类产出会直接被别处消费：

1. **填 A 类 ARM 列**：QSPI/RAM 的 INDEX 里 ARM 列空白，缺的正是"访问路径 + 缓存语义"这两块。
2. **FreeRTOS 移植的 M7 侧**：任务栈、MPU 保护、BusFault 恢复策略都要用到 S02/S05 的结论。
3. **DMA 一致性设计**：具身智能项目里 TC397 与 Jetson 走通信链路、板内 ADC/编码器走 DMA，M7 侧若做同类设计，S03 的 checklist 可直接复用。
4. **带宽预算**：QSPI 第 8 章已经建立了"一次传输在总线上占多少拍"的方法，S06 把它从 AURIX 迁到 AXI 互连。

## 边界与不适用范围

- **本线讲核，不讲具体芯片**：M7 的 Cache 有无、大小、TCM 大小、是否带 ECC、AXIM 位宽都是**实现时配置**的（`[CM7-TRM]` Ch5.9 明确"配置于实现阶段"）。没有具体芯片手册时，结论只能停在"核允许什么"，不能断言"这颗芯片是什么"。
- **不跨架构搬运结论**：AXI 的乱序完成、ID 重排属于高性能互连语义，不能直接套到 AURIX 的 SRI/SPB（那里是固定优先级 + 不同协议）。跨平台对照要显式说明"什么变了"。
- **教材层级低于规范**：`[Yiu]` 只能用来建立直觉；与 `[ARMv7-M]`/`[CM7-TRM]` 冲突时以规范为准并记录冲突。
- **AXI5 内容不适用于 M7**：见「结论」第 3 条。

## 假设与未验证问题

| 假设/问题 | 目前依据 | 如何验证 | 状态 |
|---|---|---|---|
| M7 的 L1 D-Cache 为 4 路组相联、I-Cache 2 路、行宽 32 字节 | `[CM7-TRM]` Ch5.9 | 读具体芯片手册的 Cache 配置，或读 CCSIDR | ✅ 核级已核实；芯片级 ❓ |
| Store buffer 为 4 项、每项 64 位数据 + 32 位地址 | `[CM7-TRM]` Ch5.9.2（p.5-42） | 同上，属实现固定值 | ✅ 核级 |
| DTCM 有两条 32 位接口，按地址 bit[2] 选择 | `[CM7-TRM]` Ch5.8（p.5-36） | 芯片手册的 TCM 章节 | ✅ 核级 |
| TCM 接口允许 speculative read，故不适合 FIFO | `[CM7-TRM]` Ch5.8 | 核对芯片是否有 TCM 及连接方式 | ✅ 核级 |
| 具体芯片的 Cache/TCM 配置与是否带 ECC | 无 | **需要一颗 M7 芯片的参考手册**（S32K3 / i.MX RT / STM32H7 之类） | ❓ 材料缺口 |
| BusFault 在哪些访问上表现为 imprecise | `[CM7-DGUG]` 2.4（待该阶段精读确认） | S05 阶段做故障注入 | ❓ 未验证 |
| AHB-Lite 协议细节 | 库内只有 TRM 的接口描述，无 AHB-Lite 规范 | 需要补 IHI0033 一类规范 | ❓ 材料缺口 |

## 学习进度与路线调整

| 日期 | 完成阶段 | 新认识 | 路线调整及原因 |
|---|---|---|---|
| 2026-11-30 | 路线建立（S00） | IHI0022L 是 AXI5 线、内容与 M7 不匹配；Yiu 书无 Cache 章 | 初版：AXI 用 E 版为主；Yiu 降为支撑读；新增 S07/S08 两组按需/暂缓阶段 |

## 关联笔记

- [ARM_M7_Core_Exception_Model_Types_Entry_Return.md](ARM_M7_Core_Exception_Model_Types_Entry_Return.md) — 异常模型（S05 的故障链基础）
- [ARM_M7_Core_FAULTMASK_Hardware_Mechanism_Use_Cases.md](ARM_M7_Core_FAULTMASK_Hardware_Mechanism_Use_Cases.md) — FAULTMASK 与 Lockup（S05 边界）
- [ARM_M3M4_Core_Yiu_00_学习路线与问题地图.md](ARM_M3M4_Core_Yiu_00_学习路线与问题地图.md) — M3/M4 的 DSP/MPU/OS 支持对照（M7 的 M-profile 基线）
- [ARM_M7_Core_Manual_Detailed_Mermaid.md](ARM_M7_Core_Manual_Detailed_Mermaid.md) — 早期 23 章概览稿，结论需按本路线逐条回规范核对
- [Core_Comparison_CPU_Pipeline_M7_TC3xx_Engineering.md](../03_Comparison/Core_Comparison_CPU_Pipeline_M7_TC3xx_Engineering.md) — 流水线与性能诊断（S01 的前置）
- [Core_Comparison_TriCore_Trap_vs_CortexM7_Exception.md](../03_Comparison/Core_Comparison_TriCore_Trap_vs_CortexM7_Exception.md) — 跨平台异常对照
- [SoC_Book_00_学习路线与问题地图.md](../../00_SoC_Design_Book_精读/SoC_Book_00_学习路线与问题地图.md) — SoC 线；其第 4 章（总线）与本线 S06 有重叠，见下条

## 待补充问题

1. **S06 与 SoC 精读阶段 03 的重叠怎么处理**：SoC 书第 4 章讲互连框架（语汇与结构），本线 S06 讲仲裁、ID 与带宽（可算可用）。建议 SoC 线只保留"框架 + 与本书其他章的接口"，把总线机制的主体放到本线——**这是对另一条线的路线改动，需用户确认后再动 SoC 路线文档**。
2. **具体 M7 芯片手册**：决定 S01/S03/S05 能做到哪一层。没有它，S05 的"实现特定"部分只能停在规范允许范围。
3. **AHB-Lite 规范（IHI0033）未入库**：S07 若要深做需要补。
4. **实践载体**：M7 侧目前没有对应工程（外部工程 `TC397_Platform_Jason` 是 TC397）。S01/S03 的实验需要在 M7 板卡上做，选型待定。

## 校验记录

| 日期 | 范围 | 方式 | 结论 |
|---|---|---|---|
| 2026-11-30 | 本文档 | 自查（逐条回原文核对） | 素材路径、章节号、版本边界（M7=ARMv7E-M/AMBA 4 AXI、AXI5-L 删除 AXI4）均已回原文核对；**未做独立 agent 复核**（路线文档非技术结论文档，若需按 §6.6 复核可单独跑） |

## 标签

`#Cortex-M7` `#总线架构` `#AXI4` `#Cache` `#TCM` `#MPU` `#学习路线` `#目的驱动` `#ARM`

## Agent 整理记录

- 2026-11-30：按 `purpose-driven-book-study` 建立。素材盘点结论：四份一手规范齐备（TRM/DGUG/ARMv7-M/AXI4-E），AXI5-L 为版本陷阱，Yiu 书无 Cache 章。路线定为 S01–S06 + S07/S08，最小可用集合 S01–S03 + S05。
