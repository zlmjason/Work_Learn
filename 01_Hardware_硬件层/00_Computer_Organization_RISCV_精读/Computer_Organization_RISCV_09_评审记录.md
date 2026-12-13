# V1 综合体评审记录

> 评审对象：`00`–`08` 文件，重点是 4 份 drawio 图源与 HTML 讲解层。
>
> 评审日期：2026-12-13。方法：XML/链接/结构自动校验 + Chrome headless 截图 + 人工对照书目录与路线。

## 核心问题

这套“思维导图 + drawio + MD + HTML”是否可信、可维护、可复现？图上的每条边是否表达了正确的机制，而不是好看但误导？

## 结论

V1 的结构、文件关系、HTML 入口和 MD 模板通过自查；drawio 发现并修复 3 类问题（多行标签被 XML 属性归一化、流水线冒险边语义不准、章节依赖图例不一致）。`full.md` 发现 473 张未被引用的图片（约 9.4 MB），列为待决问题。drawio 的 GUI 渲染未在本机验证（无 drawio CLI），需人工打开确认。

## 背景

本轮把书做成四层载体：HTML 讲解、MD 底稿、XMind/MD 导图、drawio 图源。评审重点不是“有没有文件”，而是：

- 文件之间是否有明确的主从关系；
- HTML 的图与 drawio 的图是否表达同一机制；
- 图像/标签在 drawio 的 XML 里是否真的会按预期渲染；
- 解析产物是否完整、可检索、没有明显坏链。

## 关键机制

### 1. 评审对象

| 文件 | 评审点 |
|---|---|
| `00_学习路线与问题地图.md` | 路线、文件关系、PDF/MinerU 索引、链接 |
| `01_全书图谱.html` | 视图切换、SVG 图、S01 内容、内部/外部链接、离线自包含 |
| `02_思维导图.md` / `.xmind` | 大纲与 XMind 主题数、格式兼容 |
| `03_章节讲解.md` | 9 个推荐章节、公式、MCU 映射、链接 |
| `04_全书结构.drawio` | 六章依赖、三条主线、图例、边的虚实 |
| `05_流水线冒险.drawio` | 5 级流水、forwarding/stall/flush 的方向与语义 |
| `06_存储层次.drawio` | 层次顺序、AMAT、箭头 |
| `07_多核一致性.drawio` | coherence vs consistency、MESI、总线/内存 |
| `08_解析索引.md` | 章节行号、OCR 质量、图片引用 |

### 2. 自动校验结果

| 项 | 结果 |
|---|---|
| drawio XML 解析 | 4/4 通过 |
| HTML 视图/导航 id | 9/9 对齐 |
| HTML 本地链接 | 全部存在；无外部 http/CDN |
| HTML 渲染 | Chrome headless 截图：overview / S01 / S04 通过 |
| MD 链接 | 三份 MD 全部解析到现有文件 |
| XMind | zip 内 4 个 XML 全部合法；56 个 topic |
| `full.md` | 14,928 行、412 标题；267 个图片引用全部存在 |
| 图片库存 | 740 张；473 张未被 `full.md` 引用（约 9.4 MB） |

### 3. 发现与修复

| # | 严重度 | 发现 | 处理 |
|---:|---|---|---|
| 1 | 高 | drawio 节点标签里的换行写在 XML **属性**中，XML 解析会把它归一化成空格，双行标题变一行 | 标签改用 `<br>`（`html=1`），已重新生成并解析验证 |
| 2 | 高 | `05_流水线冒险.drawio` 原先把 `ID→EX` 标成 forwarding、`EX→MEM` 标成 load-use，方向和机制都不对 | 改为 `MEM→EX`、`WB→EX` 两条 forwarding；`EX→ID` 标 load-use stall；`EX→IF` 标 branch flush |
| 3 | 中 | `04_全书结构.drawio` 的图例说“虚线=概念回读”，但 Ch4/Ch5→Ch6 是实打实的前置依赖，却画成虚线 | Ch4/Ch5→Ch6 改实线；图例改为“实线=前置依赖；金色虚线=度量/验证主线贯穿” |
| 4 | 中 | `06_存储层次.drawio` 全部用虚线，和 04 的虚线语义冲突 | 层次箭头改实线；标题已说明“越往下越慢/越大” |
| 5 | 低 | `07_多核一致性.drawio` 的 Cache 盒没有标 MESI，读者要去看旁注 | Core 盒补 `MESI` 一行 |
| 6 | 中 | HTML 内嵌 SVG 与 drawio 是**两套手工维护的图**，改 drawio 不会自动更新 HTML | 在 00 的文件关系中明确“drawio 是图源，HTML SVG 需手工同步”；HTML S04 已补 forwarding/stall/flush 箭头，与 drawio 语义对齐 |
| 7 | 中 | `full.md` 有 473 张未被引用的图片（约 9.4 MB），仓库体积翻倍 | 暂不删除；列为待决问题，逐章核对后再决定是否裁剪 |
| 8 | 低 | doc-review 报 `文件名可能未大写缩写: ['MPU']` | 误报：`Computer` 含 `mpu`；不改文件名 |

### 4. 未解决 / 待确认

- **drawio GUI 渲染**：本机没有 drawio CLI，只有 XML/结构校验；请用 draw.io 打开 4 份文件目检标签、箭头、连线是否重叠。
- **HTML 与 drawio 同步**：当前是手工同步；若后续频繁改图，考虑用 drawio 导出 SVG 再替换 HTML 中对应 `<svg>`，减少两套图漂移。
- **`full.md` 图片裁剪**：473 张 orphan 图可能是 MinerU 提取但未插入正文的图；删之前要确认没有值得补回的图。
- **OCR 公式/表格**：第 4 章标题层级、公式上下标、表格断行仍需对照原 PDF。
- **附录 B/C/D**：本扫描件只有附录 A；如需 GPU/控制/指令参考，另找网络内容。

## 应用场景

- 每次改 drawio/HTML 图后，按本记录第 3 节复查“标签是否多行、箭头方向是否表达机制、图例是否一致”。
- 新人接手时，先读 00 的文件关系，再读本评审记录，避免把 drawio 当 HTML 的自动源。
- 后续 V2 扩章时，把新图纳入同一套评审清单。

## 关联笔记

- [学习路线与问题地图](Computer_Organization_RISCV_00_学习路线与问题地图.md)
- [全书图谱 HTML](Computer_Organization_RISCV_01_全书图谱.html)
- [解析索引](Computer_Organization_RISCV_08_解析索引.md)
- [WORKBENCH](../../WORKBENCH.md)

## 待补充问题

1. drawio 在 draw.io Desktop / diagrams.net 的实际渲染目检结果。
2. 473 张 orphan 图片的取舍：保留、裁剪，还是逐章补回正文。
3. HTML SVG 是否改为由 drawio 导出，建立单一图源。
4. 第 4 章标题、公式、表格的 OCR 逐条校对。
5. XMind 12 打开 legacy 格式的兼容性确认（结构已按库内样例生成）。

## 标签

`#计算机组成` `#RISC-V` `#评审` `#drawio` `#HTML` `#知识库`

## Agent 整理记录

- 2026-12-13：完成 V1 自查；修复 drawio 标签/边/图例问题，记录 full.md 图片库存问题与 drawio/HTML 同步限制。
