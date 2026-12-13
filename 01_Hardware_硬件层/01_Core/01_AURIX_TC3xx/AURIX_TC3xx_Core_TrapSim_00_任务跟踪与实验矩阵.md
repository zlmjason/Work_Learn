# AURIX TC3xx TrapSim 任务跟踪：Trap 模拟实验矩阵

## 核心问题

如何在 TC397 + FreeRTOS 工程里，用可控的编译期宏逐个触发 TriCore 的 trap 类/TIN，记录 `TCN/TIN/A11/PSW/PCXI/FCX/LCX` 等现场，系统验证 [Trap 笔记](AURIX_TC3xx_Core_Trap_System_Types_Triggers_Handling.md) 中的“类型—触发条件—响应机制”，同时不破坏 FreeRTOS 的 SYS call yield？

## 结论

1. **独立分支**：外工程 `TC397_Platform_Jason/ADS/FreeRTOS` 的 `study/trap-sim` 分支；master 不动。
2. **宏模型**：`TRAP_SIM_ENABLE` + `TRAP_SIM_CASE` 选择单个 trap；`TRAP_SIM_SYSCALL_ID=0x55` 避开 FreeRTOS yield 的 TIN 0。
3. **接入方式**：不改 iLLD；打开 `IFX_CFG_EXTEND_TRAP_HOOKS`，用 `Ifx_Cfg_Trap.h` 把类级 hook 收到 `TrapSim_OnTrap()`；SYS hook 保留 `vPortSyscallHandler()`。
4. **裸机触发**：不做 FreeRTOS 任务；`core0_main()` 在 `vTaskStartScheduler()` 之前直接调用 `TrapSim_Run()`。SYS 用例返回后继续启动调度器，其余用例停在 `__debug()`。
5. **Phase A 已上板（SYS / MPN）**：SYS 返回后 OS 正常；MPN 记录到 faulting PC、`DSTR.MPE=1` 后停在 `__debug()`；ALN / IOPC / OVF / SOVF 待逐案验证。
6. **分批次**：Phase A 安全可停；Phase B 保护/总线；Phase C 上下文/ECC/NMI。能安全模拟的都要做，但 Batch C 必须先有复位/恢复流程。

## 背景

用户手上有 TC397 TFT 板，已有 FreeRTOS 工程和 Trap 笔记。目标不是写一个“万能 trap handler”，而是把每个 trap 的触发条件、向量入口、硬件现场和返回路径做成可重复实验，服务于硅前/硅后验证中的 trap 定位能力。工程是 TASKING/ADS；iLLD 已提供 trap 向量表和 hook，FreeRTOS 已占用 Class 6 TIN 0 做任务让出，必须避开。

## 关键机制

### 1 分支与文件

| 项     | 内容                                                                          |
| ------ | ----------------------------------------------------------------------------- |
| 分支   | `study/trap-sim`（从 `master` 拉出）                                      |
| 外工程 | `C:\Users\11064\Desktop\TC397_Platform_Jason\ADS\FreeRTOS`                  |
| 新增   | `TrapSim/TrapSim_Cfg.h`、`TrapSim/TrapSim.h`、`TrapSim/TrapSim.c`       |
| 新增   | `Configurations/Ifx_Cfg_Trap.h`                                             |
| 修改   | `Configurations/Ifx_Cfg.h`（`IFX_CFG_EXTEND_TRAP_HOOKS` + SYS hook）      |
| 修改   | `Cpu0_Main.c`（`TRAP_SIM_ENABLE` 时在调度器启动前调用 `TrapSim_Run()`） |

### 2 宏与触发方式

```c
#define TRAP_SIM_ENABLE             1
#define TRAP_SIM_CASE               TRAP_SIM_CASE_SYS
#define TRAP_SIM_SYSCALL_ID         0x55
#define TRAP_SIM_ALLOW_DESTRUCTIVE  0
```

- `TRAP_SIM_ENABLE=0`：普通 FreeRTOS 构建，不调用 TrapSim。
- `TRAP_SIM_CASE`：每构建只选一个 case；Batch A 见 `TrapSim_Cfg.h`。
- `TRAP_SIM_SYSCALL_ID=0x55`：SYS 模拟 ID；**0 是 FreeRTOS portYIELD**，不能占用。
- **触发点**：`core0_main()` → `IfxCpu_waitEvent()` 之后、`xTaskCreate()` 之前 → `TrapSim_Run()`。不创建任务、不依赖调度器；SYS 用例返回后正常启动 FreeRTOS。

### 3 Hook 链

```text
iLLD IfxCpu_Trap_vectorTable0
  → IfxCpu_Trap_<class>Error()
    → IFX_CFG_CPU_TRAP_*_HOOK
      → TrapSim_OnTrap()       // 记录 g_trapSimLog
    → IFX_CFG_CPU_TRAP_DEBUG   // 非 SYS：__debug() 停现场
    → rslcx / rfe

SYS:
  → IFX_CFG_CPU_TRAP_SYSCALL_CPU0_HOOK
    ├─ tId == 0 → vPortSyscallHandler(0)   // 直接调用，保持 CALL_DEPTH=2
    └─ tId != 0 → TrapSim_OnSyscall()
                    → TrapSim_OnTrap()
                    → vPortSyscallHandler(tId)  // default 分支，不切换
```

**关键约束：ID 0 不能多一层函数调用。** FreeRTOS 端口用 `configSYSCALL_CALL_DEPTH=2` 从 CSA 链上定位被中断任务的上下文；它按“trap handler → `vPortSyscallHandler` → `vPortSyscallYield`”这条链校准。若 `TrapSim_OnSyscall` 插在中间，实际多一帧，`vPortSaveContext()` 会保存错误的 CSA，调度器启动后第一次 yield 就会破坏上下文，表现为 OS 不跑/跑飞。因此 `Ifx_Cfg.h` 对 ID 0 直接调 `vPortSyscallHandler(0)`，TrapSim 只处理非 0 的模拟 ID。

### 4 现场记录

`volatile TrapSim_Log g_trapSimLog` 字段：

```text
magic, seq, tAddr, tId, tClass, tCpu,
psw, pcxi, fcx, lcx,
dstr, datr, deadd
```

调试器 watch `g_trapSimLog`；`magic=0x54524150`（"TRAP"）。Phase A 先记录基础字段；DSTR/DATR/DEADD 已带读，Phase B/C 再按类别补 PSTR/PIE/DIE/SMU。

**寄存器读取依据**：`__mfcr(CPU_DSTR/CPU_DATR/CPU_DEADD)` 使用 CSFR 地址 `0x9010/0x9018/0x901C`；TriCore TC1.6.2 Architecture vol1 Table 21「Core Special Function Registers (CSFR)」明确列出这三个地址（p.183–185）。本次编译生成 `mfcr d15,#36880/#36888/#36892`（即 0x9010/0x9018/0x901C，`Debug/TrapSim/TrapSim.src`），证明工具链接受该 CSFR 地址。iLLD 的内存映射别名 `CPU0_DSTR` @ `0xF8819010` 指向同一寄存器；`__mfcr` 读当前核，多核场景优于硬编码的 `CPU0_*` 别名。`Ifx_Cfg_Trap.h` 的类级 hook 在 iLLD 清标志之前调用，读到的是 trap 现场值。

## 实验矩阵

> 状态：✅ 已上板（SYS）· ✅ 已编译（其余 Phase A 待上板）· 🟡 计划中 · ❌ 不安全/不适用。
> 触发方式以 TC397 + 当前 FreeRTOS 工程为准；“停现场”指 iLLD `__debug()` 停在 trap 入口。

| Class | TIN    | 名称           | 触发方式                 | 批次 | 状态                           |
| ----- | ------ | -------------- | ------------------------ | ---- | ------------------------------ |
| 0     | 0/1    | VAF/VAP（MMU） | TC3xx 无 MMU             | —   | ❌ 不适用                      |
| 1     | 1      | PRIV           | 用户模式执行特权指令     | B    | 🟡                             |
| 1     | 2      | MPR            | MPU 读保护               | B    | 🟡                             |
| 1     | 3      | MPW            | MPU 写保护               | B    | 🟡                             |
| 1     | 4      | MPX            | MPU 取指保护             | B    | 🟡                             |
| 1     | 5      | MPP            | User-0 访问外设段        | B    | 🟡                             |
| 1     | 6      | MPN            | 读地址 0                 | A    | ✅ 已上板                      |
| 1     | 7      | GRWP           | 写全局寄存器             | B    | 🟡                             |
| 2     | 1      | IOPC           | 非法 opcode `0x36`     | A    | ✅                             |
| 2     | 2      | UOPC           | 未实现指令               | B    | 🟡                             |
| 2     | 3      | OPD            | 奇寄存器对               | B    | 🟡                             |
| 2     | 4      | ALN            | 非对齐 32-bit 访问       | A    | ✅ 已上板（读/写）            |
| 2     | 5      | MEM            | 跨段/CSFR/CSA 非法       | B    | 🟡                             |
| 3     | 1      | FCD            | CSA 将耗尽               | C    | 🟡                             |
| 3     | 2      | CDO            | 调用深度溢出             | C    | 🟡                             |
| 3     | 3      | CDU            | 调用深度下溢             | C    | 🟡                             |
| 3     | 4      | FCU            | FCX 空/上下文失败        | C    | ❌ 不可恢复，只做故障注入/复位 |
| 3     | 5      | CSU            | PCX 空                   | C    | 🟡                             |
| 3     | 6      | CTYP           | 上下文类型不符           | C    | 🟡                             |
| 3     | 7      | NEST           | 调用深度非 0 时 RFE      | C    | 🟡                             |
| 4     | 1      | PSE            | 非法取指/取指总线错      | B    | 🟡                             |
| 4     | 2      | DSE            | 非法 load                | B    | 🟡                             |
| 4     | 3      | DAE            | 非法 store               | B    | 🟡                             |
| 4     | 4      | CAE            | 协处理器错误/FPU 异常    | B/C  | 🟡                             |
| 4     | 5      | PIE            | 取指 ECC 不可纠          | C    | 🟡（需 MTU/SMU）               |
| 4     | 6      | DIE            | 数据 ECC 不可纠          | C    | 🟡（需 MTU/SMU）               |
| 4     | 7      | TAE            | 时间保护超时             | C    | 🟡（deprecated）               |
| 5     | 1      | OVF            | 溢出后 `trapv`         | A    | ✅                             |
| 5     | 2      | SOVF           | sticky 溢出后 `trapsv` | A    | ✅                             |
| 6     | 0–255 | SYS            | `__syscall(0x55)`      | A    | ✅ 已上板                      |
| 7     | 0      | NMI            | SMU alarm                | C    | 🟡（需 SMU 配置）              |

### 读/写变体：MPN 与 ALN

MPN 和 ALN 都是**同步 trap**，且 **load 和 store 共用同一个 TIN**：

| Trap | 触发范围 | TIN 是否区分读写 |
|---|---|---|
| MPN | 对有效地址 0 的 **load 或 store** | ❌ 都是 Class 1 TIN 6 |
| ALN | 数据访问地址不满足对齐要求（**load 或 store**） | ❌ 都是 Class 2 TIN 4 |

也就是说：

- `tId` / `tClass` 只能告诉你“是 MPN/ALN”，不能告诉你“是读还是写”。
- `DSTR` 的 `MPE` / `ALN` 是**错误类型位**，不是方向位；`DATR` 也没有“读/写”方向字段。
- 要区分读/写，最直接的证据是 **A11 指向的 faulting instruction**：反汇编看它是 `ld.*` 还是 `st.*`。

因此矩阵按读/写拆成四个变体，分别记录，不能只做读就下结论：

| 变体 | 触发代码 | 预期 Class/TIN | 重点对比 |
|---|---|---|---|
| `MPN_R` | `value = *(volatile uint32 *)0x0u;` | 1 / 6 | 已做；`DSTR.MPE=1`、`DEADD=0` |
| `MPN_W` | `*(volatile uint32 *)0x0u = 0x12345678u;` | 1 / 6 | store 的 `DSTR/DEADD/DATR` 是否与读不同 |
| `ALN_R` | `value = *(volatile uint32 *)(buffer + 1);` | 2 / 4 | 已上板；`DSTR.ALN=1`、`DEADD=buffer+1` |
| `ALN_W` | `*(volatile uint32 *)(buffer + 1) = 0x12345678u;` | 2 / 4 | 已上板；与读变体同 TIN/DSTR，DEADD 同样非零 |
| `WORD_HALF_R` | `value = *(volatile uint32 *)(buffer + 2);` | 不应 trap | 控制实验：2 字节对齐的字读；待上板 |
| `WORD_HALF_W` | `*(volatile uint32 *)(buffer + 2) = 0x12345678u;` | 不应 trap | 控制实验：2 字节对齐的字写；待上板 |

实现计划：

- `ALN_R` / `ALN_W` 均已上板；下一步做“半字对齐 + 32-bit 访问”的控制实验，确认不 trap。
- `TRAP_SIM_CASE_MPN_W` 也已加入；ALN_W 之后切 MPN_W。
- 每个变体记录后复位；MPN/ALN 在写入内存前就 trap，理论上没有副作用，但仍按“停现场 + 复位”处理。

> 结论：**“同步”是 trap 的时序属性，不是读写属性；读写是否不同，要靠单独的用例和 A11 指向的指令来验证。**

## 实验记录：SYS（Class 6）

| 项          | 内容                                                                                                                   |
| ----------- | ---------------------------------------------------------------------------------------------------------------------- |
| 日期        | 2026-12-13                                                                                                             |
| 工程 / 分支 | `TC397_Platform_Jason/ADS/FreeRTOS`，`study/trap-sim`                                                              |
| 构建        | ELF 3,387,208 B / HEX 60,405 B（17:02:34）；analyze 41 pass / 1 warn / 0 fail                                          |
| 用例        | `TRAP_SIM_CASE_SYS`，`__syscall(0x55)`                                                                             |
| 触发点      | `core0_main()`，`vTaskStartScheduler()` 之前                                                                       |
| 指令编码    | `0x008550AD`（小端 `AD 50 85 00`，字节按**地址从左到右递增**排列），`SYSCALL` RC 格式，TIN=`const9[7:0]` |
| 预期        | Class 6，TIN=0x55；`TrapSim_OnSyscall()` 记录后 `rfe` 返回；OS 继续启动                                            |
| 实测        | trap 记录后正常返回；FreeRTOS 调度器启动，OS 恢复运行                                                                  |
| 结论        | ✅ SYS trap 路径与 FreeRTOS yield 共存正常                                                                             |

> **字节序读法**：`AD 50 85 00` 按**地址从左到右递增**书写，即 `0x80001B84=AD`、`0x80001B85=50`、`0x80001B86=85`、`0x80001B87=00`；CPU 按小端把低地址字节当最低字节，拼回 32-bit 字 `0x008550AD`。

### 现场寄存器（`g_trapSimLog`）

> 2026-12-13 实测值，调试器 watch `g_trapSimLog`（对象地址 `0x70004068`）。

| 字段       | 实测值         | 说明                                             |
| ---------- | -------------- | ------------------------------------------------ |
| `magic`  | `0x54524150` | "TRAP"，日志有效                                 |
| `seq`    | `0x00000001` | 第 1 次 trap                                     |
| `tAddr`  | `0x80001B88` | SYSCALL 后一条指令（返回 PC）                    |
| `tId`    | `0x00000055` | 与 `TRAP_SIM_SYSCALL_ID` 一致                  |
| `tClass` | `0x00000006` | Class 6 SYSCALL                                  |
| `tCpu`   | `0x00000000` | CPU0                                             |
| `psw`    | `0x0C000A82` | IO=2 supervisor，IS=1，CDE=1，CDC=2              |
| `pcxi`   | `0x00170E75` | 解码 CSA 地址 `0x70039D40`                     |
| `fcx`    | `0x00070E76` | 解码 CSA 地址 `0x70039D80`（下一个空闲）       |
| `lcx`    | `0x00070EED` | 解码 CSA 地址 `0x7003BB40`（距 CSA 末尾 3 个） |
| `dstr`   | `0x00000000` | SYS 不置数据错误位                               |
| `datr`   | `0x00000000` | 与 SYS 无关                                      |
| `deadd`  | `0x00000000` | 与 SYS 无关                                      |

### 现场解读

1. **`tAddr = 0x80001B88` 是返回地址，不是故障地址。** `SYSCALL` 位于 `0x80001B84`（4 字节编码），手册明确“trap return PC will be the instruction following the SYSCALL instruction”，实测 A11 正好是 `0x80001B84 + 4`。这与 ALN/MPN 等同步故障 trap 的 A11 语义不同，Phase A 后面要逐项对照。
2. **PSW `0x0C000A82`**：`IO[11:10]=10b` 为 Supervisor；`IS[9]=1` 表示 trap 已切到共享中断栈；`CDE[7]=1`、`CDC[6:0]=2`，正好对应读取点之前的两层 C 调用：`IfxCpu_Trap_systemCall_Cpu0` → `TrapSim_OnSyscall` → `TrapSim_OnTrap`；`C/V/SV/AV=0`，`SAV=1`。
3. **CSA 指针解码**：`PCXI → 0x70039D40`、`FCX → 0x70039D80`、`LCX → 0x7003BB40`，具体拆位与链表含义见下节。
4. **DSTR/DATR/DEADD 全 0**：SYS 不是数据访问错误，三个数据 trap 现场寄存器不参与；后续 MPN/ALN 应能看到 DSTR 对应位置位。

### CSA 指针解码（详细）

**CSA 是什么**：Context Save Area，固定 **64 字节 = 16 字**，地址低 6 位恒为 0。每个 CSA 存一份 upper 或 lower context；`PCXI.UL` 标记类型（0=lower，1=upper）。

**寄存器怎么存地址**：PCXI/FCX/LCX 不直接放 32 位地址，而是拆成两段：

| 字段                           | 位域        | 宽度 | 作用                                       |
| ------------------------------ | ----------- | ---: | ------------------------------------------ |
| `PCXS` / `FCXS` / `LCXS` | `[19:16]` |    4 | 段地址（segment）                          |
| `PCXO` / `FCXO` / `LCXO` | `[15:0]`  |   16 | 偏移，单位是 **64 字节**（CSA 大小） |

换算公式（与 iLLD `pxPortCsaToAddress()` 一致）：

```text
addr = (S << 28) | (O << 6)
```

**三个实测值拆解**：

| 寄存器   | 原始值         | S       |          O |       解码地址 | CSA 序号 |               含义 |  |
| -------- | -------------- | ------- | ---------: | -------------: | -------- | -----------------: | - |
| `PCXI` | `0x00170E75` | `0x7` | `0x0E75` | `0x70039D40` | 5        | 当前正在使用的 CSA |  |
| `FCX`  | `0x00070E76` | `0x7` | `0x0E76` | `0x70039D80` | 6        |     下一个空闲 CSA |  |
| `LCX`  | `0x00070EED` | `0x7` | `0x0EED` | `0x7003BB40` | 125      |         耗尽预警线 |  |

计算过程：

```text
PCXI: 0x0E75 << 6 = 0x39D40 -> 0x70000000 | 0x39D40 = 0x70039D40
FCX : 0x0E76 << 6 = 0x39D80 -> 0x70000000 | 0x39D80 = 0x70039D80
LCX : 0x0EED << 6 = 0x3BB40 -> 0x70000000 | 0x3BB40 = 0x7003BB40
```

**“序号”怎么来的**：序号不是硬件字段，是我用 CSA 数组基址算出来的可视化编号。map 里：

```text
__CSA0     = 0x70039C00
__CSA0_END = 0x7003BC00
csa_tc0    = 0x2000 字节
```

每个 CSA 64 字节，所以：

```text
index = (解码地址 - 0x70039C00) / 0x40
总 CSA 数 = 0x2000 / 0x40 = 128（index 0..127）

PCXI: (0x70039D40 - 0x70039C00) = 0x140 -> 0x140/0x40 = 5
FCX : (0x70039D80 - 0x70039C00) = 0x180 -> 0x180/0x40 = 6
LCX : (0x7003BB40 - 0x70039C00) = 0x1F40 -> 0x1F40/0x40 = 125
```

也可以直接用 PCXO 算相对序号：数组基址对应的 PCXO 是 `0x70039C00 >> 6 = 0x0E70`，所以 `index = PCXO - 0x0E70`。例如 PCXI 的 `0x0E75 - 0x0E70 = 5`。两种算法结果一致。

**PCXI 的其他位**（`0x00170E75`）：

| 字段     | 位域        | 值              | 含义                                                 |
| -------- | ----------- | --------------- | ---------------------------------------------------- |
| `RES`  | `[31:30]` | `00`          | 保留                                                 |
| `PCPN` | `[29:22]` | `0`           | 前一个 CPU 优先级                                    |
| `PIE`  | `[21]`    | `0`           | 前一个中断使能状态                                   |
| `UL`   | `[20]`    | **`1`** | **Upper Context**（CALL 保存的 upper context） |
| `PCXS` | `[19:16]` | `7`           | 段 7                                                 |
| `PCXO` | `[15:0]`  | `0x0E75`      | 偏移                                                 |

注意：这里的 `PCXI` 指向的是**当前函数调用的 upper context**（`UL=1`），不是 trap 入口 `SVLCX` 保存的 lower context；lower context 在 CSA 链的更深处。这也是为什么读到的 `PSW.CDC=2`——链上确实有两层 C 调用。

#### Upper / Lower Context 内容

CSA 固定 16 字（64 字节），一个字都不浪费；word 0 固定是 Link Word（PCXI 格式）。两种上下文的字布局由 `STUCX` / `STLCX` 指令定义（vol2 `3-370` / `3-369`，PDF p.416 / p.415）：

**Upper Context**（中断、trap、CALL 自动保存；`RFE`/`RET` 恢复）

| word | 寄存器 | 说明 |
|---:|---|---|
| 0 | `PCXI` | Link Word |
| 1 | `PSW` | 程序状态字 |
| 2 | `A10` | SP |
| 3 | `A11` | RA（返回地址） |
| 4–7 | `D8`–`D11` | 数据寄存器 |
| 8–11 | `A12`–`A15` | 地址寄存器 |
| 12–15 | `D12`–`D15` | 数据寄存器 |

**Lower Context**（`SVLCX`/`BISR` 显式保存；`RSLCX` 恢复）

| word | 寄存器 | 说明 |
|---:|---|---|
| 0 | `PCXI` | Link Word |
| 1 | `A11` | RA（返回地址） |
| 2–3 | `A2`–`A3` | 地址寄存器 |
| 4–7 | `D0`–`D3` | 数据寄存器 |
| 8–11 | `A4`–`A7` | 地址寄存器 |
| 12–15 | `D4`–`D7` | 数据寄存器 |

几个容易混淆的点：

- **trap 入口保存的是 upper context**（硬件自动），随后 iLLD 向量里的 `SVLCX` 再保存 lower context；退出时先 `RSLCX` 恢复 lower，再 `RFE` 恢复 upper。
- **`PCXI.UL` 标记当前 CSA 里存的是 upper 还是 lower**：`UL=1` 是 upper，`UL=0` 是 lower。实测 `PCXI=0x00170E75` 的 `UL=1`，说明它指向的是当前 C 调用保存的 upper context；trap 现场更深的 lower context 在 PCX 链的下一环。
- **两个 A11 不是同一个阶段的值**，这是最容易混淆的地方：

  | 阶段 | A11 的内容 | 写入位置 |
  |---|---|---|
  | 事件发生前 | 当前代码的 LR（返回到它自己的调用者） | 当前 A11 |
  | 保存 upper context | 上述 LR 被存进 upper CSA | upper CSA word 3 |
  | 保存 upper 之后 | 硬件把 A11 更新为**本次事件的返回 PC** | 当前 A11 |
  | 向量执行 `SVLCX` | 更新后的 A11 被存进 lower CSA | lower CSA word 1 |
  | handler 读 `__getA11()` | 本次事件的返回 PC（与 lower CSA word 1 相同） | 当前 A11 |

  更新规则（vol1 4-4，p.51）：CALL = 函数返回地址；同步故障 trap = faulting instruction 的 PC；SYSCALL / 异步 trap / 中断 = 下一条指令的 PC。

  所以本用例里：

  - **trap 入口由硬件保存的那份 upper context** 的 A11 是**被中断代码** `TrapSim_Trigger` 的 LR，即 `TrapSim_Run()` 里 `call TrapSim_Trigger` 的下一条指令 `0x80001B82`（`TrapSim_Run` 的 `ret`），**不是** trap 返回地址；
  - lower context 的 A11 才是 SYSCALL 更新后的返回 PC `0x80001B88`；
  - `TrapSim_OnTrap()` 里的 `__getA11()` 读的是当前 A11，也就是 lower 里保存的这个值。

  补充：日志里的 `PCXI` 指向的是 `TrapSim_OnTrap` 自己的 upper context（CALL 保存），它的 A11 是返回到 `TrapSim_OnSyscall` 的 LR；trap 入口保存的那份 upper context 属于 `TrapSim_Trigger`，A11 是返回到 `TrapSim_Run` 的 LR。两份 upper 的 A11 都是“上一层代码的 LR”，都不是 `0x80001B88`；只有 lower 的 A11 是 SYSCALL 更新后的返回 PC。

  退出时的顺序也对应：`RSLCX` 先恢复 lower（含 A11=`0x80001B88`），`RFE` 用这个 A11 分支回 SYSCALL 的下一条指令，同时恢复 upper context（其中 A11 恢复成被中断代码原来的 LR）。
- **upper context 的寄存器不继承**：handler 入口只有 A10、A11、PSW、PCXI（trap 时还有 D15 的 TIN）有架构定义值，其他 upper 寄存器必须先写后读；lower context 的寄存器则像全局寄存器，handler 用到时必须自己保存/恢复。

**FCX / LCX 的链表含义**：

- `FCX` 是空闲 CSA 链表的**头**，总是指向一个可用 CSA；每个空闲 CSA 的第一个字存放“下一个空闲 CSA”的 PCXI 格式链接。
- `CALL` / `SVLCX` / `BISR` 保存上下文时，从 `FCX` 摘走一个 CSA，`FCX` 前进到链表下一个；`PCXI` 指向刚摘走的 CSA。
- `RET` / `RSLCX` / `RFE` 恢复上下文时，把 CSA 还回空闲链表。
- `LCX` 是**耗尽预警线**：一次保存后如果 `FCX == LCX`，触发 Class 3 TIN 1 的 FCD（Free Context List Depletion）。
- 本例 `PCXI` 与 `FCX` 正好相差 `0x40`（一个 CSA），说明当前调用刚摘走 index 5，空闲链头在 index 6；`LCX` 在 index 125，CSA 区共 `0x2000 / 0x40 = 128` 个，后面还留 index 126、127 两个余量，符合 iLLD 初始化时把 LCX 设在 `numOfCsa - 3` 的“last but 2”布局。
- 因此当前 CSA 余量充足，距离 FCD 还很远；这也解释了为什么 SYS 用例可以安全返回。

## 实验记录：MPN（Class 1 TIN 6）

| 项 | 内容 |
|---|---|
| 日期 | 2026-12-13 |
| 构建 | ELF 3,387,336 B / HEX 60,417 B（18:23:43）；analyze 41 pass / 1 warn / 0 fail |
| 用例 | `TRAP_SIM_CASE_MPN`（`TRAP_SIM_ENABLE=1`） |
| 触发代码 | `volatile uint32 value = *(volatile uint32 *)0x0u;` |
| 生成代码 | `TrapSim_Trigger @0x80001B84`：`sub.a` → `ld.w d15,0x0` → `st.w` → `ld.w` → `ret`；faulting load 预计 `0x80001B86` |
| 预期 | Class 1 / TIN 6；A11 = faulting instruction 的 PC；`DSTR.MPE=1`；`__debug()` 停住 |
| 实测 | ✅ 全部符合预期：`tAddr=0x80001B86`、`tId=6`、`tClass=1`、`DSTR=0x00080000` |

### 现场寄存器（`g_trapSimLog`）

> 2026-12-13 实测，调试器 watch `g_trapSimLog`（对象地址 `0x70004068`）。

| 字段 | 实测值 | 说明 |
|---|---|---|
| `magic` | `0x54524150` | "TRAP"，日志有效 |
| `seq` | `0x00000001` | 第 1 次 trap |
| `tAddr` | `0x80001B86` | **faulting `ld.w` 的 PC**，不是下一条 |
| `tId` | `0x00000006` | MPN |
| `tClass` | `0x00000001` | Class 1 Internal Protection |
| `tCpu` | `0x00000000` | CPU0 |
| `psw` | `0x0C000A81` | IO=2 supervisor，IS=1，CDE=1，CDC=1 |
| `pcxi` | `0x00170E74` | 解码 CSA 地址 `0x70039D00`，index 4 |
| `fcx` | `0x00070E75` | 解码 CSA 地址 `0x70039D40`，index 5 |
| `lcx` | `0x00070EED` | 解码 CSA 地址 `0x7003BB40`，index 125 |
| `dstr` | `0x00080000` | bit19 `MPE=1` |
| `datr` | `0x00000000` | MPN 不置数据错误位 |
| `deadd` | `0x00000000` | 与故障地址 0 一致（无法区分“未更新”） |

### 现场解读

1. **A11 语义与 SYS 形成对照**：`tAddr=0x80001B86` 正好是 `TrapSim_Trigger` 里 `ld.w d15,0x0` 的地址（`0x80001B84+2`），符合“同步故障 trap 的 A11 = faulting instruction PC”；SYS 则是下一条指令 `0x80001B88`。
2. **`DSTR=0x00080000`**：bit19 `MPE` 置位，正是 Memory Protection Error；`DATR/DEADD=0` 说明 MPN 不走数据错误地址寄存器路径，或者地址 0 与“未更新”同值，需后续非零地址用例（ALN/DSE）区分。
3. **`PSW.CDC=1`，比 SYS 少 1**：MPN 的调用链是 `IfxCpu_Trap_internalProtectionError` → `TrapSim_OnTrap`（1 层 CALL）；SYS 是 `IfxCpu_Trap_systemCall_Cpu0` → `TrapSim_OnSyscall` → `TrapSim_OnTrap`（2 层 CALL）。CDC 正好反映这个差异。
4. **CSA 链也整体早一个 CSA**：MPN `PCXI index=4 / FCX index=5`，SYS 是 `5 / 6`；同样是一个 CALL 层的差异，PCXI/FCX 仍相差 `0x40`。这进一步验证了 CSA 链与调用深度的关系。
5. **调用栈**：`TrapSim_OnTrap` ← `IfxCpu_Trap_internalProtectionError` ← `TrapSim_Trigger`（0x80001B86）← `TrapSim_Run` ← `core0_main`；与 Phase A 裸机触发点一致，调度器尚未启动（`pxCurrentTCB=0`、`xTickCount=0`）。

### `DSTR.MPE`（bit19）是什么

`DSTR` = **Data Synchronous Trap Register**，数据同步 trap 的原因寄存器；iLLD 里 `CPU_DSTR` 的 CSFR 地址是 `0x9010`，也可以用内存映射别名 `CPU0_DSTR` @ `0xF8819010` 读。本次是用 `__mfcr(CPU_DSTR)` 读的。

`DSTR` 的关键位（`IfxCpu_regdef.h`）：

| 位 | 字段 | 含义 |
|---:|---|---|
| 0 | `SRE` | Scratch Range Error |
| 1 | `GAE` | Global Address Error |
| 2 | `LBE` | Load Bus Error |
| 3 | `DRE` | Local DLMU Range Error |
| 6 | `CRE` | Cache Refill Error |
| 14 | `DTME` | DTAG MSIST Error |
| 15 | `LOE` | Load Overlay Error |
| 16 | `SDE` | Segment Difference Error |
| 17 | `SCE` | Segment Crossing Error |
| 18 | `CAC` | CSFR Access Error |
| **19** | **`MPE`** | **Memory Protection Error** |
| 20 | `CLE` | Context Location Error |
| 24 | `ALN` | Alignment Error |

`0x00080000` 的二进制是：

```text
0000 0000 0000 1000 0000 0000 0000 0000
                    ↑
                  bit19
```

也就是 `1 << 19`，只有 `MPE` 置位。它的含义是：**这次数据访问触发了内存保护错误**。MPN 是“访问地址 0”的 null-address 保护错误，所以落在 `MPE` 这一类。

但注意：**`MPE=1` 不能单独区分 MPN / MPR / MPW / MPX / MPP**——这几个 Class 1 数据保护 trap 都可能置 `MPE`，真正区分它们的是 `tId`（TIN）：

| TIN | 名称 | 含义 |
|---:|---|---|
| 2 | MPR | MPU 读保护 |
| 3 | MPW | MPU 写保护 |
| 4 | MPX | MPU 取指保护 |
| 5 | MPP | User-0 访问外设段 |
| **6** | **MPN** | **访问地址 0** |

所以本次判断链是：

```text
tClass = 1  → 内部保护类
tId    = 6  → 具体是 MPN
DSTR   = 0x00080000 → MPE=1，确认是数据内存保护错误
```

`DSTR` 的字段是 `rwh`（read / write-1-to-clear）：读出来是当前 trap 原因，写 1 清除对应位。iLLD 的 hook 在清标志之前调用，所以我们读到的是现场值。本次每个用例只触发一次 trap、随后复位，不存在多个 trap 标志叠加的问题；如果以后要连续捕获多个 trap，读完 `DSTR` 后要写 1 清掉，避免下一次看到旧标志。

### `__debug()` 是什么、为什么非 SYS 用例会停住

`__debug()` 是编译器 intrinsic，对应 TriCore 的 **`DEBUG` 指令**（指令集手册 vol2 `3-84`，PDF p.130）：

```text
If the Debug mode is enabled (DBGSR.DE == 1), cause a Debug Event;
otherwise execute a NOP.
```

- **调试器已连接、`DBGSR.DE=1`**：`DEBUG` 触发 Debug Event，CPU 进入调试模式，调试器停在现场。
- **没有调试器、`DBGSR.DE=0`**：`DEBUG` 当 NOP 执行。

iLLD 的默认配置：

```c
#ifndef IFX_CFG_CPU_TRAP_DEBUG
 #define IFX_CFG_CPU_TRAP_DEBUG __debug()
#endif
```

非 SYS 的 trap handler 顺序：

```c
IFX_CFG_CPU_TRAP_*_HOOK(trapWatch);   // TrapSim_OnTrap() 记录
IFX_CFG_CPU_TRAP_DEBUG;               // __debug() 停住
__asm("rslcx");
__asm("rfe");
```

为什么要有这一停：同步故障 trap 的 `rfe` 返回地址是 **faulting instruction**。如果不停，handler 直接 `rfe` 回去，会重新执行同一条故障指令，再次触发同一个 trap，形成死循环。所以 iLLD 默认让调试器停在 trap 现场，方便看 `g_trapSimLog`、CSA、PSW。

SYS 是例外：SYSCALL 的返回地址是**下一条指令**，iLLD 的 `IfxCpu_Trap_systemCall_Cpu0()` 只调 hook，然后直接 `rslcx; rfe`，**没有** `IFX_CFG_CPU_TRAP_DEBUG`。所以 SYS 能记录后继续跑；MPN/ALN 等非 SYS 用例会停在 `__debug()`。

实际影响：

- 接调试器跑非 SYS 用例：停在 `__debug()`，记录后**复位**，不要点“继续”。
- 不接调试器直接上电：`__debug()` 是 NOP，handler 会 `rfe` 回 faulting instruction，表现为反复 trap/卡死，不会自动恢复。
- `__debug()` 只是调试辅助，不是恢复机制；产品代码不能靠它，应该复位、降级或进入安全状态。

### 与 SYS 的关键对照

| 项 | SYS 实测 | MPN 实测 |
|---|---|---|
| Class / TIN | 6 / 0x55 | 1 / 6 |
| A11 语义 | SYSCALL 下一条指令 `0x80001B88` | faulting instruction `0x80001B86` |
| DSTR | `0` | `0x00080000`（MPE=1） |
| PSW.CDC | `2` | `1`（少一层 CALL） |
| PCXI / FCX index | `5 / 6` | `4 / 5`（早一个 CSA） |
| 返回 | `rfe` 返回，OS 继续 | `__debug()` 停住，记录后复位 |

> 非 SYS 用例停在 iLLD 的 `__debug()`；记录后复位，不要继续跑——继续会重新执行 `ld.w d15,0x0`，再次触发 MPN。

## 实验记录：ALN（Class 2 TIN 4）

| 项 | 内容 |
|---|---|
| 日期 | 2026-12-13 |
| 构建 | ELF 3,387,364 B / HEX 60,465 B（20:39:55）；analyze 41 pass / 1 warn / 0 fail |
| 用例 | `TRAP_SIM_CASE_ALN` |
| 触发代码 | `volatile uint8 buffer[8]={0}; volatile uint32 value = *(volatile uint32 *)(buffer+1);` |
| 生成代码 | `TrapSim_Trigger @0x80001B84`，size `0x24`；含 `ld.w d15,[a10]1`（非对齐 load） |
| 预期 | Class 2 / TIN 4；A11 = faulting `ld.w` 的 PC；`DSTR.ALN=1`（bit24）；`DEADD` = buffer+1（非零） |
| 实测 | ✅ 全部符合预期：`tAddr=0x80001B9E`、`tId=4`、`tClass=2`、`DSTR=0x01000000`、`DEADD=0x700395F1` |

### 现场寄存器（`g_trapSimLog`）

| 字段 | 实测值 | 说明 |
|---|---|---|
| `magic` | `0x54524150` | "TRAP"，日志有效 |
| `seq` | `0x00000001` | 第 1 次 trap |
| `tAddr` | `0x80001B9E` | faulting `ld.w d15,[a10]1` 的 PC |
| `tId` | `0x00000004` | ALN |
| `tClass` | `0x00000002` | Class 2 Instruction Errors |
| `tCpu` | `0x00000000` | CPU0 |
| `psw` | `0x0C000A81` | IO=2 supervisor，IS=1，CDE=1，CDC=1 |
| `pcxi` | `0x00170E74` | 解码 CSA 地址 `0x70039D00`，index 4 |
| `fcx` | `0x00070E75` | 解码 CSA 地址 `0x70039D40`，index 5 |
| `lcx` | `0x00070EED` | 解码 CSA 地址 `0x7003BB40`，index 125 |
| `dstr` | `0x01000000` | bit24 `ALN=1` |
| `datr` | `0x00000000` | 未置数据错误位 |
| `deadd` | `0x700395F1` | 非对齐数据地址（DSPR 栈区，末位 1） |

### 现场解读

1. **A11 指向 faulting instruction**：`tAddr=0x80001B9E` 位于 `TrapSim_Trigger`（`0x80001B84`，size `0x24`）内，对应生成的 `ld.w d15,[a10]1`；不是下一条指令。与 MPN 的 `0x80001B86` 语义一致。
2. **`DSTR=0x01000000`**：bit24 `ALN=1`，Class 2 的 alignment error；`DATR=0`，说明 ALN 不通过数据异步错误寄存器报告。
3. **`DEADD=0x700395F1`**：非零，位于 DSPR 栈区，末位为 1，正好是 `buffer+1` 的非对齐特征。这确认了 **ALN 会更新 DEADD**；也反过来说明 MPN 的 `DEADD=0` 更可能是“地址 0”而非“未更新”，但仍需 MPN_W 写变体进一步区分。
4. **PSW/CSA 与 MPN 相同**：`CDC=1`、PCXI/FCX index 4/5。两者 handler 深度相同（`IfxCpu_Trap_*Error` → `TrapSim_OnTrap` 一层 CALL），所以 CDC 和 CSA 位置一致；与 SYS 的 CDC=2、5/6 形成对照。
5. **调用栈**：`TrapSim_OnTrap` ← `IfxCpu_Trap_instructionError` ← `TrapSim_Trigger`（0x80001B9E）← `TrapSim_Run` ← `core0_main`；调度器未启动（`pxCurrentTCB=0`、`xTickCount=0`）。

### ALN 对齐规则（TriCore）

ALN 的规则在 [Architecture vol1] **2.2.1 Alignment Requirements（p.2-4 / PDF p.18）**，Table 1（非外设空间）和 Table 2（外设空间）。ALN trap 描述在 6.3.3（PDF p.78），明确指向这一节。

**非外设空间**（DSPR/PSPR/LMU/Flash 等普通数据内存）：

| 访问类型 | 访问宽度 | 地址对齐要求 |
|---|---|---:|
| Load/Store 数据寄存器 | Byte | 1 字节 |
| Load/Store 数据寄存器 | Half-word | 2 字节 |
| **Load/Store 数据寄存器** | **Word** | **2 字节** |
| **Load/Store 数据寄存器** | **Double-word** | **2 字节** |
| Load/Store 地址寄存器 | Word | 4 字节 |
| Load/Store 地址寄存器 | Double-word | 4 字节 |
| `SWAP.W` / `LDMST` | Word | 4 字节 |
| `CMPSWAP.W` / `SWAPMSK.W` | Word | 4 字节 |
| `ST.T` | Byte | 1 字节 |
| Context load/store/restore/save | 16×32-bit | **64 字节** |

**外设空间**（自然对齐，更严格）：

| 访问类型 | 访问宽度 | 地址对齐要求 |
|---|---|---:|
| Load/Store 数据寄存器 | Byte | 1 字节 |
| Load/Store 数据寄存器 | Half-word | 2 字节 |
| Load/Store 数据寄存器 | Word | **4 字节** |
| Load/Store 数据寄存器 | Double-word | **8 字节** |
| Load/Store 地址寄存器 | Word | 4 字节 |
| Load/Store 地址寄存器 | Double-word | 8 字节 |
| `SWAP.W` / `LDMST` / `ST.T` | Word | 4 字节 |
| `CMPSWAP.W` / `SWAPMSK.W` | Word | 4 字节 |
| Context load/store/restore/save | 16×32-bit | **不允许** |

几个容易踩的点：

- **普通内存里的 32-bit `ld.w`/`st.w` 只要求 2 字节对齐，不要求 4 字节对齐**。所以 `buffer+2`（偶地址、非 4 字节对齐）不会触发 ALN；`buffer+1`（奇地址）才会。本次 ALN_R/ALN_W 用 `buffer+1`，正好违反 2 字节对齐。
- **地址寄存器**的 load/store 要求 4 字节对齐；`SWAP.W`/`LDMST`/`CMPSWAP.W`/`SWAPMSK.W` 也要求 4 字节对齐。
- **Context 操作**（`SVLCX`/`RSLCX`/`STLCX`/`LDLCX`/`STUCX`/`LDUCX`）要求 16 字（64 字节）对齐；CSA 本身就是 64 字节对齐。
- **外设空间**必须自然对齐：word 4 字节、double-word 8 字节；context 操作在外设空间不允许。
- 手册文字说“外设空间 double-word 可以 word 对齐”，但 Table 2 写 8 字节；这是一处 🟡 手册自身不一致，实际以 Table 2 和具体外设手册为准。
- ALN 还可能由 **circular buffer** 的 size/length/index 不合法触发，见手册 “Circular Addressing”（p.9）。

所以：**“数据读写有对齐需求”是对的，但不是简单粗暴的“32 位必须 4 字节对齐”**；TriCore 普通内存对数据寄存器访问只要求半字对齐，外设空间和原子/地址寄存器/Context 操作才更严格。

### 与 MPN 的关键对照

| 项 | MPN 实测 | ALN 实测 |
|---|---|---|
| Class / TIN | 1 / 6 | 2 / 4 |
| 故障类型 | 地址 0（MPN） | 非对齐地址（ALN） |
| A11 | `0x80001B86`（faulting `ld.w`） | `0x80001B9E`（faulting `ld.w`） |
| DSTR | `0x00080000`（MPE） | `0x01000000`（ALN） |
| DEADD | `0`（地址 0，歧义） | `0x700395F1`（buffer+1，非零） |
| PSW.CDC / PCXI/FCX | `1` / `4/5` | `1` / `4/5` |
| 返回 | `__debug()` 停住 | `__debug()` 停住，记录后复位 |

> ALN 用例继续跑会重新执行那条非对齐 `ld.w`；记录后复位。

## 实验记录：ALN_W（Class 2 TIN 4，写变体）

| 项 | 内容 |
|---|---|
| 日期 | 2026-12-13 |
| 构建 | ELF 3,387,300 B / HEX 60,473 B（21:02:19）；analyze 41 pass / 1 warn / 0 fail |
| 用例 | `TRAP_SIM_CASE_ALN_W` |
| 触发代码 | `volatile uint8 buffer[8]={0}; *(volatile uint32 *)(buffer+1) = 0x12345678u;` |
| 生成代码 | `TrapSim_Trigger @0x80001B84`，size `0x28`；含对 `buffer+1` 的非对齐 store |
| 预期 | Class 2 / TIN 4；A11 = faulting `st.w` 的 PC；`DSTR.ALN=1`；`DEADD` = buffer+1（非零） |
| 实测 | ✅ 符合预期：`tAddr=0x80001BA6`、`tId=4`、`tClass=2`、`DSTR=0x01000000`、`DEADD=0x700395F9` |

### 现场寄存器（`g_trapSimLog`）

| 字段 | 实测值 | 说明 |
|---|---|---|
| `magic` | `0x54524150` | "TRAP"，日志有效 |
| `seq` | `0x00000001` | 第 1 次 trap |
| `tAddr` | `0x80001BA6` | 非对齐 `st.w` 的 PC |
| `tId` | `0x00000004` | ALN |
| `tClass` | `0x00000002` | Class 2 Instruction Errors |
| `tCpu` | `0x00000000` | CPU0 |
| `psw` | `0x0C000A81` | IO=2 supervisor，IS=1，CDE=1，CDC=1 |
| `pcxi` | `0x00170E74` | 解码 CSA 地址 `0x70039D00`，index 4 |
| `fcx` | `0x00070E75` | 解码 CSA 地址 `0x70039D40`，index 5 |
| `lcx` | `0x00070EED` | 解码 CSA 地址 `0x7003BB40`，index 125 |
| `dstr` | `0x01000000` | bit24 `ALN=1` |
| `datr` | `0x00000000` | 未置数据错误位 |
| `deadd` | `0x700395F9` | 非对齐数据地址（DSPR 栈区，末位 9） |

### 现场解读

1. **读写共用 TIN，但 A11 指令不同**：ALN_R 的 `tAddr=0x80001B9E` 对应 `ld.w`；ALN_W 的 `tAddr=0x80001BA6` 对应 `st.w`。`tId=4` / `tClass=2` 完全相同，说明方向不编码在 TIN 里。
2. **`DSTR=0x01000000` 与 `DATR=0`**：读写都只置 `ALN` 位，不置 `DATR`。
3. **`DEADD=0x700395F9`**：非零、奇地址、DSPR 栈区，与 `buffer+1` 一致；写变体同样更新 `DEADD`。
4. **PSW/CSA 与 ALN_R/MPN 一致**：`CDC=1`、PCXI/FCX index 4/5；handler 深度相同，方向不影响上下文层数。
5. **调用栈**：`TrapSim_OnTrap` ← `IfxCpu_Trap_instructionError` ← `TrapSim_Trigger`（0x80001BA6）← `TrapSim_Run` ← `core0_main`。

### ALN_R vs ALN_W 对照重点

| 项 | ALN_R 实测 | ALN_W 实测 |
|---|---|---|
| TIN / Class | 4 / 2 | 4 / 2（相同） |
| A11 指令 | `0x80001B9E`（`ld.w`） | `0x80001BA6`（`st.w`） |
| DSTR | `0x01000000` | `0x01000000`（相同） |
| DEADD | `0x700395F1` | `0x700395F9`（非零、同量级） |
| DATR | `0` | `0` |
| PSW.CDC / PCXI/FCX | `1` / `4/5` | `1` / `4/5` |

> 写变体同样在真正写入内存前 trap；记录后复位。

## 控制实验：半字对齐的 32-bit 读写

目的：验证手册 2.2.1 的规则——**非外设空间的 32-bit 数据访问只要求 2 字节对齐**。`buffer+2` 是偶地址（2 字节对齐，但不是 4 字节对齐），预期 **不触发 ALN**。

| 用例 | 触发代码 | 预期 |
|---|---|---|
| `TRAP_SIM_CASE_WORD_HALF_R` | `value = *(volatile uint32 *)(buffer + 2);` | 不 trap；marker 置位；OS 继续 |
| `TRAP_SIM_CASE_WORD_HALF_W` | `*(volatile uint32 *)(buffer + 2) = 0x12345678u;` | 不 trap；marker 置位；OS 继续 |

判定方法：

- `g_trapSimLog.seq == 0`、`tId == 0`：没有 trap 进入 logger。
- `g_trapSimControlDone == 0xC0DE0001`：控制访问确实执行到了（不是被优化掉）。
- OS 继续运行（调度器启动）。
- 如果反而看到 `seq=1`、`tId=4`、`tClass=2`、`DSTR=0x01000000`，说明该访问被硬件判成 ALN，和手册规则冲突，需要查生成的指令/地址。

当前构建（`WORD_HALF_R`）：

| 项 | 内容 |
|---|---|
| 构建 | ELF 3,387,960 B / HEX 60,534 B（21:11:01）；analyze 41 pass / 1 warn / 0 fail |
| 生成代码 | `TrapSim_Trigger @0x80001B90`，size `0x34`；含 `ld.w d15,[a10]2`（2 字节对齐） |
| 预期 | 不 trap；`seq=0`、`tId=0`、`g_trapSimControlDone=0xC0DE0001`；OS 正常运行 |

> 对照：`buffer+1`（奇地址）触发 ALN_R/ALN_W；`buffer+2`（偶地址）应正常完成。这个控制实验把“2 字节对齐”规则从文档结论变成板上证据。

## Phase A 运行方法

1. **编译**：关闭 ADS GUI，在知识库根目录运行
   `py -3 .claude/skills/aurix-build-analyze/scripts/build.py --mode headless --analyze`
   （技能说明见 `.claude/skills/aurix-build-analyze/SKILL.md`；非商业 TASKING 许可禁止脱离 IDE 单独跑 `cctc`，会报 `F104`。）
   - 首次新增 `TrapSim/` 目录时，ADS 资源树不认识它，headless 会漏编并报 `unresolved external: TrapSim_Run`；需用 `-import file:/C:/.../FreeRTOS` 重新注册（本次已做一次，并已把 `_src_capture/` 排除出构建）。后续只改 `TRAP_SIM_CASE` 不需要再 import。
   - 若构建进程卡住不退出，见技能 `gotchas.md` 第 16 条。
2. 确认 `TrapSim/` 被编译、`Configurations/Ifx_Cfg.h` 已打开 `IFX_CFG_EXTEND_TRAP_HOOKS`。
3. 选 case：修改 `TrapSim/TrapSim_Cfg.h` 的 `TRAP_SIM_CASE`，重新编译。
4. 下载并运行；调试器 watch `g_trapSimLog`。
5. 非 SYS case：`__debug()` 停在 trap 入口；记录后**复位**，不要继续跑（会重复触发）。
6. SYS case：`tId=0x55` 记录后经 `rfe` 返回 `core0_main()`，继续创建任务并启动调度器；FreeRTOS yield 仍走 `tId=0`。
7. 每个 case 记录：`TCN/TIN/A11/PSW/PCXI/FCX/LCX/DSTR/DATR/DEADD`，与 Trap 笔记的“现场记录建议”对照。

## 风险与边界

- **IOPC**：`__asm(".half 0x0036")` 依赖 TASKING 汇编器对 `.half` 的支持；若编译报错，需要换 raw halfword 写法。
- **ALN/OVF/SOVF**：编译器优化可能改变指令序列；必须看反汇编确认 `ld.w`/`add`/`trapv` 真的生成，且 `PSW.V/SV` 未被中间指令清掉。
- **MPN**：地址 0 访问必须用 `volatile` 防优化；若被拆成字节访问，可能不触发 MPN。
- **非 SYS trap**：iLLD 的 `__debug()` 后仍会 `rslcx/rfe`；继续执行会重入。Batch A 以“停现场 + 复位”为准，不承诺恢复。
- **Batch C**：FCD/FCU/CDO/CDU/NEST、PIE/DIE、NMI 可能丢上下文或复位；必须先有 `TRAP_SIM_ALLOW_DESTRUCTIVE` + 复位流程。
- **FreeRTOS SYS**：TIN 0 必须由 `Ifx_Cfg.h` 直接调用 `vPortSyscallHandler(0)`，不能经 `TrapSim_OnSyscall` 多一层；`configSYSCALL_CALL_DEPTH=2` 按原始调用链校准，多一帧会让 `vPortSaveContext()` 取错 CSA，调度器启动后第一次 yield 就破坏上下文（本次已修）。

## 进度与批次

| 日期       | 批次    | 内容                                                                                                                                                                      | 状态             |
| ---------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- |
| 2026-12-13 | 准备    | 读 Trap 笔记、iLLD trap hook、FreeRTOS SYS 端口；建 `study/trap-sim`                                                                                                    | ✅               |
| 2026-12-13 | Phase A | 落 `TrapSim` 模块、`Ifx_Cfg_Trap.h`、`Cpu0_Main.c` 裸机调用                                                                                                         | ✅ 代码；⏳ 上板 |
| 2026-12-13 | Phase A | headless 构建通过（ELF 3,387,016 B / HEX 60,364 B / map 1,303,950 B）；analyze 41 pass / 1 warn / 0 fail                                                                  | ✅ 编译          |
| 2026-12-13 | Phase A | 修复 TIN 0 调用深度后重编（TrapSim 只收非 0 ID；删 `IfxCpu_Trap.src/.o` 强制重编）；ELF 3,387,208 B / HEX 60,405 B / map 1,303,967 B；analyze 41 pass / 1 warn / 0 fail | ✅ 编译          |
| 2026-12-13 | Phase A | SYS 0x55 上板复测：trap 记录后正常返回，FreeRTOS 调度器启动，OS 恢复运行                                                                                                  | ✅ 上板          |
| 2026-12-13 | Phase A | 切 MPN（Class 1 TIN 6），删 `Debug/TrapSim` 产物强制重编；ELF 3,387,336 B / HEX 60,417 B（18:23:43）；analyze 41/1/0                                                     | ✅ 编译，待上板 |
| 2026-12-13 | Phase A | MPN 上板：`tAddr=0x80001B86`（faulting `ld.w`）、`tId=6`、`tClass=1`、`DSTR=0x00080000`（MPE）、CDC=1；停在 `__debug()`                                              | ✅ 上板          |
| 2026-12-13 | Phase A | 切 ALN（Class 2 TIN 4），强制重编；ELF 3,387,364 B / HEX 60,465 B（20:39:55）；生成 `ld.w d15,[a10]1`；analyze 41/1/0                                                   | ✅ 编译，待上板 |
| 2026-12-13 | Phase A | ALN 上板：`tAddr=0x80001B9E`（faulting `ld.w`）、`tId=4`、`tClass=2`、`DSTR=0x01000000`（ALN）、`DEADD=0x700395F1` | ✅ 上板          |
| 2026-12-13 | Phase A | 增加并编译 ALN_W（非对齐 store）；ELF 3,387,300 B / HEX 60,473 B（21:02:19）；analyze 41/1/0                                                     | ✅ 编译，待上板 |
| 2026-12-13 | Phase A | ALN_W 上板：`tAddr=0x80001BA6`（`st.w`）、`tId=4`、`tClass=2`、`DSTR=0x01000000`、`DEADD=0x700395F9`；与 ALN_R 同 TIN/DSTR | ✅ 上板          |
| 2026-12-13 | Phase A | 增加 WORD_HALF_R/W 控制实验并编译 R：`ld.w d15,[a10]2`；ELF 3,387,960 B / HEX 60,534 B（21:11:01）；analyze 41/1/0 | ✅ 编译，待上板 |
| 待定       | Phase A | ALN/IOPC/OVF/SOVF 逐个验证                                                                                                                                                | ⏳               |
| 待定       | Phase B | PRIV/MPR/MPW/MPX/MPP/GRWP/UOPC/OPD/MEM/PSE/DSE/DAE/CAE                                                                                                                    | ⏳               |
| 待定       | Phase C | FCD/CDO/CDU/FCU/CSU/CTYP/NEST/PIE/DIE/TAE/NMI                                                                                                                             | ⏳               |

## 待补充问题

1. TASKING 对 `.half`、`trapv`、`trapsv`、`__syscall` 的实际编译结果；需要一次 build 验证（构建入口已固化为 `aurix-build-analyze` 技能的 headless 模式）。
2. Phase B 的 MPU 区域/用户模式切换方案；PRIV 需要安全地从 Supervisor 切 User 再返回。
3. DSE/DAE 的“安全非法地址”选择；不能选会挂总线或触发 SMU 复位的地址。
4. PIE/DIE 是否用 MTU 注入；需要确认 TC397 的 MTU/SMU 路径和是否可恢复。
5. NMI 的 SMU alarm 配置；是否会直接复位。
6. 现场记录是否要加 `PSTR/PIETR/PIEAR/DIETR/DIEAR/SMU alarm`；按批次补，避免现场读错寄存器。

## 应用场景

- **Trap 机制学习**：逐个触发 SYS/MPN/ALN/IOPC/OVF/SOVF，现场对照 Trap 笔记的 TCN/TIN/A11/PSW/PCXI/FCX/LCX。
- **硅前/硅后验证准备**：把“trap 类型 → 触发条件 → 现场寄存器 → 期望反应”做成可重复用例，后续可迁移到真实芯片验证。
- **FreeRTOS 端口回归**：确认新增 trap hook 后，TIN 0 的任务让出仍然正常，不把调度打坏。
- **新人训练/评审**：用同一分支和宏矩阵讲解“trap 与 interrupt 的区别、向量表、RFE 返回”。

## 关联笔记

- [AURIX TC3xx Trap 系统：类型、触发条件与响应机制](AURIX_TC3xx_Core_Trap_System_Types_Triggers_Handling.md)
- [FreeRTOS 总体学习与实践方案](../../../02_Middleware_中间件层/02_FreeRTOS/FreeRTOS_00_总体学习与实践方案.md)
- [WORKBENCH](../../../WORKBENCH.md)

## 标签

`#AURIX` `#TC3xx` `#Trap` `#TrapSim` `#FreeRTOS工程` `#验证实验` `#study/trap-sim`

## Agent 整理记录

- 2026-12-13：建 `study/trap-sim` 分支；落 Phase A 代码与 hook；建立本跟踪页。尚未编译/上板；Batch B/C 只列矩阵，不落破坏性触发。
- 2026-12-13：按用户要求把 TrapSim 从 FreeRTOS 任务改为裸机入口 `TrapSim_Run()`，在 `core0_main()` 启动调度器前触发；`__mfcr(CPU_DSTR/DATR/DEADD)` 的 CSFR 地址依据 Architecture vol1 Table 21（p.183–185）核实。
- 2026-12-13：headless 构建通过。踩到的坑已固化到 `aurix-build-analyze` 技能 gotchas 第 14–16 条（`_src_capture` 重复定义、新增目录漏编、`-import` URI 与进程挂起）。
- 2026-12-13：定位上板后 OS 不跑的原因——`TrapSim_OnSyscall` 插进 FreeRTOS yield 路径，使 `configSYSCALL_CALL_DEPTH=2` 的 CSA 链错位；改为 `Ifx_Cfg.h` 对 TIN 0 直接调 `vPortSyscallHandler(0)`，TrapSim 只收非 0 ID，重新编译。
- 2026-12-13：用户上板复测确认 SYS 用例后 OS 正常启动，修复有效。其余五个 Phase A 用例待逐案验证。
- 2026-12-13：新增「实验记录：SYS」小节，记录构建、指令编码、预期/实测结论；`g_trapSimLog` 现场寄存器表待用户从调试器补入。
- 2026-12-13：补入 SYS 实测值（`g_trapSimLog` @ `0x70004068`）：`tId=0x55`、`tClass=6`、`tAddr=0x80001B88`（SYSCALL 返回 PC）、`PSW=0x0C000A82`、`PCXI/FCX/LCX` 解码到 CSA 区、`DSTR/DATR/DEADD=0`；现场解读见该节。
- 2026-12-13：切 MPN（Class 1 TIN 6），删 `TrapSim.src/.o/.d` 强制重编；生成代码为 `ld.w d15,0x0`（TrapSim_Trigger 0x80001B84，faulting load 预计 0x80001B86）；ELF/HEX 18:23:43，analyze 41/1/0。待上板记录 `tAddr/DSTR.MPE/DATR/DEADD`。
- 2026-12-13：MPN 上板实测：`tAddr=0x80001B86`（faulting PC）、`tId=6`、`tClass=1`、`DSTR=0x00080000`（MPE）、`DATR/DEADD=0`；`PSW.CDC=1`、PCXI/FCX index 4/5，比 SYS 少一层 CALL/一个 CSA，符合预期。
- 2026-12-13：切 ALN（Class 2 TIN 4），强制重编；生成 `ld.w d15,[a10]1`（TrapSim_Trigger @0x80001B84，size 0x24）；ELF/HEX 20:39:55，analyze 41/1/0。待上板记录 `tAddr/DSTR.ALN/DEADD`。
- 2026-12-13：ALN 上板实测：`tAddr=0x80001B9E`（faulting PC）、`tId=4`、`tClass=2`、`DSTR=0x01000000`（ALN）、`DEADD=0x700395F1`（buffer+1，非对齐）；CDC=1、PCXI/FCX 4/5 与 MPN 一致。DEADD 非零确认 ALN 更新数据错误地址。
- 2026-12-13：增加 `TRAP_SIM_CASE_MPN_W` / `TRAP_SIM_CASE_ALN_W` 读写变体；当前切 ALN_W，生成非对齐 store，ELF/HEX 21:02:19，analyze 41/1/0。待上板对比 DEADD/DATR。
- 2026-12-13：ALN_W 上板实测：`tAddr=0x80001BA6`（`st.w`）、`tId=4`、`tClass=2`、`DSTR=0x01000000`、`DATR=0`、`DEADD=0x700395F9`；与 ALN_R 同 TIN/DSTR/CDC/CSA，方向只体现在 A11 指令。
- 2026-12-13：增加 WORD_HALF_R/W 控制实验（buffer+2，2 字节对齐的字读写），加 `g_trapSimControlDone=0xC0DE0001` 完成标记；当前编译 WORD_HALF_R，生成 `ld.w d15,[a10]2`，ELF/HEX 21:11:01。
