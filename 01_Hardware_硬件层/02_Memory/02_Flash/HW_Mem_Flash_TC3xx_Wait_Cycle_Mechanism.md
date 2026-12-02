# TC3xx PFlash 等待周期与读时序：机制、配置与验证

## 核心问题

Flash 读一次为什么要"等"？TC3xx 上这个等待到底由谁决定、数值是多少、怎么算怎么配？温度/电压/工艺角怎么影响它，数据手册和车规标准各管到哪一层？配错了会以什么形式暴露？

## 结论（一页速查）

| 问题 | 答案 |
|---|---|
| 等待周期是什么 | 把 Flash 的**物理读出时间**（ns）换算成**整数时钟周期**的适配值 |
| 谁来定 | `DMU_HF_PWAIT`：`RFLASH`/`RECC`（Operation）、`CFLASH`/`CECC`（Cranking） |
| 怎么算 | `读周期 = max(2, ceil(tPF × f))`；`RFLASH` 写 `周期 − 1`（仅它的 0/1 都算 2） |
| 数值 | `tPF = 30 ns`、`tPFECC = 10 ns`；cranking（VDDP3 降至 2.6 V）`tPF = 60 ns` |
| 计数时钟 | PFlash 按 `fFSI2` 计；`CCUCON0.FSI2DIV` 只允许 `fFSI2 = fSRI`，实际等价 |
| CPU 看到什么 | `基础值 + PWS`；**本地**取指命中固定 3 周期（远端为 6 / 9），与 PWS 无关 |
| 什么时候必须改 | **改频率之前**；进入 Cranking 之前 |
| 配错的表现 | 偶发读错数据；`HF_PWAIT` 有 ECC 保护，错配触发读路径监控告警 → SMU |
| 数据手册管到哪 | 用 Operating Conditions 覆盖全温度全电压，只给最大值，不给逐角曲线 |
| 车规标准管到哪 | 没有标准规定数值；AEC-Q100 定温度等级，ISO 26262 要求时序论证与安全机制 |

## 关键机制（总览）

整条因果链一句话：**物理读出时间固定，时钟周期可变，用整数周期去覆盖物理时间**。

```text
Flash 阵列物理读出时间 tPF（工艺/电压/温度决定，最大 30 ns）
        │  与时钟周期 T = 1/f 比较
        ▼
读周期 = max(2, ceil(tPF × f))  ← f 取 fFSI2（恒等于 fSRI）；最小 2 周期
        │  寄存器写入"周期 − 1"（RFLASH/CFLASH 的 0/1 都算 2；RECC/CECC 是 value+1）
        ▼
HF_PWAIT.RFLASH  →  PWS
        │  与访问路径基础开销相加
        ▼
CPU 停顿 = 基础值（5 / 2 / 3）+ PWS
        │  周期不足时
        ▼
数据未稳定即被采样 → 读错 → DECTED 纠正或告警 → 读路径监控 → SMU
```

**三个必须记住的数**：`30 ns`（正常）、`60 ns`（cranking 低电压）、`10 ns`（ECC）。
**一条必须记住的规则**：先改等待周期，再改时钟。

## 背景

### 读通路

```text
CPU ──DPI/PFI──► PFRWB（ECC 校验/纠正）──► PFLASH Bank 阵列
                      │
                      └──► 预取缓冲（speculative）──► CPU
```

- **PFI（Program Flash Interface）**：每个 PFlash bank 有一条**点对点**快速连接到某个 CPU，接口内含预取缓冲。`[TC3xx UM part1] Ch6.2`
- **PFRWB（PFlash Read Write Buffer）**：做 ECC 的检测与纠正，并把数据交给系统。
- **本地 vs 远端**：本地 CPU 通过 DPI 访问本地 bank；其他主设备经 SRI（远端会多一跳）。

### 数据组织与访问粒度

| 项 | 值 | 依据 |
|---|---|---|
| 编程页 | 32 Byte（PFlash） | Ch6（Fast programming of 32 byte pages） |
| 突发编程 | 256 Byte | Ch6（burst programming of 256 byte units） |
| Load Page 装配缓冲 | 256 Byte（PFlash）/ 32 Byte（DFlash） | Ch6 命令说明 |
| **读/ECC 粒度** | **256-bit（32 Byte）块** | Ch6：Errors are only reported for 256-bit data blocks |
| 总线传输 | **BTR4**（4×64-bit = 256 bit） | Ch6 Table 141/142 |

访问宽度按地址属性区分：cacheable 取指/数据走 **BTR4（256-bit）**，non-cacheable 数据为 Minimum width（Ch6 Table 141/142）；ECC 按 256-bit 块计算与上报。

### ECC 方案

| 存储 | 方案 | 能力 |
|---|---|---|
| PFlash | **DECTED** | 单比特、双比特纠正；三比特检测 |
| DFlash | **TECQED** | 单/双/三比特纠正；四比特检测 |

依据：Ch6.2 PFlash/DFlash Features。ECC 在写入时自动生成（可由 `DMU_HF_ECCW.PECENCDIS` 关闭），读时自动评估。

## 2 Why：为什么需要等待周期

### 2.1 一次读在芯片里发生了什么

```text
地址锁存 → 行解码 → 字线建立 → 存储单元读出电流 → 位线建立 → sense amp 判决 → ECC 校验 → 返回
```

- 每一段都有物理延时，总量由**工艺、供电、温度**决定，**不随时钟变**。
- 数据手册给的是这个总量的最大值：`tPF = 30 ns`、`tPFECC = 10 ns`。

> 🟡 行解码/字线/sense amp 属通用 NOR Flash 原理，手册未逐段展开；手册给的是 `tPF` 与寄存器机制。

### 2.2 时间与周期的错配

```text
T = 1/f
f = 200 MHz → T = 5 ns → 30 ns 需要 6 个周期
f = 300 MHz → T = 3.33 ns → 30 ns 需要 9 个周期
```

周期数必须按**最坏访问时间 ÷ 当前周期**向上取整。频率越高，同样的 30 ns 需要越多周期。

### 2.3 配少了会怎样

数据尚未稳定就被采样 → 读到错误值。因为 PFlash 是 256-bit 块 + ECC，**错误不一定立刻表现为崩溃**：

- 单/双比特错误会被 DECTED 悄悄纠正，软件看不到
- 三比特错误触发检测告警
- 反复的临界采样可能表现为"偶发读错"或偶发 ECC 告警

这就是为什么 `HF_PWAIT` 本身要有 ECC 保护、并有读路径监控（见 §4.5）。

## 3 What：TC3xx 的实现

### 3.1 数据手册参数与工作条件

[TC39xB DS] Table 3-70：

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

Table 3-3 开篇声明：**"All parameters specified in the following tables refer to these operating conditions"**——即 30 ns 是覆盖全温度全电压的最坏值。

### 3.2 寄存器：`DMU_HF_PWAIT`（0x68，System Reset 值 `0x0716_040B`）

| 字段 | 位 | 模式 | 编码 | 实际周期 |
|---|---|---|---|---|
| **RFLASH** | [5:0] | Operation / Error | `00H`→2、`01H`→2、`02H`→3 … `3FH`→64 | value + 1（0 和 1 都是 2） |
| **RECC** | [10:8] | Operation / Error | `000B`→1 … `111B`→8 | value + 1 |
| **CFLASH** | [21:16] | Cranking | 同 RFLASH（2…64） | value + 1（0/1 → 2） |
| **CECC** | [26:24] | Cranking | 同 RECC（1…8） | value + 1 |

复位值解码：

| 字段 | 原始值 | 实际周期 |
|---|---|---|
| RFLASH | `0x0B` = 11 | **12** |
| RECC | `0x4` = 4 | **5** |
| CFLASH | `0x16` = 22 | **23** |
| CECC | `0x7` = 7 | **8** |

`RFLASH=0` 与 `=1` 都表示 2 周期，是编码上的平台，写 0 并不表示"零等待"。

### 3.3 CPU 侧看到的周期（Table 71，p.4-33）

`PWS` 手册只定义为"配置的 PFlash 等待周期（只含 PFlash 访问周期）"；下表按 `PWS = RFLASH 实际周期` 代入 🟡（等式为推断）：

| 访问类型 | 本地 CPU | 本地 SRI | 远端 SRI |
|---|---|---|---|
| 数据读 PFlash | 5 + PWS | 10 + PWS | 13 + PWS |
| 取指（缓冲未命中） | 2 + PWS | 9 + PWS | 12 + PWS |
| 取指（缓冲命中） | **3** | 6 | 9 |
| ECC 纠正（仅纠错时）※ | + RECC 实际周期（复位值 5） | 同左 | 同左 |

按复位值 `PWS = 12` **推算**：本地数据读 17、取指未命中 14、命中 3；本地 SRI 22/21/6；远端 25/24/9。

※ ECC 行不是 Table 71 的原行：脚注只说"仅在需要纠正时产生"，周期数由 `HF_PWAIT.RECC` 推得。

**基数从哪来（推断 🟡）**：手册只给结果，未给分解。可观察到的规律是——命中 3 周期说明预取缓冲访问 + 返回约 3 拍；未命中基数 2 比数据读基数 5 少 3 拍，推测取指走 DPI 点对点、数据通路多一次 PFRWB 侧处理；本地与远端相差 5～7 拍，对应 SRI 跳数。这些是**推断，不是手册结论**。

### 3.4 计数时钟：fFSI2、fSRI、fFSI 的关系（原"矛盾"已解决）

三处表述看似不同：

- p.6-22：`counted with the fSRI clock`
- p.6-44：`wait-cycles are counted with fFSI2 for PFlash and fFSI for DFlash`
- p.6-91：`number of SRI clock cycles for a PFLASH Bank read access`

查 `SCU_CCUCON0` 后解决：**`FSI2DIV[27:26]` 只有 `01B` 合法，含义是 `fFSI2 = fSRI`**（`00B/10B/11B` 均 Reserved）。因此：

- PFlash 读周期**按 fFSI2 计**，而 fFSI2 恒等于 fSRI → 三处表述等价
- `fFSI`（DFlash 等其它 flash 操作）可由 `FSIDIV[25:24]` 设为 `fSRI`、`fSRI/2` 或 `fSRI/3`
- Ch6 也写明：`fFSI2` 定义 PFlash 读速度，`fFSI` 定义其它 flash 操作

结论：**按 fSRI 算 PFlash 等待周期是正确的**，因为硬件不允许两者不同。

## 4 How：配置与维护

### 4.1 计算流程

1. 确定 `fSRI`（= `fFSI2`）；若用 FM-PLL，手册提示**按 fSRI 的最大频率**计算
2. 从数据手册取 `tPF`、`tPFECC`
3. `读周期 = max(2, ceil(tPF × fSRI))`；`RFLASH = 读周期 − 1`
4. `ECC 周期 = ceil(tPFECC × fSRI)`；`RECC = ECC 周期 − 1`
5. Cranking 用 `tPF_low_VDDP3 = 60 ns` 重算，写入 `CFLASH`/`CECC`

### 4.2 算例

| 场景 | 参数 | 读周期 | 寄存器写入 |
|---|---|---|---|
| 手册示例 | 30 ns @ 200 MHz | 6 | `RFLASH = 5` |
| 推算 | 30 ns @ 100 MHz | 3 | `RFLASH = 2` |
| 推算 | 30 ns @ 160 MHz | 5 | `RFLASH = 4` |
| 推算 | 30 ns @ 240 MHz | 8 | `RFLASH = 7` |
| 推算 | 30 ns @ 300 MHz | 9 | `RFLASH = 8` |
| Cranking 推算 | 60 ns @ 100 MHz | 6 | `CFLASH = 5` |

ECC：10 ns @ 200 MHz → 2 周期 → `RECC = 1`。

### 4.3 时钟切换的硬规则（p.6-44）

- 切换分频时**只允许读 Flash**，其它 Flash 操作禁止
- 切换前、中、后等待周期都必须足够
- `fFSI2` 不得低于 `fSRI`（寄存器层面已由 `FSI2DIV` 保证）
- **System Reset / Power-On Reset 后**，等待周期只按启动频率（100 MHz）配置（手册原话限定这两类复位）
- 推论：**先改等待周期，再改时钟**

### 4.4 Cranking 模式

- 触发：低电压工况，`VDDP3` 可低至 2.6 V；访问时间 60 ns
- 进入前必须挂起进行中的 Flash 操作；Cranking 期间命令序列返回 `SQER`
- 使用 `CFLASH`/`CECC`，与 `RFLASH`/`RECC` 互不影响
- Demand 模式是其子模式（`HF_CCONTROL.CRANKING = 11B`）

### 4.5 ECC 保护与读路径监控

- `HF_PWAIT` 内容受 ECC 保护，随等待周期信息从 DMU 送到各 PFI
- PFI **每个周期**校验一次；校验错 → **PFlash read path monitor** 告警 → SMU
- 为什么：等待周期配错的表现是偶发读错，必须可检测而非静默

### 4.6 启动代码该做什么

- 复位值（Operation 12/5）在 fSRI = 100 MHz 时相当于 120 ns，而 `tPF` 只有 30 ns——**保守约 4 倍**，说明它不是按最优写的
- 启动流程在切到目标频率**之前**重配 `RFLASH`/`RECC`
- 若产品支持启停工况，进入 Cranking 前按 60 ns 重配 `CFLASH`/`CECC`
- 具体由 SSW 还是用户启动代码完成，需按型号确认（见待补充）

## 5 温度 / 电压 / 工艺角

### 5.1 影响机制

| 因素 | 机制 | 方向 |
|---|---|---|
| **电压** | 字线/位线电压降低 → 单元读出电流下降 → 位线建立与判决变慢 | 变慢。手册直接证据：VDDP3 2.6 V 时 `tPF` 60 ns |
| **温度** | 单元电流、漏电、sense amp 偏置随温度变化 | 有影响但方向取决于工艺，不能一概而论 |
| **工艺角** | 晶体管驱动/漏电的全局与局部偏差 | 有影响，设计 margin 覆盖 |

### 5.2 数据手册的覆盖方式

- 只给**一个最大值**，声明适用于 Table 3-3 的全部工作条件
- 唯一显式拆分的是 cranking 低电压（60 ns）
- 参数分类：`CC` = Controller Characteristic（芯片特性），`SR` = System Requirement（系统必须提供），见 §3.1

### 5.3 没有公开的部分

逐温度/逐电压曲线、工艺角分布、cranking 以外的电压分档——属厂商 characterization 数据，不在数据手册。

## 6 车规标准

### 6.1 结论

**没有标准规定等待周期数值**。等待周期是实现参数，由数据手册定义；标准约束的是"全工作范围内必须保证"。

### 6.2 相关标准

| 标准 | 管什么 | 与本文的关系 |
|---|---|---|
| **AEC-Q100** | 车规 IC 应力资格；温度分级（Grade 0：−40…150 °C；Grade 1：−40…125 °C；Grade 2：−40…105 °C） | 决定参数保证的温度范围。TC39x 的 TA 125/150 约对应 Grade 1/0 🟡（推断） |
| **ISO 26262** | 功能安全：时序论证、时序监控、诊断覆盖 | DECTED ECC、读路径监控即安全机制；时序要求须在最坏条件下论证 |
| **JEDEC JESD47 / JESD22-A117** | 可靠性资格、擦写寿命、数据保持 | 管寿命，不管读时序 |
| **ISO 16750** | 车辆电气电子环境条件（温度、电压、振动） | 定义环境应力范围 |
| **IATF 16949 / ASPICE** | 质量与开发过程 | 与参数无关 |

### 6.3 对设计与验证的含义

- 设计端：按最大值留 margin，不按典型值优化
- 验证端：按 corner 矩阵覆盖（§7.2），判据是"不读错"，不是"测得快"
- 安全端：等待周期的保护（ECC）与读路径监控纳入安全机制清单

## 7 验证方法

### 7.1 硅后表征 `tPF` 的思路

固定 PWS，逐步提高 `fSRI` 直到出现读错 → 记录临界频率；由 `tPF ≈ PWS / f_临界` 反推实际访问时间。反向做法：固定频率，逐步降低 PWS 直到读错。两种都要在 ECC 使能下做，并记录告警。

### 7.2 Corner 矩阵

| 维度 | 取值 |
|---|---|
| `VDDP3` | 2.97 / 3.3 / 3.63 V；cranking 2.6 V |
| 温度 | −40 / 25 / 125 °C（SAK）；150 °C（SAL） |
| `fSRI` | 各档（100 / 200 / 300 MHz） |
| 访问类型 | 本地数据读、本地取指（命中/未命中）、远端核读取 |
| 判据 | 按最坏 `tPF` 配的 PWS 下，数据正确、无 ECC 告警 |

### 7.3 常见误区

| 误区 | 事实 |
|---|---|
| 复位值最优 | 只保证 100 MHz 启动可用 |
| 改频率不用改等待周期 | 必须先改等待周期 |
| ECC 延迟总在 | 只在纠错时叠加 `RECC` |
| 缓冲命中也要加 PWS | 命中固定 3 周期 |
| 等待周期 = CPU 周期 | 按 fFSI2（= fSRI）计 |
| 实测 15 ns 就配 15 ns | 必须用最大值 30 ns |

## 8 与其它 MCU 的对照（简述）

| 平台 | 机制 | 差异点 |
|---|---|---|
| TC3xx | `HF_PWAIT` 按周期数配，两个模式各一套 | 读粒度 256-bit，ECC 与等待周期强耦合 |
| NXP S32K 类 | Flash 控制器按频率配 wait states + 预取/缓存 | 通常以"频率档→等待周期"表给出 |
| STM32 类 | latency + 预取缓冲 + 指令/数据缓存 | 有 ART/Cache，命中后不再受 Flash 等待影响 |

🟡 三者的具体数值与命名不同，对照仅用于理解"同一问题的不同解法"，不作为跨平台结论迁移的依据。

## 附图：官方原文

以下为手册/数据手册原页渲染（200 dpi），用于核对表格与位域，避免转述误差。

### 附图 1　Flash 参数表（`tPF` / `tPFECC` / cranking 60 ns）

![DS Table 3-70 Flash Parameters](../../../99_Attachments_附件/AURIX_TC3xx/Flash_Wait_Cycle/fig01_DS_Table3-70_Flash_Parameters.png)

来源：[TC39xB DS] Table 3-70（p.1-494）。注意 `tPF = 30 ns`、`tPFECC = 10 ns`、`tPF_low_VDDP3 = 60 ns` 三行，以及"see register DMU_HF_PWAIT"的交叉引用。

### 附图 2–3　工作条件表（温度与电压范围）

![DS Table 3-3 Operating Conditions 1](../../../99_Attachments_附件/AURIX_TC3xx/Flash_Wait_Cycle/fig02_DS_Table3-3_Operating_Conditions_p1.png)

![DS Table 3-3 Operating Conditions 2](../../../99_Attachments_附件/AURIX_TC3xx/Flash_Wait_Cycle/fig03_DS_Table3-3_Operating_Conditions_p2.png)

来源：[TC39xB DS] Table 3-3（p.1-402 / 1-403）。重点看三处：表前声明"所有参数均适用于这些工作条件"；`TA`/`TJ` 的分档；`VDDP3` 的 cranking 档（2.6 V，读性能下降）。

### 附图 4–5　资源访问延迟与 CPU 停顿周期

![UM Table 70 Access Latency](../../../99_Attachments_附件/AURIX_TC3xx/Flash_Wait_Cycle/fig04_UM_Table70_Access_Latency.png)

![UM Table 71 CPU Stall Cycles](../../../99_Attachments_附件/AURIX_TC3xx/Flash_Wait_Cycle/fig05_UM_Table71_CPU_Stall_Cycles.png)

来源：[TC3xx UM part1] Ch4.8（p.4-32 / p.4-33）。附图 5 中可核对 `5 + PWS`、`2 + PWS`、`3` 三行，以及脚注对 `PWS` 的定义（只含 PFlash 访问周期，ECC 纠正延迟仅按需叠加）。

### 附图 6–7　`HF_PWAIT` 寄存器与字段描述

![UM HF_PWAIT Register](../../../99_Attachments_附件/AURIX_TC3xx/Flash_Wait_Cycle/fig06_UM_HF_PWAIT_Register.png)

![UM HF_PWAIT Fields](../../../99_Attachments_附件/AURIX_TC3xx/Flash_Wait_Cycle/fig07_UM_HF_PWAIT_Fields.png)

来源：[TC3xx UM part1] Ch6.5.3.2（p.6-90 / p.6-91）。附图 6 下半部是寄存器位域图（`CECC[26:24]`、`CFLASH[21:16]`、`RECC[10:8]`、`RFLASH[5:0]`，复位值 `0716 040B`）；附图 7 是字段编码（`00H` 与 `01H` 均对应 2 周期）。

## 实战坑清单：硬件与软件

所有坑的根因只有四类，先给分类再看清单：

| 根因 | 本质 | 典型表现 |
|---|---|---|
| **时序错配** | 配少了、配晚了、用错值 | 偶发读错、ECC 告警 |
| **工况越界** | 电压/温度/模式超出配置假设 | 启停、低温、负载突变时出错 |
| **路径差异** | 本地/远端、命中/未命中、调试口 | 同一代码在不同核/不同阶段表现不同 |
| **并发与状态** | 多核、擦写、低功耗、缓冲失效 | 只在特定时序组合下复现 |

### 硬件坑

| # | 坑 | 为什么会发生 | 怎么解决 | 验证/依据 |
|---|---|---|---|---|
| H1 | 先切频、后配等待周期 | 改 `CCUCON0` 后周期数不足 | **先写 `HF_PWAIT`，再改时钟** | p.6-44 明示 |
| H2 | 把复位值当最优值 | 复位只按 100 MHz 启动频率配置 | 启动时按目标 `fSRI` 重算并写回 | p.6-44 |
| H3 | Cranking 未切 `CFLASH` | 低电压下 `tPF` 从 30 ns 变 60 ns | 进入前配 `CFLASH`/`CECC`、挂起 Flash 操作 | DS Table 3-70/3-3；p.6-56 |
| H4 | 电源纹波或瞬态跌落 | 读出时间随电压下降变长；手册要求数字电源**静态稳压** | 电源完整性设计、去耦、按最低电压配、留 margin | DS §3.4 原话 "must be static regulated voltages"；板级设计属工程经验 🟡 |
| H5 | 极端温度下 margin 不足 | 按典型值配置，批次/温度差异吃掉余量 | 一律按最大值配；硅后 corner 验证 | DS Table 3-3 适用范围 |
| H6 | 远端核访问慢一倍 | SRI 跳数：本地 5+PWS vs 远端 13+PWS | 热代码就近放置、进 TCM、按远端值算 WCET | Table 71 |
| H7 | 擦写期间读同一 bank | 命令模式下读不可用；suspend-to-read 有延迟 | 双 bank 交替、用 suspend、把擦写代码放 RAM | `tSPNDP = 120 µs`（DS）；跨 bank 读能力 🟡 待按 bank 组织确认 |
| H8 | ECC 纠正延迟未进 WCET | `RECC` 只在真纠错时叠加，平时看不到 | WCET 按"最坏一次"加 `RECC`；监控 SBER 告警 | Table 71 脚注 |
| H9 | 预取缓冲失效导致变慢 | 擦写后缓冲自动失效；DEMAND 模式关预取 | 擦写后执行顺序代码"预热"；非低功耗场景不关预取 | p.6-44 / p.6-55 |
| H10 | 调试口访问路径不同 | 调试器走 DAP/AHB，与 CPU 路径不同 | 调试时避开低功耗/停机模式；了解工具访问方式 | 通用经验 🟡（手册未展开） |
| H11 | 多主同时访问同一 bank | bank 端口仲裁，冲突增加 stall | 错峰调度（DMA/多核）、数据分布到不同 bank | Table 71 前文"conflict ... additional stall cycles" |
| H12 | `HF_PWAIT` 配错却难发现 | 配置值本身合法；ECC 只保护传输完整性，不判断语义正确 | 启动时读回比对、配置单一来源、监控读路径告警 | Ch6.3.4 + 推断 🟡 |

### 软件坑

| # | 坑 | 为什么会发生 | 怎么解决 | 验证/依据 |
|---|---|---|---|---|
| S1 | 启动代码顺序错 | 先切 PLL、后配等待周期 | 启动序列固定为"配 PWAIT → 切时钟" | p.6-44 |
| S2 | 用实测值配 PWS | 常温实测 15 ns，按 15 ns 算 | 一律用数据手册最大值 30 ns | DS Table 3-70 |
| S3 | 只配 Operation，不配 Cranking | 启停工况才用 `CFLASH`，容易被忽略 | 两套都要配，并写入配置表 | DS；p.6-56 |
| S4 | 切频期间做擦写 | 切换时只允许读，其它操作返回 `SQER` | 切频前后禁止 Flash 命令 | p.6-44 |
| S5 | 多核下只考虑一个核改 `HF_PWAIT` | 它是全局寄存器，任一核改都影响所有核 | 固定由 CPU0 配置，其他核等启动完成标志 | 寄存器为全局；属并发设计经验 🟡 |
| S6 | 低功耗唤醒后未恢复配置 | 睡眠/待机进出后时钟可能变化 | 唤醒流程重配 `HF_PWAIT` 并校验 | 需按具体低功耗流程确认 🟡 |
| S7 | Bootloader 跳到 App 后配置失配 | 时钟已变，`HF_PWAIT` 仍是 Boot 的设置 | 交接前重配或由 App 启动代码重配 | p.6-44 的推论 |
| S8 | OTA 擦写时执行 Flash 中的代码 | 擦写期间同一 bank 不可读 | 擦写例程与中断向量放 RAM | `tSPNDP` + 工程经验 |
| S9 | 热代码放 Flash 而非 TCM | 每次取指都付 PWS/未命中 | 链接脚本把 ISR/热点放 TCM | Table 71 |
| S10 | 忽略 ECC 告警 | SBER 被纠正、软件看不见 | 使能并处理 SBER/SBAB 告警，纳入诊断 | Ch6 ECC 章节 |
| S11 | 误开 DEMAND 模式 | 以为省电，实际关了预取 | 仅在低功耗场景使用，退出后恢复 | p.6-55 |
| S12 | ISR 放在 Flash | 中断响应延迟含 PWS | ISR 放 TCM/PSPR | Table 71 推论 |
| S13 | 编译布局变化导致命中率下降 | 函数重排、内联改变取指局部性 | 关注 map 与热点函数布局；必要时对齐/分组 | 工程经验 🟡 |
| S14 | 调试版与发布版配置不一致 | 两份配置文件各自演化 | 配置单一来源，版本化管理 | 流程要求 |
| S15 | 多核启动竞态 | 核 1 在核 0 配好前执行 Flash 代码 | 启动同步：核 0 配置完成后释放其他核 | 启动流程要求 |

### 系统性避免

1. **配置单一来源**：`fSRI` → 计算 → 写 `HF_PWAIT` 的代码只允许存在一份，Boot/App/测试共用
2. **启动检查表**：频率、`RFLASH`、`RECC`、`CFLASH`、`CECC` 五项读回比对并记录
3. **WCET 按最坏算**：`5/2/3 + PWS + 偶发 RECC`，远端再加 5～7 拍
4. **corner 验证**：按 §7.2 矩阵跑，判据是"不读错"而非"跑得快"
5. **告警闭环**：SBER、SBAB、读路径监控三项必须进诊断与日志

## 应用场景

- 启动代码：按目标频率重配 `HF_PWAIT`
- 频率切换：`CCUCON0` 修改前后的顺序约束
- Cranking：低电压工况切换到 `CFLASH`/`CECC`
- WCET：PWS 是确定性项，cache 未命中与总线竞争才是难点
- 多核：远端核访问本地 bank 基础值从 5 变 13
- 硅后验证：按 §7.2 的 corner 矩阵

## 关联笔记

- [AURIX_TC3xx_Mem_Flash_Prefetch_Store_Buffer_System_Requirements.md](AURIX_TC3xx_Mem_Flash_Prefetch_Store_Buffer_System_Requirements.md) —— 预取/读缓冲/写缓冲
- [TC3xx_Mem_RAM_INDEX.md](../01_RAM/TC3xx_Mem_RAM_INDEX.md) —— 存储子系统索引

## 待补充问题

1. 各型号的 SSW 是否已按目标频率重配 `HF_PWAIT`，待查启动流程文档。
2. Cranking 的触发源（SCU/PMU 谁发起、电压阈值）未展开。
3. Table 71 基数（5/2/3）的官方分解手册未给，目前为推断。
4. 正式版数据手册（非 Target V0.6）中 `tPF` 是否仍为 30 ns。

## 校验记录

| 日期 | 范围 | 方式 | 结论 |
|---|---|---|---|
| 2026-12-03 | 本文 | 自查 + 原文附图 + 独立 agent 评审 | 首轮 13 条（错误 2 / 失准 8 / 存疑 3）已修：RECC 编码、ECC 行周期、PWS 等式标推断、条件列改 DS 原文、256-bit 限定、命中周期限定本地、公式补最小 2 周期、复位范围限定、复位值保守性给出 120 ns 依据 |

## 标签

`#AURIX` `#TC3xx` `#Flash` `#等待周期` `#PWAIT` `#读时序` `#WCET` `#车规`

## Agent 整理记录

- 2026-12-03：建立并四轮扩写；补实战坑清单（硬件 12 条 / 软件 15 条，按四类根因组织）。依据 [TC3xx UM part1] Ch4.8 Table 71（p.4-33）、Ch6 读通路与 ECC（p.6-13/6-14）、Ch6 配置（p.6-22/6-23）、Ch6.5.3.2（p.6-90/6-91）、时钟规则（p.6-44）、Ch10 `CCUCON0`（FSI2DIV），以及 [TC39xB DS] Table 3-70、Table 3-3、§3.1。
