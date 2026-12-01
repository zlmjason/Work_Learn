# 测试验证记录：TC3xx SPI

> **文档**：TC3xx_Com_SPI_TE ｜ **版本**：v0.2 ｜ **状态**：草稿 ｜ **更新**：2026-12-01 ｜ **修改人**：Claude

> ⚠️ **示例数据**：本文件中的执行结果**未在真实硬件上运行**，仅用于演示记录格式与流转方式，不得作为验证证据。

## 核心问题

用例跑完，结果记在哪、怎么让报告和追溯脚本拿到？原始日志要不要进文档库？

## 结论

文档只保留**执行索引**（用例 ID、日期、环境、结论、备注）；原始日志不进库，按约定路径存放。结果判定由代码给出，不靠人读波形。

## 背景

执行记录最容易变成"一个巨大的表格 + 截图文件夹"。把索引和原始数据分开，既保证可追溯，又不让仓库膨胀。

## 关键机制

### 1 执行环境

| 项 | 值 |
|---|---|
| 板卡 | TC3xx 评估板（型号待填） |
| 参考从机 | 待定 |
| 仪器 | 逻辑分析仪（4 通道） |
| 固件版本 | 待填 |
| 执行人 | 待填 |

### 2 执行索引

| 用例 | 对应需求 | 日期 | 结果 | 备注 |
|---|---|---|---|---|
| CTC-COM-SPI-001 | CTR-COM-SPI-001 | — | 示例 PASS | 通用用例，全双工基本收发 |
| CTC-COM-SPI-002 | CTR-COM-SPI-002 | — | 示例 PASS | 四种模式组合遍历 |
| CTC-COM-SPI-003 | CTR-COM-SPI-003 | — | 示例 BLOCKED | 片选数依赖 CAP-TC3XX-COM-SPI-007 |
| CTC-COM-SPI-004 | CTR-COM-SPI-004 | — | 示例 BLOCKED | 位序能力依赖 CAP-TC3XX-COM-SPI-009 |
| CTC-COM-SPI-005 | CTR-COM-SPI-005 | — | 示例 BLOCKED | 帧长依赖 CAP-TC3XX-COM-SPI-003 |
| CTC-COM-SPI-006 | CTR-COM-SPI-006 | — | 示例 BLOCKED | 连续模式依赖 CAP-TC3XX-COM-SPI-005 |
| PTC-TC3XX-COM-SPI-001 | PTR-TC3XX-COM-SPI-001 | — | 示例 PASS | 单次模式 |
| PTC-TC3XX-COM-SPI-002 | PTR-TC3XX-COM-SPI-001 | — | 示例 PASS | 批量模式 |
| PTC-TC3XX-COM-SPI-003 | PTR-TC3XX-COM-SPI-001 | — | 示例 BLOCKED | 组合模式切换需先确认 CAP-TC3XX-COM-SPI-005 |
| PTC-TC3XX-COM-SPI-010 | PTR-TC3XX-COM-SPI-002 | — | 示例 BLOCKED | 采样点能力 CAP-TC3XX-COM-SPI-006 未填 |
| PTC-TC3XX-COM-SPI-020 | PTR-TC3XX-COM-SPI-003 | — | 示例 BLOCKED | FIFO 深度 CAP-TC3XX-COM-SPI-004 未填 |
| PTC-TC3XX-COM-SPI-030 | PTR-TC3XX-COM-SPI-004 | — | 示例 BLOCKED | 片选数 CAP-TC3XX-COM-SPI-007 未填 |
| PTC-TC3XX-COM-SPI-040 | PTR-TC3XX-COM-SPI-005 | — | 示例 BLOCKED | DMA 能力 CAP-TC3XX-COM-SPI-010 未填 |

### 3 结果口径

| 结果 | 含义 | 后续动作 |
|---|---|---|
| PASS | 判据全部满足 | 计入覆盖率 |
| FAIL | 判据不满足 | 提 DEF，进报告未关闭项 |
| BLOCKED | 前置条件缺失（多为 CAP 未填） | 不掩盖，写明阻塞原因 |
| N/A | 能力档案声明不支持 | 计入豁免，不参与覆盖率分母 |

### 4 原始日志约定

- 存放：独立目录（路径待定），按 `日期_用例ID` 命名。
- 文档只记索引，不贴日志正文、不贴截图。
- 关键波形若需保留，存图片并在索引备注里写文件名。

## 应用场景

- 报告阶段：直接按索引统计 PASS/FAIL/BLOCKED。
- 追溯脚本：解析用例列与结果列，回填矩阵。
- 复盘：BLOCKED 集中出现时，说明 CAP 没先到位——这是流程问题，不是测试问题。

## 关联笔记

- [TC3xx_Com_SPI_TD](TC3xx_Com_SPI_TD.md)
- [TC3xx_Com_SPI_RPT](TC3xx_Com_SPI_RPT.md)
- [VF_02_纵定义与准出](../../../../00_Framework/VF_02_纵定义与准出.md)

## 待补充问题

1. 执行环境字段（板卡型号、固件版本、执行人）待填。
2. 原始日志路径与保留期。

## 标签

`#验证体系` `#SPI` `#TC3xx` `#执行记录`

## Agent 整理记录

- 2026-12-01：建立。所有结果均为示例，未执行；BLOCKED 项对应 CAP 未填条目的真实缺口。

## 变更记录

| 版本 | 日期 | 修改人 | 改动项 |
|---|---|---|---|
| v0.2 | 2026-12-01 | Claude | ID 增加模块段（TC3XX-COM-SPI） |
| v0.1 | 2026-12-01 | Claude | 初稿：示例执行索引与结果口径 |
