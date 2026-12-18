# TC3xx DOC-001 ACS + GCC + Makefile 工具链迁移方案

> 文档：TC3xx_DOC-001_ACS_GCC_Makefile_工具链迁移方案 ｜ 版本：v0.1 ｜ 状态：已验证（master 已合入） ｜ 更新：2026-12-18 ｜ 修改人：Claude

## 核心问题

在不破坏现有 ADS 1.7.2/TASKING 可回退路径、不误写 UCB、不改变板卡安全状态的前提下，如何把 TC397 外部工程迁到 ACS 1.0.24 的 TriCore GCC + make，并接入 ZeZhan 的 AURIX MCP / TCF 调试链路，使“构建 → 静态检查 → 主机测试 → 烧录 → 上板回归”成为可重复的自动化闭环？

## 结论

1. **可行，但不是“换个编译器”四个字**：现有工程已具备 GCC 基础（`Lcf_Gnuc_Tricore_Tc.lsl`、iLLD 的 GCC 支持、另一个官方示例中的 `portable/GCC/TC3` FreeRTOS port），主要工作量在构建脚本、FreeRTOS port 切换和编译器相关内建函数/启动与 trap 胶水。
2. **分阶段推进、逐级披露、每阶段一个门禁**：当前只推进到 Stage 1（安装 ACS）；未通过门禁不展开下一阶段，不提前改工程代码，不自动烧板。
3. **三条安全红线**：
   - 现有 `ADS/FreeRTOS` 的 TASKING 构建基线和 `study/ai-lab`、`study/trap-sim`、`master` 分支不动；新工作只在新分支 `exp/DOC-001-acs-gcc-build`；
   - 烧录必须人工确认，禁止默认 `-bmhd on`、`-erase all` 和任何 UCB 写入；GCC 产物输出到独立目录，不覆盖现有 `Debug/` 基线产物；
   - 未上板实测的结论只能写“待实测/待上板”。
4. **当前状态（2026-12-18）**：用户决定**此后不再使用 ADS/TASKING 作为日常构建链**；已将 `exp/DOC-001-trap-gcc`（含 GCC + Makefile + 自动化脚本 + AI Lab + TrapSim）快进合并到 `master`（`6d569f7`），master 即 GCC 主分支；`exp/DOC-001-blink-demo`、`study/ai-lab`、`study/trap-sim` 等保留不动。master clean 构建/检查/PC 测试 PASS，已烧录 master 固件并经 TCF `debug-ai` 验证 PASS；板子保持运行。

### 阶段总览（只看这一屏）

| 阶段 | 目标 | 是否碰板 | 门禁（通过才能下一阶段） |
|---|---|---|---|
| Stage 0 | 基线冻结与回滚点 | 否 | 分支/commit/产物 SHA-256/工具版本已记录 |
| Stage 1 | 安装并验证 ACS 1.0.24（GCC/make/AurixFlasher/TCF 后端） | 否 | 工具路径和版本实测记录；ADS 1.7.2 与 DAS/UDE 未被破坏 |
| Stage 2 | 新分支建立 GCC + Makefile 构建（只编译） | 否 | ELF/HEX/MAP 产出；0 error；PC 测试通过；map 检查通过；用户确认 |
| Stage 3 | 首次 GCC 产物烧录与启动验证 | **是（人工在场）** | 烧录/校验成功；板子正常启动；UCB 未被改写；失败可回退 TASKING |
| Stage 4 | 功能回归（AI Lab / TrapSim） | **是** | 约定用例通过或有记录的偏差；未测项明确列出 |
| Stage 5 | 自动化闭环与 MCP/调试接入 | **是（烧录仍人工确认）** | 一键构建+主机测试；受控烧录；调试链路可用或有明确替代 |
| Stage 6 | 收尾、文档、人工批准后合并 | 否 | 评审检查单通过；用户批准合并；WORKBENCH/INDEX 更新 |

## 基本信息

| 项 | 内容 |
|---|---|
| 任务号 | `DOC-001` |
| 等级 | `L2 复杂`（改构建工具链、启动/port、烧录流程） |
| 类型 | `修改 / 实验` |
| 负责人 | 用户（批准与上板）；Claude（草案、实现、构建分析） |
| 日期 | 2026-12-17 |
| 关联需求/缺陷 ID | 无 |
| 目标分支 | `exp/DOC-001-acs-gcc-build`（从 `study/ai-lab` @ `6a7896c` 拉出；旧分支只读保留） |
| 外部工程 | `C:\Users\11064\Desktop\TC397_Platform_Jason\ADS\FreeRTOS` |
| 状态 | `已验证（master 已合入）` |

## 背景：现状基线（2026-12-17 实测）

### 工具与环境

| 项 | 现状 | 影响 |
|---|---|---|
| 现有 IDE | ADS 1.7.2（`C:\Infineon\AURIX-Studio-1.7.2`） | 保留为 TASKING 回退构建链 |
| 现有编译器 | 仅 `Compilers\Tasking_1.1r8\ctc\bin\cctc.exe`，无 `tricore-gcc` | ZeZhan MCP 的 `make + tricore-gcc` 不能直接构建现有工程 |
| 现有烧录器 | `plugins\com.infineon.aurix.tools_1.7.2\build_system\tools\AurixFlasher_v2.5.3.0\AurixFlasher.exe` | 旧布局；`-h` 支持 `-hex/-elf/-erase/-ver/-bmhd/-connect/-start/-log`，无 `-id`/`-prog` |
| DAS | `C:\Program Files\DAS64`（ADS 自带安装包 `DAS_V7_3_7_SETUP.exe`，Release Notes 2019-07-09） | 低于 TCF Debugger 要求的 DAS 8.3.0.1；安装 ACS 时不要破坏旧 DAS/UDE 回退 |
| 现有调试器 | PLS UDE Starterkit 2021；`C:\Users\11064\Desktop\UDE_Automation\Targets\AppKit_TC39xB.cfg` 使用 DAS | 本轮目标是不再依赖 UDE；GCC 未验证前保持可用 |
| 目标 IDE | ACS 1.0.24 已安装：`C:\Infineon\AURIX-Configuration-Studio-1.0.24`（约 15 GB；Release Notes 支持 TC39x / KIT_A2G_TC397_5V_TFT） | 提供 TriCore GCC 11.3.1、GNU Make 4.2.1、AURIXFlasher 3.1.0.0 与 TCF 调试后端 |
| DAS | ACS 随附 `das-setup-8.4.0.exe` → 已安装 `C:\Program Files\DAS64`（TAS/DAS 8.4.0，含 `tas_server.exe`、`das_api.dll`） | 满足 TCF Debugger 要求的 ≥8.3.0.1；安装 ACS 后旧 DAS 7.3.7 目录曾缺失，已由 8.4.0 取代；UDE 回退需后续复测 |
| 下载记录 | 用户下载到 `C:\Users\11064\Downloads\aurixconfigurationstudio_1.0.24_Windows_x64.exe`（1,371,100,688 B，SHA-256 `3f2acf97589c0675d644f74a29bc26b72601d569ed3c4e645a870b01b9426675`） | 直链 403 需登录；已安装，安装日志 `C:\Users\11064\Downloads\acs_install.log`、`das_install.log` |

### git 基线

| 分支/引用 | commit | 说明 |
|---|---|---|
| `master` | `097e78e` | TASKING 可构建基线 |
| `study/ai-lab` | `6a7896c` | AI Lab 已合入、编译通过（待上板）；本轮迁移的起点 |
| `study/trap-sim` | `5a7f426` | TrapSim 实验改动保留，不直接合入本轮 |

### 现有产物基线（TASKING，`Debug/`）

| 文件 | 大小 | SHA-256 |
|---|---|---|
| `Debug/FreeRTOS.elf` | 3,357,040 B | `11467b840aa59ec5c6d9ac5f0b01b53f433dbb1609f371a8378f4a7fc6bd32a2` |
| `Debug/FreeRTOS.hex` | 62,260 B | `53586f2f09e6d60d9f987352a67ffbd6ff0048139e7390c51f0920a09bee9719` |
| `Debug/FreeRTOS.map` | 1,311,852 B | `46c8580b85d699cfbd161dd502e1a564313d15fe40c7ec84f7efd81352c2577d` |

### 关键现状事实

- `Debug/FreeRTOS.hex` 除 PFlash（`0x80000000` 缓存别名 / `0xA0000000` 非缓存别名）外，还含 **UCB BMHD** 段：`0xAF400000-0xAF4007F4`、`0xAF401000-0xAF4017F4`（map 中 `mpe:ucb` / `bhm_0_orig` 等）。任何自动烧录都必须默认 `-bmhd off` 并禁止 `-erase all`。
- 工程已含 `Lcf_Gnuc_Tricore_Tc.lsl`；`ADS/iLLD_TC375_ADS_FreeRTOS_Basic/OS/FreeRTOS/portable/GCC/TC3/` 存在现成 GCC FreeRTOS port（与当前 `portable/Tasking/TC3` 并列，含 `_syscall/_mfcr/_nop/_dsync` 与 `__attribute__((interrupt_handler))` 等 GCC 写法）。
- 现有源码中的 TASKING 内建/写法（Stage 2 需处理）：`Configurations/FreeRTOSConfig.h` 的 `__disable(); __debug();`、`Configurations/Ifx_Cfg_Ssw.c/.h` 的 `__debug()`、`Cpu0_Main.c` 的 `__nop()`、`TrapSim/`（`study/trap-sim` 分支）的 `__mfcr()`、`__syscall()`、`__debug()`。
- 历史经验 LRN（见 `.learnings/LEARNINGS.md`）：ADS 会自动把工程内所有目录加入 include；FreeRTOS 的 port 选择是“目录选择”而非 `#ifdef`，GCC 工程必须排除 `portable/Tasking/TC3`，否则头文件会互相抢占。

## 关键机制

### 1. 目标架构（迁后）

```text
代码（iLLD + FreeRTOS + Configurations + App）
        │
        ▼
ACS 1.0.24: tricore-gcc + make（GCC/TC3 port，Lcf_Gnuc_Tricore_Tc.lsl）
        │ ELF / HEX / MAP（build_gcc/，不覆盖 Debug/ 基线）
        ▼
AurixFlasher（ACS 自带，DAS，参数固定 -bmhd off、-erase on、-ver on、-log）
        │ 人工确认 + 用户在场
        ▼
TC397 AppKit TC39xB（启动 / FreeRTOS / AI Lab / TrapSim）
        ▲
        │ 调试与读变量：TCF Debugger（DAS ≥8.3.0.1）→ 后续再接 MCP
```

自动化目标：**主机侧（构建、map 检查、PC 测试）全自动；硬件侧（烧录/复位/运行测试）脚本化但保留人工确认闸门。**

### 2. 安全措施（防翻车）

| ID | 措施 | 验证方式 |
|---|---|---|
| S-01 | 旧分支与旧工具链只读保留：不改写 `master`、`study/ai-lab`、`study/trap-sim`；新分支 `exp/DOC-001-acs-gcc-build` | `git branch -vv`、`git status`；旧 commit 可达 |
| S-02 | GCC 产物写入独立目录（如 `build_gcc/`），**不覆盖** `Debug/` 下 TASKING 基线产物 | 对比 SHA-256 与文件列表 |
| S-03 | ACS 安装到独立目录（建议纯英文无空格路径，如 `C:\Infineon\AURIX-Configuration-Studio-1.0.24`），不卸载 ADS 1.7.2 / UDE / 旧 DAS | 安装后旧 `AurixFlasher.exe -h`、UDE 配置仍可访问；记录 DAS 版本变化 |
| S-04 | 安装 ACS 时不勾选/不执行任何烧录/连接板卡操作；Stage 1 全程不接板或板子保持安全状态 | 记录用户确认；无硬件会话 |
| S-05 | 烧录前必须人工确认（板卡安全、线缆、探针独占、产物路径/SHA-256）；AI 不自动烧板 | 任务卡“烧板确认”签名/日期 + 命令回放 |
| S-06 | 烧录参数固定 `-bmhd off`、`-erase on`、`-ver on`、`-log <xml>`；**禁止** `-erase all`、`-bmhd on`、任何 UCB 写操作；如支持 `-prog off` 先做空跑/只读确认 | 命令审计 + XML 日志 + 首次烧录后检查 UCB 区未被改写（❓具体读回手段在 Stage 3 前核实） |
| S-07 | 烧录前关闭 UDE 会话（同一探针只能一个会话占用）；先确认 DAS 正常、设备唯一 | 烧录日志连接成功、无多会话冲突 |
| S-08 | 首次 GCC 上板失败的回退路径：用已验证的 TASKING `Debug/FreeRTOS.hex`（SHA-256 已记录）通过 UDE/既有方式回刷 | 回退步骤写入任务卡；失败后记录日志并停止自动重试 |
| S-09 | 独立编译、独立审查、小步提交；不在同一阶段混入 TrapSim/AiLab 逻辑改动 | `git diff --stat`、评审检查单 |
| S-10 | 不把构建产物、安装包、密钥/NDA 资料提交进 Work_Learn 或外部工程；仓库只放文档与脚本 | `git status`、提交前检查 |
| S-11 | 任何“成功”结论必须有证据：命令、退出码、日志、实际读数；未上板只能写“待实测” | 任务卡证据表 |
| S-12 | DAS 版本升级（若 ACS 附带或 TCF 需要 ≥8.3.0.1）前先记录旧安装包位置（`ADS\DAS_V7_3_7_SETUP.exe`、Memtool 目录中同版本安装包），确保可回退 | 升级前后版本记录；UDE 回退测试（可选） |

### 3. 逐级披露规则

- **L0（一屏）**：只看「结论」+「阶段总览」+「安全措施」。
- **L1（当前阶段）**：只展开当前 Stage 的步骤与门禁；未过门禁不打开下一 Stage 的实现细节。
- **L2（动手时）**：按需看「附录 A 改动文件清单」「附录 B GCC/TASKING 差异」「风险与回滚」。
- 每次进入下一阶段前，在对话中给出：本阶段目标、已做、证据、剩余风险、是否请求确认；不一次性倾倒后续阶段细节。

### 4. 自动化闭环设计（目标形态）

| 环节 | 目标命令/工具 | 自动化程度 | 人工闸门 |
|---|---|---|---|
| 构建 | `make all`（ACS GCC + Makefile）或 `build.py` | 全自动 | 无 |
| 构建校验 | 解析 MAP/ELF/HEX：内存区域、BMHD 段、`g_ai` 符号、产物 SHA-256、warnings 统计 | 全自动 | 无 |
| 主机测试 | 现有 `gcc ... PC/test_lab.c`（AI Lab 逻辑） | 全自动 | 无 |
| 烧录 | `AurixFlasher.exe` 包装脚本（固定安全参数 + 日志解析） | 脚本执行 | **每次人工确认 + 用户在场** |
| 上板运行测试 | 先人工观察（调试器/UART/示波器等），稳定后用 TCF/MCP 读 `g_ai`、TrapSim 日志或串口输出自动比对 | 逐步自动化 | 首次与异常处理需人工 |
| 调试 | VS Code TCF Debugger（优先）；MCP 桥接待实测 | 半自动 | 外设寄存器写需单独确认 |
| Agent 接口 | ZeZhan `aurix-mcp-server-py`（手动注册到 Claude Code）或自有轻量 wrappers | 受控 | 烧录确认框/脚本闸门不可绕过 |

## 分阶段执行（逐级披露）

### Stage 0：基线冻结与回滚点（已完成）

- [x] 记录 git 分支/commit：`master@097e78e`、`study/ai-lab@6a7896c`、`study/trap-sim@5a7f426`
- [x] 记录 `Debug/FreeRTOS.elf/.hex/.map` 大小与 SHA-256（见上）
- [x] 记录工具版本/路径：ADS 1.7.2、TASKING 1.1r8、AurixFlasher 2.5.3.0、DAS 7.3.7、UDE 2021
- [x] 记录 HEX 含 UCB BMHD 地址段
- 门禁 G0：通过（只读记录，无改动）。

### Stage 1：安装并验证 ACS 1.0.24（已完成只读验证；等待 G1 确认）

**目标**：ACS 安装完成且工具可调用；不修改任何工程文件，不接板烧录。

1. 用户下载 `aurixconfigurationstudio_1.0.24_Windows_x64.exe` 到 `C:\Users\11064\Downloads`（SHA-256 见上）。
2. 已静默安装到独立目录 `C:\Infineon\AURIX-Configuration-Studio-1.0.24`（约 15 GB，纯英文路径）。
3. 已只读验证（2026-12-17）：
   - [x] GCC：`eclipse\tricore-gcc11\bin\tricore-elf-gcc.exe` → `tricore-elf-gcc.exe (AURIX(tm) GCC - Built 2026-08-03) 11.3.1 20221230`；`-dumpmachine` = `tricore-elf`；multilib 含 `tc162`、`tc18` 等
   - [x] make：`eclipse\tools\make.exe` → `GNU Make 4.2.1`
   - [x] AurixFlasher：`eclipse\plugins\com.ifx.ads2.flash_2.0.24\AurixFlasherSoftwareTool\3.1.0.0\AURIXFlasher.exe` → `AURIX Flasher Software Tool 3.1.0.0, built on 2026/9/1`；`-l` 含 `TC39x B step` / `TC39x B step Extended / ADAS`
   - [x] AurixFlasher 3.1.0.0 选项（`-h`）：`-hex/-elf`、`-id`、`-freq`、`-erase on|all|off`、`-prog on|off`、`-ver on|off`、`-ucb on|off`（帮助中标注别名 `-bmhd`）、`-connect 0|6`、`-start on|off`、`-log`、`-script`；**含 `-prog off`**（注意：`-prog off` 只禁止编程、不禁止擦除；仅校验须同时 `-erase off -prog off -ver on`，不能单独配 `-erase on` 当空跑）
   - [x] TCF 调试后端：`eclipse\plugins\com.rt.hightec.tcf.agent.launcher_1.0.69\res\aurix-debugger.exe`（9,198,575 B）、`mcdxdas.dll` 及 TCF 插件存在；Release Notes：TCF Launcher 1.0.69 / TCF Agent 1.63
   - [x] DAS：ACS 后旧 `C:\Program Files\DAS64` 目录缺失（注册表曾仍列 7.3.7）→ 已安装 ACS 随附 `das-setup-8.4.0.exe` → `C:\Program Files\DAS64` 为 TAS/DAS 8.4.0（`servers\tas_server.exe`、`clients\das_api.dll`、`win32\das_api.dll`）
   - [x] 旧 ADS 1.7.2：`Aurix-studioc.exe`、TASKING `cctc.exe`、旧 `AurixFlasher v2.5.3.0 -h` 仍可访问/运行；UDE 目录仍在；未做旧 UDE 与 DAS 8.4 的兼容性运行验证
4. **未执行**：未连接板卡、未运行带 `-hex/-elf` 的烧录、未改工程、未卸载旧 ADS。
5. 门禁 G1：只读验证完成；**用户已于 2026-12-17 确认继续，进入 Stage 2**。⚠️ 注意：旧 DAS 7.3.7 已被 8.4.0 取代，如 UDE 需要回退，可用 `C:\Infineon\AURIX-Studio-1.7.2\DAS_V7_3_7_SETUP.exe` 重装（未执行）。

### Stage 2：GCC + Makefile 构建（只编译，不烧录）

1. 从 `study/ai-lab@6a7896c` 创建新分支 `exp/DOC-001-acs-gcc-build`（不 rebase/不改写旧分支）。
2. 新增根 `Makefile`（供 ACS GCC 构建，输出到独立目录 `build_gcc/`；不要覆盖 `Debug/`）：
   - 编译器：ACS 的 `tricore-elf-gcc`；链接脚本：`Lcf_Gnuc_Tricore_Tc.lsl`；
   - 源文件与 include 以现有构建真实清单为准（可读 `Debug/*Include_paths.opt` / `subdir.mk` 对照，不凭猜测）；排除 `portable/Tasking/TC3` 与未使用的 `MemMang/heap_*.c`，选用 `portable/GCC/TC3` 和唯一的 heap；
   - 将 `Libraries`、`Configurations`、`OS/FreeRTOS`、`Cpu*_Main.c`、`AiLab.c` 等纳入；宏定义与 ADS `.cproject` 对齐。
3. 处理 TASKING → GCC 源码差异（附录 B）：`FreeRTOSConfig.h`、`Ifx_Cfg_Ssw.c/.h`、`Cpu0_Main.c`；逐项记录改动与依据。
4. 编译仅生成产物，不烧板：
   - `0 error`；warning 数量/内容记录并与 TASKING 基线对照；
   - 生成 `build_gcc/FreeRTOS.elf/.hex/.map`（命名可对齐后续 MCP，但先独立目录）；
   - 检查 map：`g_ai` 等关键符号存在；内存段与 TASKING 基线对照（PFlash、RAM、UCB/BMHD 段是否符合预期）；不得出现未预期 UCB 布局变化；
   - PC 主机测试（AI Lab 逻辑）继续通过。
5. 门禁 G2：构建产物存在、0 error、告警已评审、PC 测试通过、map 检查通过、**未烧板**；用户确认后再进入 Stage 3。
   - 状态：✅ 2026-12-17 已达成（详见「实现记录」）；**等待用户确认后进入 Stage 3**。

### Stage 3：首次 GCC 烧录与启动验证（硬件门）

前置条件：Stage 2 已通过；板卡处于安全状态；用户在场并明确同意本次烧录；UDE 已关闭；探针/板卡唯一；记录 `build_gcc/FreeRTOS.hex` 与 `build_gcc/FreeRTOS.elf` SHA-256 与时间戳。

1. 先确认 ACS 版 `AurixFlasher.exe -h` 的实际选项（特别是 `-ucb`/`-bmhd`、`-erase`、`-ver`、`-log`、`-prog`/`-id`）；只读校验用 `-erase off -prog off -ver on`（`-prog off` 单独不禁用擦除，严禁配 `-erase on` 当空跑），否则直接进入受控首次刷写。首次烧录前用 `-log` 核对擦写范围，确认未触碰 UCB（`0xAF400000/0xAF401000`）。
2. 首次刷写命令模板（参数以 ACS 版 `-h` 为准，禁止擅自加 `-bmhd on`/`-erase all`）：

   ```text
   AurixFlasher.exe -hex build_gcc\FreeRTOS.hex -erase on -ver on -start on -bmhd off -log flash_gcc.xml
   ```

3. 成功判据：退出码 0；XML 日志无 error；verify 成功；板子启动后 FreeRTOS 任务运行、AI Lab 周期行为符合预期（具体观测值按 AI Lab 指南）。
4. 额外安全确认：UCB/BMHD 区域未被改写（具体读回方式在首次烧录前核实并在本任务记录；若无法确认，暂停并回报用户）。
5. 失败处理：记录日志与现象 → 不自动重试 → 回退刷已知可用 TASKING 基线镜像（SHA-256 见基线表），恢复后分析。
6. 门禁 G3：GCC 镜像可启动且通过基础观测；失败已回退或明确原因；用户确认 → 进入 Stage 4。
   - **2026-12-17 首次烧录记录（G3 已通过）**：用户接板并确认安全后执行
     `AURIXFlasher.exe -hex build_gcc\FreeRTOS.hex -id 0 -erase on -prog on -ver on -ucb off -connect 6 -start on -log build_gcc\flash_gcc.xml`
     → 退出码 0；识别 `TC39x B step`；Erase/Program/Verify 均 Pass；`Flash memory differences found: 0 Bytes`；共 990 条 warning **全部**是 HEX 中 `0xAF400000–0xAF4017F0` UCB 地址被跳过（`reserved area ... skipped`，`-ucb off` 生效），无其他被跳过地址；日志 `build_gcc/flash_gcc.xml`、`build_gcc/flash_stdout.log`；耗时 3685 ms。**用户目视确认板上 LED1（约 250 ms）/LED2（约 500 ms）正常闪烁 → FreeRTOS 启动，G3 通过。**
   - **第二次烧录（观察烧录过程）**：用户要求再次烧录观察 LED 行为；同参数执行（log `build_gcc\flash_gcc_2.xml`、stdout `build_gcc/flash_stdout_2.log`）→ 退出码 0，Verify Pass，990 条 warning 仍全部为 UCB 地址跳过，耗时 2730 ms。烧录期间 `-connect 6` 使芯片 reset & halt，CPU 停在擦写/校验阶段，LED 不翻转（停在停止瞬间的状态）；`-start on` 复位后恢复闪烁。
   - **第三次烧录（可见变化验证）**：临时分支 `exp/DOC-001-blink-demo` 将 LED1 翻转周期 250→1000 ms、LED2 500→100 ms，重新编译后同参数烧录（log `build_gcc\flash_blink_demo.xml`）→ 退出码 0，Verify Pass，耗时 2766 ms，UCB 未动；用户目视确认 LED 频率明显变化，证明编译产物确实切换生效。该分支仅作演示，不合并。

### Stage 4：功能回归（AI Lab + TrapSim）

| 用例 | 内容 | 预期/证据 |
|---|---|---|
| R-AI-01 | AI Lab 主机测试（现有 `PC/test_lab.c`） | `PASS` 输出（构建前/后一致） |
| R-AI-02 | 上板运行 AI Lab，观测 `g_ai`/trace 收敛 | 按 [AI Lab 指南](../../../03_Application_应用层/01_Embodied_AI_具身智能/AI_TC397_AI_Lab_线性神经元_训练推理实验指南.md) 的预期范围；记录实测值 |
| R-TR-01 | TrapSim 关键项（需从 `study/trap-sim` 合入/移植到迁移分支后测） | 对照 [TrapSim 跟踪矩阵](../../../01_Hardware_硬件层/01_Core/01_AURIX_TC3xx/AURIX_TC3xx_Core_TrapSim_00_任务跟踪与实验矩阵.md)；重点：`__mfcr`/`__syscall`/trap hook/`__debug` 停止点 |
| R-FS-01 | FreeRTOS 基本调度/任务切换/临界区 | WDG 不触发、任务周期与栈/CSA 正常；记录观测 |
| R-BL-01 | 构建/链接一致性 | 产物哈希、sections、符号表、告警记录 |

- 门禁 G4：上表必需项通过，或偏差有记录且用户接受；未测项写“待实测”。

### Stage 5：自动化闭环与 MCP/调试接入

1. **构建/检查自动化**：把 Stage 2 的构建、map/ELF 检查、PC 测试固化为脚本（建议外部工程 `tools/` 下；Work_Learn 只放文档与命令约定），失败即非零退出码并保留日志。
2. **烧录自动化（受控）**：封装 `AurixFlasher.exe`，只接受白名单参数，固定 `-bmhd off`、`-erase on`、`-ver on`、`-log`，每次执行前要求用户确认并记录 SHA-256；不要绕过人工闸门。
3. **ZeZhan MCP 接入（Claude Code）**：
   - 将 `aurix-ai-agent` 放到外部工程之外的独立目录（不进 Work_Learn 仓库），用独立 Python 环境安装 `aurix-mcp-server-py`（`requires-python >=3.10`，依赖 `httpx==0.28.1`、`mcp==1.28.1`）；
   - `claude mcp add` 以 stdio 注册 `python -m aurix_mcp_server`，设置 `AURIX_ADS_STUDIO_PATH` 指向 ACS 安装目录；
   - 其 `build_run` 需要工作区根目录 `Makefile` 支持 `make all`（默认命令 `make --output-sync -j20 all`），并依赖 `tricore-gcc`/`make` 路径匹配 ACS 布局；先验证 `project_scan` → `build_run` → `flash_program`（每次刷写会弹 Windows 确认框，不能绕过）；
   - 只选择性拷贝其 `skills/` 到项目技能目录并复审；本仓库的工程规范与安全闸门优先。
4. **调试（替代 UDE）**：
   - 评估并安装 `ZeZhan/vscode-aurix-tcf-debugger` VSIX（要求 VS Code 1.102+、DAS ≥8.3.0.1）；先验证 VS Code 中 F5 调试、断点、变量/寄存器、外设视图；注意其首次新会话会强制烧录且失败可能全片擦除重试；
   - 它的 MCP 是 VS Code 内通过 Streamable HTTP 暴露，Claude Code 是否能直连/需桥接必须实测（❓未验证）；未验证前保留 UI 调试或用脚本读变量。
5. 门禁 G5：一键构建 + 主机测试可重复；受控烧录可用；至少一条调试路径可用并留下实测证据；用户确认。

### Stage 6：收尾与合并

- 按评审检查单自检；更新任务卡证据表、WORKBENCH、相关 INDEX；
- 只有在用户明确批准后才合并；旧分支/旧工具链保留；记录 ACS/GCC/make/DAS 版本与回滚方式。

## 实现记录（Stage 2，2026-12-17）

- **分支**：`exp/DOC-001-acs-gcc-build`（从 `study/ai-lab@6a7896c` 拉出；旧分支未改写）
- **commit**：`ee849bc`（外部工程 `TC397_Platform_Jason/ADS/FreeRTOS`）
- **改动文件**：
  - 新增 `Makefile`（ACS GCC 构建；输出 `build_gcc/`）
  - 新增 `OS/FreeRTOS/portable/GCC/TC3/port.c`、`portmacro.h`（取自同工作区 `ADS/iLLD_TC375_ADS_FreeRTOS_Basic/OS/FreeRTOS/portable/GCC/TC3/`，同 Version V10.5.1）
  - `.gitignore` 增加 `/build_gcc/`
  - GCC port 两处适配：`port.c` `portASSERT_IF_IN_ISR()` 补分号（GCC 下 `configASSERT` 为空表达式时缺 `;` 编译失败）；`pxPortCsaToAddress()` 的 `pxCsa` 初始化为 0（消除 `-Wuninitialized`，内联汇编输出实际会覆盖）
- **关键编译/链接选项**：
  - `CFLAGS`: `-mcpu=tc39xx -D__CPU__=tc39xb -D__HIGHTEC__ -O0 -g -fno-common -Wall -Wextra -ffunction-sections -fdata-sections`
  - `-D__HIGHTEC__` 是 iLLD 的 GCC 分支选择宏（`Compilers.h` / `Ifx_Types.h` 没有 `__GNUC__` 分支，GCC 系工具链需定义它）；不是换成 HighTec 商业工具链
  - `LD_FLAGS`: `-mcpu=tc39xx -T Lcf_Gnuc_Tricore_Tc.lsl -Wl,-Map=... -Wl,--gc-sections`
  - include 目录取自现有 TASKING 生成文件 `Debug/TASKING_C_C___Compiler-Include_paths.opt`，把 `portable/Tasking` 换成 `portable/GCC`（FreeRTOS port 按目录选择）
- **构建命令与结果**：`make clean && make -j8 all`（ACS `eclipse\tools\make.exe`）→ 106 源文件，**0 error**，clean build 两次产物 SHA-256 一致
- **告警（全部来自第三方/供应商代码或 LSL，未来自自研文件）**：
  - 36× `OS/FreeRTOS/portable/GCC/TC3/portmacro.h`：`always_inline` 在 `-O0` 的 `-Wattributes` 提示（TASKING 基线无此项；不改 vendor port 属性）
  - 2× `Ifx_Ssw_Infra.c` `-Wunused-parameter`、3× `IfxGtm_Dtm.c` `-Wenum-conversion`（iLLD 源码）
  - 6× ld `LOAD segment with RWX permissions`（`Lcf_Gnuc_Tricore_Tc.lsl` 未定义 PHDRS 权限；不影响 TriCore 执行，记录待 Stage 5 决定是否清理）
- **产物（`build_gcc/`，已 gitignore；`Debug/` TASKING 基线未改，SHA-256 与 Stage 0 一致）**：

  | 文件 | 大小 | SHA-256 |
  |---|---|---|
  | `build_gcc/FreeRTOS.elf` | 1,015,056 B | `9d8eb7fe6ab68f1d4b4c54242e822efd3c4d34e0e59f3b283a52a5af5df6b6b1` |
  | `build_gcc/FreeRTOS.hex` | 116,911 B | `28421ee4ea29f873fcf09ae69249f758de2411e5dc261e926c5be948316b53f4` |
  | `build_gcc/FreeRTOS.map` | 1,328,566 B | `5cc28abbdeb326979a5236b6c9ae780094e4c90f36fc531b4bf544e00c1b6400` |

- **map/HEX 核对**：
  - ELF Entry = `0xa0000000`（`_START`），核心 0-5 启动入口齐全；ELF Flags = TC1.6.2
  - `__TRAPTAB_CPU0 = 0x80000100`、`__INTTAB_CPU0 = 0x802fe000`、`__USTACK0 = 0x70039600`、`__CSA0 = 0x70039c00`，与 TASKING 基线地址一致
  - FreeRTOS 向量表：`.inttab_tc0_001` @ `0x802fe020` → `vPortSystemContextHandler`；`.inttab_tc0_002` @ `0x802fe040` → `vPortSystemTickHandler`；与 TASKING 的 `0x802fe020/0x802fe040` 对应
  - `g_ai`：`0x70000020`，大小 `0x1e4`（484 B，与主机测试一致）；`core0_main`、`task_ai_lab`、`vPortSyscallHandler` 均存在
  - HEX 段：PFlash（`0x80000100-0x80008318` 等）+ `0xAF400000-0xAF4007F4`、`0xAF401000-0xAF4017F4`；**UCB 两段与 TASKING 基线逐字节对比 0 差异**
  - 体积：GCC `text 41,361 / data 52 / bss 105,376`（`tricore-elf-size`）；TASKING map 报 `Code 0x4f7c (20,348)`、`Data 0x9a74`；GCC 因 `-O0` + 链接 newlib 运行时/库体积更大，属已知差异，已上板验证可启动
- **PC 主机测试**：从 `C:\Users\11064\Downloads\TC397_AI_Lab.zip` 取出 `PC/test_lab.c`（未入库），用 MinGW `gcc -std=c99 -O2 -Wall -Wextra -Werror -I. -IAiLab` 编译 `AiLab.c` → `PASS: two datasets, both ADC sweeps, commands and invalid inputs. State: 484 bytes.`，退出码 0
- **未完成/待实测**：未连接板卡、未烧录、未运行 TrapSim（`study/trap-sim` 分支）；Stage 3 需要用户在场确认

## 实现记录（Stage 5 自动化，2026-12-17）

- **分支/commit**：`exp/DOC-001-automation`（从 `exp/DOC-001-acs-gcc-build@ee849bc` 拉出），commit `9953513`
- **新增文件**：`tools/tc397_loop.py`（build / check / test-host / all / flash / info）、`PC/test_lab.c`（从 AI Lab zip 纳入工程）
- **脚本安全设计**：
  - `flash` 固定 `-id 0 -erase on -prog on -ver on -ucb off -connect 6 -start on -log ...`，不接受自定义擦写参数
  - `flash` 强制 `--confirm`（未带时退出码 2、不调用 flasher）
  - 解析 XML：要求 ERRORS=0、ABORTS=0、`differences found: 0 Bytes`、`matches expected value`；所有 warning 必须是 UCB `0xAF400000–0xAF402000` 的 reserved-area skip；失败不自动重试
  - `check` 校验 HEX checksum/地址范围、UCB 与 TASKING 基线逐字节一致、ELF 符号/固定地址、FreeRTOS 向量表入口、size
  - `test-host` 用 MinGW gcc 编译运行 `PC/test_lab.c + AiLab.c`，要求 `PASS`
  - 脚本为 make 子进程注入 `C:\Program Files\Git\usr\bin` 到 PATH，解决 `SHELL := sh`
- **实测结果**：
  - `py -3 tools/tc397_loop.py all --clean` → `BUILD: PASS`（0 error，47 warning lines，与基线一致）、`CHECK: PASS`、`TEST-HOST: PASS`
  - `py -3 tools/tc397_loop.py flash`（无 `--confirm`）→ `FLASH: REFUSED`，退出码 2，未触发硬件操作
- **Skill**：`.claude/skills/tc397-loop/`（SKILL.md / config.json / gotchas.md / reference.md），已镜像 `.kimi-code/skills/tc397-loop/`，并登记到 `.claude/CLAUDE.md` 与 `AGENTS.md` §5.1
- **形态决策**：当前采用 **Skill + 本地 Python 脚本**为主（确定性执行 + 流程/安全闸门）；不急于自建 MCP；后续可把同一脚本包成 MCP 或接 ZeZhan `aurix-mcp-server-py` / TCF Debugger
- **未做**：尚未用 `tc397_loop.py flash --confirm` 实际烧录（下一次用户确认烧录时验证）；未做 AI Lab 上板变量观测、未做 TrapSim GCC 回归、未装 TCF Debugger
- **更新（同日）**：用户确认后首次执行 `py -3 tools/tc397_loop.py flash --confirm --log-name flash_restore.xml` → 退出码 0、`FLASH: PASS`，脚本解析 XML 通过（VERIFY 0 字节差异、990 条 UCB reserved-area skip 全部在 `0xAF400000–0xAF4017F0`），耗时 2748 ms，恢复原版 250/500 ms 固件；脚本烧录路径验证通过。

## 实现记录（Stage 4 调试验证，2026-12-18）

- **VS Code 扩展**：下载并安装 `zehuazhang.vscode-aurix-tcf-debug@0.1.38`（VSIX Git blob SHA1 `96cb413abb99f36f63c3fc8355c77eb7f5415552` 校验通过），依赖 `mcu-debug.peripheral-viewer@1.6.5`、`eclipse-cdt.memory-inspector@1.3.1`；工程增加 `.vscode/launch.json`（`enableFlashing:false`、`flashDownload:false`、`targetDevice` = `DAS JDS Application Kit TC397 V2.0 AK7N00S4`、`svdFile` = ACS `TC39XBPD.svd`）
- **程序化 TCF 调试**（不使用 UDE，不使用截图/键鼠自动化）：
  - `tools/tc397_loop.py` 新增 `debug-ai` 子命令；`tools/tc397_debug.js` 复用已安装扩展内的 `out/tcfclient.js` / `out/tcf.js`（TCFClient），启动 ACS 的 `aurix-debugger.exe`（TCF agent）连接 DAS 8.4，halt/resume/读内存
  - 启动前提：目标先经 AurixFlasher `-erase off -prog off -ver on -ucb off -connect 6 -start off` verify-only reset&halt（不擦除、不编程、不动 UCB）；目标 running 时直接起 agent 可能卡在 `openCore`
  - commit `7c04689`（外部工程 `exp/DOC-001-automation`）
- **实测结果**：`py -3 tools/tc397_loop.py debug-ai` → `DEBUG-AI: PASS`
  - 线程：6 核均 halt → resume 运行 11.5 s → halt 快照 → 读 `g_ai`（`0x70000020`, 484 B）
  - `g_ai`: `adc=2750, epoch=20, w=19.9365768, b=9.9999905, mse=0.00201125, prediction_deg=24.952423, ticks=23`
  - `trace0` = (0, 0, 0, 300, 0)；`trace1` = (1, 5, 5, 137.5, 8.75)；`trace20` 同当前值 —— 与 PC 主机测试输出一致；结束后恢复全部核运行
- **未做/边界**：VS Code F5 UI 路径未单独做自动化验证（后端 TCF agent + TCFClient 已由 `debug-ai` 验证）；TrapSim GCC 回归待做；调试过程允许 halt/resume/读内存，不写寄存器/内存

## 实现记录（Stage 4 TrapSim GCC 回归，2026-12-18 深夜）

- **分支/commit**：`exp/DOC-001-trap-gcc`（从 `exp/DOC-001-automation@7c04689` 拉出），commit `6d569f7`；保留 `exp/DOC-001-automation` 为正常 AI Lab/自动化主线，不自动合并
- **移植内容**：从 `study/trap-sim` 引入 `TrapSim/`、`Configurations/Ifx_Cfg_Trap.h`；合并 `Ifx_Cfg.h` trap hooks 与 `Cpu0_Main.c` 的 `TrapSim_Run()`（保留 AI Lab 任务）；`Makefile` 加入 `TrapSim/*.c`；`TrapSim.c` 的 IOPC 非法指令针对 GCC 使用 `.short 0x0036`（TASKING 仍 `.half`）
- **新增工具**：`tools/tc397_trap_check.js`（TCF 读 `g_trapSimLog`/`g_trapSimControlDone`，识别运行态或 `__debug()` trap 停止）与 `tc397_loop.py trap-check --case control|sys|trap`
- **上板回归结果（GCC 镜像，全部 `TRAP_SIM_CHECK=PASS`）**：

  | 用例 | 类型 | 关键实测（g_trapSimLog） | 备注 |
  |---|---|---|---|
  | WORD_HALF_R | control | seq=0, magic=0x54524150, control_done=0xC0DE0001 | 2-byte 对齐 32-bit 读，不 trap；FreeRTOS 继续运行 |
  | WORD_HALF_W | control | seq=0, magic=0x54524150, control_done=0xC0DE0001 | 2-byte 对齐 32-bit 写，不 trap；FreeRTOS 继续运行 |
  | SYS | sys | seq=1, tAddr=0x80007986, tId=85(0x55), tClass=6, tCpu=0 | 模拟 syscall 被记录，FreeRTOS yield 路径保持，继续运行 |
  | MPN | trap | seq=1, tAddr=0x80007986, tId=6, tClass=1, dstr=0x80000 | 全核 halt 于 `__debug()` |
  | ALN | trap | seq=1, tAddr=0x80007996, tId=4, tClass=2, dstr=0x1000000, deadd=0x700395F9 | 同上 |
  | IOPC | trap | seq=1, tAddr=0x80007982, tId=1, tClass=2, dstr=0 | 同上；GCC `.short` 已实测 |
  | OVF | trap | seq=1, tAddr=0x800079A4, tId=1, tClass=5, psw=0x2C000A81 | 同上 |
  | SOVF | trap | seq=1, tAddr=0x800079A4, tId=2, tClass=5, psw=0x2C000A81 | 同上 |
  | MPN_W | trap | seq=1, tAddr=0x8000798C, tId=6, tClass=1, dstr=0x80000 | 同上 |
  | ALN_W | trap | seq=1, tAddr=0x8000799E, tId=4, tClass=2, dstr=0x1000000, deadd=0x700395F9 | 同上 |

- **安全记录**：每一项均经 `tc397_loop.py flash --confirm`（固定参数，`-ucb off`，990 条 UCB skip 均为预期，Verify Pass）；每次 trap 后需 reset/重新烧录，未自动重试异常；UCB 未改写
- **收尾状态**：板子已切回 `exp/DOC-001-automation` 正常 GCC AI Lab 固件（无 TrapSim，日志 `build_gcc/flash_final_normal.xml`），并再次 `debug-ai` → `AI_LAB_BOARD_CHECK=PASS`；板子保持运行
- **待用户评审**：DOC-001 分支结构（`exp/DOC-001-acs-gcc-build` → `exp/DOC-001-automation` → `exp/DOC-001-trap-gcc`）、是否需要合并到 `master`（按规范由人工批准，AI 不自动合并）
- **最终合并（2026-12-18，用户指示）**：用户明确“以后不去 ADS，AI Lab 和 Trap 都合并到主分支，主分支用 GCC”。已将 `exp/DOC-001-trap-gcc@6d569f7` 快进合并到 `master`（现 `master` = `6d569f7`）；合并后再次 `py -3 tools/tc397_loop.py all --clean` → BUILD/CHECK/TEST-HOST PASS；`flash --confirm` 烧录 master 固件（`build_gcc/flash_master_gcc.xml`，Verify Pass、990 条 UCB skip 正常）；`debug-ai` → `AI_LAB_BOARD_CHECK=PASS`。master 现同时包含 AI Lab 与 TrapSim（默认 `TRAP_SIM_CASE_WORD_HALF_R`）；ADS/TASKING 仅保留为旧回退，不再作为日常构建链。

## 验收与测试规则（实现前写）

| 用例/检查 ID | 对应需求 | 类型 | 步骤/输入 | 预期结果 | 证据形式 |
|---|---|---|---|---|---|
| T-01 | 环境可用 | 正常 | 安装 ACS 后执行 gcc/make/`AurixFlasher -h` 版本检查 | 版本与路径记录完整；旧 ADS 仍可用 | 终端输出节选 |
| T-02 | GCC 可构建 | 正常 | 新分支执行 `make all` | 0 error；产出 ELF/HEX/MAP 到 `build_gcc/` | 构建日志、产物哈希 |
| T-03 | 构建不覆盖基线 | 负向/安全 | 对比 `Debug/` 基线 SHA-256 | TASKING 三个基线文件哈希不变 | 哈希对照表 |
| T-04 | 主机逻辑不回归 | 正常 | 运行现有 PC 测试 | `PASS: two datasets...` | 命令与输出 |
| T-05 | 内存布局受控 | 安全 | 解析新 map/HEX：段地址、UCB BMHD、关键符号 | 符合预期；无未授权 UCB 差异 | map/HEX 分析结果 |
| T-06 | 首次烧录安全 | 安全 | 用户确认后按固定参数烧录，解析 XML 日志 | 退出码 0、日志无 error、verify 通过 | 日志路径、命令、日期 |
| T-07 | 启动与 AI Lab | 正常 | 烧录后观测 FreeRTOS/AI Lab | 按指南预期；记录实测值 | 实测读数/截图 |
| T-08 | TrapSim 回归 | 正常/边界 | 迁移分支上运行约定的 TrapSim 用例 | 与 TASKING 基线行为一致或有记录偏差 | 日志/截图 |
| T-09 | 回退能力 | 故障 | 模拟/实际失败后回刷 TASKING 基线 | 恢复可运行；记录耗时与现象 | 记录 |
| T-10 | 自动化闭环 | 正常 | 执行一键构建+主机测试+受控烧录脚本 | 结果可重复；人工闸门生效 | 脚本输出与日志 |

## 风险与回滚

| 风险 | 触发条件 | 影响 | 预防/回滚 |
|---|---|---|---|
| ACS 下载/安装失败 | 无 Infineon 登录、网络/权限问题、旧 Launcher 不支持 | 无法进入 Stage 2 | 用户手工从 Developer Center 下载安装；保留 ADS/TASKING 现状；暂不迁移 |
| GCC 启动/链接失败 | 启动代码、LSL 脚本、符号/库差异 | 构建不出或板子不启动 | 先仅编译；对照 `Lcf_Gnuc_Tricore_Tc.lsl` 与官方 GCC 示例；保留 TASKING 构建；失败停在 Stage 2 分析 |
| FreeRTOS GCC port 不匹配 | 旧头文件抢占/ABI/内联汇编差异 | 调度/Trap 异常 | 显式排除 `portable/Tasking/TC3`；使用现成 GCC/TC3 port；回归测试；必要时回退 TASKING |
| TrapSim 行为差异 | TASKING 内建函数、syscall/trap 钩子、`__debug` 停止点不同 | 实验现象不一致 | 逐项对照 GCC intrinsics；保留两条分支；未验证不合并 |
| UCB/BMHD 误写 | 参数误用 `-bmhd on`/`-erase all`；工具默认行为不明 | 锁芯片/调试口失效 | S-06 参数白名单 + 人工确认；首次前核实 ACS 版选项与读回方式；失败即停 |
| 烧录失败/板子变砖风险 | 连接不稳、产物错误、探针被占用 | 板子无法启动 | 关闭 UDE、单会话、固定参数 + 日志；准备已知好 TASKING 镜像回退；不自动重试 |
| DAS 版本冲突 | ACS 安装更新 DAS，影响旧 UDE / TCF 需求 ≥8.3.0.1 | 旧调试器不可用或 TCF 连不上 | 已发生：ACS 安装后旧 DAS 7.3.7 目录缺失，已装 ACS 随附 DAS 8.4.0；旧 ADS 工具仍可访问；UDE 与 DAS 8.4 兼容性未测；回退安装包 `ADS\DAS_V7_3_7_SETUP.exe` 仍在 |
| ZeZhan MCP 不兼容 | 旧 ADS/ACS 路径、Makefile 形状、烧录确认框、Claude Code 手动配置差异 | 无法直接复用其 build/flash | 先验证 `project_scan`/`build_run`；不行则保留自研脚本，只借其 skills/文档检索 |
| 调试 MCP 不能直连 Claude Code | TCF Debugger MCP 为 VS Code 内部 provider | AI 无法直接驱动断点/读变量 | 先用 VS Code UI 调试和脚本读变量；后续再评估桥接/替代方案 |

## 附录 A：预计改动文件清单（Stage 2 才展开）

> 仅为草案；实际以 Stage 2 对照 `.cproject` 真实构建清单后逐个确认，不凭猜测改文件。

| 文件/目录 | 动作 | 说明 |
|---|---|---|
| `Makefile`（根目录，新） | 新增 | ACS GCC + make 构建；输出 `build_gcc/`；对齐后续 MCP 的 `make all` 约定 |
| `OS/FreeRTOS/portable/GCC/TC3/` | 新增/引用 | 从 `ADS/iLLD_TC375_ADS_FreeRTOS_Basic/.../GCC/TC3` 复制或引用；排除 `portable/Tasking/TC3` |
| `Configurations/FreeRTOSConfig.h` | 修改 | `configASSERT` 里的 `__disable(); __debug();` 改为 GCC 等价（以 GCC intrinsics/官方示例为准） |
| `Configurations/Ifx_Cfg_Ssw.c/.h` | 修改（待核对） | `__debug()` 等 TASKING 内建改为 GCC 兼容写法；确认启动/CSA 初始化不变 |
| `Configurations/Ifx_Cfg.h` | 修改（待核对） | syscall/trap hook 接线；注释里的 `__syscall` 描述同步更新 |
| `Cpu0_Main.c` | 修改 | `__nop()` → GCC 内建等价 |
| `TrapSim/TrapSim.c/.h`（`study/trap-sim`） | 修改（后续合入时） | `__mfcr()`/`__syscall()`/`__debug()` → GCC 等价；trap vector/hook 适配 |
| `.cproject` / `Debug/` | **不改/不覆盖** | 旧 TASKING 工程与产物保留作回退 |
| `build_gcc/` 或约定产物目录 | 新增（git 忽略） | GCC 的 ELF/HEX/MAP/日志；不提交产物 |

## 附录 B：GCC 与 TASKING 在本任务中的实际差异

| 项 | GCC / TriCore GCC | TASKING VX-toolset | 证据/备注 |
|---|---|---|---|
| 内建函数/头 | `_syscall()`、`_mfcr()`、`_nop()`、`_dsync()`、`_isync()`，`<machine/intrinsics.h>` | `__syscall()`、`__mfcr()`、`__nop()`、`__dsync()`、`__isync()` | 对比 `portable/Tasking/TC3` 与 `portable/GCC/TC3` 实测 diff |
| 中断/向量 | `__attribute__((interrupt_handler))`，GCC port 配置 trap 向量 | `__interrupt(prio)`、`__vector_table(cpu)` | GCC port.c 实测 |
| 链接脚本 | `Lcf_Gnuc_Tricore_Tc.lsl`（GNU ld 可用） | `Lcf_Tasking_Tricore_Tc.lsl` | 工程根目录两套都在 |
| 运行时/库 | newlib/GCC 运行时，由 GCC 工具链提供 | TASKING 自带运行时/库 | 不能混链两个工具链的目标文件 |
| 编译告警/诊断 | GCC 风格（`-Wall -Wextra` 等） | TASKING 风格（`.lst`/`.mdf`、`E219` 等） | 迁移时记录告警差异，不直接比较编号 |
| 调试/符号 | DWARF，GNU objdump/readelf 可读 | TASKING ELF + `.src/.lst/.mdf` 快照 | 产物分析脚本需按工具链适配 |

> 结论：ISA 相同只保证“指令能被 TC397 执行”；内建函数、启动/运行时、port、链接脚本和 ABI 细节必须整套切换，不能把 TASKING 的 `.o` 与 GCC 的 `.o` 混链。

## 应用场景

- **日常开发闭环**：改完 AI Lab/驱动代码后，先跑主机测试与 GCC 构建检查，再人工确认后烧录上板，不再手动打开 UDE。
- **TrapSim 等编译器敏感实验**：用 GCC 分支复测 trap/syscall/CSA 行为，与 TASKING 分支结果对照，作为双工具链交叉验证。
- **Agent 自动化**：Claude Code 通过受控脚本或 ZeZhan MCP 调用构建、烧录、调试接口；AI 负责分析与生成，人保留烧板与外设寄存器写的确认权。
- **回退演练**：任一阶段失败可按本方案回到 TASKING 基线镜像，不影响现有学习实验分支。

## 关联笔记

- [研发流程与交付规范](../TC3xx_MCAL_CDD_研发流程与交付规范.md)
- [任务卡模板](../templates/TC3xx_MCAL_CDD_任务卡模板.md)
- [评审检查单](../templates/TC3xx_MCAL_CDD_评审检查单.md)
- [AI Lab 实验指南](../../../03_Application_应用层/01_Embodied_AI_具身智能/AI_TC397_AI_Lab_线性神经元_训练推理实验指南.md)
- [TrapSim 跟踪矩阵](../../../01_Hardware_硬件层/01_Core/01_AURIX_TC3xx/AURIX_TC3xx_Core_TrapSim_00_任务跟踪与实验矩阵.md)
- [WORKBENCH](../../../WORKBENCH.md)

## 待补充问题

- ✅ DAS 版本：ACS 1.0.24 随附 DAS 8.4.0，已安装到 `C:\Program Files\DAS64`（满足 TCF ≥8.3.0.1）；⚠️ 旧 DAS 7.3.7 目录在 ACS 安装后缺失，UDE 兼容性未测。
- ✅ ACS 版 `AurixFlasher.exe` 路径与选项：3.1.0.0，位于 `eclipse\plugins\com.ifx.ads2.flash_2.0.24\AurixFlasherSoftwareTool\3.1.0.0\`，含 `-prog off`、`-id`、`-freq`、`-ucb on|off`（别名 `-bmhd`）、`-script`。
- ❓ `-ucb off`（或 `-bmhd off`）时 HEX 中的 `0xAF400000/0xAF401000` 段是否确实被跳过；首次烧录前后的 UCB 只读核对方式。
- ✅ GCC/iLLD 兼容：GCC 分支需定义 `-D__HIGHTEC__`（iLLD `Compilers.h`/`Ifx_Types.h`/`IfxCpu_Intrinsics*` 用该宏选择 GNU 分支）；已加入 Makefile；`__debug()` 在 iLLD GCC 头中映射为 `Ifx__debug`，实际 TrapSim 停止点待 Stage 4 上板验证。
- ✅ Makefile 的 `SHELL := sh` 依赖 Git Bash 的 `sh.exe`；`tools/tc397_loop.py` 已在 make 子进程 PATH 中注入 `C:\Program Files\Git\usr\bin`，从普通 Windows 进程调用也可用。
- ❓ `tc397_loop.py flash --confirm` 的首次实际烧录验证（下一次用户批准烧录时进行）；AI Lab 上板变量观测与 TrapSim GCC 回归仍待办。
- ❓ TCF Debugger 的 MCP 是否有 Claude Code 可直连的 URL/鉴权方式，还是只能 VS Code 内使用。→ 已改用程序化 TCF（`tools/tc397_debug.js`）验证调试链路，不依赖 MCP；扩展 MCP 未接入 Claude Code。
- 🟡 ACS 1.0.24 未单独安装 Device Pack；Release Notes 已列 TC39x/KIT_A2G_TC397_5V_TFT，Stage 2 构建时验证设备模板是否可直接使用。
- ❓ 若 Stage 3 失败需要回退，UDE 在 DAS 8.4.0 下是否仍能连接板卡（未实测，旧 DAS 7.3.7 安装包仍在）。
- ✅ 调试后端：程序化 TCF（ACS TCF agent + 扩展 TCFClient）已验证 halt/resume/读 `g_ai`，结果与 PC 测试一致；VS Code F5 UI 路径未单独验证；TrapSim GCC 回归待做。

## 校验记录

- 2026-12-17：初稿。本机事实（ADS 1.7.2/TASKING 1.1r8、AurixFlasher 2.5.3.0、DAS 7.3.7、现有 HEX 的 UCB BMHD 段、git 分支与产物 SHA-256、GCC/TC3 port 存在）为实测/只读检查；ACS 1.0.24 元数据来自 Infineon Developer Center 工具 API，直链下载返回 403 已实测。未做独立 agent 复核（流程/迁移方案，待阶段评审）。
- 2026-12-17 Stage 1：用户下载安装包后，静默安装 ACS 1.0.24 到 `C:\Infineon\AURIX-Configuration-Studio-1.0.24`（约 15 GB）；实测 GCC 11.3.1、GNU Make 4.2.1、AURIXFlasher 3.1.0.0（`-h`/`-l` 只读调用，支持 TC39x B step）、TCF agent/插件存在；安装 ACS 随附 DAS 8.4.0 到 `C:\Program Files\DAS64`；旧 ADS 1.7.2 与 TASKING 文件仍在且旧 flasher `-h` 可运行。未连接板卡、未烧录、未改工程。未做独立 agent 复核；DAS 7.3.7 目录缺失原因未查明（需在进入 Stage 3 前确认回退路径）。
- 2026-12-17 Stage 2：在 `exp/DOC-001-acs-gcc-build` 建立 GCC + Makefile 构建并完成只编译验证（commit `ee849bc`）；106 源文件 0 error；clean build 两次产物哈希一致；`Debug/` 基线哈希未变；UCB 区与 TASKING 基线逐字节一致；PC 主机测试 PASS；未烧板、未连接硬件。告警已分类记录；未做独立 agent 复核。
- 2026-12-17 Stage 3（GCC 烧录与启动，G3 通过）：三次受控烧录（原版两次 + 改 LED 周期演示一次）均退出码 0、Verify Pass（0 字节差异）；XML 的 990 条 warning 全部为 `-ucb off` 下 UCB 地址（`0xAF400000–0xAF4017F0`）被跳过，无其他跳过地址；未改 UCB；用户目视确认原版 LED1/LED2 闪烁（FreeRTOS 启动），以及改频率后 LED 明显变化（1000 ms/100 ms），证明烧录与运行生效。演示分支 `exp/DOC-001-blink-demo` 保留不入主线。进入 Stage 4 前待用户决定下一步（自动化脚本 / AI Lab 观测 / TrapSim 回归）。
- 2026-12-17 Stage 5（自动化脚本+Skill 初版）：在 `exp/DOC-001-automation` 提交 `9953513`（`tools/tc397_loop.py`、`PC/test_lab.c`）；`all --clean` 的 BUILD/CHECK/TEST-HOST 全 PASS；`flash` 无 `--confirm` 正确拒绝（退出码 2）；Skill `tc397-loop` 建立并镜像登记；尚未用脚本实际烧录，未做 AI Lab 变量观测/TrapSim 回归/TCF 调试。
- 2026-12-18 Stage 4 调试验证（通过）：安装 TCF Debugger VS Code 扩展并配置 launch.json；实现 `tools/tc397_debug.js` + `tc397_loop.py debug-ai`（commit `7c04689`）；运行 `debug-ai` 经 TCF agent + TCFClient halt/resume/读内存，`g_ai` 得到 epoch=20、w=19.9366、b=10.0、mse=0.002011，与 PC 测试一致，`AI_LAB_BOARD_CHECK=PASS`，板子已恢复运行；未使用 UDE、未用截图/键鼠自动化。TrapSim GCC 回归待做。

## 标签

`#TC3xx` `#工具链迁移` `#ACS` `#GCC` `#Makefile` `#自动化` `#工程规范`

## Agent 整理记录

- 2026-12-17：创建迁移方案任务卡 `DOC-001`；建立 Stage 0–6 门禁、安全措施、自动化目标与 GCC/TASKING 差异清单；拉起 Developer Center Launcher，等待用户登录安装 ACS 1.0.24。
- 2026-12-17：ACS 1.0.24 安装完成；补装 ACS 随附 DAS 8.4.0；完成 Stage 1 只读验证并回填结果；未改工程、未碰板；G1 等待用户确认后进入 Stage 2。
- 2026-12-17：用户确认 G1；完成 Stage 2 GCC+Makefile 仅编译构建并提交 `ee849bc`；记录产物哈希、告警分类、map/HEX/UCB 核对与 PC 测试结果；停在 G2，等待用户确认后进入 Stage 3（首次烧录）。
- 2026-12-17：完成 Stage 3 三次烧录（含 blink-demo 可见性验证）；完成 Stage 5 自动化脚本 `tools/tc397_loop.py`（commit `9953513`）与 `tc397-loop` Skill 镜像登记；实测 `all --clean` 全 PASS、`flash` 无确认拒绝；下一步 AI Lab 上板观测/TrapSim 回归/TCF Debugger。
- 2026-12-18：完成 TCF 调试接入：安装 VS Code 扩展及依赖、准备 launch.json、新增 `tools/tc397_debug.js` 与 `debug-ai`（commit `7c04689`）；经 TCF 程序化读取 `g_ai` 验证 AI Lab 上板结果并恢复板子运行；更新 Skill 镜像；下一步 TrapSim GCC 回归。
- 2026-12-18：完成 TrapSim GCC 移植与 Batch-A 回归（branch `exp/DOC-001-trap-gcc@6d569f7`）：WORD_HALF_R/W、SYS、MPN、ALN、IOPC、OVF、SOVF、MPN_W、ALN_W 全部 PASS；板子恢复为 `exp/DOC-001-automation` 正常 AI Lab 固件并再次 `debug-ai` PASS；待用户评审与决定合并。
- 2026-12-18（用户指示后）：`master` 快进合并到 `6d569f7`（GCC 主分支，含 AI Lab + TrapSim + 自动化脚本 + TCF 调试）；master 重新 clean 构建/烧录/`debug-ai` 全部 PASS；板子运行 master 固件。
