# 测试方案：TC3xx SPI

> **文档**：TC3xx_Com_SPI_TP ｜ **版本**：v0.5 ｜ **状态**：草稿 ｜ **更新**：2026-12-02 ｜ **修改人**：Claude

## 核心问题

一个模块几百个测试点，不可能一个功能点一条 TC。怎么合并、按什么顺序、每条 TC 里放多少 subcase？

## 结论

**按"一类一个 TC"合并，TC 内用 subcase 覆盖边界。** 分三段、按依赖顺序：

1. **通用基线**（6 条，**引用**通用库 `CTC-COM-SPI-001~006`，不在本项目重复定义）
2. **特别 · 寄存器基础**（4 条）：复位值、读写、权限、复位源——不通则后面的没有意义
3. **特别 · 功能覆盖**（5 条）：按应用导向分组，每条 TC 扫一个功能族的边界
4. **特别 · 应用场景**（5 条）：压力、多实例、多核并发、DMA 竞争

合计 **20 条**（6 条引用 + 14 条定义）。每条标注**模式**（怎么测），覆盖声明回指 CFN/PTR。

## 背景

一条 TC 对应一个功能点的写法，在大模块上会膨胀到不可维护，且大量用例其实是同一个模式换数据。合并的前提是判据仍然清晰——所以每条 TC 必须有明确的"通过条件"，subcase 只是数据不同。

## 关键机制

### 1 TC 总表

#### 1.1 通用基线（引用，不在此定义）

| CTC | 覆盖需求 | 说明 |
|---|---|---|
| CTC-COM-SPI-001 | CTR-COM-SPI-001 | 全双工基本收发，图样 0x00/0xFF/0xAA/0x55 |
| CTC-COM-SPI-002 | CTR-COM-SPI-002 | CPOL×CPHA 四组合遍历 |
| CTC-COM-SPI-003 | CTR-COM-SPI-003 | 片选建立/保持与未选中行为 |
| CTC-COM-SPI-004 | CTR-COM-SPI-004 | MSB-first / LSB-first 位序 |
| CTC-COM-SPI-005 | CTR-COM-SPI-005 | 帧长边界与图样边界 |
| CTC-COM-SPI-006 | CTR-COM-SPI-006 | 连续传输帧间行为 |

定义见 [COMMON_Com_SPI_TP](../../../../10_Common/07_Com/SPI/COMMON_Com_SPI_TP.md)；执行时纳入 TE。

#### 1.2 特别 TC（本项目定义）

| PTC | 名称 | 模式 | 覆盖 | subcase |
|---|---|---|---|---|
| PTC-TC3XX-COM-SPI-001 | 寄存器复位值检查 | PAT-REG-RST | 寄存器表（待建） | 按寄存器组 |
| PTC-TC3XX-COM-SPI-002 | 寄存器读写一致性 | PAT-REG-RW | 寄存器表（待建） | 按位宽/位型 |
| PTC-TC3XX-COM-SPI-003 | 寄存器访问权限 | PAT-REG-ACC | 寄存器表（待建） | 特权/非特权/只读 |
| PTC-TC3XX-COM-SPI-004 | 复位源行为 | PAT-REG-RSTSRC | Application Reset / KRST / GLOBALCON.RESETS | 按复位源 |
| PTC-TC3XX-COM-SPI-011 | 时钟模式与采样点位置 | PAT-FUNC-BOUNDARY | CFN-COM-SPI-002、PFN-TC3XX-COM-SPI-002 | 4 组合 × 两组 A/B/C 段长 |
| PTC-TC3XX-COM-SPI-014 | 数据组织方式 | PAT-FUNC-SEQ | PFN-TC3XX-COM-SPI-001 | Short/Long/Continuous/XXL/Move Counter |
| PTC-TC3XX-COM-SPI-015 | FIFO 中断模式与阈值 | PAT-FUNC-BOUNDARY | PFN-TC3XX-COM-SPI-003 | Single/Batch/Combined × 阈值 |
| PTC-TC3XX-COM-SPI-016 | 片选与剩余计数 | PAT-FUNC-SEQ | PFN-TC3XX-COM-SPI-004 | 计数 1/2/N |
| PTC-TC3XX-COM-SPI-017 | 异常路径 | PAT-FUNC-SEQ | 待映射（溢出/超时/时钟停止） | 按异常类型 |
| PTC-TC3XX-COM-SPI-020 | DMA 联动 | PAT-FUNC-BASIC | PFN-TC3XX-COM-SPI-005 | 单次/链式/完成中断 |
| PTC-TC3XX-COM-SPI-021 | 高速率长时间传输 | PAT-APP-STRESS | 压力 | 按频率×时长 |
| PTC-TC3XX-COM-SPI-022 | 多实例并行 | PAT-APP-PARALLEL | 压力 | 实例组合 |
| PTC-TC3XX-COM-SPI-023 | 多核并发访问 | PAT-APP-CONCURRENT | 压力 | 核组合 |
| PTC-TC3XX-COM-SPI-024 | CPU 与 DMA 竞争 | PAT-APP-CONCURRENT | 压力 | 优先级/突发 |

### 2 三段说明

**第一段 寄存器基础**：与功能无关，只验"寄存器本身对不对"。顺序固定 RST → RW → ACC → RSTSRC，因为后一条依赖前一条的结论（复位值不对，读写比对就没有基准）。

**第二段 功能覆盖**：按**应用导向**分组，不按寄存器章节。例如"帧长与位序"合一条，因为实际应用里它们总是同时配置；而"传输模式切换"单独一条，因为切换是状态迁移，判据不同。

**第三段 应用场景**：单独成段，因为它们的失败往往不是功能错，而是资源竞争或时序余量不足，定位路径完全不同。

### 3 subcase 设计示例

**PTC-TC3XX-COM-SPI-013 帧长与位序**

| subcase | 帧长 | 位序 | 图样 | 判据 |
|---|---|---|---|---|
| sc-01 | min | MSB | 全 0 | 接收 == 发送 |
| sc-02 | min | MSB | 全 1 | 接收 == 发送 |
| sc-03 | min | LSB | 交替 0xAA | 位序重排后相等 |
| sc-04 | max | MSB | 递增 | 无错位、无截断 |
| sc-05 | max | LSB | 递减 | 位序重排后相等 |
| sc-06 | mid | 两种 | 随机 | 相等 |

**PTC-TC3XX-COM-SPI-015 FIFO 中断模式与阈值**（TX 阈值 1–4、RX 阈值 0–3；Single 模式阈值不生效）

| subcase | 方向 | 模式 | 激励 | 判据 |
|---|---|---|---|---|
| sc-01 | TX | Single | 持续写至触发补装 | 中断发生在写入后仍有空位时；写满时不触发（Ch37.3.6.3） |
| sc-02 | TX | Batch | 填充水平下穿阈值 | 仅在穿过阈值的瞬间产生一次中断 |
| sc-03 | TX | Combined | 阈值内每写一次 | 水平 ≤ 阈值时每次写入都触发 |
| sc-04 | RX | Single | 读至仍非空 | 读后仍非空才触发；读空不触发（Ch37.3.6.4） |
| sc-05 | RX | Batch | 填充水平上穿阈值 | 仅在穿过阈值的瞬间产生一次中断 |
| sc-06 | RX | Combined | 阈值上每收一帧 | 水平 ≥ 阈值时每次写入都触发 |
| sc-07 | RX | — | 满后继续收 | 溢出中断置位，已收数据不被覆盖 |

### 4 判定与观测

| 类别 | 观测点 | 判定规则 |
|---|---|---|
| 寄存器类 | 回读值 | 与期望逐位相等；例外（自清/保留）逐条列出 |
| 功能类 | 接收缓冲 + 引脚波形 | 数据相等；时序以 SCLK 周期为单位 |
| 应用类 | 中断计数、CPU 负载、错误标志 | 无丢数/无溢出/无死锁；性能退化在约定范围内 |

### 5 风险与限制

| 风险 | 影响 | 应对 |
|---|---|---|
| CAP 未填（帧长、FIFO 深度、片选数） | 多条 TC 无法定参 | 先要 CAP |
| 寄存器表未整理 | 前四条 TC 无法开始 | 从手册导出寄存器清单 |
| 多核/并发场景需要多核平台 | 第三段无法在单核板执行 | 确认平台能力 |

## 应用场景

- 实现阶段：按 TC 逐条编码，subcase 用参数化循环。
- 评审：检查每条 TC 是否有模式、有覆盖声明、有判定。
- 排期：第一段最快，第三段最慢，可按段并行。

## 关联笔记

- [TC3xx_Com_SPI_TR](TC3xx_Com_SPI_TR.md)
- [TC3xx_Com_SPI_CAP](TC3xx_Com_SPI_CAP.md)
- [COMMON_TC_Patterns](../../../../10_Common/COMMON_TC_Patterns.md)

## 待补充问题

1. 寄存器表（地址/复位值/可写掩码）需从手册导出。
2. PTC-017 异常路径的具体类型待确认（芯片是否提供溢出/超时标志）。
3. 第三段需要的多核平台与测试工具未定。

## 标签

`#验证体系` `#SPI` `#TC3xx` `#测试方案` `#TC设计`

## Agent 整理记录

- 2026-12-01：重构为 TC 清单形式，按寄存器/功能/应用三段组织；每条 TC 绑定模式与覆盖声明。

## 变更记录

| 版本 | 日期 | 修改人 | 改动项 |
|---|---|---|---|
| v0.5 | 2026-12-02 | Claude | 拆为通用基线（引用 CTC×6）+ 特别 TC（PTC×14），去掉重复的 PTC-010/012/013 |
| v0.4 | 2026-12-02 | Claude | 按手册修正 TC-011/014/015：采样点为 A/B/C 段长、数据组织方式替代传输模式、FIFO 按 TX/RX 与三种中断模式重写 subcase |
| v0.3 | 2026-12-01 | Claude | 重构为三段式 TC 清单（17 条），引入模式列与通用/特别类型；补 subcase 示例 |
| v0.2 | 2026-12-01 | Claude | 表列改为"激励序列/观测点/判定规则"；ID 增加模块段 |
| v0.1 | 2026-12-01 | Claude | 初稿 |
