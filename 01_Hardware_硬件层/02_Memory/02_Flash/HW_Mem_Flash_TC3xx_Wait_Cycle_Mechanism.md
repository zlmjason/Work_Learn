# TC3xx PFlash 等待周期与读时序：机制、配置与验证

## 核心问题

Flash 读一次为什么要"等"？TC3xx 上等待周期由谁决定、数值是多少、怎么算怎么配？温度/电压/工艺角怎么影响它，数据手册和车规标准各管哪一层？配错了会以什么形式暴露，硬件和软件各有哪些坑？

## 结论（一页速查）

| 问题 | 答案 |
|---|---|
| 等待周期是什么 | 把 Flash 的**物理读出时间**（ns）换算成**整数时钟周期**的适配值 |
| 谁来定 | `DMU_HF_PWAIT`：`RFLASH`/`RECC`（Operation）、`CFLASH`/`CECC`（Cranking）；**Error 模式继承进入前的模式** |
| 怎么算 | `读周期 = max(2, ceil(tPF × f))`；`RFLASH/CFLASH` 写 `周期 − 1`（0 与 1 都算 2）；`RECC/CECC` 实际 1…8，写值 = 实际 − 1（写 0 表示 1 周期） |
| 数值 | `tPF = 30 ns`、`tPFECC = 10 ns`；cranking（VDDP3 2.6 V）`tPF_low_VDDP3 = 60 ns` |
| Cranking 算法 | **只用 60 ns 算 `CFLASH`**；`CECC` 仍按 `tPFECC = 10 ns` 算（DS 没有 cranking 专用 ECC 值） |
| 计数时钟 | PFlash 按 `fFSI2` 计；`FSI2DIV` 合法值只有 `01B`（= fSRI），SSW 执行后生效 |
| CPU 看到什么 | 数据读 `5 + PWS`、取指（预取缓冲）未命中 `2 + PWS`、**本地预取缓冲命中 3（不加 PWS）**；本地 SRI 为 `10+PWS / 9+PWS / 6`，远端为 `13+PWS / 12+PWS / 9` |
| 什么时候必须改 | **改频率之前**；进入 Cranking 之前（软件写 `HF_CCONTROL.CRANKING`） |
| 配错的表现 | 两条不同链路：**配置位翻转**→`HF_PWAIT` 的 ECC → read path monitor → SMU；**周期配小**→数据不稳定 → SBER/DBER/MULTIFAIL 或静默错误 |

## 关键机制（总览）

```text
Flash 阵列物理读出时间 tPF（工艺/电压/温度决定，最大 30 ns）
        │  与时钟周期 T = 1/f 比较
        ▼
读周期 = max(2, ceil(tPF × f))    ← f 取 fFSI2（= fSRI）；寄存器最小 2 周期
        │  写入"周期 − 1"
        ▼
PWS（当前模式生效值：Operation→RFLASH，Cranking→CFLASH）
        │  与访问路径基础开销相加
        ▼
CPU 停顿：数据读 5+PWS / 取指未命中 2+PWS / 本地命中 3
        │  周期不足时
        ▼
数据未稳定即采样 → 数据 ECC（SBER/DBER/MULTIFAIL）或静默错误
```

**三个数**：`30 ns`（正常）、`60 ns`（cranking，仅用于 `CFLASH`）、`10 ns`（ECC）。
**一条规则**：先改等待周期，再改时钟。

## 背景

### 读通路

```text
CPU ──请求──► PFI（含预取缓冲）──► PFRWB（ECC）──► PFLASH Bank 阵列
CPU ◄──数据── PFI ◄────────────── PFRWB ◄────────── Bank
```

- **PFI**：每个 PFlash bank 有一条点对点连接（DPI）到某个 CPU；**预取缓冲在 PFI 内**。

  > ⚠ 术语：Table 71 的 "buffer hit/miss" 指 **PFI 里的预取缓冲**，不是 CPU 缓存。TC3xx 上三者并存，语义不同：
  >
  > | 结构 | 位置 | tag/替换 | 失效方式 |
  > |---|---|---|---|
  > | 预取缓冲 | PFI（Flash 接口） | 无，按地址流顺序投机 | 擦写后自动失效 / 复位 |
  > | 程序缓存 ICACHE | CPU 侧 | 有 tag、有替换 | 显式 invalidate |
  > | 程序行缓冲 | CPU 侧 | 单行、无替换 | `PBINV` |
  >
  > 把预取缓冲当成 cache，会误以为需要 cache 维护操作——这是实质性误导。
- **PFRWB**：负责 ECC 检测/纠正，把数据回送给 PFI。
- 本地 CPU 走 DPI；其他主设备经 SRI（远端多一跳）。

### 数据组织与访问粒度

| 项 | 值 | 依据 |
|---|---|---|
| 编程页 | 32 Byte（PFlash；DFlash 8 Byte） | Ch6 |
| 突发编程 | 256 Byte | Ch6 |
| Load Page 装配缓冲 | 256 Byte（PFlash）/ 32 Byte（DFlash） | Ch6 命令说明 |
| **ECC 粒度** | **256-bit 块** | Ch6：错误只按 256-bit 块上报 |
| 总线传输 | cacheable 用 **BTR4（4×64-bit）**；non-cacheable 数据为 **minimum width** | Ch6 Table 141/142 |

### ECC 方案

| 存储 | 方案 | 能力 |
|---|---|---|
| PFlash | **DECTED** | 单/双比特纠正；三比特检测 |
| DFlash | **TECQED** | 单/双/三比特纠正；四比特检测 |

## 2 Why：为什么需要等待周期

### 2.1 一次读在芯片里发生了什么

```text
地址锁存 → 行解码 → 字线建立 → 单元读出电流 → 位线建立 → sense amp 判决 → ECC 校验 → 返回
```

- 每段都有物理延时，总量由工艺、供电、温度决定，**不随时钟变**。
- 数据手册给的是最大值：`tPF = 30 ns`、`tPFECC = 10 ns`。

> 🟡 行解码/字线/sense amp 属通用 NOR Flash 原理，手册未逐段展开。

### 2.2 时间与周期的错配

```text
f = 200 MHz → T = 5 ns   → 30 ns 需要 6 个周期
f = 300 MHz → T = 3.33 ns → 30 ns 需要 9 个周期
```

周期数必须按**最坏访问时间 ÷ 当前周期**向上取整，且**最小 2 周期**（寄存器无法表示 1 周期）。

### 2.3 配少了会怎样：两条不同的失败链

**数据读路径**（经 PFRWB）：

- 单比特错误：**纠正，并产生 SBER 告警**（可由 `CPUx_FLASHCON2.RECDIS = 01B` 抑制告警）
- 双比特错误：**纠正（DECTED 可纠 2-bit），并产生 DBER 告警**
- 多比特（3-bit 及以上）：`MULTIFAIL` + 总线错误，不可纠

**取指预取路径**（被丢弃的预取数据）：

- ECC 错的数据被丢弃、**不记录、不触发 SMU 告警**——这条路径上的问题最隐蔽
- 软件只能通过后续取指行为（重取、变慢）间接感知

**ECC 不是 100% 兜底**：DECTED 能检测 1/2/3 比特，但存在未检测模式；时序不足可能产生"合法码字"或静默错误。因此等待周期必须按最坏值配，而不是指望 ECC 兜底。

## 3 What：TC3xx 的实现

### 3.1 数据手册参数与工作条件

[TC39xB DS] Table 3-70（**Preliminary Target V0.6，2017**；量产以正式版为准）：

| 参数 | 符号 | 最大值 | DS 原文条件 |
|---|---|---|---|
| Program Flash access delay | `tPF` | **30 ns** | see RFLASH of DMU register HF_PWAIT |
| Program Flash ECC delay | `tPFECC` | **10 ns** | see RECC and CECC of DMU register HF_PWAIT |
| Program Flash access delay（cranking） | `tPF_low_VDDP3` | **60 ns** | see register DMU_HF_PWAIT.CFLASH |
| Data Flash access delay | `tDF` | 100 ns | see RFLASH of DMU register HF_DWAIT |
| Data Flash ECC delay | `tDFECC` | 20 ns | see RECC of DMU register HF_DWAIT |

工作条件（Table 3-3）：

| 参数 | 范围 |
|---|---|
| 环境温度 `TA` | −40…125 °C（SAK）/ 150 °C（SAL 带封装）/ 170 °C（SAL 无封装） |
| 结温 `TJ` | −40…150 °C（SAK）/ 170 °C（SAL） |
| `VDDP3` | 2.97…3.63 V（正常）；**2.6…3.63 V（cranking，读性能下降）** |
| `fSRI` / `fFSI2` | 最高 300 MHz |
| `fFSI` | 20…100 MHz |

注意 DS 原话是"refer to these operating conditions, **unless otherwise noticed**"——cranking 的 60 ns 就是那个"otherwise"。

### 3.2 寄存器：`DMU_HF_PWAIT`（0x68，System Reset 值 `0x0716_040B`）

| 字段 | 位 | 模式 | 编码 | 实际周期 |
|---|---|---|---|---|
| **RFLASH** | [5:0] | Operation（Error 继承） | `00H`→2、`01H`→2、`02H`→3 … `3FH`→64 | value + 1（0 也按 2） |
| **RECC** | [10:8] | Operation（Error 继承） | `000B`→1 … `111B`→8 | value + 1 |
| **CFLASH** | [21:16] | Cranking（Error 继承） | 同 RFLASH | value + 1（0 也按 2） |
| **CECC** | [26:24] | Cranking（Error 继承） | 同 RECC | value + 1 |

**Error 模式不单独定义等待周期**：进入 Error Mode 时，读取周期**继承进入前模式**的设置（Operation 用 `RFLASH/RECC`，Cranking 用 `CFLASH/CECC`）。

复位值解码：

| 字段 | 原始值 | 实际周期 |
|---|---|---|
| RFLASH | `0x0B` = 11 | **12** |
| RECC | `0x4` = 4 | **5** |
| CFLASH | `0x16` = 22 | **23** |
| CECC | `0x7` = 7 | **8** |

`RFLASH/CFLASH = 0` 与 `= 1` 都表示 2 周期；`RECC/CECC = 0` 表示 1 周期。

### 3.3 CPU 侧看到的周期（Table 71，p.4-33）

`PWS` = 当前模式生效的 PFlash 等待周期（Operation→`RFLASH` 实际值，Cranking→`CFLASH` 实际值）。**下表按 Operation 模式给出**；Cranking 下预取被关闭（Demand 子模式），命中 3 周期不能作为持续命中假设：

| 访问类型 | 本地 CPU | 本地 SRI | 远端 SRI |
|---|---|---|---|
| 数据读 PFlash | 5 + PWS | 10 + PWS | 13 + PWS |
| 取指（**预取缓冲**未命中） | 2 + PWS | 9 + PWS | 12 + PWS |
| 取指（**预取缓冲**命中） | **3** | 6 | 9 |
| ECC 纠正（仅可纠正错误时）※ | + `RECC` 实际周期（复位 5） | 同左 | 同左 |

按复位值 `PWS = 12` **推算**：本地 17/14/3，本地 SRI 22/21/6，远端 25/24/9。

※ ECC 不是 Table 71 的原行：脚注只说"纠正延迟仅在需要纠正时产生"，周期数来自 `HF_PWAIT.RECC`（p.6-91）。

**路径差值**（按表直接相减）：本地 CPU→本地 SRI 为 +5/+7/+3；本地 SRI→远端恒为 +3（机制未分解，推断 🟡）；本地 CPU→远端合计 +8/+10/+6。

### 3.4 计数时钟：fFSI2、fSRI、fFSI

三处表述看似不同（p.6-22 说 fSRI、p.6-44 说 fFSI2、p.6-91 说 SRI clock），查 `SCU_CCUCON0` 后解决：

- `FSI2DIV[27:26]`：**唯一合法值 `01B` = `fFSI2 = fSRI`**（`00B/10B/11B` 均 Reserved）
- 复位态 `0x03130113` 解出 `FSI2DIV = 00B`（Reserved），**SSW 执行后**为 `0x05120112`，即 `01B`
- `FSIDIV[25:24]`：`01B`→fFSI=fSRI；`10B`/`11B`→fSRI/2、fSRI/3，**且仅当 SRIDIV = 0001B 或 0010B**
- Ch10.5.1.1（p.10-25）：`fFSI2` 定义 PFlash 读速度，`fFSI` 定义其它 flash 操作

结论：**按 fSRI 算 PFlash 等待周期是正确的**（硬件不允许两者不同）。

## 4 How：配置与维护

### 4.1 计算流程

1. 确认 `fSRI`（= `fFSI2`）；用 FM-PLL 时按手册提示取 fSRI 最大频率计算
2. 取 `tPF=30 ns`、`tPFECC=10 ns`
3. `读周期 = max(2, ceil(tPF × fSRI))`；`RFLASH = 读周期 − 1`
4. `ECC 周期 = max(1, ceil(tPFECC × fSRI))`；`RECC = ECC 周期 − 1`
5. Cranking：`CFLASH = max(2, ceil(60 ns × fSRI)) − 1`；**`CECC` 仍用 10 ns 算**

**实现提示**：浮点乘法在不同求值顺序/平台上可能得到略小于或略大于整数的值，`ceil` 会因此多算或少算 1 个周期。用整数算法：`(tPF_ns * f_MHz + 999) / 1000`。

### 4.2 算例

| 场景 | 参数 | 周期 | 寄存器写入 |
|---|---|---|---|
| 手册示例 | 30 ns @ 200 MHz | 6 | `RFLASH = 5` |
| 推算 | 30 ns @ 100 / 160 / 240 / 300 MHz | 3 / 5 / 8 / 9 | 2 / 4 / 7 / 8 |
| Cranking | **60 ns** @ 100 MHz | 6 | `CFLASH = 5` |
| ECC（正常） | 10 ns @ 200 MHz | 2 | `RECC = 1` |
| ECC（Cranking） | **10 ns** @ 100 MHz | 1 | `CECC = 0` |

### 4.3 时钟切换的硬规则（p.6-44）

- 切换分频时**只允许读 Flash**，其它 Flash 操作禁止
- 切换前、中、后等待周期都必须足够
- `fFSI2` 不得低于 `fSRI`
- **System Reset / Power-On Reset 后**，等待周期只按启动频率（100 MHz）配置
- 推论：**先改等待周期，再改时钟**

### 4.4 Cranking 模式

- **进入方式：软件写 `DMU_HF_CCONTROL.CRANKING = 11B`**（不是硬件自动检测低电压）
- **寄存器位置**：`0xF804_0050`（DMU 基址 `0xF804_0000` + 偏移 `0x50`），普通 SFR，**不是 UCB**；System Reset 值 `0x0000_0000`
- **写访问条件**：`P,SV`——该 master 在 DMU 访问使能寄存器 `HF_ACCEN0` 中使能 + supervisor 模式；**不需要 ENDINIT 解锁**（对比 `HF_PWAIT` 的 `P,SV,E`）
- 写入值 `0x0000_0003`（其余位写 0），读回校验；`HF_PSTATUS.DEMAND=1` 表示处于 Cranking/Demand 子模式
- 使用条件：低电压工况，`VDDP3` 可低至 2.6 V，`tPF` 变 60 ns
- 进入前必须**挂起正在进行的 Flash 操作**；退出并回到 Operation 后可用 **Resume NVM Operation** 恢复
- Cranking 期间：除 **DMU 命令与 FSI ROM 命令**外，其余命令返回 `SQER`；**读访问仍允许**
- 等待周期用 `CFLASH`（60 ns 算）与 `CECC`（10 ns 算）
- **Cranking 自动进入 Demand 子模式，PFlash 预取访问被关闭**：已有预取数据仍可交付，但不能再按"持续命中 3 周期"估算性能
- 依据：Table 152（p.6-60）、`HF_CCONTROL`（p.6-88）、`HF_PSTATUS`（p.6-89）、访问符号 Table 3/4（p.1-4/1-5）

### 4.5 两条保护链，不要混为一谈

| 链路 | 保护对象 | 触发条件 | 结果 |
|---|---|---|---|
| **配置完整性** | `HF_PWAIT` 内容在传输中的完整性 | PFI 每周期校验，1/2-bit 错 | PFlash read path monitor → SMU |
| **数据完整性** | 读出数据 | 1/2/3-bit 错 | SBER / DBER / MULTIFAIL（数据路径）；预取丢弃则静默 |

关键区别：**软件写入一个"合法但过小"的值，不会触发读路径监控**——它只是让数据变得不可靠。把两者混为一谈，会误以为配置错误一定会被硬件抓住。

#### 4.5.1 ECC 错误标志与告警映射（PFlash DECTED）

一句话：**纠正不等于静默**。1-bit、2-bit 被纠正的同时会置状态位并产生 SMU 告警；3-bit 是"检测到但纠不了"，报 `MULTIFAIL` 并终止总线访问。

| 事件 | 是否纠正 | PFI 状态位 | SMU 告警 | 总线行为 |
|---|---|---|---|---|
| 1-bit 错 | 是 | `ECCS.ERR1` + 累计 `AER1` | **SBER** | 正常返回纠正后数据 |
| 2-bit 错 | 是 | `ECCS.ERR2` + 累计 `AER2` | **DBER** | 正常返回纠正后数据 |
| 3-bit 错 | 否 | `ECCS.ERRM` + 累计 `AERM` | **MULTIFAIL** | **总线错误** |
| ≥4-bit / all-0 / all-1 | 否 | `ERRM`（另有 `ALL0/ALL1`） | **MULTIFAIL**（all-0 可触发 ZBAB full） | 总线错误 |

- **状态位在哪**：每个 PFI 实例有一份 `ECCS`（偏移 `0x20`；PFI0 为例 `0xA808_0020`）。`ERR1/ERR2/ERRM` 描述"最后一次读"，`AER1/AER2/AERM` 是累计位；所有状态位由对应 CPU 的 `FLASHCON2.ECCSCLR = 01B` 清除（p.6-174）。
- **PFlash 没有 `ERR3` 位**：3-bit 对 PFlash 就是多比特错，进 `ERRM`。`ERR3` 只存在于 DFlash（TECQED，可纠 3-bit）的 ECC 状态寄存器里，表示"已纠正的三比特错"。
- **`DBER` 名字陷阱**：PFlash 的 2-bit 错误是**已纠正**的，DBER 是"发生过双比特错"的告警，不是不可恢复错误；真正不可恢复的是 `MULTIFAIL`。
- **地址捕获**：`RECDIS = 10B` 时，纠正错误会把地址记入 `SBAB/DBAB`，缓冲区满时再报安全告警；`RECDIS = 01B` 只抑制 SBER 告警，`ERR1` 状态位仍会置位。
- **唯一静默路径**：被丢弃的预取数据如果 ECC 错，数据直接丢弃，**不记录状态位、不触发 SMU 告警**（p.6-17）。
- **上报粒度**：错误按 256-bit ECC 块上报；块内至少有一个字节被 CPU 端口读取时才上报。
- **检测覆盖率**：1/2/3-bit 为 100% 检出；≥4-bit 在 white-noise 模型下 >99%，另含 all-0/all-1 与地址错检测。不要把"有 ECC"当成全覆盖。

依据：Ch6.3.3.1（p.6-17/6-18）、Ch6.3.5（p.6-18/6-19）、PFI `ECCS`（p.6-175）、清除说明（p.6-174）。

### 4.6 启动代码该做什么

- 复位值（Operation 12/5）在 fSRI = 100 MHz 时相当于 120 ns，而 `tPF` 只有 30 ns——**保守约 4 倍**，不是最优
- 启动流程在切到目标频率**之前**重配 `RFLASH`/`RECC`
- 若支持启停工况，进入 Cranking 前按 60 ns 重配 `CFLASH`，`CECC` 按 10 ns
- 由 SSW 还是用户启动代码完成，按型号确认

## 5 温度 / 电压 / 工艺角

### 5.1 影响机制

| 因素 | 机制 | DS/UM 依据 |
|---|---|---|
| **电压** | 读出电流与 sense margin 随电压下降而减小，访问变慢 🟡（机制为通用原理） | 事实：VDDP3 2.6 V 时 `tPF_low_VDDP3 = 60 ns` |
| **温度** | 单元电流、漏电、sense amp 偏置随温度变化；方向取决于工艺 | 由"全工作范围最大值"覆盖，未逐温给值 |
| **工艺角** | 晶体管驱动/漏电偏差 | 由设计 margin 与 characterization 覆盖，不公开 |

### 5.2 数据手册的覆盖方式

- 正常 `VDDP3`（2.97–3.63 V）下，`tPF = 30 ns` 覆盖表 3-3 的全部温度
- **cranking 是 DS 明示的例外**，另给 60 ns
- 参数分类：`CC`（Controller Characteristic，芯片特性）/ `SR`（System Requirement，系统必须提供）

### 5.3 没有公开的部分

逐温度/逐电压曲线、工艺角分布、cranking 以外的电压分档——属厂商 characterization 数据。

## 6 车规标准

### 6.1 结论

**就本文检索的 AEC-Q100、ISO 26262、JEDEC、ISO 16750 公开范围而言，没有标准规定"等待周期"的数值**（负向结论，检索边界如上）。等待周期是实现参数，由数据手册定义；标准约束的是"全工作范围内必须保证"。

### 6.2 相关标准

| 标准 | 管什么 | 与本文的关系 |
|---|---|---|
| **AEC-Q100** | 车规 IC 应力资格；温度分级（Grade 0：−40…150 °C；Grade 1：−40…125 °C；Grade 2：−40…105 °C） | 决定参数保证的温度范围；TC39x 的 TA 125/150 约对应 Grade 1/0 🟡（推断） |
| **ISO 26262** | 功能安全：时序论证、时序监控、诊断覆盖 | DECTED ECC、SBER/DBER、读路径监控即安全机制 |
| **JEDEC JESD47 / JESD22-A117** | 可靠性资格、擦写寿命、数据保持 | 管寿命，不管读时序 |
| **ISO 16750** | 车辆电气电子环境条件 | 定义环境应力范围 |
| **IATF 16949 / ASPICE** | 质量与开发过程 | 与参数无关 |

### 6.3 对设计与验证的含义

- 设计端：按最大值留 margin，不按典型值优化
- 验证端：按 corner 矩阵覆盖，判据是"不读错"，不是"测得快"
- 安全端：把 SBER/DBER/read path monitor 纳入安全机制清单

## 7 验证方法

### 7.1 硅后表征 `tPF` 的方法

固定 PWS，逐步提高 `fSRI` 直到首次读错；或固定频率逐步降低 PWS 直到读错。得到的是**区间边界**，不是"实际值"：

```text
固定频率、逐步降 PWS：((PWS_pass − 1) / f,  PWS_pass / f]
固定 PWS、逐步升频率： (PWS / f_fail,  PWS / f_pass]
```

多取几个频率点做拟合，才能收窄区间。测试必须在 ECC 使能下进行，并分别观测数据读告警与取指行为（预取错误不告警）。

### 7.2 Corner 矩阵

| 维度 | 取值 |
|---|---|
| `VDDP3` | 2.97 / 3.3 / 3.63 V；cranking 2.6 V（切 `CFLASH`/`CECC`） |
| 温度 | 明确用 `TA` 或 `TJ`（如 TA = −40 / 25 / 125 °C（SAK）；SAL 带封装 150 / 无封装 170 °C） |
| `fSRI` | 100 / 200 / 300 MHz 等档位 |
| 访问路径 | 本地 CPU 数据读、本地取指（命中/未命中）、**本地 SRI（DMA）**、远端核 |
| 错误场景 | 两类注入：① 告警注入（`FLASHCON3.SBERERRINJ/DBERERRINJ/MBABERRINJ`）；② 等待周期信息注入（`DMU_HF_CONTROL.WSERRINJ`）。手册未提供按 1/2/3-bit 注入数据 ECC 的寄存器 |
| 判据 | 按最坏 `tPF` 配的 PWS 下数据正确；告警按预期出现；预取错误按预期静默、不记录 |

### 7.3 常见误区

| 误区 | 事实 |
|---|---|
| 复位值最优 | 12 周期@100 MHz = 120 ns，约为 30 ns 的 4 倍 |
| 改频率不用改等待周期 | 必须先改等待周期 |
| ECC 静默纠正 | 单/双比特会产生 SBER/DBER；预取丢弃是静默途径**之一**，ECC 未检测模式也可能静默 |
| 配置错一定被硬件抓到 | 读路径监控只查配置传输完整性，不管语义 |
| 缓冲命中也要加 PWS | 本地命中固定 3 周期 |
| 等待周期 = CPU 周期 | 按 fFSI2（= fSRI）计 |
| 实测 15 ns 就配 15 ns | 必须用最大值 30 ns |
| Cranking 的 ECC 也按 60 ns | 只 `CFLASH` 用 60 ns，`CECC` 用 10 ns |

## 8 与其它 MCU 的对照（简述）

| 平台 | 机制 | 差异点 |
|---|---|---|
| TC3xx | `HF_PWAIT` 按周期数配，两套模式各一组 | 读粒度按 cacheable 属性不同；ECC 与等待周期强耦合 |
| NXP S32K 类 | Flash 控制器按频率配 wait states + 预取/缓存 | 通常以"频率档→等待周期"表给出 |
| STM32 类 | latency + 预取 + 指令/数据缓存 | 命中后不再受 Flash 等待影响 |

🟡 对照仅用于理解同一问题的不同解法，不作为跨平台结论迁移的依据。

## 附图：官方原文

### 附图 1　Flash 参数表（p.1-494：`tDF`/`tDFECC`/`tPF`/`tPFECC`）

![DS Table 3-70 Flash Parameters](../../../99_Attachments_附件/AURIX_TC3xx/Flash_Wait_Cycle/fig01_DS_Table3-70_Flash_Parameters.png)

### 附图 2　Flash 参数表续（p.1-495：**cranking 60 ns**）

![DS Table 3-70 cranking](../../../99_Attachments_附件/AURIX_TC3xx/Flash_Wait_Cycle/fig08_DS_Table3-70_Flash_Parameters_cranking.png)

注意 60 ns 那行的 note 只指向 **`CFLASH`**，没有对应的 cranking ECC 值。

### 附图 3–4　工作条件表

![DS Table 3-3 Operating Conditions 1](../../../99_Attachments_附件/AURIX_TC3xx/Flash_Wait_Cycle/fig02_DS_Table3-3_Operating_Conditions_p1.png)

![DS Table 3-3 Operating Conditions 2](../../../99_Attachments_附件/AURIX_TC3xx/Flash_Wait_Cycle/fig03_DS_Table3-3_Operating_Conditions_p2.png)

### 附图 5–6　资源访问延迟与 CPU 停顿周期

![UM Table 70 Access Latency](../../../99_Attachments_附件/AURIX_TC3xx/Flash_Wait_Cycle/fig04_UM_Table70_Access_Latency.png)

![UM Table 71 CPU Stall Cycles](../../../99_Attachments_附件/AURIX_TC3xx/Flash_Wait_Cycle/fig05_UM_Table71_CPU_Stall_Cycles.png)

### 附图 7–8　`HF_PWAIT` 寄存器与字段

![UM HF_PWAIT Register](../../../99_Attachments_附件/AURIX_TC3xx/Flash_Wait_Cycle/fig06_UM_HF_PWAIT_Register.png)

![UM HF_PWAIT Fields](../../../99_Attachments_附件/AURIX_TC3xx/Flash_Wait_Cycle/fig07_UM_HF_PWAIT_Fields.png)

## 实战坑清单：硬件与软件

所有坑的根因只有四类：

| 根因 | 本质 | 典型表现 |
|---|---|---|
| **时序错配** | 配少了、配晚了、用错值 | 偶发读错、ECC 告警 |
| **工况越界** | 电压/温度/模式超出配置假设 | 启停、低温、负载突变时出错 |
| **路径差异** | 本地/远端、命中/未命中、数据/预取 | 同一代码在不同核/不同阶段表现不同 |
| **并发与状态** | 多核、擦写、低功耗、缓冲失效 | 只在特定时序组合下复现 |

### 硬件坑

| # | 坑 | 为什么会发生 | 怎么解决 | 验证/依据 |
|---|---|---|---|---|
| H1 | 先切频、后配等待周期 | 改 `CCUCON0` 后周期数不足 | 先写 `HF_PWAIT`，再改时钟；切频期间只读 | p.6-44 |
| H2 | 把复位值当最优值 | 复位 12 周期@100 MHz = 120 ns，约为 30 ns 的 4 倍 | 启动按目标频率重算 | p.6-44 + 复位解码 |
| H3 | Cranking 漏改或改错 | 60 ns 只适用 `CFLASH`；`CECC` 仍按 `tPFECC=10 ns` | 两套分别算并进配置表 | DS p.1-495 |
| H4 | 电源纹波/瞬态跌落 | DS 要求数字电源静态稳压；跌落改变读出时间 | 电源完整性、去耦、按最低电压配、留 margin | DS §3.4；板级属经验 🟡 |
| H5 | 极端温度 margin 不足 | 按典型值配置，批次/温度吃掉余量 | 按最大值配；硅后 corner 验证 | DS Table 3-3 |
| H6 | 远端访问显著变慢 | 数据读 5→13（+8，约 2.6 倍）、取指未命中 2→12（+10）、命中 3→9（+6） | 热代码就近、进 TCM、按远端值算 WCET | Table 71 |
| H7 | 擦写期间访问同一 bank | busy PFLASH bank：`STALL=0` 返回 bus error，`STALL=1` 一直 stall 到 BUSY 清除；busy DFLASH 恒 bus error；suspend-to-read（`tSPNDP=120 µs`）仅限特定命令 | 双 bank 交替、suspend、擦写例程放 RAM | p.6-52；DS Table 3-70 |
| H8 | ECC 纠正延迟未进 WCET | `RECC` 仅在可纠正错误时叠加 | 按最坏加 `RECC` 实际周期；监控 SBER | Table 71 脚注 + p.6-91 |
| H9 | 预取失效或被关闭 | 擦写后缓冲失效；DEMAND 关预取；**Cranking 自动进入 Demand 子模式** | 擦写后顺序代码预热；非低功耗不关；Cranking 下 WCET 不得按持续命中 3 计 | p.6-44 / p.6-55 |
| H10 | 多主争同一 bank | 资源冲突会增加 stall；仲裁细节手册未展开 🟡 | 错峰调度、数据分布 | Table 71 前文 |
| H11 | 配错难发现 | 合法但过小的配置值**不会**触发读路径监控 | 启动读回比对、配置单一来源、用数据 ECC 告警间接发现 | p.6-165 + 推断 🟡 |

### 软件坑

| # | 坑 | 为什么会发生 | 怎么解决 | 验证/依据 |
|---|---|---|---|---|
| S1 | 用实测值配 PWS | 常温实测 15 ns，按 15 ns 算 | 一律用 DS 最大值 30 ns | DS Table 3-70 |
| S2 | 只配 Operation，不配 Cranking | 启停工况才用 `CFLASH`，容易漏 | 两套都配并进配置表 | DS；p.6-56 |
| S3 | 切频期间做擦写 | 切换时只允许读，其它操作 `SQER` | 切频前后禁止 Flash 命令 | p.6-44 |
| S4 | 多核只考虑一个核改 | `HF_PWAIT` 是全局寄存器，任一核改都影响所有核 | 固定 CPU0 配置，其他核等启动完成标志 | 全局寄存器；并发经验 🟡 |
| S5 | 低功耗唤醒后未恢复 | 睡眠/待机进出后时钟可能变化 | 唤醒流程重配 `HF_PWAIT` 并校验 | 需按具体低功耗流程确认 🟡 |
| S6 | Bootloader 跳到 App 后失配 | 时钟已变，`HF_PWAIT` 仍是 Boot 的设置 | 交接前重配或由 App 启动代码重配 | p.6-44 推论 |
| S7 | 热代码放 Flash | 未命中付 `2+PWS`，命中也要 3 周期 | 链接脚本把 ISR/热点放 TCM | Table 71 |
| S8 | 忽略 ECC 告警 | 把 SBER/DBER 当成"自动纠正" | 使能并处理 SBER/DBER/SBAB，纳入诊断 | Ch6 ECC 章节 |
| S9 | 误开 DEMAND 模式 | 以为省电，实际关了预取 | 仅在低功耗场景使用，退出后恢复 | p.6-55 |
| S10 | ISR 放在 Flash | 中断响应延迟含 PWS/未命中 | ISR 放 TCM/PSPR | Table 71 推论 |
| S11 | 编译布局变化导致命中率下降 | 重排、内联改变取指局部性 | 关注 map 与热点布局；必要时对齐/分组 | 工程经验 🟡 |
| S12 | 调试版与发布版配置不一致 | 两份配置各自演化 | 配置单一来源，版本化管理 | 流程要求 |
| S13 | 多核启动竞态 | 核 1 在核 0 配好前执行 Flash 代码 | 启动同步：核 0 配置完成后释放其他核 | 启动流程要求 |
| S14 | 以为预取错误也会告警 | 预取丢弃不记录、不触发 SMU | 用数据读路径验证；预取问题只表现为行为/性能 | p.6-17 |

### 系统性避免

1. **配置单一来源**：`fSRI` → 计算 → 写 `HF_PWAIT` 只允许一份代码
2. **启动检查表**：频率、`RFLASH`、`RECC`、`CFLASH`、`CECC` 读回比对
3. **WCET 按最坏算**：数据读 `5+PWS`、取指未命中 `2+PWS`、命中 `3`，偶发 `+RECC`；远端再加 `+8/+10/+6`
4. **corner 验证**：按 §7.2 矩阵，判据是"不读错"
5. **告警闭环**：SBER、DBER、SBAB、read path monitor 进诊断

## 应用场景

- 启动代码：按目标频率重配 `HF_PWAIT`
- 频率切换：`CCUCON0` 前后的顺序约束
- Cranking：软件进入前切换 `CFLASH`/`CECC`
- WCET：PWS 确定性项，cache 未命中与总线竞争才是难点
- 多核：远端访问基础值从 5 变 13
- 硅后验证：按 §7.2 的 corner 矩阵

## 关联笔记

- [AURIX_TC3xx_Mem_Flash_Prefetch_Store_Buffer_System_Requirements.md](AURIX_TC3xx_Mem_Flash_Prefetch_Store_Buffer_System_Requirements.md) —— 预取/读缓冲/写缓冲
- [HW_Mem_Flash_TC3xx_Wait_Cycle_Mechanism_自测.md](HW_Mem_Flash_TC3xx_Wait_Cycle_Mechanism_自测.md) —— 15 题自测（五层框架）
- [TC3xx_Mem_RAM_INDEX.md](../01_RAM/TC3xx_Mem_RAM_INDEX.md) —— 存储子系统索引

## 待补充问题

1. 各型号 SSW 是否已按目标频率重配 `HF_PWAIT`，待查启动流程文档。
2. Cranking 的电压阈值与软件决策（谁判断该进 Cranking）未展开。
3. Table 71 基数（5/2/3）的官方分解手册未给，目前为推断。
4. 正式版数据手册（非 Target V0.6）中 `tPF` 是否仍为 30 ns。
5. 跨 bank 读能力（擦写一个 bank 时读另一个）需按具体型号的 bank 组织确认。

## 校验记录

| 日期 | 范围 | 方式 | 结论 |
|---|---|---|---|
| 2026-12-03 | 本文 | 自查 + 原文附图 | 寄存器编码、复位值、Table 71、DS 参数、工作条件、CCUCON0 均已回原文 |
| 2026-12-03 | 本文 | 独立 agent 评审（第 1 轮） | 13 条（错 2/失准 8/存疑 3）已修 |
| 2026-12-03 | 本文 | 独立 agent 评审（第 2 轮） | 20 条（错 6/失准 12/存疑 2）+ 7 项必补，已逐条处理：DECTED 告警非静默、预取静默、Error 继承、CECC 用 10 ns、两条保护链拆分、路径差值修正、FSI2DIV 复位态、浮点 ceil 陷阱等 |
| 2026-12-03 | 本文 | 独立 agent 评审（定稿轮） | 17 条（错 3/失准 11/存疑 3，含 2 组重复）已修：WCET 写法、静默途径表述、浮点说明、Cranking 预取关闭、远端差值、STALL 语义、RECC 写值、速查表口径、区间公式、注入寄存器分类、SAL 170 °C、页大小、坑表去重 |
| 2026-12-08 | 本文 | 增补 | Cranking 寄存器地址与访问条件：`0xF804_0050`、`P,SV`、不需 ENDINIT、非 UCB；依据 Table 152（p.6-60）、寄存器页（p.6-88）、访问符号表（p.1-4/1-5） |
| 2026-12-08 | 本文 | 增补 | ECC 标志映射：ERR1/ERR2/ERRM、AER1/AER2/AERM、SBER/DBER/MULTIFAIL、ECCSCLR 清除、PFlash 无 ERR3；依据 p.6-17/6-18、p.6-174/6-175 |

## 标签

`#AURIX` `#TC3xx` `#Flash` `#等待周期` `#PWAIT` `#读时序` `#WCET` `#车规`

## Agent 整理记录

- 2026-12-03：建立并五轮修订。依据 [TC3xx UM part1] Ch4.8 Table 71（p.4-33）、Ch6 读通路/ECC（p.6-14/6-17/6-18）、Ch6 配置（p.6-22/6-23）、`HF_PWAIT`（p.6-90/6-91）、Error 继承（p.6-52）、Cranking（p.6-55/6-56）、时钟规则（p.6-44）、Ch10 `CCUCON0`（p.10-25/10-32/10-33），[TC39xB DS] Table 3-70（p.1-494/1-495）、Table 3-3、§3.1。
