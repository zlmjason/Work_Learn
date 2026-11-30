# AURIX TC3xx Trap 系统：类型、触发条件与响应机制

## 核心问题

TriCore 的 trap 分几类？每一类在什么条件下触发？硬件进入 trap 时到底做了什么？软件怎么接、怎么返回、怎么定位根因？

## 结论

1. **8 个 trap 类（Class 0–7）**，每类在向量表里占 **32 字节（8 words）**，入口地址 = `BTV | (TCN << 5)`；TIN 由硬件装入 `D[15]`，由 handler 自己分发。
2. **trap 与中断是两套入口**：trap 走 trap 向量表，**不改变** `ICR.CCPN`，也不受中断屏蔽影响（"Traps are always active; they cannot be disabled"）。
3. **进入 trap 时硬件自动关中断**（`ICR.IE = 0`），旧值存进 `PCXI.PIE/PCPN`；同时切到 ISP、Supervisor 模式、保护寄存器组 0、清 CDC。
4. **优先级固定**：跨类顺序为 异步 trap > 同步 trap > 中断；**同一指令**引发多个同步 trap 时按表 9，异步 trap 之间按表 10；FCU 高于一切。
5. **TC3xx 的 Class 4 可定位**：DSE 查 `DSTR`，DAE 查 `DATR`；PIE/DIE 查 `PIEAR/PIETR`、`DIEAR/DIETR`。
6. **FCU 不可恢复**：上下文保存失败，handler 应当直接触发系统复位。
7. **Class 0 在 TC3xx 上不产生**：架构规定该类仅用于带 MMU 的实现，TC1.6.2P 只有 MPU（依据见 §关键机制 6，标 🟡）。

## 背景

### trap 与 interrupt 的区别

| | interrupt | trap |
|---|---|---|
| 入口 | 中断向量表（BIV） | trap 向量表（BTV） |
| 可否屏蔽 | 可（ICR.IE） | **不可**，始终有效 |
| 对 CCPN | 更新 | **不更新** |
| 触发来源 | 外设/软件服务请求 | 指令异常、总线错误、NMI、SYSCALL、断言指令 |
| 返回指令 | RFE | RFE |

## 关键机制

### 1. 8 个 trap 类与全部 TIN

> 依据：TriCore Architecture vol1 Ch6.1 Table 8（p6-1～6-2）、Ch6.3（p6-5～6-11）。
> 标注：同步/异步、硬件/软件均按原表。

#### Class 0 — MMU（TC3xx 不适用）

| TIN | 名称 | 同步 | 触发条件 |
|---:|---|---|---|
| 0 | **VAF** Virtual Address Fill | 同步 | MMU 开启，指令引用的虚拟地址在 TLB 中无页表项 |
| 1 | **VAP** Virtual Address Protection | 同步 | PTE 保护不允许该访问；或 User-0 访问不具备特权外设属性的上层段 |

#### Class 1 — 内部保护

| TIN | 名称 | 触发条件 |
|---:|---|---|
| 1 | **PRIV** Privilege Violation | User 模式执行了该模式不允许的指令 |
| 2 | **MPR** Memory Protection Read | MPU 开启，load / LDMST / SWAP / ST.T 的有效地址不在任何可读范围 |
| 3 | **MPW** Memory Protection Write | MPU 开启，store / LDMST / SWAP / ST.T 的有效地址不在任何可写范围；CACHE 指令改 TAG 也会触发 |
| 4 | **MPX** Memory Protection Execute | MPU 开启，PC 不在任何可执行范围（按 64-bit 对齐的 fetch group 判断） |
| 5 | **MPP** Peripheral Access | User-0 模式访问了配置为外设段的空间 |
| 6 | **MPN** Null Address | 对有效地址 0 做 load / store |
| 7 | **GRWP** Global Register Write Protection | 无权限时修改 A[0]/A[1]/A[8]/A[9] |

#### Class 2 — 指令错误

| TIN | 名称 | 触发条件 |
|---:|---|---|
| 1 | **IOPC** Illegal Opcode | 指令码不对应任何该实现已知的指令（TC3xx 上 `0x36` 非法） |
| 2 | **UOPC** Unimplemented Opcode | 指令存在但该实现没做（如 MMU 指令、协处理器 2/3 指令、无 FPU 时的 FPU 指令） |
| 3 | **OPD** Invalid Operand | 需要偶奇寄存器对的指令给了奇数寄存器号；实现可不报 |
| 4 | **ALN** Data Address Alignment | 数据访问地址不满足对齐要求；循环缓冲的 size/length/index 非法也会触发 |
| 5 | **MEM** Invalid Memory Address | 违反架构或实现约束：跨段（不同 segment）、数据对象跨越两个段的边界、用内存地址访问 CSFR、CSA 位置非法、scratch 越界 |

#### Class 3 — 上下文管理

| TIN | 名称 | 触发条件 |
|---:|---|---|
| 1 | **FCD** Free Context List Depletion | 一次上下文保存用掉了 `LCX` 指向的 CSA（"almost empty"），保存完成后进入 |
| 2 | **CDO** Call Depth Overflow | 调用深度计数到最大值时又执行 CALL |
| 3 | **CDU** Call Depth Underflow | 计数为 0 时执行 RET |
| 4 | **FCU** Free Context List Underflow | **不可恢复**：保存时 FCX 为空，或上下文保存/恢复过程出错 |
| 5 | **CSU** Call Stack Underflow | 恢复时 `PCX` 为空，通常指 OS/内核的上下文管理错误 |
| 6 | **CTYP** Context Type | 恢复时 `PCXI.UL` 与要恢复的类型不符 |
| 7 | **NEST** Nesting Error | 调用深度非 0 时执行 RFE |

#### Class 4 — 系统总线与外设错误

| TIN | 名称 | 同步/异步 | 触发条件 |
|---:|---|---|---|
| 1 | **PSE** Program Fetch Synchronous Error | 同步 | 取指总线错误；或取指目标段没有 code fetch 属性 |
| 2 | **DSE** Data Access Synchronous Error | 同步 | **load** 总线错误；DSPR load/store 越界；cache refill 的 load 阶段出错 |
| 3 | **DAE** Data Access Asynchronous Error | 异步 | **store** 总线错误；cache 管理指令或 cache line writeback 出错 |
| 4 | **CAE** Coprocessor Trap Asynchronous Error | 异步 | 协处理器报错（如未实现的协处理器指令、FPU 算术错误）；所有协处理器共用，handler 需逐个查 |
| 5 | **PIE** Program Memory Integrity Error | 同步 | 取指遇到**不可纠正**的 memory integrity error |
| 6 | **DIE** Data Memory Integrity Error | 异步（TC3xx 固定为异步） | 数据访问遇到**不可纠正**的 memory integrity error |
| 7 | **TAE** Temporal Asynchronous Error | 异步 | 时间保护系统的活动定时器减到 0（任务超时保护） |

#### Class 5 — 断言

| TIN | 名称 | 触发条件 |
|---:|---|---|
| 1 | **OVF** Arithmetic Overflow | `TRAPV` 指令执行时 `PSW.V == 1` |
| 2 | **SOVF** Sticky Arithmetic Overflow | `TRAPSV` 指令执行时 `PSW.SV == 1` |

#### Class 6 — 系统调用

| TIN | 名称 | 触发条件 |
|---:|---|---|
| 0–255 | **SYS** System Call | 执行 `SYSCALL` 后的下一条指令之前进入；TIN 来自指令里的 8-bit 立即数 |

#### Class 7 — 不可屏蔽中断

| TIN | 名称 | 触发条件 |
|---:|---|---|
| 0 | **NMI** Non-Maskable Interrupt | **实现相关**；TC3xx 上可由 SMU 等安全机制触发（见 §6） |

### 2. 进入 trap 时硬件做什么

> 依据：Ch6.2.5 Initial State upon a Trap（p6-5）。

普通 trap：

```text
1. 保存 upper context
2. 更新 A[11]（返回地址）
3. TIN 装入 D[15]
4. 若 PSW.IS = 0：A[10] 切到 ISP，PSW.IS = 1
5. PSW.IO = 10B（Supervisor，全部权限）
6. PSW.PRS = 000B（保护寄存器组 0）
7. PSW.CDC = 0（调用深度上限 64），PSW.CDE = 1（启用计数）
8. PSW.S = SYSCON.TS
9. PSW.GW = 0（禁止写全局寄存器 A[0]/A[1]/A[8]/A[9]）
10. ICR.IE = 0（关中断），旧的 IE 与 CCPN 存入 PCXI.PIE / PCXI.PCPN
11. ICR.CCPN 保持不变
12. 从向量表取第一条指令
```

FCU 例外：**不保存 upper context**，只保证 TIN、ISP、Supervisor、PRS、PSW.S、ICR.IE=0、CCPN 不变。

### 3. 向量表与分发

```text
入口地址 = BTV | (TCN << 5)
```

- 每个表项 **8 words = 32 字节**，放不下就跳转
- `BTV` 要求至少 **256 字节对齐**（8 类 × 32 字节），bit0 恒为 0，建议 `BTV[7:5] = 0`
- `BTV` 受 ENDINIT 保护，用 `MTCR` 在初始化阶段设置
- **表项不可被跨越延伸（cannot be spanned）**：handler 放不下必须在 8 words 内跳转；中断向量表则允许 ISR 跨表项

### 4. 返回地址（A[11]）

| 类型 | A[11] 指向 |
|---|---|
| 同步 trap | 触发 trap 的那条指令 |
| SYS trap | `SYSCALL` 的下一条指令 |
| FCD trap | 若由中断/trap 入口触发，指向原处理程序的第一条指令 |
| 异步 trap | 若没被 trap 打断、本来要执行的下一条指令 |

### 5. 优先级与嵌套

**跨类**（Ch6.4）：

```text
异步 trap  >  同步 trap  >  中断
```

补充规则：

- 触发 trap 的指令越"老"，优先级越高；低优先级的潜在 trap 作废
- **FCU 高于一切**（保存上下文时 FCX=0）
- 同一指令引发多个同步 trap 时，按 Table 9 的顺序（p6-12～6-13）：

```text
取指类：BBM > VAF > VAP > MPX > PSE > PIE
格式类：IOPC > OPD > UOPC
指令类：BBM(地址/调试) > PRIV > GRWP > SYS
上下文：FCD > FCU > CSU > CDO > CDU > NEST > CTYP
数据访问：MEM > ALN > MPN > VAF > VAP > MPP > MPR > MPW > DSE
一般数据：SOVF > OVF > BAM
```

- 异步 trap 顺序（Table 10）：`NMI > DAE > CAE > TAE > DIE`

### 6. TC3xx 的实现细节

> 依据：TC3xx UM part1 Ch5.3.4.5（p5-13～5-14）、Ch5.3.4.7、Data Trap 寄存器（p5-90～5-91）。

**① DSE / DAE 可定位**
- `DSTR`（CPUx Data Synchronous Trap Register，`0x19010`）记录 DSE 来源
- `DATR`（`0x19018`）记录 DAE 来源；**DATR 非零时后续 DAE 被抑制**，读后写清

DSTR 位：`SRE[0]` scratch 越界、`GAE[1]` 全局地址越界、`LBE[2]` load 总线错、`DRE[3]` DLMU 越界、`CRE[6]` cache refill 错、`DTME[14]`、`LOE[15]` overlay、`SDE[16]` 跨段、`SCE[17]` 数据跨越两个段、`CAC[18]` CSFR 访问、`MPE[19]` 保护违例、`CLE[20]` 上下文位置错、`ALN[24]` 对齐错。

DATR 位：`SBE[3]` store 总线错、`CWE[9]` cache writeback 错、`CFE[10]` cache flush 错、`SOE[14]` store overlay 错。

**② PIE / DIE 可定位**
- `PIEAR` / `PIETR`：`PIETR.IED` 置位会抑制后续 PIE
- `DIEAR` / `DIETR`：`DIETR.IED` 置位会抑制后续 DIE
- TC3xx 的 DIE **固定为异步**

**③ NMI 可由 SMU 产生**
当 **DMA 等总线主设备**访问 DSPR/PSPR 遇到不可纠正 ECC 时，CPU 可能并未参与该事务：硬件向总线返回错误，同时向 SMU 报一条独立告警，SMU 可**选择性地向 CPU 产生 NMI**（UM part1 p5-76～p5-77）。

**④ 时间保护**（手册标题标注 deprecated）
`SYSCON.TPROTEN` 使能后，异常进入/退出各有计时器；超时向 SMU 报警（UM part1 Ch5.3.4.19，标题为 Exception Timer (deprecated)）。

**⑤ Class 0 在 TC3xx 上不产生** 🟡
架构规定 Class 0 仅用于带 MMU 的实现；TC3xx 的 CPU 章节只把"可选 MMU 指令"列为 UOPC 来源，未描述 VAF/VAP 的实现。由此推断 TC1.6.2P 没有 MMU，Class 0 不会触发——依据是文本缺失而非明文声明。

## 应用场景

| 场景 | 预期 trap | 定位手段 |
|---|---|---|
| 空指针解引用 | **MPN**（地址 0） | `DSTR.MPE` + `DEADD` 确认故障地址；**A[11] 是触发指令的 PC，不是故障地址** |
| 结构体指针未对齐访问 | **ALN** | 先读 `DEADD`，再按访问类型查对齐规则（字节/半字/字/双字要求不同） |
| MPU 只读区被写 | **MPW** | 查 MPU 范围配置与 `PSW.PRS` |
| 用户态调用了特权指令（如改 CSFR） | **PRIV** | 查指令与运行模式 |
| 跑飞进入 0x36 填充区 | **IOPC** | 查 A[11] 是否落在未用 Flash |
| 无 FPU 的型号执行浮点指令 | **UOPC** | 可能在 handler 里用软件模拟 |
| 递归失控 | **CDO** | 查调用深度与栈使用 |
| **CSA 空闲链表**快耗尽 | **FCD** | 查 `LCX` 与空闲 CSA 数；任务栈耗尽不属于 FCD |
| CSA 耗尽 | **FCU** | **不可恢复**，记录后复位 |
| 系统调用 | **SYS**（TIN=立即数） | 按 TIN 分发 OS 服务 |
| 外设总线错误（load） | **DSE** | 读 `DSTR` 确认 LBE/SRE/DRE |
| 写外设总线错误 | **DAE** | 读 `DATR` 确认 SBE/CWE |
| SRAM 不可纠正 ECC | **PIE / DIE** | 读 `PIEAR/PIETR` 或 `DIEAR/DIETR` |
| DMA 访问坏 SRAM | 无 DSE/DIE；SMU 可选产生 **NMI**（Class 7 trap） | 查 SMU 告警与 NMI 配置 |
| 任务超时 | **TAE** | 查时间保护定时器与 TPS 状态 |

## 关联笔记

- 启动链：[HW_Boot_AURIX_TC3xx_SSW_START_to_coreX_main.md](../../04_Boot/02_BootROM/HW_Boot_AURIX_TC3xx_SSW_START_to_coreX_main.md) §13.6（BTV/BIV 配置）
- RAM 与 ECC：[AURIX_TC3xx_Mem_RAM_Reset_Init_Report.md](../../02_Memory/01_RAM/AURIX_TC3xx_Mem_RAM_Reset_Init_Report.md) §8
- FreeRTOS 上下文切换：[FreeRTOS_Port_TC3xx_Context_Switch_CSA.md](../../../../02_Middleware_中间件层/02_FreeRTOS/05_Port/01_PortLayer/FreeRTOS_Port_TC3xx_Context_Switch_CSA.md)

## 待补充问题

1. TC3xx 上 NMI 的完整触发源清单（SMU 哪些告警可映射到 NMI）
2. `PIEAR/PIETR`、`DIEAR/DIETR` 的完整位域
3. 各 trap handler 的最小安全实现模板（保存 DSTR/DATR 后清标志的顺序）
4. Class 0 是否真的完全不实现（需要型号附录确认）

## 校验记录

| 日期 | 范围 | 方式 | 结论 |
|---|---|---|---|
| 2026-11-27 | 全文：TIN 表、进入状态、优先级、DSTR/DATR、应用场景 | 独立 agent 对抗复核 | 发现 **1 错 / 5 失准 / 3 存疑**，已全部修正：①MPN 定位改用 `DEADD`（A[11] 是 PC，不是故障地址）②"表项不可跨页"→"不可被跨越延伸"③SCE/MEM 的"段内跨界"→"跨越两个段"④FCD 与任务栈解耦⑤ALN 定位改用 `DEADD` + 访问类型规则⑥"无 CPU trap"与 NMI 矛盾⑦表 9 适用范围改为"同一指令的多个同步 trap"⑧补 CDC 上限 64⑨标注 Exception Timer 为 deprecated |

## 标签

`#TriCore` `#Trap` `#异常处理` `#AURIX` `#TC3xx` `#内核` `#DSTR` `#ECC`

## Agent 整理记录

- 2026-11-27：建立。条文来自 TriCore Architecture vol1 Ch6（p6-1～6-13）与 TC3xx UM part1 Ch5.3.4.5（p5-13～5-14）、Data Trap 寄存器（p5-90～5-91）。
