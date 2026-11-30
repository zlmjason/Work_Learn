# Jetson Orin Nano Super 8GB 资料清单

> 抓取日期：**2026-12-01**｜来源：NVIDIA 官方站点（developer.nvidia.com / docs.nvidia.com / nvidia.com）
> 用途：具身智能视觉随动关节项目的端侧 AI 平台（AURIX TC397 + Orin Nano Super 8GB）
> 抓取方式：`curl` + 自写镜像脚本（只抓 HTML 页面本身，不抓 CSS/JS；用户指南另抓了图）

## 1. 文件清单

| 目录 | 内容 | 版本 / 日期 | 规模 | 来源 |
|---|---|---|---|---|
| `01_Datasheets/` | Jetson Orin Nano **Super** Developer Kit Datasheet | 2 页，无敌号 | 189 KB | nvidia.com 产品页 → DAM CDN PDF |
| `01_Datasheets/` | Orin Nano Developer Kit **Carrier Board** Specification | **SP-11324-001 v1.3**，2024-12 | 38 页 / 980 KB | `developer.nvidia.com/downloads/assets/embedded/secure/jetson/orin_nano/docs/jetson_orin_nano_devkit_carrier_board_specification_sp.pdf` |
| `02_Release_Notes/` | Jetson Linux Release Notes r36.5.2（JetPack 6 线） | **2026-08**，17 页 | 305 KB | `docs.nvidia.com/jetson/archives/r36.5.2/ReleaseNotes/Jetson_Linux_Release_Notes_r36.5.2.pdf` |
| `02_Release_Notes/` | Jetson Linux Release Notes r39.2.2 | **2026-10**，22 页 | 371 KB | `docs.nvidia.com/jetson/archives/r39.2.2/ReleaseNotes/Jetson_Linux_Release_Notes_r39.2.2.pdf` |
| `03_OrinNano_DevKit_UserGuide/` | Orin Nano Developer Kit User Guide（含 Quick Start、BSP/JetPack/CUDA/Docker 安装、硬件布局、故障排查） | latest，13 页 HTML + 14 张图 | 5.4 MB | `docs.nvidia.com/jetson/orin-nano-devkit/user-guide/latest/` |
| `04_Jetson_Linux_r36.5.2_DeveloperGuide/` | Jetson Linux Developer Guide（BSP、启动、pinmux、CAN、PCIe、电源与性能、存储、安全） | r36.5.2，**108 页 HTML** | 7.5 MB | `docs.nvidia.com/jetson/archives/r36.5.2/DeveloperGuide/` |
| `05_Jetson_Linux_r39.2.2_DeveloperGuide/` | 同上，新基线版本 | r39.2.2，**196 页 HTML** | 15 MB | `docs.nvidia.com/jetson/archives/r39.2.2/DeveloperGuide/` |
| `06_JetPack_6.2.1_Docs/` | JetPack SDK：简介、安装配置、**6.2.1 Release Notes**、EULA | 6.2.1，5 页 HTML | 0.5 MB | `docs.nvidia.com/jetson/jetpack/` |

合计约 **30 MB**、322 个 HTML、4 个 PDF。

## 2. 版本关系（选型时最容易踩坑的地方）

| 事实 | 出处 |
|---|---|
| **JetPack 6.2.1 = Jetson Linux 36.4.4**；CUDA 12.6.10、TensorRT 10.3.0、cuDNN 9.3、VPI 3.2、DLA 3.1 | JetPack 6.2.1 Release Notes（`06_JetPack_6.2.1_Docs/release-notes/index.html`） |
| **L4T r36.5.2**（2026-08）是 36 线最新；Ubuntu 22.04 rootfs、内核 5.15 LTS；**支持全部 Orin 设备**，含 Orin Nano 8GB（**P3767-0003**）与开发者套件 SD 模块；含 **MAXN "Super Mode"**（Orin Nano / Orin NX） | r36.5.2 Release Notes p.3–4 |
| **L4T r39.2.2**（2026-10）为 Ubuntu 24.04 rootfs、内核 6.8；rootfs/内核基线与 JetPack 7 页面描述一致（🟡 官方未在本文件中直接写"JetPack 7"） | r39.2.2 Release Notes p.1–3；JetPack 下载页 |
| **Super 模式规格**：67 TOPS、1024 CUDA / 32 Tensor、6 核 Cortex-A78AE、8GB 128-bit LPDDR5 **102 GB/s**、7–25 W、2× MIPI CSI-2 22-pin | Super Dev Kit Datasheet p.2 |

结论：**6.x 与 7.x 两条线并存**。6.x 生态成熟（Ubuntu 22.04）、7.x 是新基线（Ubuntu 24.04 / 内核 6.8）。选哪条是本项目的待定决策，不在这份资料里替你定。

## 3. 未获取到的资料（需 NVIDIA 开发者账号）

以下位于 `developer.download.nvidia.com/.../secure/...`，匿名访问返回登录页，**未下载**：

1. **Jetson Orin Nano Series Modules Datasheet**（DS-11105）——模块级电气/机械、260-pin SO-DIMM 引脚定义
2. **Pinmux 配置表格**（Excel）
3. 载板设计包（OrCAD 原理图 / PCB / Gerber）

获取方式：登录 developer.nvidia.com → Jetson Download Center → 对应产品。拿到后放进 `01_Datasheets/`，并在本表登记。

## 4. 相关但未镜像的在线文档

这些站点更新频繁、体量大，只记入口不镜像：

| 资料 | 入口 | 与本项目的关系 |
|---|---|---|
| Isaac ROS | https://nvidia-isaac-ros.github.io/ | ROS 2 加速包（检测/跟踪），Phase 4–5 可能用到 |
| TensorRT 文档 | https://docs.nvidia.com/deeplearning/tensorrt/ | 推理部署 |
| PyTorch for Jetson | https://developer.nvidia.com/embedded/pytorch | 预编译 wheel |
| Jetson AI Lab | https://www.jetson-ai-lab.com/ | 教程与容器 |
| SDK Manager | https://docs.nvidia.com/sdk-manager/ | 刷机工具 |
| NVIDIA 开发者论坛 | https://forums.developer.nvidia.com/ | 问题检索 |

## 5. 使用提示

- HTML 镜像保留了原始相对链接，**未抓 CSS/JS**：能读、无样式；同一目录内的页面可互相跳转。
- `03_..._UserGuide` 抓了 14 张关键图（板卡照片、跳线、SD 槽、供电模式切换等）；为控制体积，删掉了 SDK Manager 登录等纯界面截图。
- 两版 Developer Guide **未抓图**（体积原因），带图的页面（启动流程、分区表）需在线看原文。
- 每个镜像目录下有 `_mirror_log.txt`（页面清单与失败项），用户指南另有 `_assets_log.txt`（图片清单），可用于核对完整性。

## 6. 校验记录

| 日期 | 范围 | 方式 | 结论 |
|---|---|---|---|
| 2026-12-01 | 4 个 PDF | pdfplumber 打开并核对首页标题、页数、日期 | 4/4 与预期一致 |
| 2026-12-01 | 322 个 HTML | 抓取日志 | 0 个 HTTP 错误；`_mirror_log.txt` 记录 saved 数 |
| 2026-12-01 | 用户指南图片 | 抓取日志 | 47 个引用，46 个成功，1 个失败（未使用的外部图） |

## 待补充问题

1. 选 JetPack 6.x 还是 7.x？取决于 ROS 2 发行版（Humble vs Jazzy）与 Isaac ROS 版本要求。
2. 模块数据手册（DS-11105）与 pinmux 表格需用你的 NVIDIA 账号下载。
3. 是否需要补 CSI 摄像头型号对应的驱动文档（取决于 Phase 0 选型）。
