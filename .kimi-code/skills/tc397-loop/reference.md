# tc397-loop 参考细节

## 脚本子命令与退出码

| 命令 | 行为 | 硬件 | 退出码 |
|---|---|---|---|
| `build [--clean] [-j N]` | 调 ACS `make.exe`（自动补 `sh` PATH），日志 `build_gcc/build.log` | 否 | 0 成功；1 失败 |
| `check` | 校验 ELF/HEX/MAP、符号、向量表、UCB 对比 | 否 | 0 成功；1 失败 |
| `test-host` | MinGW gcc 编译 `PC/test_lab.c + AiLab.c` 并运行 | 否 | 0 成功；1 失败 |
| `all [--clean] [-j N]` | build → check → test-host，任一步失败即停 | 否 | 0/1 |
| `flash --confirm [--log-name NAME]` | 固定安全参数调用 `AURIXFlasher.exe`，解析 XML | **是** | 0 成功；1 失败；2 缺 `--confirm` |
| `debug-ai [--wait-ms N]` | verify-only reset&halt → 启动 TCF agent → resume 运行 AI Lab N ms → halt → 读 `g_ai` 484 B → 校验 → 恢复运行 | **是**（halt/resume/读内存，不擦写） | 0 成功；1 失败（自动非破坏 reset/run 恢复） |
| `info` | 打印工具路径、产物存在性、git 分支/状态 | 否 | 0 |

## check 细节

- **HEX 解析**：自实现 Intel HEX 解析并验证每行 checksum；只允许地址落在:
  - PFlash cached `0x80000000–0x81200000`
  - PFlash uncached `0xA0000000–0xA1200000`
  - UCB `0xAF400000–0xAF402000`
- **UCB 基线对比**：读取 `Debug/FreeRTOS.hex`（TASKING 基线），比较 UCB 范围并集内每个字节；任何差异失败。
- **符号**（`tricore-elf-nm -S -n`）：必需 `_START`、`core0_main`、`g_ai`、`task_ai_lab`、`vPortSystemContextHandler`、`vPortSystemTickHandler`、`vPortSyscallHandler`；固定地址 `_START=0xA0000000`、`__TRAPTAB_CPU0=0x80000100`、`__INTTAB_CPU0=0x802FE000`、`__USTACK0=0x70039600`、`__CSA0=0x70039C00`。
- **向量表**：`objdump -d -j .inttab_tc0_001` 必须含 `vPortSystemContextHandler`；`.inttab_tc0_002` 必须含 `vPortSystemTickHandler`。
- **size**：调用 `tricore-elf-size` 打印并记录。

## flash 细节

固定命令（脚本不接受自定义擦除/UCB 参数）：

```text
AURIXFlasher.exe -hex build_gcc\FreeRTOS.hex -id 0 -erase on -prog on -ver on -ucb off -connect 6 -start on -log build_gcc\<log-name>
```

XML 校验：
- `SUMMARY/ERRORS == 0`、`SUMMARY/ABORTS == 0`
- 存在 `Flash memory differences found: 0 Bytes` 和 `Flash memory matches expected value`
- 所有 `TYPE` 为 W 的条目必须是 `reserved area (0x...)` 且地址落在 UCB 范围；否则失败
- stdout 必须包含 `AURIXFlasher Exit Status: Pass`
- 不自动重试；每次烧录生成新的 XML/stdout 日志

## debug-ai 细节（程序化 TCF，无 UDE）

1. `AurixFlasher.exe -hex build_gcc\FreeRTOS.hex -id 0 -erase off -prog off -ver on -ucb off -connect 6 -start off -log build_gcc\flash_debug_prehalt.xml`：验证镜像并 reset&halt（不擦除、不编程、不动 UCB）。
2. `node tools/tc397_debug.js --wait-ms 11500`：
   - 通过 `lsmcdd.exe` 取精确 DAS 设备名 `DAS JDS Application Kit TC397 V2.0 AK7N00S4`；
   - 通过 `tricore-elf-nm -S -n build_gcc/FreeRTOS.elf` 动态取 `g_ai` 地址/大小（当前 `0x70000020` / 484 B）；
   - 启动 ACS 的 `aurix-debugger.exe`（TCF agent，`-s TCP:127.0.0.1:1534 -p <device> -e core0_main -b 0 -r TC39XBPD.svd -K <workspace> -f`）；
   - 复用已安装 VS Code 扩展 `zehuazhang.vscode-aurix-tcf-debug-*/out/tcfclient.js` + `out/tcf.js` 里的 `TCFClient`/`SmallCommandStamper` 连接 agent；
   - 等待线程状态稳定 → 确保全部 halt → resume 全部核 → 等待 11.5 s → halt 全部核 → `readVariableMemory('S0.D0.C0', g_ai_addr, 484)` → 按 `AiLabState` 布局解码；
   - 判定：`epoch==20 && |w-19.9366|<0.05 && |b-10.0|<0.05 && mse<0.01`；
   - 最后 resume 全部核、断开并 taskkill agent，板子恢复运行。
3. 扩展模块在 `%USERPROFILE%\.vscode\extensions\zehuazhang.vscode-aurix-tcf-debug-*`，可用 `AURIX_TCF_EXT_DIR` 覆盖；设备名可用 `TC397_DAS_DEVICE` 覆盖。
4. 实测：`AI_LAB_BOARD_CHECK=PASS`，`g_ai`：adc=2750, epoch=20, w=19.9365768, b=9.9999905, mse=0.00201125, prediction_deg=24.952423, ticks=23；`trace0`=(0,0,0,300,0)、`trace1`=(1,5,5,137.5,8.75)、`trace20` 同当前值，与 PC 测试输出一致。

## 构建关键选项（Makefile）

- `CFLAGS`: `-mcpu=tc39xx -D__CPU__=tc39xb -D__HIGHTEC__ -O0 -g -fno-common -Wall -Wextra -ffunction-sections -fdata-sections`
- `LD_FLAGS`: `-mcpu=tc39xx -T Lcf_Gnuc_Tricore_Tc.lsl -Wl,-Map=... -Wl,--gc-sections`
- include 目录由原 TASKING 生成的 `Debug/TASKING_C_C___Compiler-Include_paths.opt` 转换而来，`portable/Tasking` 替换为 `portable/GCC`。
- 详细阶段记录见 `07_Engineering_工程规范/tasks/TC3xx_DOC-001_ACS_GCC_Makefile_工具链迁移方案.md`。
