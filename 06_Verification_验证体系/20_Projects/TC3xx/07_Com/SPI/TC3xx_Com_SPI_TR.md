# 差异测试需求：TC3xx SPI

> **文档**：TC3xx_Com_SPI_TR ｜ **版本**：v0.3 ｜ **状态**：草稿 ｜ **更新**：2026-12-01 ｜ **修改人**：Claude

## 核心问题

每条功能点，怎样才算"确实做到了"？测试需求要给出可判定的条件：什么前置、施加什么、比什么。

## 结论

5 条差异需求，一律写成「前置条件 + 激励 + 判据」。**不写怎么观测**（那是方案的事），也不重复通用需求。

## 背景

TR 是整条链的枢纽：上游接功能列表，下游接方案。写松了方案无法落地，写细了等于替方案做了决定。

## 关键机制

### 差异需求

| ID | 要证明什么 | 前置条件 | 激励 | 判据 | 参数来源 | 覆盖功能点 |
|---|---|---|---|---|---|---|
| PTR-TC3XX-COM-SPI-001 | 各数据组织方式都能正确收发 | 模块已初始化，FIFO 入口可切换 | 分别在 Short、Long、Continuous、XXL、Move Counter 方式下发送已知图样并回读 | 数据组织符合 Ch37.3.5 定义；Move Counter 在计数归零处结束，不多帧不丢帧 | CAP-TC3XX-COM-SPI-005/012 | PFN-TC3XX-COM-SPI-001 |
| PTR-TC3XX-COM-SPI-002 | 采样点随 A/B/C 段长移动且在高频下生效 | 同一从机，可切换频率档位 | 两组 A/B/C 段长各跑一遍，频率取低、高两档 | 采样点位于 B/C 交界；高频档数据仍正确，低频档无误采样 | CAP-TC3XX-COM-SPI-006 | PFN-TC3XX-COM-SPI-002 |
| PTR-TC3XX-COM-SPI-003 | TX/RX FIFO 中断按模式与阈值正确产生 | FIFO 初始为空，TXFM/RXFM 可配 | 分别配置 Single / Batch / Combined，改变填充水平跨越阈值 | Combined：每次移动且满足阈值即触发；Batch：仅跨越阈值瞬间触发；Single：与阈值无关，按空/满边沿触发 | CAP-TC3XX-COM-SPI-004/010/011 | PFN-TC3XX-COM-SPI-003 |
| PTR-TC3XX-COM-SPI-004 | 片选与剩余计数行为正确 | 两个从机在线 | 交替选通两个从机；计数值分别取 1、2、N | 未选中从机不响应；计数归零即结束，不丢帧不多帧 | CAP-TC3XX-COM-SPI-007 | PFN-TC3XX-COM-SPI-004 |
| PTR-TC3XX-COM-SPI-005 | DMA 联动搬运正确 | DMA 通道与请求已配置（Ch37.3.8.1） | 启动一次 N 字节搬运 | 搬运字节数等于 N；无覆盖；完成中断语义以 DMA 章为准（待补证据） | CAP-TC3XX-COM-SPI-013 | PFN-TC3XX-COM-SPI-005 |

### 通用需求的裁剪状态

| 通用需求 | 裁剪结论 | 依据 |
|---|---|---|
| CTR-COM-SPI-001 全双工 | 启用 | CAP-TC3XX-COM-SPI-001 |
| CTR-COM-SPI-002 模式组合 | 启用 | CAP-TC3XX-COM-SPI-002 |
| CTR-COM-SPI-003 片选时序 | 启用 | CAP-TC3XX-COM-SPI-007 待确认片选数 |
| CTR-COM-SPI-004 位序 | 待 CAP 确认 | CAP-TC3XX-COM-SPI-009 未填 |
| CTR-COM-SPI-005 帧内完整性 | 待 CAP 确认 | CAP-TC3XX-COM-SPI-003 帧长未填 |
| CTR-COM-SPI-006 连续传输 | 待 CAP 确认 | CAP-TC3XX-COM-SPI-005 连续模式未确认 |

"待 CAP 确认"的条目不能进方案——这是准出条件里"每条 CAP 条目有归属"的实际含义。

## 应用场景

- 方案评审：检查每条 PTR 是否都有用例设计。
- 覆盖率统计：PTR 覆盖情况单独统计，不并入通用。
- 变更影响：CAP 条目改变时，直接定位受影响的 PTR。

## 关联笔记

- [TC3xx_Com_SPI_CAP](TC3xx_Com_SPI_CAP.md)
- [TC3xx_Com_SPI_SR](TC3xx_Com_SPI_SR.md)
- [COMMON_Com_SPI_TR](../../../../10_Common/07_Com/SPI/COMMON_Com_SPI_TR.md)

## 待补充问题

1. 5 条 PTR 的具体手册章节待补。
2. 通用需求中 4 条"待 CAP 确认"，需系统工程师先给值。

## 标签

`#验证体系` `#SPI` `#TC3xx` `#测试需求`

## Agent 整理记录

- 2026-12-01：建立。差异需求按功能点展开；通用需求裁剪表暴露了 CAP 未填项。

## 变更记录

| 版本 | 日期 | 修改人 | 改动项 |
|---|---|---|---|
| v0.3 | 2026-12-02 | Claude | 按手册修正 PTR-001/002/003/005 的依据与判据；DMA 依据改为 CAP-013 |
| v0.2 | 2026-12-01 | Claude | 表列改为"要证明什么/前置/激励/判据/参数来源"；CAP 引用改为全 ID；ID 增加模块段 |
| v0.1 | 2026-12-01 | Claude | 初稿：5 条 PTR + 通用需求裁剪状态 |
