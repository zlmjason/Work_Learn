# 《计算机组成与设计：硬件/软件接口（RISC-V 版，原书第 5 版）》目的驱动型精读路线

> 按 `purpose-driven-book-study` 技能建立。原书：David A. Patterson、John L. Hennessy，*Computer Organization and Design: The Hardware/Software Interface, RISC-V Edition, 5th Edition*；中文版据 PDF 前言为机械工业出版社（华章），2021 年（据 PDF 元数据）。
>
> **素材状态**：本地扫描 PDF `计算机组成与设计硬件软件接口risc-v中文.pdf`，495 页，约 216 MB，**无文本层**；未入 git。逐章阅读需渲染页面；页码待与纸书目录核对。
>
> **来源标签**：原书观点 / 解读 / 延伸 / 验证。本路线中的“工作关联”多为**延伸**，必须回 ARM TRM、TC3xx UM、S32K RM 等一手资料验证，不能当原书结论。

## 核心问题

如何用《计算机组成与设计》的体系结构语言，解释车规 MCU 中“性能从哪来、为什么会掉”，并把流水线、cache、存储层次、多核一致性转成可执行的验证点，而不是从头到尾读完 495 页？

## 结论

按 S01–S07 的问题驱动路线读：先建立 `CPU 时间 = 指令数 × CPI × 时钟周期` 与 `AMAT` 的度量语言，再依次读指令集、算术、流水线、存储层次、多核；附录 D 只作 RISC-V 参考，附录 A/C 按需，附录 B 暂缓。本书是概念地图与推理框架，不是 MCU 规范；所有 MCU 映射都标为“延伸”，回一手手册验证。

## 关键机制

- **性能度量**：CPU 时间三因子、CPI、Amdahl 定律、latency/throughput、功耗墙。
- **软硬件接口**：RISC-V 指令/寄存器/调用约定/寻址；ISA 是编译器与硬件的契约。
- **处理器**：数据通路、控制、5 级流水线、结构/数据/控制冒险、forwarding/stall、精确异常。
- **存储层次**：局部性、cache 组织/替换/写策略、AMAT、虚拟存储/TLB。
- **多核与并行**：ILP/TLP、coherence、consistency、同步、Amdahl 的并行上限。

## 1. 学习目的

- **当前工作主线**：车规 MCU 验证（AURIX TC3xx / NXP S32xx / Cortex-M7；硅前与硅后）。
- **希望获得的能力**：
  - 用体系结构的语言解释“性能从哪来、为什么会掉”；
  - 把流水线、cache、存储层次、多核一致性映射到可执行的验证点；
  - 读 ARM/TriCore 手册的架构章节时，知道每个机制在全书框架中的位置。
- **需要解决的具体问题**：
  - WCET、CPI、wait state、Flash 预取对性能的影响；
  - cache/MPU、DMA 一致性、ECC 与存储层次；
  - 流水线冒险、异常/中断的精确性；
  - 多核、lockstep、intercore、内存序与竞争。
- **暂不解决的问题**：
  - RISC-V CPU 的 RTL/Verilog 实现（4.13 只作选读）；
  - GPU、仓库级计算机（附录 B 暂缓）；
  - 编译器/操作系统实现细节（2.15 只作支撑读）；
  - 用本书替代 ISO 26262 / AUTOSAR 规范。

## 2. 全书定位

- **作者试图解决的核心问题**：在 RISC-V 这个具体 ISA 上，讲清“软件看到的机器”和“硬件实现的机器”如何对接；性能、功耗、可靠性如何由体系结构决策决定。
- **全书中心模型**：
  - `CPU 时间 = 指令数 × CPI × 时钟周期`；
  - `AMAT = 命中时间 + 缺失率 × 缺失代价`；
  - 8 个伟大思想：并行、流水线、预测、摩尔定律、存储层次、抽象、加速经常性事件、可靠性。
- **目标读者与先修知识**：计算机/电子专业高年级与研究生、软硬件工程师；不要求先会汇编或逻辑设计，硬件读者可按前言表格跳过部分软件节。
- **证据与论证方式**：教科书式机制解释 + 商用实例 + 定量评估；不是规范文本，具体寄存器/时序仍以厂商手册为准。
- **适用范围**：体系结构基本概念、性能推理、流水线/cache/多核的通用机制。
- **不适用范围及版本/平台限制**：
  - 例子以 RISC-V 64 位、ARM Cortex-A53、Intel Core i7、NVIDIA GPU、仓库级计算机为主，**不是 MCU 专用**；
  - 第 5 版 RISC-V Edition，不能假定与 ARM/MIPS 版页码一致；
  - 中文翻译可能存在术语差异；关键术语保留英文；
  - 扫描 PDF 无文本层，页码/检索受限。

## 3. 章节角色图

| 章节/部分 | 在全书中的作用 | 与其他部分的依赖 | 阅读策略 |
|---|---|---|---|
| 第 1 章 计算机抽象及相关技术 | 建立性能语言、8 个伟大思想、功耗/多核背景 | 为全书提供度量与价值观 | **精读**（S01）；1.12 历史略读 |
| 第 2 章 指令：计算机的语言 | 软硬件接口：RISC-V ISA、寄存器、寻址、调用约定 | 依赖第 1 章的性能视角 | **精读**（S02）；2.15 编译器/Java 支撑读，2.21 历史略读；附录 D 作查阅 |
| 第 3 章 计算机的算术运算 | 整数/浮点表示、溢出、舍入、子字并行 | 依赖第 2 章的数据表示 | **精读**（S03）；3.6–3.8 子字并行重点，3.11 历史略读 |
| 第 4 章 处理器 | 数据通路、控制、流水线、冒险、异常 | 依赖第 1–3 章；附录 A/C 为硬件支撑 | **精读**（S04）；4.13 Verilog 选读，4.16 历史略读 |
| 第 5 章 大而快：层次化存储 | cache、AMAT、虚拟存储、存储层次 | 依赖第 1/4 章；与第 6 章共享“局部性” | **精读**（S05）；5.12 Verilog 选读，5.18 历史略读 |
| 第 6 章 并行处理器：从客户端到云 | ILP/TLP、多核、一致性、GPU/仓库级 | 依赖第 4/5 章 | **精读**（S06）；6.9 网络略读，6.15 历史略读；附录 B 暂缓 |
| 附录 A 逻辑设计基础 | 组合/时序逻辑，支撑第 4 章数据通路 | 第 4 章的前置/伴随 | **支撑读**，按需 |
| 附录 B 图形处理单元 | GPU 架构与编程模型 | 第 6 章的并行扩展 | **暂缓**（非 MCU 主线） |
| 附录 C 将控制映射至硬件 | 控制单元、有限状态机到硬件 | 第 4 章控制的实现细节 | **支撑读**，按需 |
| 附录 D 精简指令系统体系结构计算机 | RISC-V 指令集参考 | 第 2 章的 ISA 细节 | **支撑读/查阅**，不逐页读 |

## 4. 问题驱动学习路线

> 页码暂用章节/小节表示；扫描 PDF 的 PDF 页码与印刷页码未核对，引用时先标章节，待纸书/目录确认后再补页码。

| 阶段 | 核心问题 | 能力目标 | 对应章节/小节 | 深度 | 工作关联（延伸） | 验证方式 | 输出物 |
|---|---|---|---|---|---|---|---|
| **S01** | 性能由什么决定？8 个伟大思想如何贯穿全书？ | 用 CPU 时间/CPI/Amdahl 解释性能；区分 latency/throughput；理解功耗墙与多核转向 | 第 1 章 1.1–1.11；1.12 略读 | 精读 | PWS/wait state、Flash 预取、cache 命中率、benchmark 选择 | 复述公式；给一个 MCU workload 算 CPI/AMAT；把 8 个思想各举一个 MCU 例子 | `COAD_RISCV_01_性能与全书模型.md` |
| **S02** | 指令如何成为软硬件契约？RISC-V 与 ARM/TriCore 差在哪？ | 读汇编/ABI/调用约定/寻址；解释 trap/interrupt 入口；能解码一条指令 | 第 2 章 2.1–2.14、2.16–2.20；2.15 支撑读；2.21 略读；附录 D 查阅 | 精读 + D 支撑 | 启动代码、链接脚本、ABI、编译器输出、非法指令/对齐异常 | 解码 RISC-V/ARM/TriCore 各一段；画 trap 入口栈帧；对照 ABI 寄存器 | `COAD_RISCV_02_指令集与接口.md` |
| **S03** | 整数/浮点如何表示和运算？溢出、舍入、子字并行怎么处理？ | 解释 IEEE 754、溢出/饱和、舍入模式；区分定点/浮点；理解 SIMD/子字并行 | 第 3 章 3.1–3.10；3.6–3.8 重点；3.11 略读 | 精读 | FPU/DSP、定点、饱和运算、算术指令测试向量 | 手算浮点舍入/溢出；对照 FPU 标志；写 5 条边界测试向量 | `COAD_RISCV_03_算术与数据表示.md` |
| **S04** | 单周期如何变成流水线？冒险和异常如何保证正确？ | 画数据通路/流水线；识别结构/数据/控制冒险；解释 forwarding/stall；理解精确异常 | 第 4 章 4.1–4.12、4.14–4.15；4.13 选读；4.16 略读；附录 A/C 按需 | 精读 | Cortex-M7 双发射、TriCore 流水线、Trap、周期计数、冒险测试 | 画 5 级流水时序；数一次 load-use 的 stall；把异常映射到 trap | `COAD_RISCV_04_处理器与流水线.md` |
| **S05** | cache 和虚拟存储如何缩小 memory gap？ | 算 AMAT；解释关联度/替换/写策略；理解 TLB/虚拟存储；知道 coherence 的入口 | 第 5 章 5.1–5.17；5.12 选读；5.18 略读 | 精读 | TC3xx cache/MPU、Flash wait/prefetch、DMA 一致性、RAM/ECC | 算一组 AMAT；把 TC3xx cache/MPU 对号入座；设计 cache 维护测试 | `COAD_RISCV_05_存储层次与缓存.md` |
| **S06** | 多核/并行为什么不一定更快？一致性怎么保证？ | 区分 ILP/TLP；解释 coherence/consistency/同步；用 Amdahl 判断瓶颈 | 第 6 章 6.1–6.14；6.9 略读；6.15 略读；附录 B 暂缓 | 精读 | Lockstep、intercore、内存序、多核竞争、DMA 共享数据 | 画 coherence 状态迁移；设计一个 litmus/race 测试；映射 lockstep/intercore | `COAD_RISCV_06_多核与一致性.md` |
| **S07** | 如何把全书变成 MCU 验证问题地图？ | 把 8 个思想、性能/流水线/存储/多核机制映射到验证项；识别书的边界 | 全书 + 按需回读 | 综合 | 测试计划、覆盖率、架构评审、失效模式 | 产出一张“机制 → 验证点 → 证据”表，并用真实 MCU 手册抽查 | `COAD_RISCV_全书综合总结与实践路线.md` |

**建议顺序**：S01 → S02 → S03 → S04 → S05 → S06 → S07。若当前任务卡在 cache/性能，可先跳 S05；若卡在 trap/流水线，可先跳 S04；但 S01 的度量语言建议先建立。

## 5. 当前假设与待核实问题

| 假设/问题 | 目前依据 | 如何验证 | 状态 |
|---|---|---|---|
| 扫描 PDF 无文本层，无法直接检索 | `pypdf` 提取前 16 页均为 0 字符 | 渲染页面阅读；必要时本地 OCR 或 MinerU 分块解析 | ✅ 已确认 |
| PDF 页码与印刷页码不一致 | 扫描件由 Pdg2Pic/FreePic2Pdf 生成 | 对照纸书目录/页脚 | ❓ 待核对 |
| 中文版术语与英文原版有差异 | 译本前言/目录 | 关键术语保留英文，回原版索引 | 🟡 需对照 |
| 书的例子以 RISC-V 64 位/服务器/GPU 为主 | 前言与目录 | 迁移到 MCU 时显式标注“延伸” | ✅ 已确认 |
| “8 个伟大思想”具体表述 | 第 1 章/前言 | 读到第 1 章时逐条抄录并核对 | ❓ 待读 |
| Cortex-M7 双发射/流水线细节 | ARM TRM（库内已有素材） | 对照 M7 手册，不以本书替代 | 🟡 待对照 |
| TC3xx cache/MPU/Flash 预取映射 | TC3xx UM | 查 Ch9/Ch10/Flash 章 | ❓ 待查手册 |
| Lockstep/intercore 与第 6 章一致性 | 本书第 6 章 + TC3xx 手册 | 区分“书中的 coherence”与“MCU 的 lockstep” | ❓ 待读 |
| 第 5 版 RISC-V 与当前 RISC-V 规范差异 | 书的版本（2017/2021 中译） | 查 RISC-V 规范版本；只取稳定概念 | 🟡 需核对 |

## 6. 学习进度与路线调整

| 日期 | 完成阶段 | 新认识 | 路线调整及原因 |
|---|---|---|---|
| 2026-12-13 | 路线建立，未开始阶段 | 该书为 RISC-V Edition 第 5 版中文扫描版；前言给出“硬件人员”导读表 | 初版路线：S01–S07；4.13/5.12/附录 B 降为选读/暂缓；扫描件不入 git |

## 7. 素材与阅读方法

- **本地素材**：`计算机组成与设计硬件软件接口risc-v中文.pdf`（仓库根目录，495 页，约 216 MB，扫描版，无文本层）。
- **不入 git**：216 MB 超过 GitHub 单文件 100 MB 限制；只保留本地，仓库只放本路线与后续笔记。若要版本化，另用 Git LFS 或外部书库，不建议塞进普通 git。
- **阅读方式**：
  - 本地：PyMuPDF 按页渲染成图片阅读；全文检索可做本地 OCR（Tesseract 未安装，需另装）。
  - 结构化解析：MinerU 云端 API（495 页 > 200 页，用 `doc_to_md_split.py` 分块 → 逐块解析 → 合并 `full.md`，支持断点续跑）。扫描件 OCR 质量取决于原图；需 `MINERU_API_TOKEN` 或免登录 flash 模式。
  - 版权/上传：原书是受版权保护教材，上传第三方云前确认使用范围；解析产物入 `99_Attachments_附件`，原 PDF 不入 git。
- **页码引用**：PDF 页码 ≠ 印刷页码；当前用“章/节”引用，待纸书目录核对后再补 `p.X`。
- **来源纪律**：原书观点 / 解读 / 延伸 / 验证四类标签必须显式；MCU 映射属延伸，回一手手册验证。

## 背景

当前工作集中在车规 MCU 的硅前/硅后验证，已有 AURIX TC3xx、Cortex-M7、NXP S32xx 的零散机制笔记，但缺少一本把“性能—流水线—存储层次—多核”串起来的体系结构主线。这本书正好提供这条主线；RISC-V 只是载体，重点不是 ISA 本身，而是软硬件接口与定量推理。素材是本地扫描 PDF，未入 git；先建路线，再按阶段阅读和落盘。

## 应用场景

- **性能与 WCET 分析**：用 CPU 时间三因子、CPI、AMAT 解释 PWS/等待周期/Flash 预取/cache 命中率。
- **流水线与异常验证**：用冒险、forwarding/stall、精确异常设计周期计数与 trap 测试。
- **存储与一致性验证**：用 cache/MPU/虚拟存储/coherence 设计 cache 维护、DMA 一致性、多核竞争测试。
- **读手册的元能力**：把 ARM TRM/TC3xx UM 的架构章节映射回“性能/流水线/存储/多核”框架。
- **评审与沟通**：用统一术语和定量模型和设计/软件团队讨论“为什么慢、为什么错”。

## 待补充问题

1. 扫描 PDF 的印刷页码与 PDF 页码对应关系（当前只有章/节）。
2. 中文版术语与英文原版索引的对照（尤其 pipeline hazard、coherence、consistency）。
3. 第 5 版 RISC-V Edition 与当前 RISC-V 规范的差异；只取稳定概念。
4. TC3xx cache/MPU/Flash 预取、Cortex-M7 双发射/流水线的一手手册页码。
5. 8 个伟大思想在第 1 章中的准确表述与出现位置。
6. OCR/解析路线：本地 PyMuPDF + OCR，还是 MinerU 云端分块解析；需确认 Token、扫描质量与书籍版权/上传范围。

## 本地素材索引

| 项 | 值 |
|---|---|
| 文件 | `计算机组成与设计硬件软件接口risc-v中文.pdf`（仓库根目录） |
| 类型 | 原书扫描 PDF |
| 大小 | 216,562,293 B（约 206.5 MiB） |
| 页数 | 495 |
| 文本层 | 无（`pypdf` 提取前 16 页均为 0 字符） |
| 版本 | RISC-V Edition 第 5 版中文版；机械工业出版社（华章），2021（据 PDF 元数据/前言） |
| SHA256 | `29983cbe9569fbb8d859c8a3bf54c570133d892fce031b015d9acf3e0c69244a` |
| Git | 原 PDF **不入库**；`full.md` 与 `images/` 按库内解析产物惯例入库；`_parts/`、`full_part*.md` 不入库 |
| 阅读方式 | 本地 PyMuPDF 按页渲染；结构化解析用 MinerU 云端（495 页 > 200 页，走 `doc_to_md_split.py` 分块）；扫描件 OCR 质量取决于原图 |
| 阶段映射 | S01–S07，见上方路线表 |
| 解析产物 | `99_Attachments_附件/Computer_Organization_RISCV_原书解析/full.md`（1.5 MB，14,928 行，412 个标题，740 张图 / 21 MB） |
| 解析索引 | [Computer_Organization_RISCV_08_解析索引.md](Computer_Organization_RISCV_08_解析索引.md)（章节行号地图 + 关键小节速查 + OCR 质量） |

> 移动/替换 PDF 后请同步更新本表；引用时用“章/节”，页码待与纸书目录核对。

> **MinerU 解析状态（2026-12-13）**：已完成。3 块（195/195/105 页）合并为 `full.md`，按行号索引见 [08_解析索引](Computer_Organization_RISCV_08_解析索引.md)。原 PDF、`_parts/` 与 `full_part*.md` 仅本地保留。

## 文件关系与阅读顺序

本目录是“一个主题、多种载体”，不是多篇互不相干的笔记。分工如下：

| 文件 | 角色 | 怎么用 |
|---|---|---|
| `00_学习路线与问题地图.md` | **总入口 / 路线** | 先读这一篇；所有配套文件都从这里挂出去 |
| `01_全书图谱.html` | **讲解层（主入口）** | 浏览器打开；侧边栏切换导图/章节/S01–S07；内嵌 SVG 图 |
| `02_思维导图.md` | **大纲源** | 看森林；可导入 XMind / markmap；也是 HTML 导图的数据源 |
| `02_思维导图.xmind` | **XMind 版导图** | 用 XMind 打开；与 02 的 MD 同源，适合演示/修改 |
| `03_章节讲解.md` | **长文底稿** | 章节细节、公式、MCU 映射；HTML 的内容底稿 |
| `04_全书结构.drawio` | **图源：章节依赖** | drawio 打开/编辑；对应 HTML 的“章节依赖”图 |
| `05_流水线冒险.drawio` | **图源：5 级流水线** | drawio 编辑；对应 HTML 的 S04 图 |
| `06_存储层次.drawio` | **图源：存储层次** | drawio 编辑；对应 HTML 的 S05 图 |
| `07_多核一致性.drawio` | **图源：多核一致性** | drawio 编辑；对应 HTML 的 S06 图 |
| `08_解析索引.md` | **原书全文索引** | `full.md` 的章节行号地图、关键小节速查、OCR 质量 |
| `09_评审记录.md` | **V1 评审与已知问题** | drawio/HTML/MD 的校验结果、修复项与待决问题 |

**推荐阅读顺序**：

```text
00 路线（本篇）
  → 01 全书图谱 HTML（先看总览 + S01）
    → 02 思维导图（XMind 或 MD，建立森林感）
      → 03 章节讲解（逐章细节）
        → 08 解析索引（需要查原文时）
        → 04–07 drawio（需要改图时再打开）
          → 09 评审记录（改图/接手前先看）
```

一句话记忆：**HTML 是讲解层，MD 是底稿，drawio 是图源，XMind 是导图，08 是原文索引，09 是评审；00 是总入口。**

> **drawio 与 HTML 的关系**：drawio 是图源，HTML 内嵌 SVG 是手工同步版本；改 drawio 不会自动更新 HTML。改完后要么按同一结构改 HTML 的 `<svg>`，要么从 drawio 导出 SVG 替换对应块。

## 配套图谱（V1）

- [全书图谱 HTML](Computer_Organization_RISCV_01_全书图谱.html)：思维导图 / 章节依赖 / S01 完整样板 / S02–S07 骨架，自包含离线可开。
- [思维导图大纲](Computer_Organization_RISCV_02_思维导图.md)：可导入 XMind / markmap。
- [思维导图 XMind](Computer_Organization_RISCV_02_思维导图.xmind)：XMind 8/12 兼容格式（legacy `content.xml`），已含 56 个主题。
- [章节讲解底稿](Computer_Organization_RISCV_03_章节讲解.md)：第 1 章完整，S02–S07 结构化占位。
- [MinerU 解析索引](Computer_Organization_RISCV_08_解析索引.md)：`full.md` 的章节行号地图、关键小节速查与 OCR 质量说明。
- [V1 评审记录](Computer_Organization_RISCV_09_评审记录.md)：drawio/HTML/MD 的校验结果、修复项与待决问题。
- drawio 图源：[全书结构](Computer_Organization_RISCV_04_全书结构.drawio) · [流水线冒险](Computer_Organization_RISCV_05_流水线冒险.drawio) · [存储层次](Computer_Organization_RISCV_06_存储层次.drawio) · [多核一致性](Computer_Organization_RISCV_07_多核一致性.drawio)。

## 关联笔记

- [TriCore Trap 篇](../01_Core/01_AURIX_TC3xx/AURIX_TC3xx_Core_Trap_System_Types_Triggers_Handling.md)
- [ARM M7 异常模型](../01_Core/02_ARM_Cortex/ARM_M7_Core_Exception_Model_Types_Entry_Return.md)
- [TriCore Trap vs Cortex-M7 异常对比](../01_Core/03_Comparison/Core_Comparison_TriCore_Trap_vs_CortexM7_Exception.md)
- [ARM M7 CPU 与总线架构路线](../01_Core/02_ARM_Cortex/ARM_M7_Core_CPU_Bus_00_学习路线与问题地图.md)
- [SoC 设计基础教程精读路线](../00_SoC_Design_Book_精读/SoC_Book_00_学习路线与问题地图.md)
- [TC3xx Flash 等待周期](../02_Memory/02_Flash/HW_Mem_Flash_TC3xx_Wait_Cycle_Mechanism.md)
- [TC3xx RAM 索引](../02_Memory/01_RAM/TC3xx_Mem_RAM_INDEX.md)

## 标签

`#计算机组成` `#RISC-V` `#体系结构` `#精读` `#目的驱动` `#MCU验证`

## Agent 整理记录

- 2026-12-13：按 `purpose-driven-book-study` 建立路线。已核对 PDF 元数据、封面/前言/目录：RISC-V Edition 第 5 版中文版，495 页，扫描无文本层；采用前言“硬件人员”导读路径，建立 S01–S07。尚未开始章节精读。
