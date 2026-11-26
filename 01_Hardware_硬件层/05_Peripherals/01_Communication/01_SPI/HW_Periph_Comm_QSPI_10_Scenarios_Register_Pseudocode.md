# TC3xx QSPI：10 种 FIFO 补给场景的寄存器级伪代码

> 范围：仅借用截图的「CPU/DMA × 同步/异步 × Single/Batch × 轮询水位/事件」测试矩阵；截图中 PASS、卡死、0/8/F 阈值属于**另一颗芯片**，不是 TC3xx 的结论。本稿基于英飞凌 *AURIX TC3xx User's Manual V2.0.0* 第 37 章 QSPI、第 18 章 DMA。以下是解释硬件原理的伪代码，不是可直接编译的 iLLD 程序。寄存器实例写作 `QSPI0.*`、`DMA.CH[c].*`、`SRC_QSPI0TX`；实际芯片的头文件成员命名、SRC 可用 TOS、DMA 通道号及寄存器写保护需结合所用型号核对。

## 0. 先把「CNT / CNT-IF」翻译为 TC3xx 的语言

| 图片抽象概念 | TC3xx QSPI 可对应什么 | 注意单位与语义 |
|---|---|---|
| `CNT`：FIFO 中尚有几项 | `QSPI0.STATUS.TXFIFOLEVEL`，读值 0～4 | 数的是 **32-bit FIFO entry**，不是字节；BACON 和 DATA 都占一项。 |
| `CNT == 0` 才写 | 软件读水位；只要 `< 4` 即可写一项 | 仅等 0 是刻意退化的测试，容易让连续流断粮。 |
| `CNT-IF`：要补给了 | `QSPI0.STATUS.TXF`（事件记忆位）；使能 `GLOBALCON1.TXEN` 后经 `SRC_QSPI0TX` 形成 CPU 中断或 DMA 请求 | `TXF` **不是**「当前还剩多少空位」，也不是会自动清除的电平条件；其具体发生时机由 `TXFM` 决定。 |
| 清除事件 | 向 `QSPI0.FLAGSCLEAR.TXC` 写 1 | 清粘滞位后才适合用下一次 `TXF` 判定新事件；不能以清旗代替查水位。 |
| FIFO 阈值 | `GLOBALCON1.TXFIFOINT`，编码 `00/01/10/11` 分别代表水位 **1/2/3/4 项** | Batch 在水位**下降到严格小于**阈值时才请求；既不是 0～15，也不是阈值表示空位数。 |

**示例统一为 QSPI0 主机、CS0、16 个 8-bit 帧、CS 在这 16 帧间保持有效**：`tx[0..15]` 是 16 个有效字节，但为避免混淆，把每字节扩展为一项对齐的 `uint32_t txWord[i] = tx[i]`，每次向 `DATAENTRYx` 作一次 **32-bit** 写；RX 每帧向 `RXEXIT` 读一次（接收数据有效位取决于 BACON 的长度与移位方向）。故「16 字节」是 16 次 DATA entry 写，而非往 4 深 FIFO 一次塞入 16 项。若测试对象改成 4 个 32-bit 帧，应相应把 `N` 改为 4、`BACON.DL` 改为 31；不影响补给框架。[QSPI §37.3.5, 37-40；§37.3.6.3, 37-58～61]

## 1. 共同的硬件准备：一个 BACON 管住 16 个短帧

```c
const int N = 16;
uint32_t txWord[16] __attribute__((aligned(8))) = { /* 每项仅低 8 bit 有效 */ };
uint32_t rxWord[16];
volatile int txQueued = 0, rxRead = 0;
volatile bool txDmaDone = false, wireDone = false, failed = false;

// 实际工程还需 CLC 使能、Pin/PC 配置、ECON0 波特率/极性/相位、SSOC 输出等。
QSPI0.GLOBALCON.MS = MASTER_TX_RX;  // 先于第一次写 TXFIFO
QSPI0.GLOBALCON.SI = 0;             // 不向 RXFIFO 注入 STATUS；否则 RX 项数不是 16
QSPI0.GLOBALCON.SRF = 1;            // RXFIFO 满时先停止主机取 TX，避免 RX 溢出
QSPI0.GLOBALCON1.RXFM = SINGLE_MOVE;
QSPI0.GLOBALCON1.RXEN = 1;
SRC_QSPI0RX = { .TOS = CPU0, .SRPN = RX_PRIORITY, .SRE = 1 };

QSPI0.MC.MCOUNT = 16;               // 16 个 DATA 移位输出，不把 BACON 算成数据
QSPI0.MCCON.MCEN = 1;
QSPI0.MCCON.IALC = 1;                // 清旧的“最后一项已发完”旗
// 同步方案可只轮询 MCCON.IALF；异步方案另设：
QSPI0.MCCON.IALEN = async ? 1 : 0;
if (async) SRC_QSPI0U = { .TOS=CPU0, .SRPN=U_PRIORITY, .SRE=1 };

uint32_t bacon = BACON(CS=0, BYTE=0, DL=7, LAST=0, MSB=..., delays=...);
// MC 模式的必要组合：MCCON.MCEN=1 且 BACON.BYTE=0 且 BACON.LAST=0。
// 此组合由 MC.MCOUNT 指定最后一个数据移位后释放 CS；勿用 MIXENTRY。

// RX 在每种 TX 方案中都要有人消费。此处共用 RX CPU 中断；
// 若要测纯同步整机，可把它换成主循环轮询 RXFIFOLEVEL 并读 RXEXIT。
ISR_QSPI0_RX() {
    QSPI0.FLAGSCLEAR.RXC = 1;                  // 清本次 sticky 事件
    if (rxRead < N && QSPI0.STATUS.RXFIFOLEVEL > 0)
        rxWord[rxRead++] = QSPI0.RXEXIT;       // RX Single：一次中断只读一项
    // 若仍非空，本次读操作会产生下一次 RX 请求。
}
ISR_QSPI0_U() {
    if (QSPI0.MCCON.IALF) {
        QSPI0.MCCON.IALC = 1;
        wireDone = true;
    }
}

// 工程中再启用/处理 SRC_QSPI0ERR；监测 STATUS.ERRORFLAGS 的 TXFIFO 溢出、
// RXFIFO 溢出、EXPECT 超时等；所有等候循环有应用层 deadline 与故障回收。
// 先配置 SRC/DMA/ISR，再投入 BACON/DATA，最后请求 GLOBALCON.EN=1。
```

**为什么加 MC？** 普通 Short Continuous 的 `BACON.LAST=0` 意味着还能继续来数据，单靠「TXFIFO 已空」不足以证明这一组事务真的结束。Move Counter 模式指定这 16 次 DATA 为一个边界，`MCCON.IALF` 在最后一个数据块移位完成后置位，CS 随之释放；这与 DMA 仅仅「写进 TXFIFO」完成不同。[QSPI §37.3.5.1.3, 37-48；MC 寄存器 37-96～99]

### 三种时刻，绝不可混作一个 done

| 观测 | 表示 | 不表示 |
|---|---|---|
| `DMA.CH[c].CHCSR.ICH` 且 `TCOUNT == 0` | 预定数据已由 DMA 搬进 QSPI TXFIFO | 最后几位已经在 SCLK 上发完；RX 已取完 |
| `QSPI0.MCCON.IALF` / `MC.CURRENT == 0` | MC 最后一帧移位结束 | CPU 已把 `RXEXIT` 中的数据读完 |
| `rxRead == 16` | 16 个接收 entry 已弹出、存到内存 | TX DMA 和 MC 旗都已清理 |

最终完成条件用三者的合取（无 DMA 时省略 DMA 条件）：`txQueued==16 && wireDone && rxRead==16 && !failed`。`GLOBALCON.SRF=1` 的作用是 RX 满时停下 TX 取数，因此 **RX 中断不工作会拖住 TX 甚至让等待永不结束**。[QSPI §37.4 `GLOBALCON.SRF`, 37-82；`MC`, 37-97]

## 2. CPU 同步 / Single / 轮询 CNT（图片第 1 行）

逐项提交，每写一项都等 FIFO 已空，这是最易观察、吞吐最低的模拟。与图片不同，BACON 也占 entry；为了不在 `BACON` 后刻意空等，先送首字节：

```c
QSPI0.GLOBALCON1.TXEN = 0;         // 只看 LEVEL，不要求 QSPI-TX service request
QSPI0.BACONENTRY = bacon;
while (QSPI0.STATUS.TXFIFOLEVEL >= 4) check_deadline();
QSPI0.DATAENTRY0 = txWord[0]; txQueued = 1;
QSPI0.GLOBALCON.EN = 1;
for (; txQueued < N; ) {
    while (QSPI0.STATUS.TXFIFOLEVEL != 0) { drain_RX_if_no_RX_ISR(); check_deadline(); }
    QSPI0.DATAENTRY0 = txWord[txQueued++];
}
wait_until(QSPI0.MCCON.IALF && rxRead==N);  // 随后清 IALC
```

为什么能工作：FIFO 变成 0 才写，必然有空位；为什么不推荐：MC 连续模式在数据不到时进入 EXPECT 阶段，可能有间隙/超时。实际 Single 是「**每次一项、FIFO 不满便可补**」，不是必须空到 0。[QSPI §37.3.5.1, 37-40；§37.3.6.3, 37-58]

## 3. CPU 同步 / Single / 轮询 CNT-IF（第 2 行）

QSPI 的 Single Move `TXFM=01`：只投一次 BACON 启动补给事件链；每次观测 `STATUS.TXF` 后只写**一个** DATA。

```c
QSPI0.GLOBALCON1.TXFM = SINGLE_MOVE;  // 01；TXFIFOINT 在该模式下无关
QSPI0.GLOBALCON1.TXEN = 0;           // CPU 轮询 STATUS.TXF；无需实际 CPU 中断
QSPI0.FLAGSCLEAR.TXC = 1;            // 丢弃上一次事务遗留的事件
QSPI0.BACONENTRY = bacon;            // 首次写使 FIFO 非满，建立首个 TXF
QSPI0.GLOBALCON.EN = 1;
while (txQueued < N) {
    while (!QSPI0.STATUS.TXF) { drain_RX_if_no_RX_ISR(); check_deadline(); }
    QSPI0.FLAGSCLEAR.TXC = 1;
    if (QSPI0.STATUS.TXFIFOLEVEL < 4)
        QSPI0.DATAENTRY0 = txWord[txQueued++]; // 恰好一项
}
wait_until(QSPI0.MCCON.IALF && rxRead==N);
```

为什么查 `LEVEL`：`TXF` 是事件旗，不是本次访问的空位令牌。为何只写一个：手册明确警告 Single Move 中多次软件写/一次块 DMA 会制造额外请求及假性的 DMA transaction-lost。连续流速率仍需保证比 SCLK 取数快。[QSPI §37.3.6.2～3, 37-56～59]

## 4. CPU 同步 / Batch / 轮询 CNT（第 3 行）

不用阈值中断，仅按 `4 - TXFIFOLEVEL` 算一次能写几项。比如还要发送 16 字节，也绝不能「`CNT=0` 就连续写 16 次」。

```c
QSPI0.GLOBALCON1.TXEN = 0;
QSPI0.BACONENTRY = bacon;
QSPI0.GLOBALCON.EN = 1;
while (txQueued < N) {
    int level = QSPI0.STATUS.TXFIFOLEVEL;
    int credit = 4 - level;                  // 算的是 entry，不是 byte
    if (credit == 0) { drain_RX_if_no_RX_ISR(); check_deadline(); continue; }
    int k = min(credit, N - txQueued);
    for (int i=0; i<k; ++i)
        QSPI0.DATAENTRY0 = txWord[txQueued++];
}
wait_until(QSPI0.MCCON.IALF && rxRead==N);
```

同一个 TXFIFO 此时必须只有 CPU 写。若 DMA 也同时写，快照 `4-level` 已不能保证仍有这么多空位。读到的 level 随硬件消费只会下降，因此**没有并行生产者**时 `credit` 是安全的上界。[QSPI `STATUS` 注释 4, 37-90～92]

## 5. CPU 同步 / Batch / 轮询 CNT-IF（第 4 行）

设实际阈值 `T=2 entry`（`TXFIFOINT=01`），Batch 的事件发生在 `2 → 1`。每次补到 `>2`，不是盲写固定 `16-X` 项。

```c
QSPI0.GLOBALCON1.TXFM = BATCH_MOVE; // 10
QSPI0.GLOBALCON1.TXFIFOINT = 0b01; // T = 2 entry
QSPI0.GLOBALCON1.TXEN = 0;         // 只轮询 TXF
QSPI0.FLAGSCLEAR.TXC = 1;
QSPI0.BACONENTRY = bacon;
QSPI0.DATAENTRY0 = txWord[0];
QSPI0.DATAENTRY0 = txWord[1]; txQueued = 2; // 初始水位 3 > T，建立下降越阈条件
QSPI0.GLOBALCON.EN = 1;
while (txQueued < N) {
    while (!QSPI0.STATUS.TXF) { drain_RX_if_no_RX_ISR(); check_deadline(); }
    QSPI0.FLAGSCLEAR.TXC = 1;
    do {
        int level = QSPI0.STATUS.TXFIFOLEVEL;
        int k = min(4-level, N-txQueued);
        for (int i=0; i<k; ++i) QSPI0.DATAENTRY0 = txWord[txQueued++];
    } while (txQueued < N && QSPI0.STATUS.TXFIFOLEVEL <= 2);
    // 若 txQueued==N，尾批即使不足以重新升过 T，也不再需要下一次 TXF。
}
wait_until(QSPI0.MCCON.IALF && rxRead==N);
```

关键是「**重新武装**」：Batch 只在下降跨过阈值的那一刻触发；慢 ISR/轮询若写完仍 `<=T`，后续很可能再也等不到下一次 TXF。手册特别要求回填到 **高于** 阈值，最好填满。[QSPI §37.3.6.3, 37-60]

## 6. CPU 异步 / Single / TX 中断（第 5 行）

CPU 发起后立即返回；TX 水位事件经 `QSPI0 TX` 服务节点叫醒 ISR。主线程用回调/事件，不忙等。

```c
QSPI0.GLOBALCON1.TXFM = SINGLE_MOVE;
QSPI0.GLOBALCON1.TXEN = 1;
SRC_QSPI0TX = { .TOS=CPU0, .SRPN=TX_PRIORITY, .SRE=1 };
QSPI0.FLAGSCLEAR.TXC = 1;
QSPI0.BACONENTRY = bacon;   // 单次启动；首次请求由此建立
QSPI0.GLOBALCON.EN = 1;
return_to_application();

ISR_QSPI0_TX() {
    QSPI0.FLAGSCLEAR.TXC = 1;
    if (txQueued < N && QSPI0.STATUS.TXFIFOLEVEL < 4)
        QSPI0.DATAENTRY0 = txWord[txQueued++];  // Single：只写一项
    if (txQueued == N) QSPI0.GLOBALCON1.TXEN = 0; // 避免尾部空位继续唤醒 ISR
}
// ISR_QSPI0_RX 收 16 项；ISR_QSPI0_U 处理 IALF；二者都完成才 callback。
```

手册明确「Single 第一次请求需软件先写一项，或软件置 TX 服务请求」，而且 Single 模式下每写一项如 FIFO 仍有余量，可能再次触发请求；ISR 要短、注意负载与 ISR 重入/待处理请求。[QSPI §37.3.6.3, 37-58～59]

## 7. CPU 异步 / Batch / TX 中断（第 6 行）

与第 5 行只有两点改变：改 `TXFM=10, TXFIFOINT=01`，以及 ISR 在一个请求里写到 `level>2` 或填满。

```c
configure_TX(mode=BATCH_MOVE, threshold_code=0b01, TXEN=1);
SRC_QSPI0TX = { .TOS=CPU0, .SRPN=TX_PRIORITY, .SRE=1 };
QSPI0.FLAGSCLEAR.TXC = 1;
QSPI0.BACONENTRY = bacon;
QSPI0.DATAENTRY0 = txWord[0]; QSPI0.DATAENTRY0 = txWord[1]; txQueued=2;
QSPI0.GLOBALCON.EN = 1;
return_to_application();

ISR_QSPI0_TX() {
    QSPI0.FLAGSCLEAR.TXC = 1;
    do {
        int k = min(4-QSPI0.STATUS.TXFIFOLEVEL, N-txQueued);
        for (int i=0; i<k; ++i) QSPI0.DATAENTRY0 = txWord[txQueued++];
    } while (txQueued<N && QSPI0.STATUS.TXFIFOLEVEL <= 2);
}
```

减少 CPU 唤醒次数，代价是单次 ISR 更长；若服务不够快使 RX 满，`SRF=1` 会让发送停住，故要同时服务 RX。[QSPI §37.3.6.3, 37-60]

## 8. DMA 共用设置：不是把 SRC 当作普通 CPU ISR

以下 TX DMA 通道编号 `c` 为示意。真正的硬件链：QSPI 的 TX 事件 → `SRC_QSPI0TX.TOS=DMA`、`SRPN=c` → DMA 通道硬件请求 → DMA 32-bit RAM 读取 → QSPI `DATAENTRY1` 写入。选 `DATAENTRY1` 是因为 8 个 `DATAENTRYx` **功能相同**，而地址偏移 `0x68` 对 8 字节对齐；便于后述两 move block 的对齐约束。各 DATAENTRY **不是 8 个不同 FIFO**。[QSPI §37.3.5, 37-40；寄存器 37-101；DMA §18.3.4.4.4, 18-23]

```c
// 在 DMA 通道空闲/复位状态下配置；先 DMA.CH[c].TSR.RST=1 并等其归零。
DMA.CH[c].SADR = physical_address_of(&txWord[startIndex]);
DMA.CH[c].DADR = physical_address_of(&QSPI0.DATAENTRY1); // 固定目的地址
DMA.CH[c].CHCFGR.CHDW = 0b010; // 32-bit 总线 move；不是 8-bit 总线访问
DMA.CH[c].ADICR.SMF = 0b000;   // 源地址每 move +4
DMA.CH[c].ADICR.INCS = 1;
DMA.CH[c].ADICR.DCBE = 1;
DMA.CH[c].ADICR.CBLD = 2;      // 4-byte circular destination：每 move 写同一 DATAENTRY1
DMA.CH[c].CHCFGR.RROAT = 0;   // 每次 DMA transfer 后重新等待下一次硬件请求
DMA.CH[c].CHCFGR.CHMODE = 0;  // DMA Single *transaction* mode：TREL 走完后自动关硬件请求
DMA.CH[c].CHCFGR.PRSEL = 0;   // 非 daisy chain
DMA.CH[c].ADICR.INTCT = 0b10;// TCOUNT 命中时发 DMA 通道完成请求
DMA.CH[c].ADICR.IRDV = 0;     // TCOUNT==0 时命中
DMA.CH[c].CHCSR.CICH = 1;     // 清上一次通道完成旗
SRC_QSPI0TX = { .TOS=DMA, .SRPN=c, .SRE=1 }; // SRPN 此时是 DMA 通道号
QSPI0.GLOBALCON1.TXEN = 1;
DMA.CH[c].TSR.ECH = 1;        // 允许本次硬件请求
```

**两个 `Single` 不要混淆**：QSPI `TXFM=Single` 指 FIFO 单项补给事件；DMA `CHMODE=Single` 指做完一整笔 `TREL` 后自动关闭硬件请求。前者选 one move/request；后者是避免最后多来一个 TX 请求时 DMA 越过源数组继续写。[DMA §18.3.3.1, 18-7～9]

## 9. DMA 同步 / Single / CPU 轮询 DMA 完成（第 7 行）

```c
QSPI0.GLOBALCON1.TXFM = SINGLE_MOVE;       // 01；TXFIFOINT don't care
configure_dma_common(startIndex=0);
DMA.CH[c].CHCFGR.BLKM = ONE_MOVE_PER_REQUEST;
DMA.CH[c].CHCFGR.TREL = 16;               // 16 次 QSPI TX 请求，各搬一个 32-bit entry
// 源为 txWord[0..15]；先武装 DMA，再投一次 BACON，切忌再用 CPU 填多个 DATA。
QSPI0.FLAGSCLEAR.TXC = 1;
QSPI0.BACONENTRY = bacon;
QSPI0.GLOBALCON.EN = 1;

while (!(DMA.CH[c].CHCSR.ICH && DMA.CH[c].CHCSR.TCOUNT == 0)) check_deadline();
DMA.CH[c].CHCSR.CICH = 1;
while (!QSPI0.MCCON.IALF || rxRead != N) check_deadline();
QSPI0.MCCON.IALC = 1;
```

启动为什么只写 BACON：Single 的首次补给链需要一笔软件 TXFIFO 写；后续每次「只 DMA 一项」使链自维持。如果 DMA 完成后还需要下一组数据，应当重配并重新使能通道，不可假设旧的 `TREL` 会继续供数。[QSPI §37.3.6.3, 37-58～59；DMA §18.3.3.1, 18-8]

## 10. DMA 同步 / Batch / CPU 轮询 DMA 完成（第 8 行）

取 `T=2`、每个硬件请求搬 **2 个 DATA entry**。预装 `BACON + DATA0 + DATA1`，占 3 格，已在阈值之上。后续 14 个 DATA = 7 个两项 block；硬件消费使水位 `3→2→1` 时触发一次，请求的 2 move 把 `1→3`，再次越过阈值，形成下一轮。

```c
QSPI0.GLOBALCON1.TXFM = BATCH_MOVE;       // 10
QSPI0.GLOBALCON1.TXFIFOINT = 0b01;      // 水位 T=2，非 2 字节
configure_dma_common(startIndex=2);
DMA.CH[c].CHCFGR.BLKM = TWO_MOVES_PER_REQUEST;
DMA.CH[c].CHCFGR.TREL = 7;              // 7 个 transfer，每个 2 move：14 个 DATA
// 注意 txWord[2] 和 DATAENTRY1 都选 8 字节对齐地址，供 2-move block 使用。
QSPI0.FLAGSCLEAR.TXC = 1;
QSPI0.BACONENTRY = bacon;
QSPI0.DATAENTRY0 = txWord[0];
QSPI0.DATAENTRY0 = txWord[1];             // 恰好 3 项（BACON 也占一项）
QSPI0.GLOBALCON.EN = 1;

while (!(DMA.CH[c].CHCSR.ICH && DMA.CH[c].CHCSR.TCOUNT == 0)) check_deadline();
DMA.CH[c].CHCSR.CICH = 1;
while (!QSPI0.MCCON.IALF || rxRead != N) check_deadline();
QSPI0.MCCON.IALC = 1;
```

这里的 `BLKM=2` 可安全的前提，是事件时有至少 2 格空位、写入时 FIFO 未被另一生产者填满，并且 DMA 能赶上 SCLK；即便事件后 FIFO 从 1 被继续消费到 0，写 2 格后水位也可能只有 2，**尚未 `>T`**：此时不保证下次 Batch 请求！生产配置必须有速率裕量，或由 CPU 监控 `TXFIFOLEVEL` 并恢复/补给；比起硬套图片中的 `X=0/8/F`，应实际扫描 TC3xx 的 1～4 entry 阈值、DMA 延迟和最短帧时间。若无法保证及时重武装，选 QSPI Single+DMA one move/request。[QSPI §37.3.6.3, 37-60；DMA §18.3.4.4, 18-19～23]

## 11. DMA 异步 / Single / DMA 完成通知 CPU（第 9 行）

硬件接线、DMA 配置、QSPI 启动都与第 9 节相同；唯一改变是 CPU 不 `while` 轮询，配置 DMA 通道完成服务节点 `SRC_DMA_CHc` 到 CPU，ISR 看 `CHCSR.ICH` 并清 `CICH`。

```c
configure_as_section_9();
SRC_DMA_CHc = { .TOS=CPU0, .SRPN=DMA_DONE_PRIORITY, .SRE=1 };
start_single_move_dma_and_return();

ISR_DMA_CHc() {
    if (DMA.CH[c].CHCSR.ICH && DMA.CH[c].CHCSR.TCOUNT==0) {
        DMA.CH[c].CHCSR.CICH = 1;
        txDmaDone = true;                  // 只说明 16 次 RAM→TXFIFO 写已完成
        maybe_callback_if(txDmaDone && wireDone && rxRead==N);
    }
}
// QSPI U ISR 更新 wireDone；QSPI RX ISR 更新 rxRead，最后一个完成者发 callback。
```

TX 请求的 `SRC_QSPI0TX` 指向 **DMA**；DMA 完成的 `SRC_DMA_CHc` 指向 **CPU**。这是两条不同的服务链，不是一个 TX 中断既让 DMA 搬又让 CPU 执行 ISR。[DMA §18.3.4.4.7～8, 18-25～26]

## 12. DMA 异步 / Batch / DMA 完成通知 CPU（第 10 行）

用第 10 节的 Batch/T=2/BLKM=2/TREL=7/前置 3 项；用第 11 节的 DMA 完成 ISR、QSPI IAL ISR、RX ISR 组成异步回调。

```c
configure_as_section_10();
SRC_DMA_CHc = { .TOS=CPU0, .SRPN=DMA_DONE_PRIORITY, .SRE=1 };
prefill_BACON_DATA0_DATA1();
QSPI0.GLOBALCON.EN = 1;
return_to_application();

ISR_DMA_CHc() {  // 与第 11 节相同
    if (DMA.CH[c].CHCSR.ICH && DMA.CH[c].CHCSR.TCOUNT==0) {
        DMA.CH[c].CHCSR.CICH = 1; txDmaDone = true; maybe_callback();
    }
}
ISR_QSPI0_RX() { /* 如第 1 节，读 RXEXIT，rxRead++，清 RXC，maybe_callback() */ }
ISR_QSPI0_U()  { /* 验 MCCON.IALF，清 IALC，wireDone=true，maybe_callback() */ }
```

## 13. 选型和检查清单

| 你的目的 | 建议变体 | 主要风险 |
|---|---|---|
| 初次确认 16 字节收发、寄存器写路径 | CPU 同步 + `TXFIFOLEVEL` | 最直观但 CPU 忙等、容易饿死连续流。 |
| 验证 `TXF` 的发生与清旗 | CPU 同步/异步 + `TXFM=Single` | `STATUS.TXF` 是 sticky event；一次只写一项。 |
| 降低 CPU ISR 频率 | CPU Batch + `TXFIFOINT=2` | ISR 结束前必须补到 `>T`（尾批除外）。 |
| 降 CPU 拷贝负担 | DMA Single + QSPI Single | QSPI 单次事件 = DMA 单 move；DMA 最后一笔和线上的帧末不同时。 |
| 降 DMA 请求频率 | DMA Batch + QSPI Batch | `BLKM`、阈值、预填量、对齐、最坏延迟必须一起设计。 |

通用检查：① BACON 占 TXFIFO entry；② 若 `GLOBALCON.SI=1`，RXFIFO 还会有 STATUS entry，不能再假定 RX 仅 16 项；③ TX FIFO 满时误写会溢出且写入被忽略；RXFIFO 空时误读会欠载且返回全 1；④ 纯轮询 `TXF` 时 `TXEN` 不必开，异步 TX ISR / DMA 必须 `TXEN=1` 且正确配置 `SRC_QSPI0TX`；⑤ DMA 的 `SRC_QSPI0TX.SRPN` 是 DMA channel number，不是 CPU 优先级；⑥ 同一个 TXFIFO 避免 CPU 和 DMA 同时作为未知的生产者；⑦ 检查 `STATUS.ERRORFLAGS`、DMA `TSR.TRL`、`MCCON.IALF` 及 deadline，不能把任何超时直接归咎于 FIFO；⑧ 如需周期性连续任务而不是本例有限 16 帧，DMA `CHMODE`、末尾重装与 RX 缓冲也需重新设计。[QSPI §37.3.5～6；DMA §18.3.3～4]

### 原始依据（手册印刷页码）

- *TC3xx User's Manual Part 2*, QSPI 第 37 章：User Interface **37-40～41**；TXFIFO Single/Batch **37-58～61**；RXFIFO **37-62～64**；`GLOBALCON1` **37-83～86**；`STATUS` **37-90～92**；`FLAGSCLEAR` **37-95**；`DATAENTRYx`/`RXEXIT` **37-100～102**；MC **37-96～99**。
- *TC3xx User's Manual Part 1*, DMA 第 18 章：DMA Request/CHMODE/RROAT **18-7～9**；BLKM/TREL、地址步进与 circular buffer **18-19～23**；通道完成中断 **18-25～26**；`ADICR`、`CHCFGR`、`CHCSR` 寄存器定义见该章后半。

> **实现边界：** `SRC` 名称、服务提供者编码、真实 DMA 通道数量、物理地址映射及芯片勘误由实际 TC3xx 型号和工具链头文件确定；实际操作使用厂商 iLLD 的寄存器 API 并遵守 ENDINIT/模块时钟/复位流程。此处用逻辑字段名强调「读哪个硬件状态、写哪个目的寄存器、何时清旗」及其因果关系。
