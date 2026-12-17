# TC397 AI Lab：线性神经元训练与推理实验指南

## 核心问题

第一次接触 AI 时，怎样在熟悉的 TC397 + FreeRTOS 上，用调试器亲眼看到“训练（改参数）”和“推理（读参数算结果）”的区别，而不是只会调用一个黑盒函数？这个实验和具身智能项目是什么关系？

## 结论

1. 这是一个**线性神经元/线性回归**教学实验：模型 `y = w * x + b`，输入归一化 `x = (adc - 2000) / 1000`，用 5 个标定点、20 轮批量梯度下降学出 `w ≈ 19.94`、`b ≈ 10.00`，对没见过的 `ADC = 2750` 预测约 `24.95°`。
2. 训练时每个 500 ms 的 Tick 修改一次 `w/b`；推理时只读 `w/b`、不修改任何参数。训练和推理在代码里是两个独立函数（`train_one_epoch()` 与 `AiLab_Predict()`）。
3. 它是**概念教具**，不是具身智能的 AI 部署方案：真正的具身智能仍按项目路线，由 Jetson/Linux 侧跑视觉模型，TC397 侧负责实时控制与安全兜底；这个实验只用来建立 AI 直觉。
4. 工程已集成到外部工程的 `study/ai-lab` 分支（commit `6a7896c`），ADS/TASKING 无头构建通过，产物 `Debug/FreeRTOS.elf` / `.hex` 已生成；**尚未上板实测**，下面步骤供你烧板对照执行。

## 背景

- 来源：与 GPT 讨论“不懂 AI 是否影响具身智能推进”后，GPT 生成并打包了 `TC397_AI_Lab.zip`（位于 `C:\Users\11064\Downloads\TC397_AI_Lab.zip`）；包内含 `ADS/AiLab.c`、`ADS/AiLab.h`、`ADS/Cpu0_Main.c`、`PC/test_lab.c`、`integration.patch`、`README.md`、`TC397_AI_Training.png`。
- 代码位置：外部工程 `C:\Users\11064\Desktop\TC397_Platform_Jason\ADS\FreeRTOS`，分支 `study/ai-lab`（从 `master` 097e78e 切出）。
- 与 TrapSim 的关系：原 `study/trap-sim` 分支的未提交现场已作为本地 WIP commit `5a7f426` 保存，不受本实验影响。
- 实验边界：只接独立教学板，**不接正在控制电机的系统**；程序只改 RAM 里的变量，不写 Flash、不持久化参数。

## 关键机制

### 1. 实验原理：一个会自己学直线的神经元

训练数据（5 个模拟标定点；`2750` 与 `1250` 故意不在训练集，用来验证“举一反三”）：

| 模拟 ADC | 1000 | 1500 | 2000 | 2500 | 3000 |
|---|---:|---:|---:|---:|---:|
| 归一化 x | -1 | -0.5 | 0 | 0.5 | 1 |
| 正向标签（度） | -10 | 0 | 10 | 20 | 30 |
| 反向标签（度，mirrored=1） | 30 | 20 | 10 | 0 | -10 |

- **特征归一化**：`x = (adc - 2000) / 1000`。中点 2000 对应 x=0，半宽 1000 把输入压到 [-1, 1]；这样权重、偏置和标签量级接近，常数学习率 0.5 不会冲飞。真实规律是 `角度 = 20x + 10`，所以学稳后 `w≈20`（每单位 x 对应 20°）、`b≈10`（ADC=2000 即 x=0 时的角度）。
- **推理**（`AiLab_Predict`）：`y = w * x + b`，只读 `w/b`，不读标签、不写参数。
- **训练**（`train_one_epoch`）：批量梯度下降，优化 `0.5 * mean(error^2)`，误差 `error = 预测 - 真实`：
  - `gw = mean(error * x)`，`gb = mean(error)`
  - `w += -RATE * gw`，`b += -RATE * gb`，学习率 `RATE = 0.5`，每轮更新一次。
- **手算第 1 轮**（对应调试器 `epoch=0→1`）：

```text
初始 w=0, b=0 -> 5 个点预测全是 0
error = 预测 - 真实 = [10, 0, -10, -20, -30]
gw = mean(error*x) = (-10 + 0 + 0 - 10 - 30) / 5 = -10
gb = mean(error)   = (10 + 0 - 10 - 20 - 30) / 5 = -10
last_dw = -0.5 * (-10) = +5；last_db = +5
更新后：w = 5, b = 5
对 2750（x=0.75）预测：5 * 0.75 + 5 = 8.75°（没有写死在代码里）
```

- **权重 w、偏置 b、梯度和学习率到底是什么**：

| 名称 | 代码/符号 | 是什么 | 在这个实验里 |
|---|---|---|---|
| 权重 | `w` | 输入 x 每变化 1 时预测值变化多少（直线的斜率）；模型要学的参数 | 初始 0；20 轮后约 +19.94（反向标签约 -19.94） |
| 偏置 | `b` | x=0 时的基准输出（直线的截距），让直线不必过原点；模型要学的参数 | 初始 0；20 轮后约 10.00（ADC=2000 即 x=0 时约 10°） |
| 输入 | `adc`、`x` | 外部给的模拟读数及归一化结果；不是模型参数 | `x = (adc - 2000) / 1000`；adc=2750 → x=0.75 |
| 预测 | `prediction_deg` | 用当前 w、b 算出的结果 `y = w*x + b` | 初始 0°；20 轮后对 2750 约 +24.95° |
| 误差 | `error`（局部变量） | 训练时单个样本的“预测 − 真实标签” | 第 0 轮第 1 个点为 10 |
| 梯度 | `gw`、`gb`（局部变量） | 损失对 w、b 的偏导数，表示往哪边调、敏感程度 | 第 1 轮 `gw = -10`、`gb = -10` |
| 更新量 | `last_dw`、`last_db` | 已经乘过 `-RATE` 的实际步长，**不是纯梯度** | 第 1 轮 `+5`、`+5`；`w += last_dw`、`b += last_db` |
| 学习率 | `RATE` | 人为设定的超参数：沿负梯度方向每步走多大 | `0.5`（固定值，不是学出来的） |
| 训练轮数 | `epoch` | 已完成多少轮训练（每轮遍历 5 个点并更新一次） | 0~20 |

  **为什么需要偏置 b**：如果只有 `y = w*x`，直线必须穿过原点 (0,0)，也就是 ADC=2000 时必须预测 0°，可真实标定是 10°。加入 `b` 才能把整条直线上下平移；`w` 决定倾斜程度，`b` 决定整体基准。
  **为什么梯度这样算**：令 `error_i = w*x_i + b - y_i`，损失 `J = 0.5 * mean(error_i^2)`。对 w、b 求导（链式法则）：
  - `dJ/dw = mean(error_i * x_i) = gw`（`w` 的影响要乘 `x`：x 越大，改一点 w 对预测影响越大；x=0 的点对 gw 贡献为 0）
  - `dJ/db = mean(error_i) = gb`（`b` 对所有预测统一加减 1，不乘 x）
  - 梯度指向“损失变大”的方向，所以更新取负号：`w -= RATE * gw`、`b -= RATE * gb`（代码先存成 `last_dw = -RATE * gw`、`last_db = -RATE * gb`）
  - 除以 N（mean）是对 5 个样本取平均；0.5 只是让平方求导的系数 2 约掉，不改变最小值位置；调试器里的 `mse` 显示的是不带 0.5 的完整均方误差。
  - **学习率**决定步幅：太小收敛慢，太大跨过最低点会振荡/发散；这里 x 归一化到 [-1,1]、标签是几十度，`RATE=0.5` 稳定。前两轮可以手算看到“误差变小 → 梯度变小 → 步长自动变小”：

```text
第 1 轮开始 w=0,b=0：
  error = [10, 0, -10, -20, -30]（5 点预测均为 0）
  gw = (10*(-1) + 0 + 0 + (-20)*0.5 + (-30)*1) / 5 = -10
  gb = (10 + 0 - 10 - 20 - 30) / 5 = -10
  last_dw = -0.5*(-10) = +5，last_db = +5 -> w=5, b=5

第 2 轮开始 w=5,b=5：
  5 点预测 = [0, 2.5, 5, 7.5, 10]
  error = [10, 2.5, -5, -12.5, -20]
  gw = (-10 -1.25 + 0 -6.25 -20) / 5 = -7.5
  gb = (10 + 2.5 - 5 - 12.5 - 20) / 5 = -5
  last_dw = -0.5*(-7.5) = +3.75，last_db = +2.5 -> w=8.75, b=7.5
```

- **20 轮后的期望结果**（PC GCC 实测，板端 TASKING 浮点末位可能略有差异）：

| epoch | w | b | mse（度²） | 输入 2750 的预测（度） |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 300 | 0 |
| 1 | 5 | 5 | 137.5 | 8.75 |
| 2 | 8.75 | 7.5 | 69.531 | 14.063 |
| 5 | 15.254 | 9.688 | 11.360 | 21.128 |
| 10 | 18.874 | 9.990 | 0.634 | 24.146 |
| 20 | 19.937 | 10.000 | 0.00201 | 24.952 |

- **反向实验**（`mirrored=1`，`cmd=5`）：标签倒序，第 20 轮约 `w = -19.937`、`b = 10.000`、`mse = 0.00201`、对 2750 预测约 `-4.952°`（对 1250 预测约 `+25.05°`）。

### 2. 工程集成与构建结果

- 新增文件：`AiLab.c`（模型/训练/推理/状态机，带详细中文注释）、`AiLab.h`（`g_ai` 状态结构、命令宏、函数声明）。
- 修改文件：`Cpu0_Main.c` 增加 `#include "AiLab.h"`、`g_ai_task_status`、`task_ai_lab`（初始化后 `vTaskDelay(pdMS_TO_TICKS(500U))` 再 `AiLab_Tick()`）、`xTaskCreate(task_ai_lab, "AI Lab", 512U, NULL, 1U, NULL)`；原有 LED1/LED2 两个任务保留。
- 修改文件：`.cproject` 的 `sourceEntries excluding` 列表补 `_src_capture|`——`master` 里没有该排除项，直接构建会把 `_src_capture/*.o` 与正式启动对象一起链接，报大量重复定义（`Ifx_Ssw_*`、`_START`、`core0_main` 等）。
- 构建命令与结果（2026-12-17，后台执行）：
  - `py -3 .claude/skills/aurix-build-analyze/scripts/build.py --mode headless --clean --analyze`
  - 编译：`Build Finished. 0 errors, 0 warnings.`（clean 全量约 2 分 22 秒）
  - 产物：`Debug/FreeRTOS.elf`（3,357,040 B）、`FreeRTOS.hex`（62,260 B）、`FreeRTOS.map`（1,311,852 B），三件同批生成
  - 链接分析：41 通过 / 1 警告 / 0 失败；唯一警告为“共享数据位于 DSRAM0 私有 RAM”，单核教学实验可接受
  - 主机测试：`gcc -std=c99 -O2 -Wall -Wextra -Werror -IADS ADS/AiLab.c PC/test_lab.c -o test_lab` → `PASS: two datasets, both ADC sweeps, commands and invalid inputs. State: 484 bytes.`（加中文注释后重跑仍 PASS）

### 3. 烧板前检查（对着做）

1. 确认桌面工程处于 `study/ai-lab` 分支、commit `6a7896c`：

```bash
cd "C:\Users\11064\Desktop\TC397_Platform_Jason\ADS\FreeRTOS"
git branch --show-current
git log -1 --oneline
```

   期望输出：`study/ai-lab`、`6a7896c feat(ai-lab): 加入 TC397 线性神经元训练/推理教学实验`。
2. 确认产物时间戳（应为 2026-12-17 15:33 左右，且晚于源码）：

```text
C:\Users\11064\Desktop\TC397_Platform_Jason\ADS\FreeRTOS\Debug\FreeRTOS.hex   62,260 B
C:\Users\11064\Desktop\TC397_Platform_Jason\ADS\FreeRTOS\Debug\FreeRTOS.elf   3,357,040 B
C:\Users\11064\Desktop\TC397_Platform_Jason\ADS\FreeRTOS\Debug\FreeRTOS.map   1,311,852 B
```

3. 用 ADS 打开 workspace `C:\Users\11064\Desktop\TC397_Platform_Jason\ADS`，选 `FreeRTOS` 工程、Debug 配置；若资源树看不到 `AiLab.c/AiLab.h`，右键工程 Refresh（F5）或重新 import，不要重复创建任务/入口。
4. 烧录前再次确认：板子只接电源/调试器/LED，**不接电机或功率级**；WDG 在本教学基线里已关闭（仅适合独立教学板）。

### 4. 烧板与开始观察

1. 按你平时烧 TrapSim 的方式连接调试器（DAP/JTAG），下载 `Debug/FreeRTOS.hex` 或直接 Debug 启动（对应 `Debug/FreeRTOS.elf`），运行 CPU0。
2. 上电/复位后现象：LED1（250 ms）、LED2（500 ms）继续闪烁；AI 实验任务每 500 ms 推进一轮，约 10 秒完成 20 轮训练，之后自动停止训练、继续推理。
3. 在调试器 **Expressions / Watch** 窗口添加（可直接展开 `g_ai`）：

```text
g_ai_task_status
g_ai.epoch
g_ai.w
g_ai.b
g_ai.mse
g_ai.adc
g_ai.x
g_ai.prediction_deg
g_ai.valid
g_ai.running
g_ai.mirrored
g_ai.cmd
g_ai.ticks
g_ai.trace
g_ai.trace[0]
g_ai.trace[1]
g_ai.trace[20]
```

4. 如果调试器不能实时刷新：等运行约 11 秒后暂停 CPU0，再展开 `g_ai` / `g_ai.trace` 查看；`g_ai.ticks` 应持续增加（即使暂停训练也增加）。
5. **任务是否跑起来的判断**：`g_ai_task_status` 应为 `1`（`0`=还没执行到创建代码，`-1`=任务创建失败）；`g_ai.ticks` 应在涨；`g_ai.epoch` 应从 0 逐渐涨到 20。若 `g_ai_task_status=-1`，先查 FreeRTOS 堆余量（`configTOTAL_HEAP_SIZE=0x8000`）和任务栈。

#### g_ai 每个参数是什么意思（含 trace）

`g_ai` 是 `volatile AiLabState` 全局变量（大小约 484 B），调试器里展开即可看到全部字段。注意 `g_ai` 里没有 `task_status`，任务创建状态是独立的全局变量 `g_ai_task_status`（`0`=尚未创建、`1`=创建成功、`-1`=创建失败）。

| 字段（`g_ai.` 下） | 类型 | 谁修改 | 含义 / 单位 / 典型值 |
|---|---|---|---|
| `adc` | `unsigned int` | 调试器/用户 | **模拟 ADC 读数（输入）**。有效范围 1000~3000；默认 2750（未参与训练的测试点）。每次推理刷新时读它。 |
| `cmd` | `unsigned int` | 调试器/用户 | **控制命令（输入）**。取值 0~5：0=空闲，1=RESET，2=STEP（单轮训练），3=RUN，4=HOLD，5=MIRROR（见下表）。写入非 0 命令后，`AiLab_Tick()` 处理完会自动把它清回 0。 |
| `prediction_deg` | `float` | `refresh_probe()` | **当前 adc 的推理预测角度（度）**。`adc` 越界时置 0（同时 `valid=0`，这个 0 不是有效预测）。 |
| `epoch` | `unsigned int` | 训练/清空 | 已完成的训练轮数，0~20。初始 0；每完成一轮 `train_one_epoch()` 加 1；到 20 后 `running` 自动回 0。 |
| `w` | `float` | 训练/清空 | 可学习的权重（weight），模型 `y = w*x + b` 的斜率参数。正向训练 20 轮后约 +19.94。 |
| `b` | `float` | 训练/清空 | 可学习的偏置（bias），x=0（ADC=2000）时的预测角度，正向 20 轮后约 10.00。 |
| `mse` | `float` | `record_model()` | 当前模型在 5 个训练点上的均方误差 `mean((预测-真实)^2)`，单位“度²”；初始 300，20 轮后约 0.00201。注意它比训练损失少乘了 0.5 系数。 |
| `running` | `unsigned int` | 命令/训练 | 训练使能：`1`=每个 `AiLab_Tick()` 自动训练 1 轮；`0`=暂停训练，但推理刷新仍继续。到 epoch=20 自动清 0。 |
| `mirrored` | `unsigned int` | `clear_model()` | 训练标签方向：`0`=正向（ADC 1000→-10° … 3000→30°）；`1`=反向（1000→30° … 3000→-10°）。只影响训练标签，不影响 `feature()`。 |
| `valid` | `unsigned int` | `refresh_probe()` | `adc` 是否有效：`1`=在 1000~3000 内；`0`=越界，此时 `x` 和 `prediction_deg` 都置 0。 |
| `x` | `float` | `refresh_probe()` | 当前 `adc` 归一化后的输入：`x = (adc - 2000) / 1000`，范围 [-1,1]；例如 adc=2750 时 x=0.75。 |
| `last_dw` | `float` | `train_one_epoch()` | 最近一次训练对 `w` 的带符号更新量，即 `w += last_dw` 里的 `last_dw`；第 1 轮为 +5。暂停时保留最后值，不清零。 |
| `last_db` | `float` | `train_one_epoch()` | 最近一次训练对 `b` 的带符号更新量，即 `b += last_db` 里的 `last_db`；第 1 轮为 +5。 |
| `last_cmd` | `unsigned int` | `AiLab_Tick()` | 最近一次处理过的非 0 命令值（用于确认调试器写的命令是否被吃到）；例如写 2 后看它是否变成 2。 |
| `bad_cmd` | `unsigned int` | `AiLab_Tick()` | 非法命令标志：`1`=最近写入的 `cmd` 不在 1~5；非法命令会置 1 并暂停训练（`running=0`）。 |
| `ticks` | `unsigned int` | `AiLab_Tick()` | 心跳计数：每次 `AiLab_Tick()` 加 1（训练/推理/暂停都会加）。用于确认 500 ms 任务确实在跑。 |
| `trace[21]` | `AiTrace` 数组 | `record_model()` / `clear_model()` | 第 0~20 轮的历史快照数组，每项对应一个 epoch 的 `{epoch, w, b, mse, at_2750_deg}`（字段见下表）。`trace[0]` 是初始状态，`trace[k]` 是第 k 轮训练后的状态。 |

`g_ai.trace[i]`（`i = 0..20`）每个元素的字段：

| `trace[i].` 字段 | 类型 | 含义 / 典型值 |
|---|---|---|
| `epoch` | `unsigned int` | 该快照对应的轮数（应等于下标 i：0~20）。 |
| `w` | `float` | 第 i 轮结束时的权重 w；`trace[0].w=0`，`trace[1].w=5`，`trace[20].w≈19.94`。 |
| `b` | `float` | 第 i 轮结束时的偏置 b；`trace[0].b=0`，`trace[1].b=5`，`trace[20].b≈10.00`。 |
| `mse` | `float` | 第 i 轮结束时 5 个训练点的均方误差（度²）；`trace[0].mse=300`，`trace[20].mse≈0.00201`。 |
| `at_2750_deg` | `float` | 第 i 轮结束时对固定测试输入 2750（x=0.75）的预测角度；`trace[0]=0`，`trace[1]=8.75`，`trace[20]≈24.95`。该测试点不参与训练梯度。 |

关于 `trace` 的更新时机：
- `AiLab_Init()`、`cmd=1`（RESET）或 `cmd=5`（MIRROR）会调用 `clear_model()`：清零整个 `trace[0..20]`，随后立刻 `record_model()` 写入 `trace[0]`（初始 `w=0,b=0,mse=300,at_2750_deg=0`）。
- 每完成一轮 `train_one_epoch()` 后调用 `record_model()`，写 `trace[epoch]`；所以每轮只有对应下标被更新。
- 推理（只改 `g_ai.adc`）只刷新 `x/valid/prediction_deg`，**不会修改 `trace` 或 `w/b/epoch/mse`**。
- 调试器不能实时刷新时，暂停后展开 `g_ai.trace[0]`~`g_ai.trace[20]` 就能回看完整训练轨迹。
- **曲线图**：打开 [AI_TC397_AI_Lab_trace_curves.html](AI_TC397_AI_Lab_trace_curves.html) 查看 `w / b / mse / 2750 预测` 随 epoch 0~20 的变化曲线（正向 vs 反向，mse 用对数纵轴；悬停或用 ←/→ 键看每轮数值，底部有完整数据表）。图中数据来自 PC GCC 运行同一份 `AiLab.c` 的 `trace.csv`；板端 TASKING 浮点末位可能略有差异。

### 5. 实验步骤（按顺序做）

#### 实验 0：确认默认现象（观察 10 秒）

- 复位/运行后不打断点，等约 11 秒，暂停 CPU0 看 `g_ai`：
  - `epoch = 20`、`running = 0`、`mirrored = 0`
  - `w ≈ 19.94`、`b ≈ 10.00`、`mse ≈ 0.00201`
  - `adc = 2750`、`x = 0.75`、`valid = 1`、`prediction_deg ≈ 24.95`
  - `trace[0]` 到 `trace[20]` 保存了每轮快照，可用来看上面那张表。

#### 实验 1：看参数自己变（训练过程）

- 复位后让程序运行；每隔一段时间暂停看 `g_ai.epoch/w/b/mse/prediction_deg`（或看 `trace[0]`、`trace[1]`、`trace[2]`、`trace[5]`、`trace[10]`、`trace[20]`）。
- 对照上面表格：第 1 轮结束 `w=5,b=5`，预测 8.75°；第 20 轮约 24.95°。
- 重点感受：`w/b` 不是代码写死的，是每轮根据 5 个样本的误差改出来的；`mse` 从 300 降到近 0。

#### 实验 2：只改输入，只做推理（参数不变）

前提：等 `running = 0`（epoch=20）后暂停在 BP3 位置（见下方断点说明），或暂停后修改再运行一个 Tick。

1. 把 `g_ai.adc` 改为十进制 `1250`，恢复运行到下一次 BP3 再暂停（或继续运行 1 个 500 ms 周期后暂停）：
   - 期望：`x = -0.75`、`valid = 1`、`prediction_deg ≈ -4.95°`（`1250` 对应的线性预测 = `20*(-0.75)+10 = -5°`，20 轮模型约 -4.95°）。
   - 同时确认：`w`、`b`、`epoch`、`mse` 都没变——**推理不修改参数**。
2. 改 `g_ai.adc = 2000`：期望 `x = 0`、`prediction_deg ≈ 10.0°`。
3. 改 `g_ai.adc = 3500`（超出 [1000, 3000]）：期望 `valid = 0`、`x = 0`、`prediction_deg = 0`；这个 0 是无效占位值，不是“预测 0°”。
4. 改回 `g_ai.adc = 2750`：预测回到约 `24.95°`。

#### 实验 3：用 `g_ai.cmd` 手动控制训练

在调试器里把 `g_ai.cmd` 写为下表中的值；每次写完等它自动变回 `0`，再进行下一步：

| 写入 `g_ai.cmd` | 下一次 `AiLab_Tick()` 的行为 |
|---:|---|
| 0 | 无新请求，保持当前模式 |
| 1 | **RESET**：恢复正向数据，清空参数和 `trace`，停在第 0 轮；保留当前 `adc`；不训练 |
| 2 | **STEP（单轮训练）**：只训练 1 轮后暂停（`running=0`）；已到 20 轮时不再增加 |
| 3 | **RUN**：从当前轮继续自动训练到第 20 轮 |
| 4 | **HOLD**：暂停训练，推理仍继续 |
| 5 | **MIRROR**：清空参数，反转角度标签（`mirrored=1`），从头自动训练到第 20 轮 |

> **单轮控制怎么用（重点）**：单轮训练命令是 **`g_ai.cmd = 2`**（`AI_STEP`），不是 1。写入 `2` 后，下一次 `AiLab_Tick()` 只执行一轮 `train_one_epoch()`：`epoch` 加 1、`w/b/mse/trace[epoch]` 更新、`running=0` 暂停；处理完命令后 `g_ai.cmd` **自动清回 0**。想再训练一轮，就再写一次 `2`。`cmd=1` 是 `AI_RESET`（清空并停在第 0 轮），不要当成单步使用。

建议动手序列：

1. 写 `cmd=1`，等 `cmd` 回 0：`epoch=0`、`w=0`、`b=0`、`mse=300`、`prediction_deg=0`、`running=0`。
2. 写 `cmd=2`，等回 0：`epoch=1`、`w=5`、`b=5`、`prediction_deg=8.75`、`running=0`。
3. 再写一次 `cmd=2`：`epoch=2`、`w=8.75`、`b=7.5`、预测约 14.06°。
4. 写 `cmd=3`：自动继续，每 500 ms 一轮，直到 `epoch=20`、`running` 自动回 0。
5. 写 `cmd=4`：暂停训练（推理刷新继续）。
6. 非法命令：写 `cmd=99`，应看到 `bad_cmd=1`、`running=0`（训练暂停）；再写合法命令或复位可恢复。

#### 实验 4：反向学习（同一份程序学出相反规律）

1. 先确认正向已训练到 epoch=20、2750 预测约 +24.95°。
2. 写 `cmd=5`，等 `cmd` 回 0；`mirrored=1`、`running=1`，程序从头自动训练；等约 11 秒后暂停：
   - 期望：`epoch=20`、`w ≈ -19.94`、`b ≈ 10.00`、`mse ≈ 0.00201`、`prediction_deg(2750) ≈ -4.95°`。
3. 把 `g_ai.adc` 改成 `1250`：预测约 `+25.05°`（反向规律：ADC 越小角度越大）。
4. 恢复正向：写 `cmd=1`（清空并停在第 0 轮，`mirrored=0`），再写 `cmd=3`（自动训练回 20 轮）。

### 6. 断点与代码导读（理解代码）

源码整体注释在 `AiLab.c` 顶部；按下面顺序读最快：

1. `AiLab.h`：先看 `AiLabState` 字段（输入 `adc/cmd`、输出 `prediction_deg/epoch/w/b/mse/running/mirrored/valid/x/last_dw/last_db/ticks`、`trace[21]`）和 5 个命令宏。
2. `AiLab.c` 顶部大段注释：模型、数据、损失函数、梯度公式、第一轮手算、训练/推理区别。
3. `feature()`、`label()`：归一化与标签（含 mirrored 倒序）。
4. `AiLab_Predict()`：**推理**，只有 `w*x+b`，标有 **BP1**。
5. `train_one_epoch()`：**训练**，5 点累加梯度 → 平均 → 更新 `w/b`，更新前标有 **BP2**。
6. `record_model()`：算完整 MSE、填 `trace[epoch]`；`at_2750_deg` 用固定测试点，不参与训练。
7. `clear_model()`、`refresh_probe()`：清参数/清轨迹、按当前 `adc` 刷新输出（越界 `valid=0`）。
8. `AiLab_Init()`、`AiLab_Tick()`：状态机和命令分发，末尾标有 **BP3**（所有输出更新完，适合暂停观察/改 `adc`/`cmd`）。

三个断点的用法：

- **BP1**（`AiLab_Predict` 内 `g_ai.w * x + g_ai.b`）：训练算误差、算 MSE、刷新输出都会调用它，命中非常频繁；想观察“纯推理”时先让 `running=0` 再启用。看 `x/w/b` 与返回值。
- **BP2**（`train_one_epoch` 里 `g_ai.w += g_ai.last_dw;` 之前）：只在训练轮次命中。暂停后看 `last_dw/last_db`，再单步跨过下面两行，看 `w/b` 是否各加了这么多；这正是“学习”落地的两行代码。
- **BP3**（`AiLab_Tick` 末尾 `++g_ai.ticks;` 前）：所有输出已更新的一致快照点，适合写 `g_ai.adc`/`g_ai.cmd` 或读取结果。若断点位置被优化，请用低优化 + 带符号的 Debug 构建（当前工程为 Debug）。

一个训练循环里容易混淆的点：

- `train_one_epoch()` 先算完 5 个样本的梯度再一次性更新 `w/b`（批量梯度下降），不是每算一个点就改一次；
- `AiLab_Predict()` 在训练函数里也被调用（算每个样本的预测），所以“推理函数被调用”不等于“在跑推理任务”；区分看有没有 `train_one_epoch()` 里的更新路径；
- `500 ms` 延时只是为了让人类在调试器里看清变化，不代表算法需要这么慢；改成每 Tick 多轮或去延时就是真实运行速度；
- 学到的 `w/b` 只在 RAM，复位/重新调用 `AiLab_Init()` 会清零重训，不保存到 Flash。

### 7. 现象背后的理解（和具身智能的关系）

- 这个实验里已经包含机器学习三件套的**最小版本**：模型（`y=w*x+b`）→ 损失（MSE）→ 梯度下降更新（`last_dw/last_db`）；推理就是前向计算。真实神经网络只是把一层线性运算扩展成多层 + 非线性激活 + 反向传播，训练循环骨架是类似的。
- 为什么 `2750` 能预测？因为模型学到的是“输入 x 与角度之间的直线关系”，不是记住了 5 个训练点；这就是泛化（从 5 个标定点推未知点）。
- 在具身智能项目中，这类“权重、前向计算、内存占用、推理延迟”会成为你之后看 Jetson 侧 TensorRT/ONNX 模型的共同语言；但真实项目的分工不变：TC397 做实时控制，Jetson 做视觉/AI 推理，两者通过通信契约连接。
- 这个线性神经元的全部参数只有 2 个 float，但 `g_ai` 结构体占 484 B（含 trace 历史）；以后看真实模型时对应的是“权重有多少、要占多少 RAM/Flash、一次前向要多少时间/带宽”。

### 8. 排查表

| 现象 | 可能原因 | 处理 |
|---|---|---|
| `g_ai_task_status = -1` | FreeRTOS 堆不足或任务参数错误 | 看 `configTOTAL_HEAP_SIZE=0x8000`；确认没有重复创建任务；重烧本分支产物 |
| `g_ai_task_status = 0` / `ticks` 不涨 | 没运行到创建代码、调试器暂停在断点、看错核 | 确认运行的是 CPU0；继续运行；检查是否停在 BP1/BP2 |
| `epoch` 一直 0 | `running=0` 或 `cmd` 被写成 1/2/4 | 写 `cmd=3` 继续；或复位重来 |
| `prediction_deg` 不变 | 改 `adc` 后还没等到下一次 Tick 刷新 | 等 500 ms 或运行到 BP3；确认 `adc` 在 [1000,3000] 内（否则 `valid=0` 输出 0） |
| `cmd` 写了没反应 | 写在了错误的字段/被上一次命令覆盖，或超过范围 | 确认写 `g_ai.cmd`；非法值会 `bad_cmd=1`；等 `cmd` 回 0 再写下一次 |
| `epoch=20` 后写 `cmd=2` 没反应 | 已到 20 轮上限 | 先写 `cmd=1` 重置，再 `cmd=2` 单步 |
| `w/b` 和 PC 表格末位不一致 | TASKING 与 GCC 浮点舍入/优化不同 | 看数量级和趋势是否一致；以板端实测记录差异 |
| 烧录后还是旧 LED 行为/无 AI | 烧了旧产物或分支不对 | 核对 `Debug/FreeRTOS.hex` 时间戳（2026-12-17 15:33）、分支 `study/ai-lab`、commit `6a7896c` |

## 应用场景

- 用调试器直观理解 AI 的“参数更新 vs 前向推理”，为之后理解 Jetson 侧模型推理（权重、Tensor、延迟、内存）打底。
- 作为具身智能项目 Phase 0 的一个低风险热身：不改动电控硬件、只烧独立教学板，建立“训练/推理/泛化”直觉。
- 可扩展：熟悉本实验后，可在同一工程里加第二层/激活函数/反向传播，或在 PC 上对比多层 NN 与线性模型的拟合能力。

### 实践记录

| 日期 | 阶段 | 做了什么 | 现象 | 结论 |
|---|---|---|---|---|
| 2026-12-17 | Phase 0 / AI 概念热身 | 检查 GPT 的 `TC397_AI_Lab.zip` 并在临时目录跑 PC 测试；在外部工程开 `study/ai-lab` 分支（从 master），集成 `AiLab.c/.h` + `Cpu0_Main.c`，补详细中文注释；修复 `.cproject` 的 `_src_capture` 排除项；执行 ADS headless clean build + 链接分析 | 主机 GCC 测试 PASS（`State: 484 bytes`），第 1 轮 `w=5,b=5,预测 8.75°`，第 20 轮 `w≈19.94,b≈10.00,预测≈24.95°`；ADS 编译 `0 errors, 0 warnings`，生成 `FreeRTOS.elf` 3,357,040 B / `FreeRTOS.hex` 62,260 B；链接分析 41 通过 / 1 警告 / 0 失败（警告为共享数据在 DSRAM0，单核可接受） | 教学实验已可烧板；按本指南上板观察调试器变量，实测结果待补 |

## 关联笔记

- [具身智能视觉随动关节：项目索引](Embodied_AI_INDEX.md)
- [训练曲线可视化（HTML）](AI_TC397_AI_Lab_trace_curves.html)
- [TC397 线性神经元 vs DeepSeek-V4.1-Flash-1214 框图对照（HTML）](AI_TC397_AI_Lab_vs_DeepSeek_V41Flash_1214.html)
- [等距 3D 概念架构图：TC397 线性神经元 vs DeepSeek-V4.1-Flash-1214（HTML）](AI_TC397_AI_Lab_3D_Isometric.html)
- [WORKBENCH 工作台](../../../WORKBENCH.md)
- [ARM Cortex-M3/M4 DSP、SIMD 与 FPU 笔记](../../01_Hardware_硬件层/01_Core/02_ARM_Cortex/ARM_M3M4_Core_DSP_SIMD_FPU.md)（浮点、Q 格式、硬件加速器背景）
- [FreeRTOS 总体学习与实践方案](../../02_Middleware_中间件层/02_FreeRTOS/FreeRTOS_00_总体学习与实践方案.md)（任务、栈、Tick）
- [AURIX TC3xx TrapSim 实验矩阵](../../01_Hardware_硬件层/01_Core/01_AURIX_TC3xx/AURIX_TC3xx_Core_TrapSim_00_任务跟踪与实验矩阵.md)（同一外部工程的另一学习分支）

## 待补充问题

1. 上板实测结果：`g_ai_task_status`、epoch=20 时 `w/b/mse/prediction_deg` 与 PC/TASKING 末位差异；任务栈 512 words 的实际 high-water mark。
2. TASKING Debug 构建下 BP1/BP2/BP3 是否都能正常命中；是否被优化。
3. 反向实验（`cmd=5`）板端数值与 PC 对照。
4. 下一步是否扩展：多层神经网络/激活函数/反向传播的 TC397 教学版；或改为对比 Jetson 侧真实模型推理指标。

## 校验记录

- **核对对象**：`AI_TC397_AI_Lab_线性神经元_训练推理实验指南.md`、外部工程 `study/ai-lab` 分支（commit `6a7896c`）。
- **证据来源**：`C:\Users\11064\Downloads\TC397_AI_Lab.zip` 内 `README.md`、`ADS/AiLab.c/.h`、`PC/test_lab.c`；本机 PC GCC 测试输出；ADS/TASKING headless 构建日志与 `aurix-build-analyze` 分析输出。
- **已核实**：PC 测试编译运行 PASS；ADS headless clean build 成功（0 error / 0 warning），ELF/HEX/MAP 同批生成；链接分析 41 通过 / 1 警告 / 0 失败；中文注释加入后重新跑 PC 测试仍 PASS。
- **未核实 / 待实测**：TC397 实板烧录与调试器断点行为、板端浮点末位数值、任务栈实测水位（本指南第 3~8 节上板步骤需按实际调试器界面调整）。
- **独立复核**：未做独立 agent 复核（本节为实验操作指南，内容直接来自已检查源码、PC 测试与自动构建分析）；2026-12-17。

## 标签

`#具身智能` `#TC397` `#AI` `#机器学习` `#线性回归` `#FreeRTOS` `#调试实验` `#应用层`

## Agent 整理记录

- 2026-12-17：检查 `TC397_AI_Lab.zip`；在外部工程创建 `study/ai-lab` 分支并集成 AI Lab，补详细中文注释（`AiLab.c/.h`、`Cpu0_Main.c`），修复 `.cproject` 的 `_src_capture` 排除项；完成 PC GCC 测试、ADS headless 构建与链接产物分析（通过，待上板），并整理本操作指南、向 `Embodied_AI_INDEX.md` 增加实践记录；补充 `g_ai`/`trace` 字段表与单轮训练说明；新增 `AI_TC397_AI_Lab_trace_curves.html` 交互曲线图（HTML 渲染截图检查通过，数据来自 `PC/trace.csv`）；新增 `AI_TC397_AI_Lab_vs_DeepSeek_V41Flash_1214.html` 框图对照（右侧 DeepSeek 架构为公开二手资料汇总并标注 § 待核实）；补充权重/偏置/梯度/学习率含义与前两轮手算说明；新增 `AI_TC397_AI_Lab_3D_Isometric.html` 等距 3D 概念架构图（HTML 渲染截图检查通过）。
