# 工程规范（iLLD + FreeRTOS：类 MCAL 分层 + CDD）

> 文档：README ｜ 版本：v0.1 ｜ 状态：试行 ｜ 更新：2026-12-17 ｜ 修改人：Claude

## 为什么有这个目录

2026-12-17 起，针对 **AURIX TC397 外部工程（iLLD + FreeRTOS，范围只到“类 MCAL 分层 + 复杂驱动 CDD”）** 启用轻量研发规范：

- [TC3xx_MCAL_CDD_研发流程与交付规范.md](TC3xx_MCAL_CDD_研发流程与交付规范.md) — 主规范：任务分级、设计前置、编码/验证门槛、交付、上传/合并、AI 权限边界。
- [TC3xx_MISRA_C_2012_项目裁剪与偏差清单.md](TC3xx_MISRA_C_2012_项目裁剪与偏差清单.md) — 自研代码 MISRA C:2012 项目裁剪、重点条款族、第三方/生成代码处理、偏差登记表。
- 模板：
  - [TC3xx_MCAL_CDD_任务卡模板.md](templates/TC3xx_MCAL_CDD_任务卡模板.md)
  - [TC3xx_MCAL_CDD_评审检查单.md](templates/TC3xx_MCAL_CDD_评审检查单.md)
- 任务记录：[TC3xx_DOC-001_ACS_GCC_Makefile_工具链迁移方案.md](tasks/TC3xx_DOC-001_ACS_GCC_Makefile_工具链迁移方案.md) — ACS 1.0.24 + GCC + Makefile 工具链迁移方案（已验证，master 已合入，Stage 0–6 完成记录）
- 技术栈与自动化说明：[TC3xx_ACS_GCC_编译刷写调试技术栈与自动化说明.md](TC3xx_ACS_GCC_编译刷写调试技术栈与自动化说明.md) — 编译/刷写/调试/自动化的组件、流程、关键坑与安全闸门一页总览
- 本地 MISRA 资料索引：`D:\TriCore_Manunal\Standards_标准规范\MISRA\README_资料说明.md`

## 关系

- 验证体系的 ID/追溯沿用 [06_Verification_验证体系](../06_Verification_验证体系/README.md) 的思路，但本规范面向**开发交付流程**（MCAL/CDD 代码与文档），不替代 VF 的验证准则；
- 总览入口仍看 [WORKBENCH.md](../WORKBENCH.md)；
- 外部工程代码在 `C:\Users\11064\Desktop\TC397_Platform_Jason\ADS\FreeRTOS`，本目录只放规范、模板、任务记录与验证结论，不放源码/构建产物。
