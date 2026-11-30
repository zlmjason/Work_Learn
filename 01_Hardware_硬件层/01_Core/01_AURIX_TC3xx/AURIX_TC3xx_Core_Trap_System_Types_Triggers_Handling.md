# AURIX TC3xx Trap 系统：类型、触发条件与响应机制

## 核心问题

TriCore 的 trap 分几类？每一类在什么条件下触发？硬件进入 trap 时到底做了什么？软件怎么接、怎么返回、怎么定位根因？

## 结论

1. **8 个 trap 类（Class 0–7）**，每类在向量表里占 **32 字节（8 words）**，入口地址 = `BTV | (TCN << 5)`；TIN 由硬件装入 `D[15]`，由 handler 自己分发。
2. **trap 与中断是两套入口**：trap 走 trap 向量表，**不改变** `ICR.CCPN`，也不受中断屏蔽影响（"Traps are always active; they cannot be disabled"）。
3. **进入 trap 时硬件自动关中断**（`ICR.IE = 0`），旧值存进 `PCXI.PIE/PCPN`；同时切到 ISP、Supervisor 模式、保护寄存器组 0、清 CDC。
4. **优先级固定**：跨类顺序为 异步 trap > 同步 trap > 中断；**同一指令**引发多个同步 trap 时按表 9，异步 trap 之间按表 10；FCU 高于一切。
5. **TC3xx 的 Class 4 可定位**：DSE 查 `DSTR` + `DEADD`，DAE 查 `DATR` + `DEADD`；PIE/DIE 查 `PIEAR/PIETR`、`DIEAR/DIETR`。状态寄存器清除前先留存关联地址。
6. **FCU 不可恢复**：上下文保存/恢复失败已丢失架构状态；handler 避免依赖普通函数调用，最终进入系统复位路径。
7. **Class 0 的 MMU trap 在 TC3xx 正常运行时不应产生**：TC3xx 无 MMU；不要把 Class 1 的 MPU 保护 trap 混入 Class 0。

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
| 2 | **UOPC** Unimplemented Opcode | 指令存在但目标实现没做（例如架构可选 MMU 指令；**无 FPU 时**浮点指令是架构通用例，非 TC3xx 的常规配置） |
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
| 4 | **CAE** Coprocessor Trap Asynchronous Error | 异步 | 协处理器报告错误；FPU 算术异常在相应 trap 使能后是实例。**目标实现没有 FPU 时执行 FPU 指令**产生 UOPC；架构还允许某些未实现协处理器指令由协处理器报告 CAE，两者需按实现条件区分 |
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
- `DSTR`（CPUx Data Synchronous Trap Register，`0x19010`）记录数据侧同步 trap 来源（包括 MPR/MPW/MPP/MPN、ALN、MEM、DSE）；**DSTR 已非零时不会更新**，处理新现场前先确认旧标志。
- `DATR`（`0x19018`）记录 DAE 来源；**DATR 非零时后续 DAE 被抑制**。先连同 `DEADD` 保存，再按手册写清 `DATR`。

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

**⑤ Class 0 是架构保留的 MMU 类，TC3xx 无 MMU**
TC3xx 正常运行时不预期发生 VAF/VAP；若调试器显示 Class 0，应先确认实际 TCN、向量表和芯片型号，再按异常故障调查。Class 1 的 MPR/MPW/MPX 属于 CPU MPU 保护，与 MMU 不同。[Infineon KBA: Understanding reactions for each trap class on AURIX TC3XX]

## 应用场景

### 从一次 trap 现场倒推根因

以下流程针对 **TC3xx CPU 自身已进入 trap** 的现场。记录数据所用的 RAM、栈和调用路径也要可用；尤其 Class 3/4 的故障现场，不应先进入会额外消耗 CSA 的普通日志函数。

1. **确认是哪颗 CPU 和哪一类**：停在入口时读该核的 `BTV`、向量位置确定 TCN，立即保存 `D[15]` 的 TIN。仅凭 A11 或“进入了错误处理函数”不能确定异常类型。
2. **保存上下文线索**：记录 `A[11]`、当前 `PCXI/PSW`、`FCX/LCX`，并沿 `PCXI` 所指 upper CSA 取得触发前的 PSW 等上下文；必要时保存相应内存映射/保护组和任务标识。trap 入口已改变当前 `PSW.IO/PRS/CDC`，不要当作触发前配置。普通同步 trap 的 A11 是触发指令；SYS 指向下一条；异步 DAE/DIE 的 A11 是**接下来将执行的指令**，不能拿它直接给之前的 store 或 ECC 访问定罪。[Architecture vol1] Ch6.2.3（p6-4）
3. **按 TCN/TIN 选择证据寄存器**：MPR/MPW/MPP/MPN、ALN、MEM、DSE 先看 `DSTR` 与 `DEADD`；DAE 看 `DATR` 与 `DEADD`；PSE 查 `PSTR`（PMI，Ch5.3.6.3.2）；PIE/DIE 分别看 `PIETR/PIEAR`、`DIETR/DIEAR`。寄存器只能解释**对应的 trap**，不要将 DSTR 误用为所有 Class 4 错误的证据。[TC3xx UM part1] Ch5.3.4.5、Ch5.3.6.3.2、Ch5.3.6.4.4（p5-13～5-14、p5-83～5-84、p5-87～p5-92）
4. **先保存后清标志**：`DSTR` 仅在自身无旧标志时更新；`DATR` 非零时抑制后续 DAE；`DEADD` 只在相关状态有效时解释，并在清 `DSTR/DATR` **之前**读取；若两者同时带旧标志，不能把同一个地址无条件归属当前 TCN/TIN，须结合时间顺序核查。同样，`PIETR.IED/DIETR.IED` 会抑制后续 PIE/DIE，记录地址、状态与故障关联后才按具体手册清标志。**先清后读会丢定位证据**。[TC3xx UM part1] Ch5.3.4.5、Ch5.3.6.4.4（p5-14、p5-90～p5-92）
5. **决定是否允许返回**：只有弄清触发条件、已修正错误且能安全重试时，才考虑 `RFE` 回到同步 trap 的 A11。若原指令没有修复，直接 `RFE` 会反复触发；异步错误的 A11 不定位前一个出错操作；FCU 已失去架构状态，应走故障处理/复位路径。实际安全反应由应用要求和 OS 策略确定。[Architecture vol1] Ch6.2.3、Ch6.3.4（p6-4、p6-9）

> **现场记录建议**：`CPU_ID | TCN | TIN | A11 | PCXI | PSW | FCX | LCX | DSTR | DATR | DEADD | PSTR | PIETR/PIEAR | DIETR/DIEAR | SMU alarm | 当前任务`。这是一份**候选字段清单**，不是要求 FCU handler 逐个读取并格式化输出；按 trap 类别采集所需字段，先保证记录路径自身安全。

### FCD 与 FCU：同一条 CSA 消耗链

以初始化后的空闲 CSA 链表为例（示意位置，不代表固定地址）：

```text
FCX → ... → LCX 指向的 CSA → 预留 CSA-1 → 预留 CSA-2 → ...
          一次上下文保存使用它
                   ↓
               FCD 被触发（原保存动作已完成）
                   ↓
               进入 FCD handler 又占用 1 个 CSA
                   ↓
       若异步 trap 打断 FCD handler，再占用 1 个 CSA
```

- **LCX 不是“最后一个空闲 CSA”**：FCD handler 自身要保存 upper context；异步 trap 可再占一个，因此 LCX 后至少预留两个 CSA。FCD handler 如还执行 `CALL`，需另加预留。[Architecture vol1] Ch6.3.4 FCD（p6-8）
- FCD 说明链表 **almost empty**，是留给 OS/应用扩容或处理的机会；FCU 表示无法完成保存/恢复并已丢失架构状态，两者不是同一个“栈溢出”。异步 handler 若打断 FCD handler，应检查 `SYSCON.FCDSF`，避免再发起普通函数调用。[Architecture vol1] Ch6.3.4 FCD/FCU（p6-8～6-9）
- 本示意不能替代对实际 `FCX` 链是否成环、`LCX` 所在位置、任务切换与 ISR 最坏嵌套深度的校验。

### 具体排障剧本

以下是**预期分支**，实际 TCN/TIN 与寄存器快照以目标型号和现场为准；优先按本节前述流程采证。

#### 1. 空指针访问：MPN 还是别的访存异常

- **触发链**：代码用地址 0 做 load/store → Class 1 / MPN（TIN 6）→ 进入保护类 trap。此处的 0 是**数据有效地址**，不是代码 PC。
- **采证**：读 `A[11]` 找发生访问的指令；在状态有效时读 `DSTR`、`DEADD`，确认 `DEADD=0`；回溯基址寄存器与上游指针赋值。从保存的 upper context 读取**触发前**的 `PSW.PRS`，并核对当时的 MPU 范围配置；trap 入口已将当前 `PSW.PRS` 设为 0。
- **判别与处理**：`A[11]` 是出错指令的位置，`DEADD` 是数据地址；修正空指针或数据流后才允许重试。仅凭 `DSTR.MPE` 无法确定一定是 MPN，应以 TCN/TIN + 地址共同判断。[Architecture vol1] Ch6.3.2；[TC3xx UM part1] Ch5.3.4.5、Ch5.3.6.4.4

#### 2. 指针偏移造成未对齐：ALN

- **触发链**：访问类型要求对齐而有效地址不满足 → Class 2 / ALN（TIN 4）。不应笼统认为所有非 4 字节对齐访问都触发，具体由指令和访问宽度决定。
- **采证**：记录 `A[11]` 的指令及访存宽度、`DSTR.ALN`、`DEADD`，对照结构体布局、指针强转及 CPU 读取 DMA 填充缓冲区时的指针/偏移计算；DMA 自身的访问不会直接触发该 CPU 的 ALN。
- **判别与处理**：区分“地址没对齐”与“对象跨越段边界（MEM）”；修正布局或改用合法宽度的访问，不用盲目跳过原指令。[Architecture vol1] Ch6.3.3；[TC3xx UM part1] Ch5.3.6.4.4

#### 3. MPU 拦截写入或执行：MPW / MPX

- **触发链**：CPU 数据写权限不满足 → Class 1 / MPW（TIN 3）；从不可执行范围取指 → Class 1 / MPX（TIN 4）。
- **采证**：MPW 看 `DSTR.MPE`、`DEADD`、故障指令和触发前保护组；MPX 对照 `A[11]`、执行范围与取指组（按 64-bit fetch group）。trap 进入后 `PSW.PRS` 已切为 0，**handler 中即时读到的 PRS 不是触发时 PRS**，要从保存的上下文中恢复原值。
- **判别与处理**：CPU MPU 对 CPU 发起的访问做保护；若错误由 DMA/其他总线主设备发起，先查对应的 bus MPU/访问保护和总线错误路径，不能先给 CPU 的 MPW 定性。核对 OS 切换保护组时机。[Architecture vol1] Ch6.2.5、Ch6.3.2；[TC3xx UM part1] Ch5.3.4.5、Ch5.3.6.4.4

#### 4. 程序跑飞到无效区域：IOPC / MPX / PSE / PIE

- **触发链**：PC 越界后**不保证**都是 IOPC；取到非法编码可能是 Class 2 / IOPC，违反执行权限可能是 Class 1 / MPX，取指总线错误为 Class 4 / PSE，取指遇不可纠正完整性错误为 Class 4 / PIE。
- **采证**：先按 TCN/TIN 分流；`A[11]` 与 map 文件核对实际代码位置；PSE 记录 `PSTR`（先确认没有旧标志，否则新现场不能覆盖旧值），PIE 记录 `PIETR/PIEAR`，MPX 查原保护组与取指组。还要核查跳转目标的函数指针、返回地址/CSA 链。
- **判别与处理**：`0x36` 填充区只在确认取指**成功且属于该非法编码**后才作为 IOPC 线索；若先发生总线/完整性错误，不能把填充值当根因。[Architecture vol1] Ch6.3.2～6.3.5；[TC3xx UM part1] Ch5.3.4.5、Ch5.3.6.3.2

#### 5. 外设读写报错：DSE 与 DAE 的时间差

- **触发链**：CPU 对外设做 load，返回总线错误 → Class 4 / DSE（TIN 2）；store 或缓存管理/回写错误 → Class 4 / DAE（TIN 3）。
- **采证**：DSE 读 `DSTR.LBE` 等状态 + `DEADD`，将 `A[11]` 关联到 load；DAE 读 `DATR.SBE/CWE/CFE` + `DEADD`，按目标地址定位外设或缓存写回，回看此前的 store 序列。
- **判别与处理**：DAE 属于异步 trap，`A[11]` 不能证明当前指令就是错误写入；先查地址是否有效、外设时钟/访问权限/ENDINIT 配置及目标模块错误状态。留存状态后再清 `DATR`，防止后续同类 DAE 被抑制。[Architecture vol1] Ch6.2.3、Ch6.3.5；[TC3xx UM part1] Ch5.3.6.4.4

#### 6. CPU 访问损坏内存与 DMA 访问损坏内存

- **CPU 分支**：CPU 从受损程序存储取指，出现 PIE（Class 4/TIN 5）；CPU 对受损数据存储执行 load/store，TC3xx 报异步 DIE（Class 4/TIN 6）。分别保存 `PIETR/PIEAR` 或 `DIETR/DIEAR`，不要用 A11 反推 DIE 的故障指令。
- **其他总线主设备分支**：DMA 读到坏的 CPU SRAM，CPU 未参与该笔访问，硬件向请求方返回总线错误并向 SMU 报警；SMU **可按配置**选择 NMI 等反应。记录 DMA 主设备事务、目标地址和 SMU 告警，不应期待“DMA 访问必然让 CPU 产生 DIE”。
- **判别与处理**：CPU trap 的寄存器与 SMU 告警可同时成为线索，但因果链不同；先确认**哪个主设备**发起访问，再选择数据完整性排障路径。不可纠正数据的恢复/安全停机取决于使用场景。[TC3xx UM part1] Ch5.3.4.5、Ch5.3.6.2

#### 7. FreeRTOS 任务切换中 CSA 不足：FCD → FCU

- **触发链**：任务切换/ISR/trap 入口保存上下文时用到 `LCX` 所指 CSA → FCD（Class 3/TIN 1）；若空闲链耗尽而再次保存或保存/恢复失败 → FCU（Class 3/TIN 4）。
- **采证**：在安全路径记录 `FCX/LCX/PCXI`、任务切换位置、近期 ISR 嵌套和 CSA 使用峰值；FCD handler 不要先调用大量日志函数。若 `SYSCON.FCDSF` 表明 FCD 处理中又有异步异常，避免让该处理再消耗 CSA。
- **判别与处理**：FCD 是早期警告，可按 OS 策略补充 CSA 或采取受控故障处理；FCU 已丢失状态，不做普通 `RFE` 重试，最终复位。任务栈余量不能直接证明 CSA 链余量。[Architecture vol1] Ch6.3.4（p6-8～6-9）

#### 8. 系统调用与算术断言：预期 trap 也要分发

- **触发链**：`SYSCALL imm8` → Class 6/TIN=立即数；`TRAPV` 遇 `PSW.V=1` → Class 5/OVF；`TRAPSV` 遇 `PSW.SV=1` → Class 5/SOVF。这些 trap 可由软件主动触发，不等价于硬件损坏。
- **采证**：SYS 记录 `D[15]` 对照 OS 服务号，A11 指向 `SYSCALL` 下一条；断言类查原 `PSW.V/SV`、A11 指向的断言指令和此前算术操作。
- **判别与处理**：SYS handler 必须定义 TIN 分发表和未知服务号行为；OVF/SOVF 由应用的数值范围策略处置，不能只清标志继续运行。[Architecture vol1] Ch6.2.3、Ch6.3.6～6.3.7

#### 9. SMU 请求 NMI：先定位报警源

- **触发链**：SMU 配置将特定告警映射为 NMI → Class 7/TIN 0。NMI 可以源自 CPU 以外的模块；该 CPU 的 A11 仅表示当时将执行的位置。
- **采证**：读 SMU 告警状态及对应反应配置、来源模块错误寄存器，联系当时的 DMA/总线活动；先确认是否存在与告警同源的 CPU trap，不用仅凭 NMI 推断某一条 CPU 指令。
- **判别与处理**：区分“CPU 自身报 PIE/DIE”和“总线主设备访问触发 SMU 告警”；选择故障记录、功能降级或复位须按系统安全策略定。完整 NMI 触发源及各告警映射仍需对目标 TC39x 配置逐项核实。[TC3xx UM part1] Ch5.3.6.2；[Architecture vol1] Ch6.3.8


## 关联笔记

- 启动链：[HW_Boot_AURIX_TC3xx_SSW_START_to_coreX_main.md](../../04_Boot/02_BootROM/HW_Boot_AURIX_TC3xx_SSW_START_to_coreX_main.md) §13.6（BTV/BIV 配置）
- RAM 与 ECC：[AURIX_TC3xx_Mem_RAM_Reset_Init_Report.md](../../02_Memory/01_RAM/AURIX_TC3xx_Mem_RAM_Reset_Init_Report.md) §8
- FreeRTOS 上下文切换：[FreeRTOS_Port_TC3xx_Context_Switch_CSA.md](../../../../02_Middleware_中间件层/02_FreeRTOS/05_Port/01_PortLayer/FreeRTOS_Port_TC3xx_Context_Switch_CSA.md)

## 待补充问题

1. TC3xx 上 NMI 的完整触发源清单（SMU 哪些告警可映射到 NMI）
2. `PIEAR/PIETR`、`DIEAR/DIETR` 的完整位域
3. 各 trap handler 的最小安全实现模板（已有采证顺序；待按编译器、OS 与芯片型号核对可运行代码）
4. Class 0 已确认 TC3xx 无 MMU；后续可补目标型号附录的交叉核验与异常注入验证（不在正常应用中直接触发）

## 参考手册与核验入口

- [Architecture vol1] [TriCore TC1.6.2 Core Architecture Manual Volume 1](https://www.infineon.com/row/public/documents/10/44/infineon-aurix-architecture-vol1-usermanual-en.pdf) Ch6.1～6.4（trap 类别、入口与异常优先级）、Ch7.2（完整性错误）、Ch9.1（FPU）；本文页码沿用手册印刷页码。
- [TC3xx UM part1] [AURIX TC3xx User Manual Part 1](https://www.infineon.com/assets/row/public/documents/10/44/infineon-aurix-tc3xx-part1-usermanual-en.pdf) Ch5.2、Ch5.3.4.5、Ch5.3.6.2、Ch5.3.6.3.2、Ch5.3.6.4.4（CPU/FPU、trap 差异、ECC、PMI/DMI 状态寄存器）。
- [Infineon KBA: Understanding reactions for each trap class on AURIX TC3XX](https://community.infineon.com/t5/Knowledge-Base-Articles/Understanding-reactions-for-each-trap-class-on-AURIX-TC3XX/ta-p/871222)：用于 TC3xx 无 MMU 的厂商明确说明；寄存器细节仍以手册为准。

## 校验记录

| 日期 | 范围 | 方式 | 结论 |
|---|---|---|---|
| 2026-11-27 | 全文：TIN 表、进入状态、优先级、DSTR/DATR、应用场景 | 独立 agent 对抗复核 | 发现 **1 错 / 5 失准 / 3 存疑**，已全部修正：①MPN 定位改用 `DEADD`（A[11] 是 PC，不是故障地址）②"表项不可跨页"→"不可被跨越延伸"③SCE/MEM 的"段内跨界"→"跨越两个段"④FCD 与任务栈解耦⑤ALN 定位改用 `DEADD` + 访问类型规则⑥"无 CPU trap"与 NMI 矛盾⑦表 9 适用范围改为"同一指令的多个同步 trap"⑧补 CDC 上限 64⑨标注 Exception Timer 为 deprecated |
| 2026-11-30 | 增补诊断顺序、寄存器清除时序、FCD/FCU 示例、九个排障剧本及 Class 0/FPU 边界 | 独立 agent 只读对抗复核 + 手册复查 | 发现 1 错 / 4 失准 / 1 边界条件，已修正：①读取触发前 PRS 而非当前 PRS ②区分 handler 当前 PSW 与 upper CSA 原 PSW ③PSTR 引用改为 PMI Ch5.3.6.3.2 ④ALN 仅按 CPU 访问的 DMA 缓冲偏移定位 ⑤无 FPU 的 UOPC 与 CAE 分开 ⑥DEADD 共用及 PSTR 旧标志；具体恢复策略仍须按目标型号、OS 与安全要求验证 |

## 标签

`#TriCore` `#Trap` `#异常处理` `#AURIX` `#TC3xx` `#内核` `#DSTR` `#ECC`

## Agent 整理记录

- 2026-11-27：建立。条文来自 TriCore Architecture vol1 Ch6（p6-1～6-13）与 TC3xx UM part1 Ch5.3.4.5（p5-13～5-14）、Data Trap 寄存器（p5-90～5-91）。
- 2026-11-30：补“现场→证据→判别→处理”链条，区分异步 A11、CPU 与 DMA 主设备；核对官方架构手册/TC3xx 用户手册。
