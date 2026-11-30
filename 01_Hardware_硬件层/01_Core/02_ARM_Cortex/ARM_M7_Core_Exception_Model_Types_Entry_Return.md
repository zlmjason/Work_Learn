# ARM Cortex-M7 异常模型：类型、触发条件与响应机制

## 核心问题

Cortex-M7（ARMv7-M）支持哪些异常？每种在什么条件下触发？硬件进入和退出异常时做了什么？故障如何分类、升级和定位？

## 结论

1. **异常编号固定**：1–15 为系统异常，16+N 为外部中断；向量表第 0 个字是 `SP_main`，第 N 个字是异常 N 的入口。
2. **进入异常由硬件压栈**：基本帧 8 个字（xPSR、PC、LR、R12、R3–R0）；带 FP 时**帧扩展为 0x68 字节**（26 words）；支持**惰性压栈**；STKALIGN=1 且 SP 未 8 字节对齐时多压 1 个对齐字。
3. **优先级数值越小越高**：Reset/NMI/HardFault 固定为 **-3/-2/-1**，其余可配；同级按**异常编号小者优先**。
4. **返回靠 `EXC_RETURN`**：`0xFFFFFFF1/F9/FD` 三态，分别返回 Handler/Main/Process；返回时做完整性检查，失败报 `INVPC` UsageFault。
5. **故障分四级**：MemManage / BusFault / UsageFault 可被禁用，禁用后**升级为 HardFault**；优先级 ≤ -1 时**多数**故障进入 **Lockup**，少数置 pending 或被忽略（见 §7）。
6. **状态寄存器可定位**：`CFSR`（含 MMFSR/BFSR/UFSR）、`HFSR`、`MMFAR`、`BFAR`。
7. **M7 的实现特点**：外部**读故障同步、写故障异步**；支持尾链；压栈/出栈异常可导致 Lockup；多周期指令可放弃并重启。

## 背景

ARMv7-M 与其他 ARM profile 的关键差别（[ARMv7-M ARM] B1.5，B1-523）：

> "using hardware save and restore of key context state on exception entry and exit, and using a table of vectors to indicate the exception entry points."

即：**上下文由硬件压栈，不靠软件保存**；入口由向量表给出，而不是固定地址。

## 关键机制

### 1. 异常编号与向量表

> 依据：[ARMv7-M ARM] Table B1-4 / Table B1-5（B1-525）。

| 异常号 | 异常 | 说明 |
|---:|---|---|
| 1 | Reset | 固定优先级 -3 |
| 2 | NMI | 固定 -2 |
| 3 | HardFault | 固定 -1，所有无法处理的故障的兜底 |
| 4 | MemManage | MPU/固定内存保护违规，可配优先级 |
| 5 | BusFault | 总线错误，可配优先级 |
| 6 | UsageFault | 指令执行相关错误，可配优先级 |
| 7–10 | Reserved | — |
| 11 | SVCall | `SVC` 指令 |
| 12 | DebugMonitor | 调试监视器 |
| 13 | Reserved | — |
| 14 | PendSV | 软件触发，供 OS 做上下文切换 |
| 15 | SysTick | 系统节拍定时器 |
| 16+N | 外部中断 N | NVIC 管理 |

向量表格式（Table B1-5）：

```text
offset 0        : SP_main（复位时装入 MSP）
offset 4 * N    : 异常 N 的入口地址（N = 1..）
```

要点：

- 表项 bit[0] **必须为 1**（置 `EPSR.T`）；为 0 时执行第一条指令即触发 `INVSTATE` UsageFault。
- 对齐：≥ `(支持的异常数 × 4)` 的 2 的幂，最小 128 字节。
- 基址由 `VTOR` 给出，运行时可重定位。

### 2. 异常类型与触发条件

> 依据：[ARMv7-M ARM] B1.5.1（B1-523～B1-524）。

| 异常 | 触发条件 | 优先级 |
|---|---|---|
| **Reset** | 上电/复位 | 固定 -3 |
| **NMI** | 硬件产生，或软件置 `ICSR.NMIPENDSET` | 固定 -2 |
| **HardFault** | 所有无法被其他异常机制处理的故障；故障升级的目标 | 固定 -1 |
| **MemManage** | MPU 或固定内存保护（XN/默认映射）违规，取指或数据 | 可配 |
| **BusFault** | 总线错误（取指/数据，非 MemManage 类） | 可配 |
| **UsageFault** | 未定义指令、非法状态、异常返回错误、协处理器不可用；可选：非对齐访问、除零 | 可配 |
| **DebugMonitor** | 调试监视器使能且 Halting debug 关闭 | 可配 |
| **SVCall** | `SVC` 指令 | 可配 |
| **PendSV** | 软件置 `ICSR.PENDSVSET` | 可配 |
| **SysTick** | SysTick 定时器到期，或软件置位 | 可配 |
| **外部中断** | NVIC 中对应中断挂起且使能 | 可配 |

### 3. 优先级与抢占

> 依据：[ARMv7-M ARM] B1.5.4（B1-526～B1-530）。

```text
数值越小，优先级越高
Reset = -3  >  NMI = -2  >  HardFault = -1  >  其余可配（0 .. max）
```

- 可配优先级的位数是 **implementation-defined，3–8 位**（8–256 级）。
- `AIRCR.PRIGROUP` 把 8 位优先级拆成 **组优先级（决定抢占）+ 子优先级（同组内排序）**。
- 同优先级挂起时，**异常号小者优先**。
- 一个异常处于 active 时，**只有更高优先级**的异常能抢占它。

### 4. 进入异常：硬件做什么

> 依据：[ARMv7-M ARM] B1.5.6（B1-531～B1-535）。

```text
1. 选择栈：Thread 模式按 CONTROL.SPSEL 选 MSP/PSP；Handler 模式固定 MSP
2. 压栈 8 个字：xPSR, PC, LR, R12, R3, R2, R1, R0
   （满递减栈：先减 SP，再写；STKALIGN=1 且 SP 未对齐时多压 1 字）
3. 若 FP 扩展使能且 CONTROL.FPCA=1：
   帧扩展为 0x68 字节，可惰性压栈（仅保留空间，用到 FP 时才写）
4. 取向量：读 vector[exception_number]
5. EPSR.T = 向量 bit[0]
6. 进入 Handler 模式，IPSR 记录当前异常号
```

关键点：

- **取向量与压栈并行**，这是低延迟入口的来源（[Cortex-M7 TRM] 2.7，2-10）。
- 压栈内容是 AAPCS 调用约定的一部分，所以 **C 函数可以直接当 handler**。

### 5. 返回：EXC_RETURN

> 依据：[ARMv7-M ARM] B1.5.8（B1-539～B1-543）。

在 Handler 模式下，把 `0xFXXXXXXX` 写入 PC（POP/LDM/LDR/BX）即触发异常返回：

| EXC_RETURN | 返回目标 | 使用的栈 |
|---|---|---|
| `0xFFFFFFF1` | Handler 模式 | Main |
| `0xFFFFFFF9` | Thread 模式 | Main |
| `0xFFFFFFFD` | Thread 模式 | Process |

带 FP 时 bit[4] 指示栈帧是否包含 FP 空间。

返回时硬件做**完整性检查**（共 5 项）：

- 当前 IPSR 的异常号必须在 SCB 中处于 active
- 若除返回异常外还有 active 异常，返回必须回 Handler（`CCR.NONBASETHRDENA` 可关闭该检查）
- 恢复到 IPSR（压栈 xPSR）的异常号：回 Thread 必须为 0，回 Handler 必须非 0
- `EXC_RETURN[3:0]` 不能是保留值

任一检查失败 → **`INVPC` UsageFault**。

### 6. 故障行为与升级

> 依据：[ARMv7-M ARM] B1.5.14（B1-551～B1-555）。

每个故障有三条去向：

```text
1. 进入对应的故障处理器（MemManage / BusFault / UsageFault）
2. 升级为 HardFault（处理器被禁用，或优先级不够）
3. 优先级 ≤ -1 时：多数 Lockup，少数 pending/忽略
```

- 故障处理器通过 `SHCSR` 单独使能；禁用即升级。
- 升级发生时 `HFSR.FORCED = 1`，原故障的 CFSR 位仍然保留。

### 7. 不可恢复：Lockup

> 依据：[ARMv7-M ARM] B1.5.15（B1-555～B1-559）；[Cortex-M7 TRM] 2.7.1（2-10）。

在优先级 **-1 或更高**（HardFault/NMI/Reset 处理器内，或 `FAULTMASK=1`）发生故障：

```text
处理器进入 Lockup：
- 反复从固定地址取同一条指令
- S_LOCKUP = 1
- 只能由 NMI、复位、调试器 Halt，或错误消失来退出
```

例外：不精确 BusFault 置 pending；`CCR.BFHFNMIGN=1` 时的精确 BusFault、或 `CCR.HFNMIENA=0` 时的 MemManage 可被忽略——并非一律 Lockup。

M7 的实现补充：**压栈阶段从 HardFault 升级到 NMI 会在 NMI 优先级 lockup；出栈阶段从 NMI 降到 HardFault 会在 HardFault 优先级 lockup**（[Cortex-M7 TRM] 2.7.1）。

### 8. Cortex-M7 的实现特点

> 依据：[Cortex-M7 TRM] 2.7（2-10）、5.3（5-5～5-6）。

| 特性 | 说明 |
|---|---|
| 读/写故障属性 | **外部**取指/load 故障同步、**外部** store 故障异步；**MPU 故障始终同步** |
| 尾链（tail-chaining） | 背靠背中断不重复保存/恢复上下文 |
| 多周期指令 | 中断到来时可放弃大部分多周期指令；返回后重启 |
| 重启而非续跑 | 指令本身出错、在 IT 块内、LDM 基址在列表中**且已加载基址**、LDM 遇 ECC 错误 |
| 故障来源 | MPU、AXI SLVERR/DECERR、AHB 错误、TCM 外部错误、断点/观察点 |

### 9. 故障状态寄存器

> 依据：[ARMv7-M ARM] B3.2.15～B3.2.19（B3-609～B3-614）。

| 寄存器 | 位 | 含义 |
|---|---|---|
| **MMFSR**（CFSR[7:0]） | `IACCVIOL[0]` | 取指 MPU/XN 违规 |
| | `DACCVIOL[1]` | 数据访问违规，`MMFAR` 有效 |
| | `MUNSTKERR[3]` | 出栈时的派生 MemManage 故障 |
| | `MSTKERR[4]` | 压栈时的派生 MemManage 故障 |
| | `MLSPERR[5]` | FP 惰性保存期间出错 |
| | `MMARVALID[7]` | `MMFAR` 内容有效 |
| **BFSR**（CFSR[15:8]） | `IBUSERR[0]` | 取指总线错误 |
| | `PRECISERR[1]` | 精确数据总线错误，`BFAR` 有效 |
| | `IMPRECISERR[2]` | 不精确（写缓冲）总线错误 |
| | `UNSTKERR[3]` / `STKERR[4]` | 出栈/压栈总线错误 |
| | `LSPERR[5]` | FP 惰性保存总线错误 |
| | `BFARVALID[7]` | `BFAR` 内容有效 |
| **UFSR**（CFSR[31:16]） | `UNDEFINSTR[0]` | 未定义指令 |
| | `INVSTATE[1]` | 非法状态（如 EPSR.T=0） |
| | `INVPC[2]` | 异常返回完整性检查失败 |
| | `NOCP[3]` | 协处理器不可用 |
| | `UNALIGNED[8]` | 多字访问非字对齐**必然**触发；单字/半字需 `CCR.UNALIGN_TRP` |
| | `DIVBYZERO[9]` | 除零（需 `CCR.DIV_0_TRP`） |
| **HFSR** | `VECTTBL[1]` | 向量表读错误 |
| | `FORCED[30]` | 由其他故障升级而来 |
| | `DEBUGEVT[31]` | 调试事件 |

## 应用场景

| 场景 | 预期异常 | 定位 |
|---|---|---|
| 空指针访问 | 视地址 0 是否有效：M7 的 ITCM 基址可为 0，可能**不产生异常** | 否则查 `MMFAR/BFAR` 与 VALID 位 |
| 数组越界踩到 MPU 保护区 | **MemManage** `DACCVIOL` | 查 `MMFAR` |
| 函数指针指到不可执行区 | **MemManage** `IACCVIOL` | 查 PC 与 MPU 配置 |
| 访问不存在的 AXI 地址 | **BusFault** `PRECISERR` | 查 `BFAR` |
| 写缓冲导致的滞后错误 | **BusFault** `IMPRECISERR` | 无法定位精确地址，需读回同步 |
| 未对齐访问 | **UsageFault** `UNALIGNED` | 多字访问非字对齐直接触发；单字/半字需先开 `CCR.UNALIGN_TRP` |
| 除零 | **UsageFault** `DIVBYZERO` | 需先开 `CCR.DIV_0_TRP` |
| 跳到非 Thumb 地址 | **UsageFault** `INVSTATE` | 查向量/LR 的 bit0 |
| 异常返回地址被破坏 | **UsageFault** `INVPC` | 查栈上 LR 与 EXC_RETURN |
| 中断压栈时总线出错 | **BusFault** `STKERR` | 查栈指针与内存 |
| 中断出栈时总线出错 | **BusFault** `UNSTKERR` | 同上 |
| 向量表**读访问失败** | **HardFault** `VECTTBL` | 读向量时的总线错误；内容被改成非法地址则可能是 IBUSERR/INVSTATE |
| 故障处理器未使能 | **HardFault** `FORCED` | 查 SHCSR 使能位 |
| HardFault 内再次出错 | 多数 **Lockup** | 少数 pending/忽略，见 §7 |

## 关联笔记

- 对比篇：[Core_Comparison_TriCore_Trap_vs_CortexM7_Exception.md](../03_Comparison/Core_Comparison_TriCore_Trap_vs_CortexM7_Exception.md)
- TriCore 侧：[AURIX_TC3xx_Core_Trap_System_Types_Triggers_Handling.md](../01_AURIX_TC3xx/AURIX_TC3xx_Core_Trap_System_Types_Triggers_Handling.md)
- 启动与向量表：[Tools_Compiler_GCC_08_Linker_Script_Startup.md](../../../../05_Tools_工具链/01_Compiler_编译器/Embedded_C_GCC_M7_TC3xx_Series/Tools_Compiler_GCC_08_Linker_Script_Startup.md)
- 参考原件：`99_Attachments_附件/Processor_Architecture_处理器架构/ARMv7-M_Architecture_Reference_Manual_DDI0403E/`

## 待补充问题

1. 目标器件实际实现的优先级位数（ARMv7-M 允许 3–8 位，器件相关）
2. FP 惰性压栈在 M7 上的具体时序与 `FPCAR`
3. 默认内存映射下地址 0 访问是否必然出错（与 MPU 配置有关）
4. `CCR.BFHFNMIGN` 在优先级 -1/-2 下屏蔽总线故障的适用边界

## 校验记录

| 日期 | 范围 | 方式 | 结论 |
|---|---|---|---|
| 2026-11-27 | 全文 | 独立 agent 对抗复核 | 发现 **1 错 / 9 失准 / 1 存疑**，已全部修正：①FP 帧是"扩展为 0x68"不是"额外"②STKALIGN 多 1 对齐字③UNALIGNED 仅单字/半字需开关④同步/异步仅限外部故障⑤Lockup 非一律⑥返回检查补 NONBASETHRDENA⑦LDM 需"已加载基址"⑧HardFault 措辞⑨MemManage 含固定保护⑩VECTTBL 是读失败⑪地址 0 可能有效 |

## 标签

`#ARM` `#Cortex-M7` `#ARMv7-M` `#异常` `#Fault` `#NVIC` `#内核`

## Agent 整理记录

- 2026-11-27：建立。条文来自 [ARMv7-M ARM] ChB1.5/B3.2（PDF p523–p560、p609–p614）与 [Cortex-M7 TRM] Ch2.7/5.3（PDF p38–p41、p70–p72）。
