# TC3xx VDDP3 供电网络：是什么、从哪来、能不能调

## 核心问题

VDDP3 是给谁供电的？它由谁产生、怎么选？软件/硬件能不能"调"它？它和 Flash 等待周期、复位、监控是什么关系？

## 结论

1. **VDDP3 是 3.3 V 数字电源轨**，供 **Flash（VDDFL3 同源）与端口（pad）域**；不是内核电源（内核是 VDD 1.25 V）。
2. **两种来源**：5 V 单源时由片内 **EVR33（LDO）** 从 VEXT 产生；3.3 V 单源时 **EVR33 关闭**，VDDP3 由外部 3.3 V 直接供给；也支持全部电源外供的 legacy 方案。
3. **不能"调压"**：EVR33 是固定 3.3 V LDO，没有设定输出电压的寄存器。能选的只有**供电源与拓扑**，且由 **HWCFG[1]** 在启动上电时锁定，运行中不能改。
4. **能监控**：一次欠压监控触发冷 PORST；二次过/欠压监控阈值可编程，越界产生中断或 SMU 告警。
5. **它与 Flash 时序强耦合**：VDDP3 跌到 cranking 档（2.6 V）时 `tPF` 从 30 ns 变 60 ns，`CFLASH` 必须重配。

## 背景

TC3xx 支持"单电源"设计：外部只给一路 5 V 或 3.3 V，片内 EVR 生成其余电源。VDDP3 正是这条链上的 3.3 V 中间轨，理解它才能看懂供电拓扑、上电时序与 Flash 性能之间的关系。

## 关键机制

### 1 VDDP3 供给了谁

- **Flash**：PFlash/DFlash 的 3.3 V 域（另有 VDDFL3 引脚，同由 EVR33 供给）
- **端口/PAD 域**：3.3 V 数字 IO
- 对照：内核 **VDD = 1.25 V**（EVRC 或外部）；ADC 模拟域 **VDDM/VAREFx** 独立，可由外部 5 V 或 3.3 V 供给

依据：Ch11.1（p.11-2）"EVR33 & EVRC generate the VDDP3 and VDD supply voltages required internally for the core, flash and port domains"。

### 2 三种供电拓扑

| 拓扑 | HWCFG[2:1] | VDDP3 来源 | VDD 来源 | EVR33 |
|---|---|---|---|---|
| 5 V 单源 | `11B` | **EVR33（LDO）** | EVRC（SMPS） | 工作 |
| 5 V + 外部 1.25 V | `01B` | **EVR33（LDO）** | 外部 1.25 V | 工作，EVRC 关闭 |
| 3.3 V 单源 | `10B` | **外部 3.3 V 直接供给** | EVRC（SMPS） | **关闭** |
| 全外部（legacy） | — | 外部 | 外部 | 关闭 |

依据：Ch11.2.1 Table 283（p.11-4）。

### 3 谁决定、什么时候决定

- **HWCFG[1]** 决定 EVR33 使能/关闭，**HWCFG[2]** 决定 EVRC；引脚在**上电 ramp-up 时锁存**
- 锁存值存于 `PMSWSTAT.HWCFGEVR`，**冷 PORST 后保留**，只有 EVR LVD 复位才清
- HWCFG 引脚经尖峰滤波，需稳定 **28–115 µs**（标称去抖期）才被采信
- 小封装型号可能没有这些引脚，此时**两个 EVR 默认都激活**

依据：Ch11.2.1（p.11-3）。

### 4 "能不能调"要说清的三件事

| 问题 | 答案 |
|---|---|
| 软件能改 VDDP3 输出电压吗？ | **不能**。EVR33 是固定 3.3 V LDO，无设定寄存器 |
| 运行中能切换供电路径吗？ | **不能**。HWCFG 在 ramp-up 锁存，运行期不可改 |
| 能监测/响应吗？ | 能。见下节监控 |

所谓"Cranking 时 VDDP3 = 2.6 V"，不是芯片调低了电压，而是**外部供电跌落**到 datasheet 允许的下限，芯片只是允许在这个区间工作并降低 Flash 读性能。

### 5 监控与保护

- **一次监控（primary）**：欠压 → 直接进入冷 PORST
- **二次监控（secondary）**：过/欠压阈值**可编程** → 中断或 SMU 告警
- 支持 PBIST/MONBIST 自测，用于验证监控本身是否有效
- 稳压器与监控有独立供电域（independent supply domain）

依据：Ch11.1（p.11-2）、Ch11.2.2.5。

### 6 与 Flash 等待周期的耦合

| VDDP3 | `tPF` | 配置 |
|---|---|---|
| 2.97–3.63 V（正常） | 30 ns | `RFLASH` |
| 2.6–3.63 V（cranking） | 60 ns | `CFLASH`，且 `CECC` 仍按 10 ns |

VDDP3 的稳定性直接影响"读多久"，所以电源完整性问题和 Flash 读错问题常常是同一个问题的两面。

## 应用场景（硬件设计检查表）

1. 确认拓扑：5 V 单源（EVR33 工作）还是 3.3 V 单源（外部供 VDDP3）
2. 5 V 单源：确认 EVR33 的输出去耦与负载能力；EVRC 需外部 MOSFET/电感（VGATE 引脚）
3. 3.3 V 单源：确认外部 3.3 V 在 PORST 释放前已稳定（"all externally provided supplies must be available and stable before warm PORST reset release"）
4. 确认 HWCFG[2:1] 的接法，并核对 `PMSWSTAT.HWCFGEVR` 读回值
5. 二次监控阈值是否按系统容差配置；告警是否接入 SMU/诊断
6. 若支持启停：验证 VDDP3 跌到 2.6 V 时 `CFLASH/CECC` 已切换

## 关联笔记

- [HW_Mem_Flash_TC3xx_Wait_Cycle_Mechanism.md](../../02_Memory/02_Flash/HW_Mem_Flash_TC3xx_Wait_Cycle_Mechanism.md) —— 等待周期与 VDDP3 的耦合
- [TC3xx_Mem_RAM_INDEX.md](../../02_Memory/01_RAM/TC3xx_Mem_RAM_INDEX.md) —— 存储子系统索引

## 待补充问题

1. EVRC 的外部元件选型（MOSFET/电感/电容）与环路补偿，需结合具体型号数据手册。
2. 二次监控寄存器的具体位域与默认阈值，待按 Ch11 寄存器表补。
3. 上电时序（VEXT/VDDP3/VDD 的 ramp 顺序与 PORST 释放条件）未展开。

## 标签

`#AURIX` `#TC3xx` `#电源` `#VDDP3` `#EVR33` `#供电拓扑` `#硬件设计`

## Agent 整理记录

- 2026-12-08：建立。依据 [TC3xx UM part1] Ch11.1（p.11-2）、Ch11.2.1（p.11-3）、Table 283（p.11-4）、Ch11.2.2.5；[TC39xB DS] Table 3-3。VDDP3 与 Flash 的耦合引自 Flash 等待周期笔记。
