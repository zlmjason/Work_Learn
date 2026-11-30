# RAM 索引：从复位到可用，以及 AURIX / ARM 对照

## 核心问题

一块 SRAM 从上电到被软件安全使用，中间经历了哪些初始化？ECC 在什么时候建立、由谁建立？建立之后如果出错，走的是 TRAP 还是 SMU alarm？

## 结论

**初始化分三层，责任主体不同**：

| 层 | 执行者 | 目标 | 触发/控制 |
|---|---|---|---|
| BootROM RAM/ECC 初始化 | Platform SSW | 选定物理 RAM + ECC | UCB 的 `DMU_HF_PROCONRAM` |
| 用户 startup 初始化 | `_start` / BSP | 未被硬件覆盖的 RAM、MPU/cache、栈与 CSA | 软件实现 |
| C runtime 初始化 | 链接器 clear/copy table | `.bss` / `.data` | 链接脚本 |

**三个关键事实**：

1. `PROCONRAM` 的选择位是 **0 = 选中**，复位值 `0x0000_0000` 实际是"最大范围初始化"
2. `RAMIN` 还控制"使能 SSH 自测时是否先自动擦除"，与 `RAMINSEL` 的启动选择无关
3. 不可纠正 ECC 错误**两条路并行**：CPU 访问到 → PIE/DIE trap；SSH 检测到 → UCE alarm 到 SMU（无人访问也会报）

ARM 列全空，待补。

## 背景

这条线的材料分两类：一类讲"复位与初始化"（1 篇综合报告），一类讲"SRAM 结构与测试"（5 篇专题）。前者是入口，后者支撑验证场景设计。

## 关键机制

### 平台对照表

| 概念 | AURIX TC3xx | ARM Cortex-M7 | 共性与差异 |
|---|---|---|---|
| 本地 RAM 类型 | DSPR / PSPR / DLMU / LMU / DAMRAM | 待补（TCM / SRAM） | 待判定 |
| 上电初始化 | BootROM SSW 按 UCB 执行 | 待补 | 待判定 |
| 初始化选择 | `PROCONRAM`（只读，UCB 回读） | 待补 | 待判定 |
| ECC 建立 | 每块 SRAM 外围的 SSH | 待补 | 待判定 |
| 自测 | MTU/SSH MBIST + NDT | 待补 | 待判定 |
| 错误上报 | PIE/DIE trap + CE/UCE/ME alarm → SMU | 待补 | 待判定 |
| 启动覆盖区 | CPU0 DSPR 前 8 KiB、PSPR 前 1 KiB | 待补 | 待判定 |
| 保护机制 | MPU + 访问保护寄存器 | 待补 | 待判定 |

### 当前进度

| 块 | 状态 | 落点 |
|---|---|---|
| 复位类型与初始化 | 完整（1–13 章 + 附录） | `AURIX_TC3xx_Mem_RAM_Reset_Init_Report.md` |
| PROCONRAM 全字段 | 已补（§4.4） | 同上 |
| MTU / SSH 自测 | 已补（§7.4） | 同上 |
| ECC 错误路径 | 结论已有，尚未成节 | 待补入 §8 |
| SRAM 结构 / 故障模型 | 专题 | `HW_Mem_SRAM_Structure_Fault_Models_Test_Algorithms.md` |
| DSPR 结构与总线 | 专题 | `TC3xx_Mem_RAM_DSPR_Structure_Bus_Interface_CPU_Mapping.md` |
| 时序 / ECC / 访问宽度 | 专题 | `TC3xx_Mem_RAM_Timing_ECC_Access_Width.md` |
| Shmoo / VFT 验证 | 专题 | `HW_Mem_RAM_Shmoo_VFT_Validation.md`、`TC3xx_Mem_RAM_DSPR_Read_Write_VFT_Shmoo.md` |
| ARM 对照 | **未开始** | — |

## 应用场景

### 实践记录

代码统一在外部工程，本表只记录结论与现象：

```text
C:\Users\11064\Desktop\TC397_Platform_Jason\ADS\FreeRTOS
```

| 日期 | 平台 | 做了什么 | 现象 | 结论 |
|---|---|---|---|---|
| — | — | 待填 | — | — |

可做的实验方向：

- 读未初始化 RAM 观察 ECC 错误类型与 trap
- 用 `RANGE.INJERR` 注入 UCE，确认 PIE/DIE 与 SMU alarm 都到
- Application Reset 前后对比 `NO_INIT` 段的保留行为
- 不同 `RAMIN` 配置下的启动时间与数据保留差异

## 关联笔记

- [AURIX_TC3xx_Mem_RAM_Reset_Init_Report.md](AURIX_TC3xx_Mem_RAM_Reset_Init_Report.md) — **主入口**（复位、初始化、ECC、MTU）
- [HW_Mem_SRAM_Structure_Fault_Models_Test_Algorithms.md](HW_Mem_SRAM_Structure_Fault_Models_Test_Algorithms.md) — 故障模型与测试算法
- [TC3xx_Mem_RAM_DSPR_Structure_Bus_Interface_CPU_Mapping.md](TC3xx_Mem_RAM_DSPR_Structure_Bus_Interface_CPU_Mapping.md) — DSPR 结构与总线接口
- [TC3xx_Mem_RAM_Timing_ECC_Access_Width.md](TC3xx_Mem_RAM_Timing_ECC_Access_Width.md) — 时序、ECC、访问宽度
- [HW_Mem_RAM_Shmoo_VFT_Validation.md](HW_Mem_RAM_Shmoo_VFT_Validation.md) — Shmoo 与 VFT 验证方法
- [TC3xx_Mem_RAM_DSPR_Read_Write_VFT_Shmoo.md](TC3xx_Mem_RAM_DSPR_Read_Write_VFT_Shmoo.md) — DSPR 读写 VFT

## 待补充问题

1. ARM Cortex-M7 侧对照列（TCM、ECC、MPU、启动初始化）
2. ECC 错误路径（PIE/DIE 与 SMU alarm 的分工）并入主报告 §8
3. `MTU_MEMSTATi` 的轮询时序与超时处理
4. DAM/DAMRAM 在安全机制中的角色（与 DMA 的关系）

## 校验记录

| 日期 | 范围 | 方式 | 结论 |
|---|---|---|---|
| 2026-11-27 | 本索引的结论与对照表 | 自查 | **未做独立校验**；AURIX 列取自 6 篇既有笔记，ARM 列全空 |

## 标签

`#RAM` `#SRAM` `#ECC` `#MTU` `#复位初始化` `#AURIX` `#ARM` `#索引`

## Agent 整理记录

- 2026-11-27：建立。作为 WORKBENCH 三条主线之一的入口；AURIX 列按现有 6 篇材料填充，ARM 列留空待补。
