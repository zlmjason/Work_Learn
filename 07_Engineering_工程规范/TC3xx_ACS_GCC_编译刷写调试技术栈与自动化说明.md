# TC3xx ACS + GCC 编译 / 刷写 / 调试技术栈与自动化说明

> 文档：TC3xx_ACS_GCC_编译刷写调试技术栈与自动化说明 ｜ 版本：v0.1 ｜ 状态：已验证 ｜ 更新：2026-12-18 ｜ 修改人：Claude

## 核心问题

现在 TC397 的编译、烧录、调试和自动化到底用了哪些工具、怎么串起来的？AI 已经把它跑通了，作为工程负责人需要知道**整体结构、数据流、关键命令、安全闸门和踩过的坑**，以便后续自己改代码、换用例、排障和评审。

## 结论（一页看懂）

- **主分支**：`master`（2026-12-18 起）＝ ACS GCC 构建链 + AI Lab + TrapSim + 自动化脚本 + TCF 程序化调试；ADS/TASKING 仅保留为旧回退，不再日常使用。
- **编译器**：AURIX Configuration Studio 1.0.24 自带的 **TriCore GCC 11.3.1**（`tricore-elf-gcc.exe`）+ GNU Make 4.2.1；链接脚本 `Lcf_Gnuc_Tricore_Tc.lsl`；FreeRTOS 用 `OS/FreeRTOS/portable/GCC/TC3`（不是 TASKING port）；iLLD 通过 `-D__HIGHTEC__` 选择 GNU 分支。
- **烧录器**：ACS 自带 **AURIX Flasher Software Tool 3.1.0.0**（`AURIXFlasher.exe`），经 **DAS/TAS 8.4.0** 连接板载 DAP miniWiggler / AppKit TC397。固定安全参数：`-erase on -prog on -ver on -ucb off -connect 6 -start on`。
- **调试器**：ACS/HighTec **TCF agent**（`aurix-debugger.exe`，agent 1.63）+ VS Code 扩展 `AURIX TCF Debugger`（`zehuazhang.vscode-aurix-tcf-debug@0.1.38`）里的 `tcfclient.js`；用 Node 脚本直接走 TCF 协议（TCP 1534）做 halt / resume / 读内存，不依赖 UDE，也不用截图/键鼠操作界面。
- **自动化入口**：`tools/tc397_loop.py`（build / check / test-host / all / flash / debug-ai / trap-check / info）；Skill `tc397-loop` 负责流程、触发词和安全闸门。**Skill + 本地脚本**为主，不自建 MCP。
- **三条主链路**：
  1. **构建**：`make` → 107 个源文件 → `build_gcc/FreeRTOS.elf/.hex/.map` → `check` 自动核对 → PC 主机测试
  2. **刷写**：`tc397_loop.py flash --confirm` → AurixFlasher 固定参数 → 解析 XML（Verify、UCB 跳过）→ 证据留档
  3. **调试/上板验证**：`verify-only reset&halt` → 起 TCF agent → resume 运行 → halt → TCF 读 `g_ai` / `g_trapSimLog` → 校验 → 恢复运行
- **三条安全红线**：烧录必须人工确认；禁止 `-ucb on`/`-erase all`；失败不自动重试，异常后按 TASKING 基线/重新烧录恢复。

```text
                 ┌──────────────────────────────────────────────┐
                 │ master @ 6d569f7 (TC397_Platform_Jason/ADS/   │
                 │ FreeRTOS)                                     │
                 └──────────────────────────────────────────────┘
       源代码 iLLD + FreeRTOS(GCC port) + AiLab + TrapSim
                              │
                    make (ACS GNU Make 4.2.1)
                    tricore-elf-gcc 11.3.1
                    Lcf_Gnuc_Tricore_Tc.lsl
                              ▼
                 build_gcc/FreeRTOS.elf/.hex/.map
                    │                 │
        check/nmap/HEX 校验      AurixFlasher 3.1.0.0
        （UCB 逐字节对比）        （DAS/TAS 8.4.0 → 板载 DAP）
                    │                 ▼
                    │          TC397 AppKit (CPU0..CPU5)
                    │                 ▲
                    ▼                 │ TCF (TCP 1534) / DAS 8.4
             PC/test_lab.c     aurix-debugger.exe (TCF agent)
             MinGW gcc         ▲
                               │ Node TCFClient（复用 VS Code 扩展 out/tcfclient.js）
                        tools/tc397_debug.js / tc397_trap_check.js
                               ▲
                               │ 调用
                        tools/tc397_loop.py（自动化统一入口）
                               ▲
                        Skill tc397-loop / Claude Code
```

## 背景：为什么从 ADS/TASKING 切到 ACS/GCC

| 原因 | 说明 |
|---|---|
| 自动化友好 | ADS 1.7.2 只有 TASKING 1.1r8，独立 `cctc` 受非商业许可限制；ACS 自带 GNU Make + `tricore-elf-gcc`，可脚本化、可重复构建 |
| 开源工具链 | ZeZhan 的 `aurix-ai-agent`/TCF 调试生态默认面向 GCC+make；后续接社区 MCP/调试工具更顺 |
| 调试闭环 | ACS 自带 TCF agent，配合 VS Code 扩展可程序化调试，不依赖 UDE |
| 兼容现有代码 | iLLD 本来就支持 GNU 分支，工程已有 `Lcf_Gnuc_Tricore_Tc.lsl`；FreeRTOS 官方示例提供 `portable/GCC/TC3` |

**保留的旧回退**：ADS 1.7.2、TASKING `cctc.exe`、旧 `AuxiFlasher 2.5.3.0`、`Debug/` 下的 TASKING 基线产物都未删除；`master` 之前的旧分支 `study/ai-lab`、`study/trap-sim`、`exp/DOC-001-*` 也保留。旧 `aurix-build-analyze` Skill 已标为“旧 ADS/TASKING 回退专用”。

## 关键机制

### 1. 技术栈组件清单

| 角色 | 工具/文件 | 版本/路径 | 备注 |
|---|---|---|---|
| IDE/工具集 | AURIX Configuration Studio | `C:\Infineon\AURIX-Configuration-Studio-1.0.24`（v1.0.24，约 15 GB） | 需 Infineon Developer Center 账号下载；提供 GCC/make/Flasher/TCF 后端 |
| 编译器 | `tricore-elf-gcc.exe` | `...\eclipse\tricore-gcc11\bin\`，GCC 11.3.1 20221230（AURIX GCC Built 2026-08-03） | 命令 `-mcpu=tc39xx -D__CPU__=tc39xb -D__HIGHTEC__ ...` |
| Make | `make.exe` | `...\eclipse\tools\make.exe`，GNU Make 4.2.1 | Makefile 用 `SHELL := sh`，脚本自动补 Git `usr\bin` 到 PATH |
| 链接器 | `tricore-elf-ld`（随 GCC） | 链接脚本 `Lcf_Gnuc_Tricore_Tc.lsl` | 入口 `_START=0xA0000000`；`__TRAPTAB_CPU0=0x80000100`、`__INTTAB_CPU0=0x802FE000` |
| 烧录器 | `AURIXFlasher.exe` | `...\eclipse\plugins\com.ifx.ads2.flash_2.0.24\AurixFlasherSoftwareTool\3.1.0.0\`，v3.1.0.0（2026/9/1） | 支持 `-hex/-elf`、`-erase on|all|off`、`-prog on|off`、`-ver on|off`、`-ucb on|off`（别名 `-bmhd`）、`-connect 0|6`、`-start on|off`、`-log`、`-script` |
| 设备访问层 | DAS / TAS | `C:\Program Files\DAS64`（DAS 8.4.0，TAS server 2.0.9，`tas_server.exe`） | 环境变量 `DAS_HOME=C:\Program Files\DAS64`；安装 ACS 后由随附 `das-setup-8.4.0.exe` 安装 |
| 调试 agent | `aurix-debugger.exe`（TCF agent） | `...\eclipse\plugins\com.rt.hightec.tcf.agent.launcher_1.0.69\res\`（agent 1.63） | 启动参数 `-s TCP:127.0.0.1:1534 -p <设备名> -e core0_main -b 0 -r <SVD> -K <工程> -f` |
| 设备发现 | `lsmcdd.exe`（同目录） | 输出 `0,"DAS JDS Application Kit TC397 V2.0 AK7N00S4",...,"TC39x",0` | 精确 `targetDevice` 名称来源；脚本自动读取 |
| SVD | `TC39XBPD.svd` | `...\libstore\DeviceFeatures\pack\0.0.0\SVD\TC39XBPD.svd` | 外设视图/寄存器定义；TCF agent `-r` 使用 |
| VS Code 扩展 | `zehuazhang.vscode-aurix-tcf-debug@0.1.38` | `%USERPROFILE%\.vscode\extensions\` | 依赖 `mcu-debug.peripheral-viewer@1.6.5`、`eclipse-cdt.memory-inspector@1.3.1`；VSIX 来自其 GitHub 仓库并校验 Git blob SHA1 |
| 调试客户端 | `out/tcfclient.js`、`out/tcf.js` | 上述扩展 `out/` 目录 | `tools/tc397_debug.js` 直接 `require` 复用，**不启动 VS Code 界面**；可用 `AURIX_TCF_EXT_DIR` 覆盖路径 |
| 自动化脚本 | `tools/tc397_loop.py` | 工程内，master | 统一入口；`tools/tc397_debug.js`、`tools/tc397_trap_check.js` 为 Node 辅助脚本 |
| 主机测试 | `PC/test_lab.c` + MinGW `gcc` | `C:\MinGW\bin\gcc.exe` | `PASS: two datasets, both ADC sweeps, commands and invalid inputs. State: 484 bytes.` |
| 目标板 | AppKit TC397 V2.0（TC39xB，CPU0–CPU5） | DAS 设备名 `DAS JDS Application Kit TC397 V2.0 AK7N00S4` | 烧录/调试须只用安全状态（不接电机/功率级） |

### 2. 工程文件地图

| 路径 | 作用 |
|---|---|
| `Makefile` | GCC 构建定义：107 源文件（9 根文件 + 7 FreeRTOS + GCC port + heap_1 + 3 Configurations + 85 iLLD/Ssw + TrapSim/TrapSim.c）；输出 `build_gcc/`；不覆盖 `Debug/` |
| `OS/FreeRTOS/portable/GCC/TC3/port.c/.h` | GCC 版 FreeRTOS 上下文切换/向量表；两处小修：`portASSERT_IF_IN_ISR();` 补分号、`pxCsa = 0` 初始化 |
| `Configurations/Ifx_Cfg.h`、`Ifx_Cfg_Trap.h` | FreeRTOS syscall 钩子（ID 0 直通 `vPortSyscallHandler`）+ TrapSim 钩子（ID 0x55 模拟 syscall 记录） |
| `Cpu0_Main.c` | `core0_main()`：关 WDG → 多核同步 → `TrapSim_Run()`（若启用）→ 创建 LED1/LED2/AI Lab 任务 → 启动调度器 |
| `TrapSim/TrapSim.c/.h/_Cfg.h` | 编译期选择用例（默认 `WORD_HALF_R`）；`TRAP_SIM_ENABLE=1`；记录 `g_trapSimLog`、`g_trapSimControlDone` |
| `AiLab.c/.h` | 线性神经元训练/推理；全局 `volatile AiLabState g_ai`（484 B，当前链接地址 `0x70000020`） |
| `tools/tc397_loop.py` | 自动化主入口（Python 3，Windows 用 `py -3`） |
| `tools/tc397_debug.js` | TCF 调试：读 `g_ai` 并校验 AI Lab 上板结果 |
| `tools/tc397_trap_check.js` | TCF 读取 `g_trapSimLog`/`g_trapSimControlDone`，识别 `__debug()` trap 停止 |
| `build_gcc/` | 构建产物与所有日志（已 gitignore）；关键日志：`build_gcc/build.log`、`build_gcc/flash_*.xml`、`flash_*.stdout.txt` |
| `.vscode/launch.json` | VS Code F5 配置（`type: aurix-tcf`，`enableFlashing:false`、`flashDownload:false`，不自动重烧）；仅作手工 UI 备用 |
| `Debug/`、`.cproject` | 旧 TASKING 构建保留基线（`Debug/FreeRTOS.elf/.hex/.map`），未改写；`check` 用 `Debug/FreeRTOS.hex` 做 UCB 逐字节对照 |

### 3. 流程一：编译与检查（不碰硬件）

自动命令：

```bash
cd C:\Users\11064\Desktop\TC397_Platform_Jason\ADS\FreeRTOS
py -3 tools/tc397_loop.py all --clean
```

等价于 `build --clean` + `check` + `test-host`；任一步失败即停。

**build**：调用 `make.exe clean` + `make -j8 all`，日志写 `build_gcc/build.log`。关键编译选项：`-mcpu=tc39xx -D__CPU__=tc39xb -D__HIGHTEC__ -O0 -g -fno-common -Wall -Wextra -ffunction-sections -fdata-sections`；链接 `-mcpu=tc39xx -T Lcf_Gnuc_Tricore_Tc.lsl -Wl,-Map=... -Wl,--gc-sections`。
- `-D__HIGHTEC__` **必须保留**：iLLD 的 `Compilers.h`/`Ifx_Types.h`/`IfxCpu_Intrinsics*` 用 `__HIGHTEC__` 选择 GNU 分支（不是改用 HighTec 商业编译器）。
- include 目录来自原 TASKING 生成文件 `Debug/TASKING_C_C___Compiler-Include_paths.opt`，把 `portable/Tasking` 替换为 `portable/GCC`（FreeRTOS port 是目录选择，不是 `#ifdef`）。

**check**（脚本自动执行，失败非零退出）：
- 三个产物存在 + SHA-256；
- 解析 Intel HEX（校验 checksum），所有地址必须落在 PFlash（缓存/非缓存别名）或 UCB 范围；
- UCB 字节与 TASKING 基线 `Debug/FreeRTOS.hex` 逐字节比对，要求 0 差异；
- `tricore-elf-nm -S -n` 检查符号：`_START=0xA0000000`、`core0_main`、`g_ai`、`task_ai_lab`、`vPortSystemContextHandler`、`vPortSystemTickHandler`、`vPortSyscallHandler`；固定符号 `__TRAPTAB_CPU0=0x80000100`、`__INTTAB_CPU0=0x802FE000`、`__USTACK0=0x70039600`、`__CSA0=0x70039C00`；
- `objdump -d -j .inttab_tc0_001` 必须含 `vPortSystemContextHandler`，`_002` 必须含 `vPortSystemTickHandler`；
- 打印 `tricore-elf-size`。

**test-host**：MinGW `gcc -std=c99 -O2 -Wall -Wextra -Werror -I. PC/test_lab.c AiLab.c -o build_gcc/host/test_lab.exe` 并运行，要求输出 `PASS:` 且退出码 0。

**已知告警**（全部来自第三方/供应商/LSL，自研文件 0 告警）：36× FreeRTOS `portmacro.h` `always_inline`（`-O0`）、2× iLLD 未使用参数、3× iLLD 枚举转换、6× ld `RWX LOAD segment`。GCC `-O0` + newlib 导致 text 约 42 KB，比 TASKING（约 20 KB）大，但已上板验证可运行。

### 4. 流程二：刷写（受控，必须人工确认）

```bash
py -3 tools/tc397_loop.py flash --confirm --log-name flash_xxx.xml
```

脚本固定参数（不可通过参数改擦除/UCB 选项）：

```text
AURIXFlasher.exe -hex build_gcc\FreeRTOS.hex -id 0 -erase on -prog on -ver on -ucb off -connect 6 -start on -log build_gcc\<log>.xml
```

| 参数 | 含义 | 为什么这样选 |
|---|---|---|
| `-hex` | 指定 Intel HEX | 使用 `build_gcc/FreeRTOS.hex`；`-elf` 也可但 HEX 经过 `check` 地址校验 |
| `-id 0` | DAS 端口号 0 | 当前单板 |
| `-erase on` | 只擦本次镜像用到的 Flash 区域（默认） | 不用 `-erase all`，不碰无关区域 |
| `-prog on` | 执行编程（默认） | 显式写出 |
| `-ver on` | 编程后回读校验 | 工具默认 `off`，必须显式打开；成功判据包含 `Flash memory differences found: 0 Bytes` |
| `-ucb off` | 禁止写 BMHD/UCB | 我们的 HEX 含 `0xAF400000`/`0xAF401000` 的 UCB BMHD 段（与 TASKING 基线字节一致）；写错/擦除 UCB 可能锁芯片或消耗 UCB 生命周期，日常代码烧录不动它（旧版叫 `-bmhd off`） |
| `-connect 6` | reset & halt 连接 | 默认；连接时复位并停住核 |
| `-start on` | 烧完复位并运行 | `off` 则保持 halt（调试前预停用） |
| `-log <xml>` | 详细日志 | 脚本解析 XML 作为证据 |

**脚本的 XML 校验**：`ERRORS=0`、`ABORTS=0`、存在 `Flash memory differences found: 0 Bytes` 与 `Flash memory matches expected value`、stdout 含 `AURIXFlasher Exit Status: Pass`；所有 warning 必须都是 `reserved area (0x...)` 且地址在 UCB 范围 `0xAF400000–0xAF4017FF`（实测每次 990 条，全部是 UCB 段被跳过），有任何其他 warning/跳过地址即失败。失败不自动重试。

**常用受控变体**（脚本内部用于调试/校验，不用于日常刷写）：
- **verify-only reset&halt**：`-erase off -prog off -ver on -ucb off -connect 6 -start off`——不擦不写、验证 Flash、复位并停在 halt；用于给 TCF agent 准备已知停止状态。
- **只校验不停止**：`-erase off -prog off -ver on -connect 6 -start on`。
- ⚠️ **`-prog off` 单独用不会禁止擦除**：`-prog off -erase on` 会擦除但不编程，严禁当“空跑”；要只读校验必须 `-erase off -prog off -ver on`。

**烧录时现象**：烧录约 2.7 秒；`-connect 6` 会 reset & halt，擦写/校验期间 CPU 停止，LED 不翻转（停在停止瞬间状态/复位态）；`-start on` 完成后 LED 恢复闪烁。验证烧录是否真的切换：可临时改 `App_Led1.c`/`App_Led2.c` 的闪烁周期（见 `exp/DOC-001-blink-demo` 演示，未合并）重编重烧。

### 5. 流程三：调试与上板验证（TCF 程序化，不走 UDE）

**为什么不能直接启动 TCF agent**：目标处于 running 时，`aurix-debugger.exe` 可能卡在 `searching for devices`/`openCore Tricore core=0`，TCP 1534 不监听（扩展 README 提到的 no-flash startup timeout）。所以 `debug-ai`/`trap-check` 内部固定先做 **verify-only reset&halt**（上面的 `-erase off -prog off -ver on -connect 6 -start off`），再启动 agent。另：agent 刚监听时线程状态可能短暂为 `suspended=false, pc=0`，脚本会等待/重新 pause 再 resume，避免读到全 0 的 `g_ai`。

**TCF agent 启动参数**（脚本根据 `lsmcdd.exe` 自动取设备名）：

```text
aurix-debugger.exe -s TCP:127.0.0.1:1534 -p "DAS JDS Application Kit TC397 V2.0 AK7N00S4" -e core0_main -b 0 -r <TC39XBPD.svd> -K <工程根> -f
```

**AI Lab 上板验证**（`py -3 tools/tc397_loop.py debug-ai`）：

1. 先 verify-only reset&halt（不擦不写；失败则退出）；
2. 启动 TCF agent，等端口 1534；
3. 复用 VS Code 扩展 `out/tcfclient.js` 的 `TCFClient` 连接；
4. 等 6 个 CPU 线程状态稳定为 halted（`S0.D0.C0`–`C5`）；必要时 pause 再统一 resume；
5. 全部核 resume 运行 11.5 秒（FreeRTOS 调度 LED 任务 + AI Lab 任务每 500 ms 一步，约 10 秒训练完 20 轮）；
6. 全部核 pause；通过 TCF `Memory.get`（`readVariableMemory`）读取 `g_ai`（符号地址/大小由 `tricore-elf-nm` 从 ELF 动态取得，当前 `0x70000020`/484 B）；
7. 按 `AiLabState` 布局解码并判定：`epoch==20 && |w-19.9366|<0.05 && |b-10.0|<0.05 && mse<0.01`；
8. 通过后恢复全部核运行、断开并 `taskkill` agent；失败自动做一次非破坏 reset/run 恢复。

**实测基准值（通过判据）**：

```text
adc=2750, epoch=20, w=19.9365768, b=9.9999905, mse=0.00201125,
prediction_deg=24.952423, ticks=23
trace0=(0,0,0,300,0) trace1=(1,5,5,137.5,8.75) trace20=当前值
AI_LAB_BOARD_CHECK=PASS
```

**TrapSim 上板回归**（master 上已含 TrapSim；`py -3 tools/tc397_loop.py trap-check --case control|sys|trap [--wait-ms 2000]`）：

- 先 verify-only reset&halt → TCF agent → resume 运行约 2 秒 → 读 `g_trapSimLog`（52 B，13 个 u32：magic/seq/tAddr/tId/tClass/tCpu/psw/pcxi/fcx/lcx/dstr/datr/deadd）与 `g_trapSimControlDone`（4 B）。
- 控制用例（`WORD_HALF_R`/`WORD_HALF_W`）：无 trap，`control_done=0xC0DE0001`，FreeRTOS 继续运行；
- SYS（`TrapSim_Run` 调 `__syscall(0x55)`）：`seq=1, tId=0x55, tClass=6`，记录后 FreeRTOS 继续运行（ID 0 的 FreeRTOS yield 仍直通 `vPortSyscallHandler`）；
- 其余 Batch-A（MPN/ALN/IOPC/OVF/SOVF/MPN_W/ALN_W）：记录后进入 iLLD `__debug()`，TCF 看到全部核 halted；`tClass` 分别为 1/2/2/5/5/1/2，与预期一致。
- trap 类用例结束后板子保持 halt，需重新烧录/复位才能跑下一项；测试均通过 `tc397_loop.py flash --confirm` 逐项烧录，UCB 未动。

**换 TrapSim 用例**：修改 `TrapSim/TrapSim_Cfg.h` 的 `TRAP_SIM_CASE`（默认 `WORD_HALF_R`；`TRAP_SIM_ENABLE=1` 为启用；如果只想跑纯 AI Lab 可改 0），然后 `build` → `flash --confirm` → `trap-check --case ...`。IOPC 的非法指令在 GCC 下用 `.short 0x0036`（TASKING 分支仍是 `.half`）。

**VS Code F5 手工调试**：`.vscode/launch.json` 已配置 `type: aurix-tcf`、不自动烧录（`enableFlashing:false`/`flashDownload:false`）、`targetDevice` 精确设备名、`svdFile` 指向 `TC39XBPD.svd`。注意手工 no-flash 启动同样可能遇到 agent timeout，自动化稳定路径是 `debug-ai`；VS Code F5 UI 未单独做自动化验证。

### 6. 自动化与 Skill（为什么是 Skill 不是 MCP）

| 层 | 内容 | 说明 |
|---|---|---|
| 执行层 | `tools/tc397_loop.py` + 两个 JS 脚本 | 确定性命令、硬编码安全参数、XML/ELF/HEX 校验、失败非零退出；不依赖自然语言判断 |
| 流程层 | Skill `tc397-loop`（`.claude/skills/` 与 `.kimi-code/skills/` 镜像） | 触发词：“编译一下/构建工程/烧板/烧录/烧录验证/跑一下闭环/构建测试/读一下产物”；规定人工确认、失败处理、结果解释 |
| 人机闸门 | 烧录必须当前对话明确同意 + `--confirm`；trap/异常不自动重试 | AI 可执行构建/检查/主机测试/读内存；烧录/复位/上电决定权在人 |

`tc397_loop.py` 子命令一览：

| 命令 | 作用 | 碰硬件 |
|---|---|---|
| `all [--clean] [-j N]` | build + check + test-host（安全主机闭环） | 否 |
| `build [--clean] [-j N]` | ACS make 构建，日志 `build_gcc/build.log` | 否 |
| `check` | ELF 符号/HEX 地址/UCB 对比/size | 否 |
| `test-host` | MinGW 编译运行 PC 测试 | 否 |
| `flash --confirm [--log-name NAME]` | 固定安全参数烧录 + XML 校验 | 是（人工确认） |
| `debug-ai [--wait-ms 11500]` | verify-only pre-halt + TCF 运行并读 `g_ai` 校验 AI Lab | 是（halt/resume/读内存，不烧写） |
| `trap-check --case control\|sys\|trap` | verify-only pre-halt + TCF 读 TrapSim 日志 | 是（halt/resume/读内存） |
| `info` | 打印工具路径/分支/状态 | 否 |

**不把自动化做成 MCP 的理由**：当前只服务本机单一工程，核心是确定性脚本 + 安全闸门；MCP 主要解决跨客户端/工具发现/结构化 schema，当前收益小、额外进程和协议维护成本大。后续若需要多客户端共享或在 Claude Code 内直接调用断点/单步（当前 `debug-ai` 仅做 halt/resume/读内存），可在 `tools/tc397_debug.js` 的 TCF 能力上封装轻量 MCP，或接 ZeZhan `aurix-mcp-server-py` / 扩展的 Debug MCP；它们不是当前自动化的必需组件。

### 7. 关键坑与排障速查

| 现象 | 原因 | 处理 |
|---|---|---|
| `Compiler unsupported` / `IFX_INLINE` 未定义 | 少 `-D__HIGHTEC__` | 恢复 Makefile 中 `-D__HIGHTEC__`（iLLD GCC 分支宏） |
| 编出 TASKING/GCC port 冲突（E219 或重复符号） | include 里仍有 `portable/Tasking` | Makefile include 目录必须排除 `portable/Tasking*`、使用 `portable/GCC/TC3` |
| `make` 报找不到 `sh` / `mkdir` 失败 | Makefile `SHELL := sh` 依赖 Git Bash | 用 `tc397_loop.py`（自动 PATH 注 `C:\Program Files\Git\usr\bin`），或手动把 Git usr\bin 加 PATH |
| Flasher 报 `reserved area ... skipped` 大量 warning | HEX 内 UCB BMHD 段在 `-ucb off` 下被跳过 | 正常；脚本解析要求所有 warning 都在 UCB 范围、无其他 skip；若出现其他地址失败即停 |
| 误加 `-prog off` 结果 Flash 被擦 | `-prog off` 不禁止擦除 | 只读校验必须 `-erase off -prog off -ver on` |
| `aurix-debugger.exe` 卡 `openCore`/1534 不监听 | 目标 running 时启动 agent | 先做 verify-only reset&halt（`debug-ai`/`trap-check` 已内置） |
| `debug-ai` 读到 `g_ai` 全 0 | agent 刚监听时状态未刷新，脚本没等到 halt/resume | 用当前脚本（等待线程状态稳定并 pause/resume）；若仍失败看 `build_gcc/flash_debug_prehalt.xml` 与 agent 输出 |
| TrapSim 非 SYS 用例后板子不跑 | 停在 `__debug()`（预期） | 重新烧录下一用例或复位；不要期望它自动恢复 |
| 板子跑的还是旧程序 | 只 build 没 flash / 只 flash 旧 hex | `flash` 前看脚本打印的 hex SHA-256；`flash` 后 `debug-ai`/LED 验证 |
| `py -3` 找不到/无输出 | Git Bash 下 `python`/`python3` 是 WindowsApps stub | 一律用 `py -3`（或 `.cmd` 包装） |
| 手工 F5 没反应/超时 | VS Code 没信任工作区、扩展依赖未加载、no-flash agent timeout | 用程序化 `debug-ai`；确认扩展 `zehuazhang.vscode-aurix-tcf-debug` 已安装、工作区 Trusted |
| UDE 打不开/旧 DAS 不在 | ACS 安装时旧 `C:\Program Files\DAS64` 7.3.7 被 8.4.0 取代 | 当前流程不用 UDE；需要回退旧 ADS 可重装 `ADS\DAS_V7_3_7_SETUP.exe`（未实测兼容性） |

### 8. 日常使用建议（给负责人）

- **改代码/改算法后验证**：`py -3 tools/tc397_loop.py all --clean`（先保证主机侧/链接不变），再 `py -3 tools/tc397_loop.py flash --confirm`（需要你在场/确认），最后 `py -3 tools/tc397_loop.py debug-ai` 或观察 LED；每次结果看 `build_gcc/flash_*.xml`。
- **看 AI Lab**：`debug-ai` 不依赖界面，直接给出 `g_ai` 解码值；想手工看可以打开外部工程窗口用已配置的 F5（当前未做 UI 自动化验收）。
- **做 TrapSim 实验**：改 `TrapSim/TrapSim_Cfg.h` → `build` → `flash --confirm` → `trap-check --case ...`；trap 类后需要重新刷下一项。
- **不要做**：不要 `-ucb on`/`-erase all`，不要直接跑未确认的 `AurixFlasher`，不要删 `Debug/` 旧基线，不要用 ADS 覆盖 master 构建流程（除非明确回退）。
- **改动流程本身**（Makefile/脚本/Skill）后：重新跑一遍 `all --clean`、一次真实烧录和 `debug-ai`，并同步更新本说明与 `tc397-loop` Skill。

### 9. 借鉴的 Git 仓库与上游来源

| 仓库/来源 | 关系 | 具体借鉴/使用内容 |
|---|---|---|
| `https://github.com/ZeZhan/vscode-aurix-tcf-debugger` | **直接借鉴并复用代码**（扩展 `package.json` 的 `repository` 指向此仓库，发布名 `zehuazhang.vscode-aurix-tcf-debug@0.1.38`） | 复用其 `out/tcfclient.js`、`out/tcf.js` 的 TCF 客户端实现（`tools/tc397_debug.js`/`tc397_trap_check.js` 直接 `require`，不启动 VS Code 界面）；借鉴其 DAS 设备发现（`lsmcdd.exe`）/TCF agent 启动参数/`launch.json` 配置思路（`type: aurix-tcf`、`targetDevice`、`svdFile`、`enableFlashing:false`、`flashDownload:false`）；VSIX 从其仓库发布文件下载并校验 Git blob SHA1；其依赖 `mcu-debug.peripheral-viewer@1.6.5`、`eclipse-cdt.memory-inspector@1.3.1` 从 VS Code Marketplace 安装。**未采用其默认自动烧录路径**（避免失败全片擦除风险），预停/等待/暂停/读内存校验均为自研脚本逻辑 |
| `https://github.com/ZeZhan/aurix-ai-agent` | **方案调研参考，未引入代码/未安装** | 参考其 GCC + Makefile 构建链与 `aurix-mcp-server-py` 的 MCP/TCF 自动化思路，用于评估“自建脚本 vs 接入现成 MCP”；最终按本项目安全要求采用自研 `tools/tc397_loop.py` + Skill，未复制代码、未运行其 MCP server |
| `https://github.com/zlmjason/TC397_FreeRTOS` | **工程自身远端（不是借鉴）** | 外部工程 `TC397_Platform_Jason/ADS/FreeRTOS` 的 `origin`；本次 GCC/AI Lab/TrapSim 提交均在本地 `master`（`6d569f7`），**截至 2026-12-18 尚未 push**（本地领先 `origin/master` 5 个 commit） |
| Infineon ACS 1.0.24 随附组件 | 工具包来源（非 Git） | 编译器 TriCore GCC 11.3.1、GNU Make 4.2.1、AURIXFlasher 3.1.0.0、TCF agent 1.63、DAS 8.4.0、SVD `TC39XBPD.svd` |
| 工程原有 iLLD / FreeRTOS | 上游组件（非本仓库代码） | iLLD 来自原 ADS TC397 工程；FreeRTOS V10.5.1 GCC/TC3 port 拷贝自本机 ADS 示例 `iLLD_TC375_ADS_FreeRTOS_Basic/OS/FreeRTOS/portable/GCC/TC3/`；仅修两处编译问题（见文件地图） |
| 本机 MinGW | 主机测试工具（非 Git） | `C:\MinGW\bin\gcc.exe` 编译 `PC/test_lab.c` |

> 说明：TrapSim 及其寄存器日志/用例为本项目自有分支 `study/trap-sim` 移植，不依赖外部 Git 仓库；除上表两个 ZeZhan 仓库外，构建/刷写/调试核心代码没有复制其他 GitHub 项目。

## 应用场景

- **日常开发验证**：改完 AiLab/驱动代码 → `all` → 人工确认 → `flash --confirm` → `debug-ai`，无需打开 ADS/UDE。
- **上板回归 TrapSim**：切换 `TRAP_SIM_CASE` 后用 `trap-check` 自动读取 trap 上下文日志；Batch-A 10 项已在 GCC master 上全部通过。
- **回退旧 ADS/TASKING**：旧分支与 `Debug/` 基线保留；旧 `aurix-build-analyze` Skill 仅作回退/分析旧产物。
- **后续自动化扩展**：CI 可复用 `all --clean` 的 build/check/test-host；硬件烧录与调试分别封装在 `flash --confirm`、`debug-ai`/`trap-check`，保持人工确认闸门。

## 关联笔记

- [迁移方案与完整记录](tasks/TC3xx_DOC-001_ACS_GCC_Makefile_工具链迁移方案.md)
- [研发流程与交付规范](TC3xx_MCAL_CDD_研发流程与交付规范.md)
- [工程规范 README](README.md)
- [WORKBENCH](../WORKBENCH.md)
- Skill：`.claude/skills/tc397-loop/SKILL.md`（镜像 `.kimi-code/skills/tc397-loop/`）
- 外部工程：`C:\Users\11064\Desktop\TC397_Platform_Jason\ADS\FreeRTOS`（`master@6d569f7`）

## 待补充问题

- ❓ VS Code F5 UI 调试路径未单独做自动化验证（后端 TCF agent + TCFClient 已由 `debug-ai` 实测）；若以后常用 F5，可补一次手工/半自动验证并记录。
- 🟡 远端 `origin/master` 截至 2026-12-18 尚未推送（本地领先 5 个 commit）；需要时由用户确认后推送。
- 🟡 GCC 已知非自研告警（FreeRTOS `always_inline`、iLLD 参数/枚举告警、ld RWX 提示）暂保留记录，未清理；如需严格 0 warning 再逐项处理/豁免。
- ❓ 当前 master 默认 `TRAP_SIM_ENABLE=1`、`TRAP_SIM_CASE=WORD_HALF_R`（安全 control，不影响启动）；若希望日常默认纯 AI Lab，可在评审后改为 0。

## 校验记录

- 2026-12-18：文档基于当前 master@6d569f7 的实际 Makefile、`tools/tc397_loop.py`、`tools/tc397_debug.js`、`tools/tc397_trap_check.js` 及本次实测记录整理；实测证据：`all --clean` BUILD/CHECK/TEST-HOST 全 PASS；`flash --confirm` 多次 PASS（Verify Pass、990 条 UCB skip 仅限 `0xAF400000–0xAF4017F0`）；`debug-ai` → `AI_LAB_BOARD_CHECK=PASS`（`epoch=20, w=19.9365768, b=9.9999905, mse=0.00201125`）；TrapSim Batch-A 10 项 `TRAP_SIM_CHECK=PASS`。未做独立 agent 复核。

## 标签

`#TC3xx` `#ACS` `#GCC` `#Makefile` `#AURIXFlasher` `#TCF` `#TrapSim` `#AiLab` `#自动化` `#工程规范`

## Agent 整理记录

- 2026-12-18：用户要求补充整套编译/刷写/调试技术栈与自动化说明；基于已落地的 DOC-001（master@6d569f7）整理本说明，作为后续人工操作、排障与评审入口。
