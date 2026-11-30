# 工作台

> 解决"跳跃式学习"的上下文切换：**每次切主题前读这张表，每次结束写回三行**。
> 主对话只做决策与当前任务；状态写在这里，细节写在各主题的 INDEX。

## 三条主线 × 两个平台

| 主线 | AURIX TC3xx | ARM Cortex-M7 | 入口 |
|---|---|---|---|
| **FreeRTOS** | S0–S9 路线 + SP Port 深潜已定；port / CSA 两篇成稿 | Runtime Model 已建 | [FreeRTOS_00_总体学习与实践方案.md](02_Middleware_中间件层/02_FreeRTOS/FreeRTOS_00_总体学习与实践方案.md) |
| **QSPI** | 图谱 13 章 + END + APP；MCAL 6 篇；总线章 | 空白 | [HW_Periph_Comm_QSPI_INDEX.md](01_Hardware_硬件层/05_Peripherals/01_Communication/01_SPI/HW_Periph_Comm_QSPI_INDEX.md) |
| **RAM** | 复位/ECC/MTU 已整理 | 空白 | [TC3xx_Mem_RAM_INDEX.md](01_Hardware_硬件层/02_Memory/01_RAM/TC3xx_Mem_RAM_INDEX.md) |

## 扩展专题

| 专题 | AURIX | ARM | 入口 |
|---|---|---|---|
| **Core / Trap-Exception** | Trap 系统 8 类 + TIN（已成稿，已复核修正） | Cortex-M7 异常模型（已成稿，已复核修正） | [TriCore 篇](01_Hardware_硬件层/01_Core/01_AURIX_TC3xx/AURIX_TC3xx_Core_Trap_System_Types_Triggers_Handling.md) · [ARM 篇](01_Hardware_硬件层/01_Core/02_ARM_Cortex/ARM_M7_Core_Exception_Model_Types_Entry_Return.md) · [对比篇](01_Hardware_硬件层/01_Core/03_Comparison/Core_Comparison_TriCore_Trap_vs_CortexM7_Exception.md) |
| **具身智能视觉随动关节** | TC397 实时控制（Phase 0 起步） | Jetson Orin Nano Super 8GB（Phase 5 迁移） | [Embodied_AI_INDEX.md](03_Application_应用层/01_Embodied_AI_具身智能/Embodied_AI_INDEX.md) |

## 实践工程

所有代码实现统一放在外部工程，**仓库只记录结论与现象，不放代码**：

```text
C:\Users\11064\Desktop\TC397_Platform_Jason\ADS\FreeRTOS
```

## 在研

| 主题 | 最近落点 | 下一步 |
|---|---|---|
| QSPI | 第 7 章补齐触发语义/阈值选型/实现矩阵；第 8 章总线足迹与拓扑图 | ECC 错误路径（PIE/DIE vs SMU alarm）尚未落进章节 |
| RAM | §4.4 PROCONRAM 全字段 + §4.4.4 MBIST 联动 + §7.4 MTU 自测 | ARM 列；MTU 错误注入的实践记录 |
| FreeRTOS | 路线 S0–S9 + SP 系列已定；port/CSA 两篇成稿 | 按 `FreeRTOS_01_学习TODO.md` 取下一支点 |

## 挂起的问题

- QSPI：`SPI_GLOBALCON1_VAL = 0x1700007F` 的 PT1 注释与位域矛盾（不影响 Level 0）
- QSPI：`ERRORFLAGS[8:7]` 的定义与漏检风险
- RAM：ARM 侧 ECC / MPU / 启动初始化的对照列全空

## 最近决策

| 日期 | 决策 |
|---|---|
| 2026-11-27 | 实践记录放各主题 INDEX；代码放外部工程 `TC397_Platform_Jason` |
| 2026-11-26 | 技能触发面按"用户原话"写，技能数 19→15 |
| 2026-11-27 | 工作方式：主窗口做决策，子代理补另一平台，状态落 WORKBENCH |

## 更新规则

1. 切换主题时：读本文件对应行 → 读该主题 INDEX → 回一句"上次停在哪"
2. 结束时：更新「在研」该行；有新待办写进 INDEX 的「待补充问题」
3. 每条主线最多三行状态，细节一律下放到 INDEX
4. 新文档完成：先按 §6.6 取证（`[文档简称] Ch.X.Y（p.N）`），再派独立 agent 做对抗校验，结论写进该 INDEX 的「校验记录」
