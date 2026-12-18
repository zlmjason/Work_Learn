# tc397-loop 陷阱与注意事项

1. **`-prog off` 不会禁止擦除**：`AurixFlasher` 中 `-prog off` 只关闭编程；若同时 `-erase on`，仍会擦 Flash。只校验必须用 `-erase off -prog off -ver on`。不要把它当“空跑”。
2. **`-ucb off` 的必要性**：新版 3.1.0.0 用 `-ucb off`（帮助里注明别名 `-bmhd`）；旧 2.5.3.0 是 `-bmhd off`。我们的 HEX 含 `0xAF400000/0xAF401000` BMHD 段，`-ucb off` 下日志会报 990 条 `reserved area ... skipped`，这是**预期**，不是错误；任何非 UCB 地址的 skip 或任何非 reserved 类型 warning 都按失败处理。
3. **UCB 生命周期**：每次写 UCB 消耗一个 UCB 周期，写错/擦除可能锁芯片。永远不要用 `-ucb on`/`-erase all` 做日常代码烧录。
4. **烧录期间 LED 不闪**：`-connect 6` 是 reset & halt；擦除/编程/校验期间 CPU 停住，FreeRTOS 不调度；`-start on` 复位后才恢复。不是故障。
5. **ACS 安装的副作用**：安装 ACS 1.0.24 后旧 `C:\Program Files\DAS64`（DAS 7.3.7）曾缺失，已安装 ACS 随附 `das-setup-8.4.0.exe` 恢复为 DAS 8.4.0；UDE 与 DAS 8.4 的兼容性未实测。回退安装包 `ADS\DAS_V7_3_7_SETUP.exe` 仍在；不卸载 ADS 1.7.2。
6. **构建告警不是 0**：已知 36× FreeRTOS `portmacro.h` `always_inline`（`-O0`）、2× iLLD 未使用参数、3× iLLD 枚举转换、6× ld RWX LOAD（LSL 无 PHDRS），全部来自第三方代码/链接脚本；自研文件 0 warning。不要用 `-w` 或删 `-Wall -Wextra` 掩盖；如新增自研告警应处理。
7. **不要改动 `-D__HIGHTEC__`**：iLLD 的 `Compilers.h`/`Ifx_Types.h`/`IfxCpu_Intrinsics*` 用 `__HIGHTEC__` 选 GCC 分支；去掉后编译报 “Compiler unsupported”。
8. **Makefile 的 SHELL**：`SHELL := sh` 依赖 Git Bash；脚本 `tc397_loop.py` 会临时把 `C:\Program Files\Git\usr\bin` 加进子进程 PATH。若手动从 cmd/PowerShell 跑 `make`，需自行保证 `sh.exe` 在 PATH。
9. **分支与产物**：2026-12-18 起 **`master`（`6d569f7`）为 GCC 主分支**，已合并 AI Lab、TrapSim、自动化脚本与 TCF 调试；旧的 `exp/DOC-001-acs-gcc-build`、`exp/DOC-001-automation`、`exp/DOC-001-trap-gcc`、`exp/DOC-001-blink-demo`、`study/ai-lab`、`study/trap-sim` 保留作历史/回退；`ADS`/`TASKING` 只作旧回退，不再作为日常构建链（旧 `aurix-build-analyze` 技能仅回退时用）。`build_gcc/` 可随意 clean；`Debug/` 是 TASKING 基线，受 SHA-256 记录保护。
16. **TrapSim 上板检查**：在 `master` 可用 `py -3 tools/tc397_loop.py trap-check --case control|sys|trap [--wait-ms 2000]`（先 verify-only reset&halt 再起 TCF agent 读 `g_trapSimLog`/`g_trapSimControlDone`）。control/sys 结束后板子继续运行；trap 用例（MPN/ALN/IOPC/OVF/SOVF/MPN_W/ALN_W）会停在 `__debug()`，脚本保留 halt 状态，需重新烧录/复位才能跑下一项。每项烧录仍需单独确认（`flash --confirm`）。
10. **PC 测试依赖**：`PC/test_lab.c` 已纳入工程；主机编译器为 MinGW gcc（`C:\MinGW\bin\gcc.exe`），脚本自动查找。`py -3` 是 Windows 上可用的 Python（Git Bash 下 `python` 可能是 stub）。
11. **`g_ai` 大小**：check 会打印大小并提示 0x1E4（484 B）基线；如果代码改了 AI Lab 状态结构，大小变化是提示而非硬失败，需人工确认。
12. **MCP 边界**：本阶段不自建 MCP；ZeZhan `aurix-mcp-server-py` 的构建只支持 GCC+make（现在是我们的构建方式，可后续试接），其 `flash_program` 每次强制弹 Windows 确认框；TCF Debugger 需要另行安装且 MCP 面向 VS Code。先以 Skill + 脚本跑稳，再考虑 MCP 封装。
13. **调试不要用截图/UI 自动化**：曾尝试截图 + SendKeys 操作 VS Code 启动 F5，被用户指出方式不对；正确方式是程序化 TCF（`tools/tc397_debug.js` 复用已安装扩展的 `out/tcfclient.js`，Node 直接连 TCF agent，halt/resume/读内存）。`aurix-debugger.exe` 不一定要用扩展的 `bin`，ACS 的 `.../com.rt.hightec.tcf.agent.launcher_1.0.69/res/aurix-debugger.exe` 同一二进制（SHA1 一致）也可用。
14. **TCF agent 的 openCore 卡住问题**：目标 running 时直接启动 TCF agent，日志会停在 `searching for devices`/`openCore Tricore core=0`，1534 端口不监听；先用 AurixFlasher `-erase off -prog off -ver on -ucb off -connect 6 -start off` reset&halt 后，agent 可正常初始化并在约 1-2s 内监听 1534。agent 刚监听时线程状态可能短暂是 `suspended=false, pc=0`（状态未刷新），脚本会等待/重新 pause 再 resume，避免读到的 `g_ai` 全 0。
15. **VS Code 扩展安装**：`zehuazhang.vscode-aurix-tcf-debug@0.1.38` + 依赖 `mcu-debug.peripheral-viewer`、`eclipse-cdt.memory-inspector` 已装；仓库内 VSIX 通过分块下载并校验 Git blob SHA1 `96cb413...5552`；`.vscode/launch.json` 使用 `enableFlashing:false`/`flashDownload:false`、`targetDevice` 取 `lsmcdd.exe` 实测名 `DAS JDS Application Kit TC397 V2.0 AK7N00S4`、`svdFile` 指向 ACS `TC39XBPD.svd`。VS Code F5 UI 调试不是自动化验证路径（未做 UI 验证）；程序化 TCF 已验证通过。
