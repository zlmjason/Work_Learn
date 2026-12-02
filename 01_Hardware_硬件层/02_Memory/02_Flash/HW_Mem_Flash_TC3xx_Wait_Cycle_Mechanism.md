# TC3xx PFlash 等待周期与访问时序：Why / What / How

## 核心问题

为什么 Flash 需要"等待周期"？TC3xx 上这个周期数是多少、怎么算、怎么配？温度、电压、工艺角会怎么影响它，数据手册管到什么程度？改频率或进 Cranking 模式时，软件必须做什么，做错了会怎样？

## 结论

1. **根因是时间与时钟的错配**：Flash 阵列读出是一段由工艺、电压、温度决定的物理时间（数据手册 `tPF = 30 ns` 最大值），而总线周期随频率变化；等待周期就是把"纳秒"换算成"周期"的适配层。
2. **TC3xx 用 `DMU_HF_PWAIT` 配四个值**：`RFLASH`/`RECC`（Operation 模式）、`CFLASH`/`CECC`（Cranking 模式）；**写入值 = 实际周期 − 1**，且 0 与 1 都表示 2 周期。
3. **CPU 感受到的不是裸周期数**，而是 `基础值 + PWS`；取指命中固定 3 周期，与 PWS 无关。
4. **数据手册的 30 ns 是覆盖全工作范围（温度/电压）的最大值**，不是常温典型值——所以配置必须按它算，不能按实测值算。
5. **改频率必须先改等待周期**；复位值只保证 100 MHz 启动可用，不是最优值。
6. **没有车规标准规定等待周期的数值**；标准约束的是"全工作范围内必须保证"，落地载体是数据手册的 Operating Conditions。

## 背景

- PFlash 通过 PFI 点对点连本地 CPU，经 PFRWB 做 ECC 校验；一次读取是 256-bit 块（BTR4，4×64-bit）。
- 预取缓冲、读缓冲、写缓冲的结构另有笔记专门讲，本笔记只讨论等待周期与读时序本身。
- 本文引用的数据手册为 TC39x BA-Step **Target Data Sheet V0.6（2017-09，Preliminary）**，量产器件应以正式版数据手册为准。

## 关键机制

### 1 Why：等待周期为什么存在

#### 1.1 一次 PFlash 读在芯片里发生了什么

```text
CPU 地址 → PFI → PFRWB（ECC）→ Flash 阵列 → 数据返回
                              ├ 行解码
                              ├ 字线升压
                              ├ 存储单元读出电流
                              └ sense amp 判决
```

- 地址译码与字线建立、单元电流建立、sense amp 判决、ECC 校验，每一段都要时间。
- 这段总时间由**工艺、供电电压、温度**决定，**不随时钟变**：数据手册给 `tPF = 30 ns`（最大）、`tPFECC = 10 ns`（最大）。
- 时钟周期 `T = 1/f`：`f = 200 MHz` 时 `T = 5 ns`，30 ns 需要 **6 个周期**才覆盖得住。
- 若周期数不足，数据还没稳定就被采样 → 读到错值。所以周期数必须按**最坏访问时间 ÷ 最短周期**取整。

> 🟡 行解码/字线/sense amp 属于通用 Flash 原理，不是手册原文；手册给出的是 `tPF` 与寄存器机制。

#### 1.2 换算式

```text
读周期 = ceil(tPF × f)
RFLASH = 读周期 − 1

ECC 周期 = ceil(tPFECC × f)
RECC   = ECC 周期 − 1
```

### 2 What：TC3xx 的三层体现

#### 2.1 数据手册层（物理参数）

[TC39xB DS] Table 3-70：

| 参数 | 符号 | 最大值 | 条件 |
|---|---|---|---|
| Program Flash access delay | `tPF` | **30 ns** | 正常 VDDP3 |
| Program Flash ECC delay | `tPFECC` | **10 ns** | — |
| Program Flash access delay（cranking） | `tPF_low_VDDP3` | **60 ns** | 降低的 VDDP3 |
| Data Flash access delay | `tDF` | 100 ns | — |
| Data Flash ECC delay | `tDFECC` | 20 ns | — |

Cranking 时访问时间翻倍（30 → 60 ns），这正是 `CFLASH`/`CECC` 独立存在的原因。

#### 2.2 寄存器层：`DMU_HF_PWAIT`（0x68，System Reset 值 `0x0716_040B`）

| 字段 | 位 | 模式 | 编码 | 实际周期 |
|---|---|---|---|---|
| **RFLASH** | [5:0] | Operation / Error | `00H`→2、`01H`→2、`02H`→3 … `3FH`→64 | value + 1（0 和 1 都是 2） |
| **RECC** | [10:8] | Operation / Error | `000B`→1 … `111B`→8 | value + 1 |
| **CFLASH** | [21:16] | Cranking | 同 RFLASH（2 … 64） | value + 1（0/1 → 2） |
| **CECC** | [26:24] | Cranking | 同 RECC（1 … 8） | value + 1 |

复位值解码：

| 字段 | 原始值 | 实际周期 |
|---|---|---|
| RFLASH | `0x0B` = 11 | **12** |
| RECC | `0x4` = 4 | **5** |
| CFLASH | `0x16` = 22 | **23** |
| CECC | `0x7` = 7 | **8** |

#### 2.3 CPU 观测层（Table 71，p.4-33）

`PWS = RFLASH 实际周期`：

| 访问类型 | 本地 CPU | 本地 SRI | 远端 SRI |
|---|---|---|---|
| 数据读 PFlash | 5 + PWS | 10 + PWS | 13 + PWS |
| 取指（缓冲未命中） | 2 + PWS | 9 + PWS | 12 + PWS |
| 取指（缓冲命中） | **3** | 6 | 9 |
| ECC 纠正（仅纠错时） | + RECC | + RECC | + RECC |

按复位值 `PWS = 12` 代入：数据读 17 / 22 / 25，取指未命中 14 / 21 / 24，命中 3 / 6 / 9。

#### 2.4 预取与缓冲的影响

- 缓冲命中时取指固定 3 周期，不随 PWS 变化；未命中才付 `2 + PWS`
- 一次读取 256-bit 块，命中时后续顺序取指不用再等 Flash
- 擦写 Flash 后预取缓冲自动失效；`HF_PCONTROL.DEMAND` 可关闭预取；复位使所有缓冲失效

### 3 How：配置与维护

#### 3.1 配置步骤

1. 确认 PFlash 读周期的计数时钟频率（见 §7 的不一致说明）
2. 从数据手册取 `tPF`、`tPFECC`
3. `读周期 = ceil(tPF × f)`，写入 `RFLASH = 读周期 − 1`
4. `ECC 周期 = ceil(tPFECC × f)`，写入 `RECC = ECC 周期 − 1`
5. Cranking 用另一组 `CFLASH`/`CECC`

#### 3.2 两个算例

- 手册示例：`tPF = 30 ns`、`tPFECC = 10 ns`、`f = 200 MHz` → 读周期 6、ECC 2 → `RFLASH = 5D`、`RECC = 1D`
- 按同一公式推算：`f = 100 MHz` → 3 / 1；`f = 160 MHz` → 5 / 2；`f = 240 MHz` → 8 / 3（推算值，实际以器件参数为准）

#### 3.3 频率切换的硬规则（p.6-44）

- 切换时钟分频时，**只允许读 Flash**，其它 Flash 操作禁止
- 切换前、切换中、切换后都必须保证等待周期足够
- `fFSI2` 不得低于 `fSRI`
- 复位后等待周期只按**启动频率（100 MHz）**配置
- 推论：**永远先改等待周期，再改时钟**

#### 3.4 Cranking 模式

- 低电压下访问时间 60 ns，周期数约为正常的两倍（见 §4.1）
- 进入前必须挂起正在进行的 Flash 操作；退出后可恢复
- Cranking 使用 `CFLASH`/`CECC`，与 Operation 模式的 `RFLASH`/`RECC` 互不影响
- Demand 模式是 Cranking 的子模式（`HF_CCONTROL.CRANKING = 11B` 时进入）

#### 3.5 安全保护

- `HF_PWAIT` 的内容受 ECC 保护，随等待周期信息一起从 DMU 送到各 PFI
- PFI 每个周期校验一次；校验错 → PFlash 读路径监控告警 → SMU
- 为什么需要：等待周期配错的表现是"偶发读错数据"，必须能被检测而不是静默

#### 3.6 启动代码该做什么

- 复位值（Operation 12/5）只保证启动频率（100 MHz）可用，**不是最优值**
- 启动流程应在切换到目标频率之前重配 `RFLASH`/`RECC`
- 进入 Cranking（如启停工况）前，按 60 ns 重算并写入 `CFLASH`/`CECC`

## 4 温度 / 电压 / 工艺角

### 4.1 影响机制

| 因素 | 物理机制 | 对访问时间的影响 |
|---|---|---|
| **电压** | 读电压越低 → 单元读出电流越小、sense margin 越小 | 变慢。手册有直接证据：`VDDP3` 降到 **2.6 V**（cranking）时 `tPF` 从 30 ns 变 **60 ns** |
| **温度** | 单元电流、漏电、sense amp 判决随温度变化 | 有影响，但**方向取决于工艺**（阈值电压温度特性），不能一概而论 |
| **工艺角** | 晶体管驱动与漏电的全局/局部偏差 | 有影响，属设计 margin 与 characterization 范畴，不公开 |

### 4.2 数据手册怎么覆盖

[TC39xB DS] Table 3-3 Operating Conditions 开篇写明：

> "All parameters specified in the following tables **refer to these operating conditions**, unless otherwise noticed."

工作条件范围：

| 参数 | 范围 |
|---|---|
| 环境温度 `TA` | −40 … 125 °C（SAK）/ 150 °C（SAL 带封装）/ 170 °C（SAL 无封装） |
| 结温 `TJ` | −40 … 150 °C（SAK）/ 170 °C（SAL） |
| `VDDP3` | 2.97 … 3.63 V（正常）；**2.6 … 3.63 V（cranking，读性能下降）** |
| `VEXT` | 4.5 … 5.5 V 或 2.97 … 3.63 V |
| `fSRI` / `fFSI2` | 最高 300 MHz |
| `fFSI` | 20 … 100 MHz |

因此 `tPF = 30 ns` **是覆盖上述全温度、全电压范围的最坏值**，不是常温典型值。配 PWS 必须按 30 ns 算，不能按实测的 15 ns 算。

### 4.3 数据手册没有给的东西

- 逐温度、逐电压的访问时间曲线
- 工艺角（FF/SS/FS…）下的参数分布
- cranking 之外的电压分档数据

这些属于厂商 characterization 数据与设计 margin，不在公开数据手册中。工程上只保证"全范围内不超过最大值"。

### 4.4 `CC` 与 `SR` 的含义

[TC39xB DS] §3.1 Parameter Interpretation：

- **`CC`（Controller Characteristic）**：芯片自身特性，系统设计必须考虑
- **`SR`（System Requirement）**：系统必须向芯片提供的条件（如供电电压、时钟频率）

Table 3-70 中 `tPF` 标记为 `CC`，含义是"这是芯片的特性"；`VDDP3` 标记为 `SR`，含义是"系统必须保证的供电条件"。

## 5 车规标准体系

### 5.1 结论：没有标准规定等待周期数值

等待周期是**芯片实现参数**，由厂商数据手册定义。标准约束的是"在全工作范围内必须保证参数"，而不是具体数值。

### 5.2 相关标准

| 标准 | 管什么 | 与 Flash 时序的关系 |
|---|---|---|
| **AEC-Q100** | 车规 IC 应力测试资格，按温度分级（Grade 0：−40…150 °C；Grade 1：−40…125 °C） | 决定器件保证参数的温度范围；TC39x 的 TA 125/150 约对应 Grade 1 / Grade 0 🟡（对应关系为推断） |
| **ISO 26262** | 功能安全：时序论证、时序监控、安全机制诊断覆盖 | 不规定数值，但要求安全相关功能在最坏时序下仍满足；`HF_PWAIT` 的 ECC 保护即安全机制 |
| **JEDEC JESD47 / JESD22-A117** | 可靠性资格与寿命（擦写、保持） | 管可靠性，不管读时序 |
| **ISO 16750** | 道路车辆电气电子设备环境条件 | 定义环境应力，间接决定参数覆盖范围 |
| **IATF 16949 / ASPICE** | 质量与开发过程体系 | 与参数无关 |

## 6 验证要点

### 6.1 Corner 覆盖矩阵（硅后）

| 维度 | 取值 |
|---|---|
| `VDDP3` | 2.97 / 3.3 / 3.63 V；cranking 档 2.6 V |
| 温度 | −40 / 25 / 125 °C（SAK）；150 °C（SAL） |
| `fSRI` / `fFSI2` | 各档（如 100 / 200 / 300 MHz） |
| 访问类型 | 本地数据读、本地取指（命中/未命中）、远端核读取 |
| 判据 | 读回数据正确；按最坏 `tPF` 配的 PWS 不出现 ECC 错或读错 |

### 6.2 判据不是"测得快"

验证目标不是"实测接近 30 ns"，而是"**按 30 ns 配的等待周期，在全 corner 下都不出现读错**"。这正是数据手册只给最大值的用意。

### 6.3 常见误区

| 误区 | 事实 |
|---|---|
| 复位值就是最优配置 | 复位值只保证 100 MHz 启动可用，通常偏保守 |
| 改频率不用改等待周期 | 必须先改等待周期，否则高频下读错 |
| ECC 延迟总在 | 只在真正纠错时叠加 `RECC` |
| 缓冲命中也要加 PWS | 命中固定 3 周期，与 PWS 无关 |
| 等待周期就是 CPU 周期数 | 是 PFlash 计数时钟周期，与 CPU 周期需换算 |
| 实测 15 ns 就可以配 15 ns | 必须用数据手册最大值 30 ns |

## 7 手册表述不一致（照实记录）

"等待周期按哪个时钟计数"在三处表述不同：

- p.6-22：`counted with the fSRI clock`
- p.6-44：`wait-cycles are counted with fFSI2 for PFlash and fFSI for DFlash`
- p.6-91（`HF_PWAIT` 寄存器描述）：`number of SRI clock cycles for a PFLASH Bank read access`

三者关系待按具体型号的 `CCUCON0` 映射核实。❓ 本笔记不替手册圆场。

## 应用场景

- **启动代码**：按目标频率重配 `HF_PWAIT`，不要沿用复位值
- **频率切换**：修改 `SCU_CCUCON0` 前后，等待周期必须先行调整
- **Cranking 工况**：低电压下切换到 `CFLASH`/`CECC`，按 60 ns 重算
- **WCET 预算**：PWS 是确定性开销；真正难估的是 cache 未命中与总线竞争
- **多核设计**：远端核读同一 PFlash bank，基础值从 5 变 13
- **硅后验证**：按 §6.1 的 corner 矩阵覆盖

## 关联笔记

- [AURIX_TC3xx_Mem_Flash_Prefetch_Store_Buffer_System_Requirements.md](AURIX_TC3xx_Mem_Flash_Prefetch_Store_Buffer_System_Requirements.md) —— 预取/读缓冲/写缓冲结构
- [TC3xx_Mem_RAM_INDEX.md](../01_RAM/TC3xx_Mem_RAM_INDEX.md) —— 存储子系统索引

## 待补充问题

1. 计数时钟的三处表述不一致，需按具体型号 `CCUCON0` 核实。❓
2. 各具体型号的复位值与量产配置（SSW 是否已按目标频率重配）待查。
3. Cranking 的进入条件（电压阈值、由谁触发）未展开。
4. 正式版数据手册（非 Target V0.6）中的 `tPF` 是否相同，待核对。

## 校验记录

| 日期 | 范围 | 方式 | 结论 |
|---|---|---|---|
| 2026-12-03 | 本文 | 自查（逐条回手册） | `HF_PWAIT` 字段、复位值解码、Table 71、`tPF`/`tPFECC`/cranking 60 ns、Operating Conditions、CC/SR 定义均已回原文核对；**独立评审结果待补** |

## 标签

`#AURIX` `#TC3xx` `#Flash` `#等待周期` `#PWAIT` `#WCET` `#时序` `#车规`

## Agent 整理记录

- 2026-12-03：建立。依据 [TC3xx UM part1] Ch4.8 Table 71（p.4-33）、Ch6 配置说明（p.6-22/6-23）、Ch6.5.3.2 寄存器（p.6-90/6-91）、时钟切换规则（p.6-44）、Ch6.3.4 保护机制，以及 [TC39xB DS] Table 3-70、Table 3-3、§3.1。
- 2026-12-03：补温度/电压/工艺角、Operating Conditions、CC/SR 含义与车规标准体系。
