---
name: tc397-loop
description: TC397（TC39xB）ACS GCC + Makefile 开发测试闭环：编译、map/HEX 检查、PC 主机测试和受控烧录。当用户说“编译一下”“构建工程”“烧板”“烧录”“烧录验证”“跑一下闭环”“构建测试”“读一下产物”或要求 TC397 GCC 工程的 build/check/flash 自动化时使用。
---

# TC397 开发测试闭环（ACS GCC + Makefile）

## 用途

把 TC397 外部工程（iLLD + FreeRTOS，ACS 1.0.24 TriCore GCC + make）的开发验证做成一条可重复的自动化链路：

```text
build (ACS make) -> check (ELF/HEX/MAP/UCB) -> test-host (PC 算法测试) -> flash (受控烧录，人工确认)
```

**最终形态是 Skill + 本地 Python 脚本（不是自建 MCP）**：脚本是确定性的执行层，Skill 负责流程、安全闸门和结果解释。后续若要跨客户端或接调试器 MCP，可在同一套脚本之上封装，不重复造轮子。

## 工程与脚本

| 项 | 路径 |
|---|---|
| 外部工程 | `C:\Users\11064\Desktop\TC397_Platform_Jason\ADS\FreeRTOS` |
| 自动化脚本 | `tools\tc397_loop.py`（工程内，随工程分支走） |
| 构建产物 | `build_gcc\FreeRTOS.elf/.hex/.map`（gitignore，不动 `Debug\` TASKING 基线） |
| 当前基线分支 | **`master@6d569f7`**（2026-12-18 起为 GCC 主分支，含 AI Lab + TrapSim + 自动化脚本 + TCF 调试） |
| 迁移方案 | 知识库 `07_Engineering_工程规范/tasks/TC3xx_DOC-001_ACS_GCC_Makefile_工具链迁移方案.md` |
| 旧 TASKING 流程 | 仍用 `aurix-build-analyze`（ADS 1.7.2 headless，产物在 `Debug\`）；不要和本流程混用 |

## 快速命令（Python 一律用 `py -3`，在工程根目录执行）

```bash
# 安全的完整主机闭环：clean build + check + PC 测试（不碰硬件）
py -3 tools/tc397_loop.py all --clean

# 单独步骤
py -3 tools/tc397_loop.py build [--clean] [-j 8]
py -3 tools/tc397_loop.py check
py -3 tools/tc397_loop.py test-host
py -3 tools/tc397_loop.py info

# 烧录：必须先获得用户在当前对话中的明确同意，再由脚本 --confirm 执行
py -3 tools/tc397_loop.py flash --confirm --log-name flash_xxx.xml

# 程序化调试验证（不依赖 UDE / 不用截图操作界面）：halt -> TCF -> resume 运行 AI Lab -> 读 g_ai -> 校验
py -3 tools/tc397_loop.py debug-ai [--wait-ms 11500]
```

## 硬规则（安全闸门）

1. **烧录必须人工确认**：用户没有明确说“烧录/烧板/可以烧”之前，绝不运行 `flash`（脚本没有 `--confirm` 也会拒绝，退出码 2）。烧录前确认板卡处于安全状态、UDE 会话已关闭、探针不被其他程序占用。
2. **固定烧录参数**：脚本写死 `-id 0 -erase on -prog on -ver on -ucb off -connect 6 -start on -log ...`；禁止改成 `-erase all`、`-ucb on`/`-bmhd on` 或任何 UCB 写操作。
3. **失败即停**：烧录失败/校验失败/日志异常时不自动重试，先报告日志与现象；必要时用 TASKING 基线镜像回退（`Debug/FreeRTOS.hex`，先关闭 UDE 或确认探针空闲）。
4. **不覆盖基线**：GCC 构建只写 `build_gcc/`；`Debug/` 与 `.cproject` 是 TASKING 回退路径，不能改。
5. **证据留痕**：报告必须带命令、退出码、产物 SHA-256、日志路径；未上板实测只能写“待实测”。
6. **不改 Makefile 安全前提**：`-D__HIGHTEC__` 是 iLLD 选择 GCC 分支的必需宏（不是用 HighTec 商业编译器）；`SHELL := sh` 依赖 Git Bash 的 `sh.exe`，脚本会自动把 `C:\Program Files\Git\usr\bin` 加入子进程 PATH。
7. **调试只走程序化接口**：使用 `tools/tc397_debug.js`（借用已安装的 VS Code `AURIX TCF Debugger` 扩展内的 `out/tcfclient.js` 作为 TCF 客户端，连接 ACS/HighTec TCF agent）；不要用截图、鼠标/键盘自动化（SendKeys/截图）操作桌面。`debug-ai` 内部会先用 flasher 做 `-erase off -prog off -ver on -connect 6 -start off`（不擦不写、reset&halt、不影响 UCB），再启动 TCF agent；实测 `g_ai` 应得 `epoch=20, w≈19.9366, b≈10.0, mse≈0.002011`，与 PC 测试一致。
8. **TCF agent 启动前提**：目标必须已 halt（由上面 verify-only reset&halt 保证）；目标 running 时直接起 agent 可能卡在 `openCore`（已知 no-flash startup timeout）。`debug-ai` 失败会自动做一次非破坏性 reset/run 恢复，不让板子停留在 halt。

## 成功判据

- `build`：`BUILD: PASS`，0 error；警告分类记录（见 `gotchas.md`）
- `check`：`CHECK: PASS`；`_START=0xA0000000`、`__TRAPTAB_CPU0=0x80000100`、`__INTTAB_CPU0=0x802FE000`、`g_ai=0x70000020 (484 B)`，HEX 的 UCB 与 `Debug/FreeRTOS.hex` 逐字节 0 diff，向量表入口正确
- `test-host`：`TEST-HOST: PASS`（`PASS: two datasets, both ADC sweeps, commands and invalid inputs. State: 484 bytes.`）
- `flash`：`FLASH: PASS`；AURIXFlasher 退出码 0、XML ERRORS=0、`differences found: 0 Bytes`、`Flash memory matches expected value`；所有 warning 仅限 UCB `0xAF400000–0xAF4017FF` 的 reserved-area skip
- `debug-ai`：`DEBUG-AI: PASS`；`AI_LAB_BOARD_CHECK=PASS`；`G_AI` 中 `epoch=20, w=19.9365768, b=9.9999905, mse=0.00201125, prediction_deg=24.952423`，`trace0/trace1/trace20` 与 PC 测试一致；结束后目标恢复运行

## 配套文件

| 文件 | 用途 |
|---|---|
| `reference.md` | 脚本各检查项与烧录日志解析细节 |
| `gotchas.md` | 本流程的坑：`-prog off` 语义、UCB/BMHD、DAS 版本、警告分类、分支约定 |
| `config.json` | 工程/工具路径与固定参数 |
