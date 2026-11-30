# TriCore Trap 与 Cortex-M7 Exception 对比：两种内核的异常控制流设计

## 核心问题

同样是"异常控制流转移"，TriCore TC1.6.2P 和 Cortex-M7（ARMv7-M）各自怎么分类、怎么保存上下文、怎么返回？这些差异对驱动、OS 移植和验证场景设计意味着什么？

## 结论

1. **分类哲学不同**：TriCore 是"**8 个类 + TIN**"的二维分类，入口按类索引、类内再分发；M7 是"**统一异常编号**"的一维模型，系统异常固定 1–15，外部中断从 16 起。
2. **上下文保存路径不同**（最本质的差异）：TriCore 保存 **upper context 到 CSA 链表**，由 OS 管理、可能耗尽；M7 **压基本帧 8 字到当前栈**（STKALIGN 时多 1 字），简单可预测、天然符合 AAPCS。
3. **入口寻址不同**：TriCore 用 `BTV | (TCN << 5)`，表项 32 字节；M7 用 `VTOR + 4 × 异常号`，表项 4 字节且 bit0 携带 Thumb 状态。
4. **优先级模型不同**：TriCore 的 trap 不改变 `ICR.CCPN`，进入即关中断；M7 的异常共享一套优先级数值（-3/-2/-1 固定，其余可配；系统异常在 SHPR，外部中断在 NVIC），可抢占、可尾链。
5. **返回机制不同**：TriCore 用 `RFE` + 上下文恢复，错误由 `NEST/CTYP/CSU` 等专门 trap 报告；M7 用 `EXC_RETURN`，完整性检查失败报 `INVPC`。
6. **不可恢复点不同**：TriCore 是 **FCU**（CSA 耗尽）；M7 是 **Lockup**（优先级 ≤ -1 时多数故障，少数 pending/忽略）。
7. **故障定位资源不同**：TriCore 有 `DSTR/DATR`、`PIEAR/PIETR`、`DIEAR/DIETR`；M7 有 `CFSR`（MMFSR/BFSR/UFSR）、`HFSR`、`MMFAR/BFAR`。
8. **安全扩展不同**：TriCore 有 SMU 告警、SMU→NMI、时间保护（TAE）；ARMv7-M 架构本身没有 SMU，安全逻辑由芯片厂商外挂。

## 背景

两者都要解决同样的四件事：

```text
检测（谁发现了异常）
 → 分类（是哪一种）
 → 上下文保存（把现场放哪）
 → 返回（怎么恢复现场）
```

差别在于**取舍**：TriCore 把上下文放到可被软件管理的 CSA 链表里，换来"OS 可统一管理、可耗尽保护"；M7 把上下文压到当前栈，换来"硬件简单、入口快、C 函数可直接当 handler"。

## 关键机制

### 1. 总对照表

| 维度 | TriCore TC1.6.2P | Cortex-M7（ARMv7-M） |
|---|---|---|
| 分类结构 | 8 个 Trap Class，类内用 TIN 区分 | 统一异常编号：1–15 系统异常，16+N 外部中断 |
| 类的编号 | Class 0–7 | 异常号 1–15 + IRQ |
| 子类型传递 | 硬件把 TIN 装入 `D[15]` | 硬件用异常号直接选向量 |
| 向量表基址 | `BTV`（ENDINIT 保护） | `VTOR`（运行时可重定位） |
| 入口计算 | `BTV \| (TCN << 5)` | `VTOR + 4 × 异常号` |
| 表项大小 | 32 字节（8 words），不可被跨越延伸（span） | 4 字节；bit0 置 `EPSR.T` |
| 上下文保存 | upper context → CSA 链表 | 基本 8 words → 当前栈（STKALIGN 多 1 字；FP 扩展帧 0x68） |
| 保存位置 | 内存中的 CSA（由 `FCX/LCX` 管理） | MSP 或 PSP（由 `CONTROL.SPSEL` 决定） |
| 保存失败 | `FCU`（不可恢复） | `STKERR/MSTKERR`（可升级为 HardFault） |
| 优先级模型 | 异步 > 同步 > 中断；同步之间按表 9、异步之间按表 10（跨 Class） | 数值越小越高；-3/-2/-1 固定；同级按异常号 |
| 抢占 | 进入 trap 即 `ICR.IE=0`；trap 之间按规则嵌套 | 高优先级异常可抢占；支持尾链 |
| 中断屏蔽 | `ICR.IE`；trap 本身不可屏蔽 | `PRIMASK/FAULTMASK/BASEPRI`；NMI 不可屏蔽 |
| 返回指令 | `RFE` | 写 `EXC_RETURN` 到 PC（POP/BX 等） |
| 返回检查 | `NEST/CTYP/CSU` 专用 trap | 完整性检查失败 → `INVPC` UsageFault |
| 不可恢复 | `FCU` | Lockup |
| 故障状态 | `DSTR/DATR`、`PIEAR/PIETR`、`DIEAR/DIETR` | `CFSR`、`HFSR`、`MMFAR`、`BFAR` |
| 安全扩展 | SMU 告警、SMU→NMI、时间保护 TAE | 架构无 SMU；厂商外挂 |

> 依据：[TriCore Architecture vol1] Ch6（p6-1～6-13）；[ARMv7-M ARM] ChB1.5 / B3.2（pB1-523～B1-560、pB3-609～B3-614）。

### 2. 上下文保存：CSA vs 栈

**TriCore**

```text
进入 trap → 保存 upper context 到 CSA
           → FCX 指向空闲 CSA 链表
           → 链表耗尽：FCD（快空）→ FCU（空，不可恢复）
```

- CSA 是**独立于任务栈**的内存区域；任务栈只放局部变量。
- OS 可以换 FCX/LCX 来管理不同任务的上下文；FreeRTOS 的 TC3xx port 就依赖这一点。
- 代价：CSA 池需要规划；耗尽时是系统级故障。

**Cortex-M7**

```text
进入异常 → 硬件压 8 字到当前栈
         → 返回时硬件弹栈
```

- 上下文和局部变量在**同一个栈**上；**异常入口压栈失败**才是 `STKERR`/`MSTKERR`，普通栈溢出是普通 BusFault/MemManage。
- 带 FP 时帧更大（0x68 字节），支持惰性压栈。
- 代价：每个任务栈要预留异常帧空间；没有"上下文池耗尽"这种故障。

**影响**：TriCore 的 OS 移植要管理 CSA 链表；M7 的 OS 只需在 PendSV 里换 PSP。

### 3. 分类粒度：二维 vs 一维

| | TriCore | Cortex-M7 |
|---|---|---|
| 顶层 | 8 类，硬件按类选向量 | 每个异常号一个向量 |
| 细分 | handler 读 `D[15]` 的 TIN，再分支 | 读 `CFSR` 的位判断具体原因 |
| 分发成本 | 在软件（读 D15 + 分支） | 在硬件（向量直接到具体 handler） |
| 典型细分 | MPR/MPW/MPX/MPN/GRWP 各自独立 | MemManage 一个 handler，靠 `MMFSR` 位区分 |

TriCore 把"保护类错误"拆得很细（读/写/执行/空地址/全局寄存器），M7 把它们合并进 MemManage，但只区分取指（IACCVIOL）与数据（DACCVIOL），**不区分读/写**；MPN/GRWP 在 M7 上没有直接对应。

### 4. 优先级与抢占

**TriCore**

- trap 不改变 `ICR.CCPN`，进入时 `ICR.IE=0`。
- 跨类顺序固定：异步 trap > 同步 trap > 中断。
- 同步 trap 之间按 Table 9、异步 trap 之间按 Table 10；该顺序**跨 Class**。
- 中断要等 handler 显式重新使能才能进来。

**Cortex-M7**

- 所有异常共享一套优先级数值，数值越小越高。
- 固定：Reset -3、NMI -2、HardFault -1。
- 可配：MemManage/BusFault/UsageFault/**DebugMonitor**/SVCall/PendSV/SysTick/IRQ；系统异常优先级在 `SHPR`，不在 NVIC。
- 高优先级可抢占低优先级；支持尾链减少切换开销。
- 同级按异常号小者优先。

**影响**：M7 的 fault handler 可能被更高优先级中断打断，需要可重入；TriCore 的 trap handler 进入即关中断，逻辑更"独占"。

### 5. 返回与完整性

| | TriCore | Cortex-M7 |
|---|---|---|
| 返回 | `RFE` | 写 `EXC_RETURN` 到 PC |
| 检查 | 调用深度（NEST）、上下文类型（CTYP）、PCX 空（CSU） | IPSR/active 一致性、返回模式、EXC_RETURN 合法性 |
| 失败后果 | 对应 trap；FCU 不可恢复 | `INVPC` UsageFault（通常可处理） |

### 6. 故障定位资源

| 故障类型 | TriCore | Cortex-M7 |
|---|---|---|
| 内存保护 | MPR / MPW / MPX / MPN / GRWP | MemManage：`IACCVIOL/DACCVIOL` + `MMFAR`（不区分读/写；MPN/GRWP 无直接对应） |
| 总线错误 | DSE（load）/ DAE（store） | BusFault：`PRECISERR/IMPRECISERR` + `BFAR` |
| 取指错误 | PSE | BusFault `IBUSERR` / MemManage `IACCVIOL` |
| ECC | PIE（取指）/ DIE（数据） | 架构无专用 ECC 异常；TCM ECC 错误按总线错误→BusFault（TRM 5.8.4），cache ECC 由 clean/invalidate/retry + error bank 处理（TRM Ch14）🟡 |
| 未定义指令 | IOPC / UOPC | UsageFault `UNDEFINSTR` / `NOCP` |
| 对齐 | ALN | UsageFault `UNALIGNED`（需开 `CCR.UNALIGN_TRP`） |
| 压栈/出栈失败 | FCU（CSA 相关） | `STKERR/UNSTKERR/MSTKERR/MUNSTKERR` |
| 向量表错误 | 无专用 trap | HardFault `VECTTBL` |

🟡 ARMv7-M 架构没有定义独立的"内存完整性错误"异常：TCM 的 ECC 错误经 TCM 接口错误表现为 BusFault（TRM 5.8.4），cache 的 ECC 由 clean/invalidate/retry 与 error bank 处理（TRM Ch14），系统级映射仍由实现决定。

### 7. 安全扩展

| | TriCore | Cortex-M7 |
|---|---|---|
| 告警汇聚 | SMU（CE/UCE/ME 等） | 架构无，厂商外挂 |
| 故障→不可屏蔽入口 | SMU 可产生 NMI | NMI 由实现定义来源 |
| 时间保护 | TPS 异常计时器 + TAE | 无架构级等价物 |
| 终态 | FCU 不可恢复 | Lockup |

## 应用场景（同一故障，两种表现）

| 场景 | TriCore | Cortex-M7 |
|---|---|---|
| 空指针解引用 | **MPN**（专用 trap） | MemManage 或 BusFault（取决于 MPU/地址映射） |
| 写只读区 | **MPW** | MemManage `DACCVIOL` |
| 跳到不可执行区 | **MPX** | MemManage `IACCVIOL` |
| 未对齐访问 | **ALN** | UsageFault `UNALIGNED`（需使能） |
| 外设总线读错误 | **DSE** + `DSTR` | BusFault `PRECISERR` + `BFAR` |
| 写缓冲滞后错误 | **DAE** + `DATR` | BusFault `IMPRECISERR`（地址不可知） |
| SRAM 不可纠正 ECC | **PIE/DIE** + `PIEAR/PIETR`、`DIEAR/DIETR` | 总线错误或实现定义 🟡 |
| CSA 链表耗尽 / 栈溢出 | **FCD → FCU**（CSA） | 普通 BusFault/MemManage；仅入口压栈失败为 `STKERR` |
| 系统调用 | **SYS**（TIN=立即数） | **SVCall** |
| 任务超时 | **TAE** | 无架构等价物 |

## 对驱动 / OS / 验证的启示

**驱动**

- TriCore：错误 handler 要先按 `D[15]` 分发，再读 `DSTR/DATR` 定位；不同错误可分别处理。
- M7：统一进 BusFault/MemManage，读 `CFSR` 判位；不精确总线错误无法定位地址。

**OS 移植**

- TriCore：上下文在 CSA，port 层要管理 `FCX/LCX`，并处理 FCD。
- M7：上下文在任务栈，PendSV 换 PSP 即可；栈大小要含异常帧。

**验证场景设计**

- TriCore 可注入的独特故障：MPN、GRWP、FCU、TAE、SMU→NMI。
- M7 可注入的独特故障：不精确 BusFault、INVPC、INVSTATE、Lockup。
- 两者都有：MPU 越界、未对齐、未定义指令、总线错误。

## 关联笔记

- TriCore 侧：[AURIX_TC3xx_Core_Trap_System_Types_Triggers_Handling.md](../01_AURIX_TC3xx/AURIX_TC3xx_Core_Trap_System_Types_Triggers_Handling.md)
- ARM 侧：[ARM_M7_Core_Exception_Model_Types_Entry_Return.md](../02_ARM_Cortex/ARM_M7_Core_Exception_Model_Types_Entry_Return.md)
- FreeRTOS 双平台运行时模型：`02_Middleware_中间件层/02_FreeRTOS/00_ExecutionModel_程序运行模型/`

## 待补充问题

1. M7 在目标器件上的 ECC 上报路径（是否有厂商专用 fault）
2. TriCore trap 能否在处理过程中被更高优先级异步 trap 抢占的精确规则
3. 两者在中断延迟上的量化对比（入口周期数）
4. M7 的 `BFHFNMIGN` 与 TriCore 在 -1/-2 优先级下的故障屏蔽策略对比

## 校验记录

| 日期 | 范围 | 方式 | 结论 |
|---|---|---|---|
| 2026-11-27 | 全文 | 独立 agent 对抗复核 | 发现 **1 错 / 6 失准**，已全部修正：①"不可跨页"→"不可跨越延伸"②表 9/10 是跨 Class 排序③PIEAR/PIETR 与 DIEAR/DIETR 配对④STKERR 只限入口压栈⑤MemManage 不区分读/写⑥ECC 上报路径细化⑦系统异常优先级在 SHPR 不在 NVIC |

## 标签

`#对比` `#TriCore` `#ARM` `#Cortex-M7` `#Trap` `#异常` `#内核`

## Agent 整理记录

- 2026-11-27：建立。TriCore 侧依据 Architecture vol1 Ch6 与 TC3xx UM Ch5.3.4.5；ARM 侧依据 ARMv7-M ARM ChB1.5/B3.2 与 Cortex-M7 TRM Ch2.7/5.3。
