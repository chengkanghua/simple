# Linux 性能分析实战手册：工具与 OS 原理对照 · 案例分析 · 故障复现

> 承接《计算机技术发展史与Linux运维根技术学习指南》第 2 层（操作系统原理）。本手册为"对照手册 + 实操篇"合并版：
> **原理层**（第 0—7 章）每个指标对应底层机制；**实战层**（第 8 章）每个典型案例配一套可在虚拟机中亲手复现的实验——**亲手制造故障，看着指标按原理预测的方向变化，机制才算真正掌握。**

---

## 0. 总览：性能分析的三层映射与实验环境

### 0.1 三层映射

```
┌─────────────────────────────────────────────────┐
│ 表象层：慢、卡、超时、丢包、OOM                    │
├─────────────────────────────────────────────────┤
│ 指标层：top / vmstat / iostat / sar / perf / strace │
├─────────────────────────────────────────────────┤
│ 机制层（本手册的核心）：                            │
│   ① 进程调度：CFS、runqueue、上下文切换、优先级      │
│   ② 内存管理：虚拟内存、缺页、页缓存、回收、swap     │
│   ③ 文件系统：VFS、inode、写回（writeback）         │
│   ④ I/O 模型：块层、I/O 调度、五种 I/O 模型         │
│   ⑤ 中断与软中断：硬中断 / softirq / ksoftirqd      │
└─────────────────────────────────────────────────┘
```

**使用本手册的姿势**：遇到异常指标 → 查第 1—7 章的对照表找到机制 → 按"排查命令"栏深入 → 到第 8 章找同类案例的分析与复现实验。

### 0.2 实验环境准备（第 8 章动手复现所需）

| 项目 | 要求 | 说明 |
|------|------|------|
| 虚拟机 | 4 vCPU / 4 GB 内存 / 系统盘 20G + **独立数据盘 5G**（挂载 `/data`） | 实验专用！IO 类实验会写穿磁盘 |
| 系统 | Ubuntu 22.04 / Rocky 9 等（内核 5.x，**cgroup v2**） | `mount | grep cgroup2` 确认 |
| 需 root | 全部实验 | 建议直接用 root 会话 |

```bash
# Ubuntu
apt install -y sysstat stress-ng fio iperf3 socat pv gcc ethtool bcc-tools linux-tools-$(uname -r)
# Rocky/RHEL
dnf install -y sysstat stress-ng fio iperf3 socat pv gcc ethtool bcc-tools perf
systemctl enable --now sysstat          # 开启 sar 10 分钟级采集

# 数据盘（独立磁盘，避免污染系统盘）
mkfs.xfs /dev/vdb && mkdir -p /data && mount /dev/vdb /data
df -h /data                              # 确认挂载成功
```

### 0.3 通用约定

- **观察窗口**：每个实验开 2—3 个终端（或用 tmux 分屏）：终端 A 跑故障负载，终端 B 跑观察命令，终端 C 做现场抓取。
- **输出均为典型化示例**：绝对数值随硬件浮动，**看的是形态与方向**（谁高谁低、何时抖动），不是精确数字。
- **实验后必做**：`pkill stress-ng; pkill fio; pkill iperf3` 清场，再进入下一实验，避免负载叠加污染观察。

---

## 1. 进程管理与调度（对应机制：CFS 调度器、runqueue、上下文切换）

### 1.1 机制速览

- **CFS（完全公平调度器）**：每个可运行进程挂在其 CPU 的红黑树上，按 `vruntime`（虚拟运行时间）排序，总是调度 `vruntime` 最小者。权重由 `nice` 值（-20 ~ +19）决定，每 `sched_period` 保证各进程按权重分享 CPU。
- **runqueue**：每个 CPU 一个运行队列。**load average 本质是"运行队列长度 + 不可中断睡眠（D 状态）任务数"的指数移动平均**（1/5/15 分钟，衰减系数约 e^-1）。这就是为什么 D 状态（通常在等 IO）也会推高 load——内核把"等磁盘"和"等 CPU"都视为"这个任务没跑完"。
- **上下文切换**：
  - **主动切换（voluntary）**：进程调用 `read`/`sleep`/`wait` 等阻塞后让出 CPU；
  - **被动切换（non-voluntary）**：时间片耗尽或更高优先级进程抢占（`__schedule` → `context_switch`，含寄存器/内核栈切换、必要时切换地址空间 `switch_mm`）。
- **进程状态**：`R`（运行/就绪）、`S`（可中断睡眠，等事件）、`D`（不可中断睡眠，通常在等磁盘/网络 IO 完成）、`Z`（僵尸，已退出未被父进程 `wait` 回收）、`T`（停止）。

### 1.2 指标对照表

| 指标 | 出处（示例） | 底层机制 | 异常特征 → 推断 |
|------|-------------|----------|----------------|
| `load average: 4.2, 3.8, 3.5` | top 第一行 | runqueue 长度 + D 状态任务的 1/5/15 分钟 EMA | load 高但 CPU 空闲 → 大量 D 状态（查 IO）；load 稳定高于核数 → CPU 饱和或 IO 饱和 |
| `%Cpu(s): 75.0 us` | top | 用户态时间：进程在用户空间执行（不含系统调用） | us 高 → 应用计算密集，用 perf on-CPU 定位热点函数 |
| `sy`（system） | top | 内核态时间：系统调用、缺页处理、锁、软中断的内核路径 | sy 高 → 系统调用风暴 / 缺页风暴 / 锁竞争，用 `perf record -g` + strace 定位 |
| `id`（idle） | top | CPU 空闲且 runqueue 为空 | id 持续 ~0 → 饱和；注意单核饱和看 `P` 键按核排序 |
| `wa`（iowait） | top | CPU 空闲**且**存在至少一个任务在等 IO（D 状态）——本质是"空闲的另一种记账"，不是 CPU 被谁占用 | wa 高 → IO 慢或 IO 量大；但 wa 低不代表 IO 没问题（多核摊薄） |
| `si`（softirq） | top | 软中断时间：网络收包（NET_RX）、时钟、tasklet 等在 `ksoftirqd` 或中断返回路径执行 | si 高 → 网卡流量大或软中断绑核不均（查 `/proc/interrupts`、RPS 配置） |
| `st`（steal） | top | 虚拟机被宿主/hypervisor 偷走的时间片（KVM/公有云） | st 高 → 宿主超售，应用没病，找云厂商或迁虚机 |
| `r` 列 | vmstat | 当前（含等待 CPU 的）**可运行任务数** | r 持续 > CPU 核数 → CPU 饱和（比 load 更实时） |
| `cs`（context switch） | vmstat | 每秒上下文切换总次数（voluntary + non-voluntary） | cs 十万级以上 + sy 高 → 线程过多或锁竞争（查 pidstat -w） |
| `in`（interrupt） | vmstat | 每秒硬中断次数 | in 骤增 + si 高 → 网卡小包风暴或设备故障 |
| `NI`（nice） | top | CFS 权重：nice 每差 1，CPU 份额约差 1.25 倍 | 用 `renice` 给离线任务让路，比 taskset 更"讲道理" |
| `S` 状态列 | top / ps | 任务状态机（见 1.1） | 大量 `D` → `cat /proc/<pid>/stack` 看卡在哪个内核函数；大量 `Z` → 父进程没 wait |
| `TIME+` | top | 累计 CPU 时间（用户+内核） | 进程吃 CPU 的最直接证据 |
| `PID/PPID/THR` | top -H | 线程即任务（task），内核调度的单位是 task 不是进程 | `top -H -p <pid>` 看"进程"内部哪个线程吃 CPU |
| `cswch/s` `nvcswch/s` | pidstat -w | 主动 / 被动切换分列 | nvcswch 高 → 抢夺激烈（就绪任务多）；cswch 极高 → 频繁阻塞唤醒（锁、超时轮询） |
| `sched:sched_switch` | perf trace | 调度器切换事件的现场 | `perf sched record` + `perf sched latency` 直接量化每个任务的调度延迟 |

### 1.3 排查命令速查

```bash
vmstat 1                    # r/cs/in 三个数是调度层总览
pidstat -w 1                # 每个进程的主动/被动切换率，锁定"切换大户"
top -H -p <pid>             # 进程内线程级 CPU 归因
perf sched record -p <pid>; perf sched latency   # 调度延迟直方图
cat /proc/<pid>/status | grep ctxt    # 自愿/非自愿切换累计值
ps -eo state,pid,wchan:32 | grep ^D  # D 状态进程及其卡住的内核函数（wchan）
```

---

## 2. 内存管理（对应机制：虚拟内存、缺页、页缓存、回收、OOM）

### 2.1 机制速览

- **虚拟内存四件套**：`VIRT`（虚拟地址空间总大小）、`RES`（常驻物理内存）、`SHR`（共享页，如 libc、页缓存映射）、`SWAP`（换出部分）。
- **缺页中断（page fault）**：CPU 访问的虚拟页不在页表有效项中 → 触发异常 → 内核 `do_page_fault` 处理：
  - **次缺页（minor）**：页在 page cache 中，只需建立映射（PTE 填充），代价小；
  - **主缺页（major）**：页不在内存，需从磁盘读入（如换出的匿名页、未读过的文件页），代价大，体现为 IO。
- **页缓存（page cache）**：读文件走缓存（这就是 `free` 里 `buff/cache` 的主体）；写文件默认走 **write-back**：`write()` 只把页标记脏并拷入缓存即返回，`dirty ratio` 阈值触发 `pdflush/kworker` 后台写回。
- **内存回收与 watermark**：每 zone 有 min/low/high 水位；低于 low 时唤醒 `kswapd` 后台回收；分配路径低于 min 时触发**直接回收（direct reclaim）**——进程自己停下来同步回收内存，表现为卡顿；匿名页回收 = 换出到 swap。
- **OOM killer**：`__alloc_pages` 在回收失败后按 `oom_score`（≈内存占用）挑牺牲者，`kill -9` 之并记录 `dmesg`。

### 2.1.1 虚拟内存四件套详解

#### 1. VIRT — Virtual Memory Size（虚拟内存大小）

进程**虚拟地址空间总大小**，包括所有映射的区域：代码段、数据段、堆、栈、mmap 映射、共享库等。

- 不是实际占用的物理内存，只是"进程认为自己拥有的地址空间"
- 一个进程 VIRT 可以几十 GB 但实际物理内存只占几 MB
- `top` / `htop` 中的 `VIRT` 列

#### 2. RES — Resident Set Size（常驻集大小）

进程**实际驻留在物理内存（RAM）中的页总量**，是真正占用的物理内存。

- 包含进程独占的匿名页（堆、栈）和映射的文件页（代码、数据）
- 不包含被换出到 swap 的部分
- 不包含尚未被访问的虚拟页（还没分配物理页的）
- 这是你最该关注的指标——"这个进程实际吃了多少内存"

#### 3. SHR — Shared Memory（共享内存）

RES 中**与其他进程共享的页**部分，比如：

- `libc.so` 的代码段被多个进程映射，物理上只有一份
- `mmap` 共享文件页
- IPC 共享内存段（`shmget`）
- SHR 是 RES 的子集，不是额外加的

#### 4. SWAP — Swapped Out（换出部分）

进程虚拟内存中**被换出到 swap 分区/swap file 的页总量**。

- 操作系统内存紧张时，把不活跃的匿名页写到磁盘 swap 区
- 进程再访问这些页时会触发主缺页，从磁盘读回
- SWAP 高意味着内存压力严重，性能下降

### 2.1.2 缺页中断详解

#### Page Fault — 缺页中断 / 缺页异常

CPU 访问一个虚拟地址时，硬件查页表（Page Table），发现对应的 PTE（Page Table Entry，页表项）无效（不存在、或权限不对），触发一个 **CPU 异常**，陷入内核态，由内核的 `do_page_fault` 处理。

#### Minor Page Fault — 次缺页（软缺页）

要访问的页**已经在物理内存中**（通常在 page cache 里），只是当前进程的页表还没建立映射。

处理过程：内核找到已有的物理页帧（page frame），在页表里填入 PTE 指向它，建立映射，进程继续运行。

代价：极小，只是填一个 PTE，没有磁盘 I/O。

典型场景：
- 多个进程共享 `libc`，第一个加载时读入 page cache，后续进程访问触发次缺页，直接映射到已有的物理页
- 进程首次访问已 mmap 但未实际映射的文件页

#### Major Page Fault — 主缺页（硬缺页）

要访问的页**不在物理内存中**，必须从磁盘读取。

处理过程：内核分配一个新物理页帧 → 发起磁盘 I/O 把数据读入 → 填入 PTE → 进程恢复执行。

代价：大，涉及磁盘 I/O，延迟高（微秒到毫秒级 vs 次缺页的纳秒级）。

典型场景：
- 访问被 swap 出去的匿名页（换回 RAM）
- 首次读取一个从未加载到 page cache 的文件页
- 内存紧张导致大量页被回收后的重新访问

#### 相关英文术语汇总

| 英文 | 全称 | 中文 |
|---|---|---|
| VIRT | Virtual Memory Size | 虚拟内存大小 |
| RES | Resident Set Size | 常驻集大小 |
| SHR | Shared Memory | 共享内存 |
| SWAP | Swapped Out | 换出内存 |
| Page Fault | — | 缺页中断 / 缺页异常 |
| Minor Page Fault | Minor Page Fault | 次缺页 / 软缺页 |
| Major Page Fault | Major Page Fault | 主缺页 / 硬缺页 |
| PTE | Page Table Entry | 页表项 |
| Page Cache | — | 页缓存 |
| Page Frame | — | 物理页帧 |
| do_page_fault | — | 内核缺页处理函数 |
| Anonymous Page | — | 匿名页（无关联文件，如堆/栈） |
| File-backed Page | — | 文件页（关联文件的缓存页） |

### 2.2 指标对照表

| 指标 | 出处（示例） | 底层机制 | 异常特征 → 推断 |
|------|-------------|----------|----------------|
| `KiB Mem: free / used` | free / top | 物理内存总账 | **free 低是正常的**，空闲内存被 page cache 占用，"available" 才是真信号 |
| `buff/cache` | free / top | 页缓存 + 块设备缓冲（现代内核统一在 page cache） | 越大越好（缓存命中免费）；`echo 3 > /proc/sys/vm/drop_caches` 仅用于测试，不能"优化" |
| `avail Mem` | free / top | 扣除不可回收部分后，估计能供新分配用的量 | available 持续走低 → 回收压力大，看 si/so |
| `VIRT` | top | 进程虚拟地址空间（含 mmap 的文件、库、堆、未触碰的保留区） | VIRT 大不是问题；Java 堆预留尤其虚高 |
| `RES` | top | 真实占用的物理页 | 内存泄漏排查主盯 RES 单调增长；RSS 由内核统计（`task->rss_stat`），非精确实时 |
| `SHR` | top | 共享页：文件映射（libc 等）+ `MAP_SHARED` 匿名页 | 进程间共享库越多，重复计算误差越大 |
| `si` / `so` | vmstat | 每秒从 swap 换入 / 换出的内存量（KB） | **so 持续 > 0 且伴随卡顿 → 内存不足已发生**；si 高 = 正在为过去的换出买单 |
| `bi` / `bo` | vmstat | 每秒读入 / 写出块设备的块数（KB） | bi 高 + majflt 高 = 主缺页风暴；bo 高 = 脏页集中写回（见第 4 章） |
| `pswpin/s` `pswpout/s` | sar -W | 与 vmstat si/so 同源（`/proc/vmstat` 的 pswpin/pswpout） | 定位"什么时候开始换页"的回放手段 |
| `frmpg/s` `bufpg/s` `campg/s` | sar -B | 每秒释放的页 / 缓冲页 / 缓存页变化 | campg 骤降 = 缓存被回收（内存压力或 drop_caches） |
| `majflt/s` | sar -B | 每秒主缺页次数 | majflt/s 持续 > 0 且无冷启动理由 → 内存被换出或 working set 超过物理内存 |
| `%vmeff` | sar -B | 每次扫描 reclaim 成功的比率 | < 30% 说明"扫了很多页却回收不到"——回收失效，内存已到极限 |
| `kbcommit` `%commit` | sar -r | 已承诺分配（含 swap）的内存 / 占比 | commit > 100% 说明 overcommit 生效，OOM 风险前置指标 |
| `pgscan` `pgsteal` | /proc/vmstat | 直接回收/后台回收扫描与回收的页数 | `pgsteal_kswapd` 正常；`pgscan_direct` 增长 = 直接回收发生 = 卡顿来源 |
| OOM 日志 | dmesg / journalctl | `oom-kill:constraint=CONSTRAINT_MEMCG` 说明是**容器/cgroup 级 OOM**；`=NONE` 是系统级 | 先看 kill 的是谁、为何是它（oom_score），再看是真实内存不足还是 limit 配小了 |

### 2.3 排查命令速查

```bash
free -m; vmstat 1 5                    # si/so + bi/bo 总览
sar -B -r -W 1                         # 缺页/回收/换页三个维度同时看
cat /proc/<pid>/smaps_rollup           # 单进程 RSS 构成（匿名/文件映射/swap）最准确
pmap -x <pid> | sort -k3 -n | tail     # 哪段映射吃掉了 RSS
ps -eo pid,comm,rss --sort=-rss | head # RSS 排行
grep -E 'pgscan|pgsteal|pswp' /proc/vmstat
smem -t -k                             # 按 PSS 计算真实占用（去掉共享页重复计数）
dmesg -T | grep -i -E 'oom|killed process'   # OOM 现场回放
```

> **关键辨析**：`RSS` 是"我名下有多少页"，`PSS` 是"我独占的页 + 共享页按人数分摊"。评估一组同构进程（如 N 个 PHP-FPM）总占用，必须用 PSS。

---

## 3. 文件系统与写回机制（对应机制：VFS、inode、脏页写回、日志）

### 3.1 机制速览

- **VFS 抽象层**：`open/read/write/close` 经过系统调用进入 VFS，按 `file → dentry（路径缓存）→ inode（文件元数据）→ address_space（文件页缓存）` 四级对象操作，再分发给具体文件系统（ext4/xfs）。
- **写路径（write-back）**：`write()` → 数据拷入 page cache、页置脏 →（达到 `vm.dirty_ratio` 或 `dirty_writeback_centisecs` 定时）→ `kworker` 线程将脏页下刷块层。**write 返回成功 ≠ 落盘**；`fsync` 才保证。
- **inode 与目录项**：`df` 报的是文件系统块统计，`du` 报的是遍历 inode 累计大小——**删除了文件但 df 不降**，几乎总是"文件被删但仍被某进程打开（fd 未关）"，inode 因引用计数不为 0 无法真正释放。
- **日志（journal）**：ext4/xfs 先写日志再写数据位，掉电后靠日志回放恢复一致性——fsck/修复期间的大 IO 也会体现在 iostat 上。

### 3.2 指标对照表

| 指标 | 出处（示例） | 底层机制 | 异常特征 → 推断 |
|------|-------------|----------|----------------|
| `df -h` vs `du -sh` 差异 | df/du | inode 引用计数 vs 实际遍历 | df 满、du 不满 → 被删文件仍被进程持有：`lsof +L1` 找到并重启/重定向该 fd |
| `Idelete`（已删未释放） | lsof +L1 | 同上 | 大量 mysql-bin/log 被删后 mysqld 仍持有时最典型 |
| Inode 用量 `df -i` | df | 文件系统 inode 表余量 | 空间没满但"无法创建文件" → 小文件耗尽 inode |
| `%vmeff`、脏页量 | sar -B / /proc/vmstat | 脏页写回参数（dirty_ratio/dirty_background_ratio） | 脏页量周期性尖峰 → 写回风暴：`iostat` 的 w_await 与其同步抖动 |
| `tsk-lst` 等异常 | dmesg | 文件系统内部错误（EXT4-fs error、XFS metadata corruption） | 立即只读重挂载保全现场，`xfs_repair`/`fsck` 处理 |

### 3.3 排查命令速查

```bash
df -h; df -i                          # 空间与 inode 双检查
lsof +L1                              # 已删除但仍占空间的文件
cat /proc/meminfo | grep -E 'Dirty|Writeback'    # 当前脏页水位
sysctl vm.dirty_ratio vm.dirty_background_ratio  # 写回阈值
sar -d 1                              # 设备级读写回放
iostat -x 1                           # 见第 4 章
```

---

## 4. 磁盘 I/O 与块层（对应机制：块层队列、I/O 合并、I/O 调度器、设备利用率）

### 4.1 机制速览

- **I/O 旅程**：`write()` 置脏页 → 写回线程构造 bio → 块层（blk-mq）经**I/O 调度器**（NVMe 多为 none，SATA/SAS 为 mq-deadline/bfq）做排序与**合并（merge）**——相邻块合成大请求 → 设备驱动 → 硬盘。
- **等待时间构成**：`await`（一次 I/O 从进入块层到完成的全部时间）= 队列等待 + 设备服务时间。**util 高但 await 正常，说明设备只是忙而不是病**；await 随队列深度（aqu-sz）线性恶化才是拥塞信号。
- **随机 vs 顺序**：机械盘寻道成本主导（随机 4K 与顺序 1M 差百倍），SSD 无寻道但仍有并行度上限；`rrqm/s`、`wrqm/s` 体现合并收益。

### 4.2 指标对照表（iostat -x 1 / sar -d）

| 指标 | 含义 | 底层机制 | 异常特征 → 推断 |
|------|------|----------|----------------|
| `r/s` `w/s` | 每秒完成读/写**请求数**（IOPS） | 块层下发的 request 数 | 数值由负载模式决定，单独看无意义 |
| `rkB/s` `wkB/s` | 每秒读/写数据量（吞吐） | IOPS × 平均请求大小 | IOPS 高但 kB/s 低 → 小随机 IO（索引查询、日志刷盘）；反之大顺序 IO（备份、全表扫） |
| `rrqm/s` `wrqm/s` | 每秒**合并**进相邻请求的 I/O 数 | 块层的 merge 阶段 | 合并率高 → 顺序性好；为 0 → 纯随机 |
| `r_await` `w_await` | 读/写平均耗时（毫秒），含排队 | 队列等待 + 设备服务时间 | 机械盘 > 20ms、SSD > 5ms 持续 → 设备慢或队列拥塞 |
| `aqu-sz`（原 avgqu-sz） | 平均队列深度 | 块层 dispatch/设备队列长度 | aqu-sz 大 + await 大 → 真拥塞；aqu-sz 大但 await 小 → 并行设备（RAID/NVMe）正常打满 |
| `rareq-sz` `wareq-sz` | 平均单请求大小（KB） | = 吞吐 / IOPS | 判断负载模式（随机小 vs 顺序大）的核心指标 |
| `%util` | 设备处理 I/O 的时间占比 | 采样期内设备非空闲比率 | **单队列机械盘上是饱和度；多队列 SSD 上"并行打满"也会到 100%，此时并非坏事**——务必结合 await 判断 |
| `dact/s` `dzak/s`（sar -d） | 丢弃/归零 I/O | 薄置备/SSD TRIM | 云盘上 dact 高可能是后端在做块回收 |

### 4.3 排查命令速查

```bash
iostat -x 1 5                          # 主力：延迟、队列、合并、模式全有
sar -d -p 1                            # 历史回放（sar 保留每天文件于 /var/log/sa/）
pidstat -d 1                           # 归因到进程：哪个进程在读/写
iotop -o -P                            # 交互式看实时 I/O 大户（需 root）
biolatency (bcc)                       # 块层延迟直方图，比平均值更能暴露长尾
cat /sys/block/<dev>/queue/scheduler   # 当前 I/O 调度器
blktrace / blkparse                    # 单个 I/O 全旅程时序（终极武器）
```

---

## 5. CPU 热点归因与 perf（对应机制：perf 事件、火焰图、on/off-CPU 分析）

### 5.1 perf 的原理定位

perf 基于**性能计数器（PMU）**采样：周期性让 CPU 抛出中断，记录中断时刻的指令指针（RIP）与调用栈。**采样即统计抽样**——样本数最多的调用路径，就是消耗 CPU 最多的路径（`perf record -F 99`：每秒 99 个样本，累计 30 秒后各函数样本占比即 CPU 占比估计）。

### 5.2 关键子命令对照

| 命令 | 输出 | 对应机制 | 用途 |
|------|------|----------|------|
| `perf stat -p <pid>` | task-clock、context-switches、page-faults、cycles、IPC | 汇总硬件计数器与软件事件 | 一眼看全局：IPC<0.5 说明访存瓶颈；context-switches 异常高进入第 1 章流程 |
| `perf top` | 实时函数热点 | PMU 采样 | 不落盘的 live 版，快速确认热点函数 |
| `perf record -F 99 -g -- <cmd>` | perf.data | 频率采样 + 栈回溯（fp/dwarf） | on-CPU 分析主命令；`-g` 让"热点"可归因到调用链 |
| `perf report` | 热点排序 + 调用树 | 解析 perf.data | 加 `--no-children` 看自耗时（self），默认含子函数（children） |
| `火焰图`（perf script \| stackcollapse \| flamegraph.pl） | 火焰图 | 同上，可视化 | 宽度=CPU 占比；平台越宽越可疑 |
| `perf record -e sched:sched_switch` / `perf sched` | 调度事件 | 调度器 tracepoint | 分析调度延迟：谁在等 CPU |
| off-CPU 分析 | `perf record -e sched:sched_stat_sleep -g` 或 eBPF `offcputime` | 睡眠时长归因 | **CPU 不忙但请求慢**时的钥匙——瓶颈不在 CPU 上而在等待链上 |

### 5.3 典型判定经验

- `IPC < 0.5` 且 cache-misses 高 → 内存带宽/缓存不友好（数据结构跳跃访问、伪共享）。
- `perf report` 里 `__memcpy`/`__memmove` 居首 → 大量数据拷贝（考虑零拷贝、sendfile）。
- `native_queued_spin_lock_slowpath` 居首 → 内核态锁竞争（多见多线程频繁 open/网络 syscalls）。
- `__d_lookup`/`shrink_dcache` 居首 → 海量小文件的目录项缓存压力。

---

## 6. 系统调用追踪与 strace（对应机制：系统调用入口、ptrace、五类 I/O 模型）

### 6.1 机制速览

- **strace 基于 ptrace**：内核在每次系统调用入口/出口暂停目标进程并通知 strace，**因此 strace 有可观开销（调用频繁时可使进程慢数倍到数十倍）**——只用于诊断，不用于生产常驻。
- **五种 I/O 模型**在 strace 输出上的"指纹"：
  1. 阻塞 I/O：`recvfrom(... <unfinished ...>` 挂起直到 `res=...`——停在调用里；
  2. 非阻塞 I/O：`recvfrom(...) = -1 EAGAIN (Resource temporarily unavailable)` 轮询指纹；
  3. I/O 多路复用：`epoll_wait(..., [{EPOLLIN, ...}], ...) = 1` + 紧跟的 read——Nginx/Redis 的标准模式；
  4. 信号驱动：`rt_sigaction(SIGIO)` + 处理函数内 read；
  5. 异步 I/O：`io_setup/io_submit/io_getevents`（libaio/io_uring 的系统调用族）。
- **常用选项**：`-c`（按 syscall 汇总计数/耗时）、`-T`（单次调用耗时）、`-e trace=%desc,%file,%network`（按类过滤）、`-f`（跟子进程）、`-yy`（fd 解码为文件/socket 对端）。

### 6.2 指标与输出对照

| strace 输出 | 底层机制 | 推断 |
|-------------|----------|------|
| `read(3, ...) = -1 EAGAIN` | 非阻塞 fd 轮询 | 配合 `strace -c` 看 calls/s——百万级 EAGAIN = 空转轮询（应改 epoll） |
| `epoll_wait(4, ...) = 0`（超时返回 0） | 多路复用等待 | 正常空闲；返回值持续大且伴随 read → 高并发活跃 |
| `read(3<socket...>) = 8` 后大段停顿 | **off-CPU 时间**（等对端数据） | 慢不在本机——去查网络/下游 |
| `openat(...) = -1 ENOENT` | 路径解析失败（VFS dentry 查找失败） | 配置/依赖缺失；百万次重复 open 同一失败路径 = 配置错误放大 |
| `futex(..., FUTEX_WAIT, ...)` | pthread 锁内核等待（内存自旋失败后退到内核） | `-c` 里 futex 调用占比高 + cswch 高 → 锁竞争 |
| `nanosleep` 高频 | 定时轮询实现 | 每 ms 一次 nanosleep 的"伪异步"实现，切上下文烧 CPU |
| `strace -c` 的 `total time` 最高的调用 | 该调用占用的墙上时间 | **注意区分两种慢**：单次耗时长（等 IO/锁）vs 次数极多（调用风暴）——处理方式完全不同 |
| `restart_syscall` | 信号打断阻塞调用后的续体 | 频繁出现 → 该进程被高频信号打扰（用 `strace -e trace=signal` 确认信号源） |

### 6.3 排查命令速查

```bash
strace -c -f -p <pid>                  # 先拿 syscall 汇总账单（30s 即可）
strace -T -e trace=read,write,fsync -p <pid> 2>&1 | sort -t'<' -k2 -n | tail
                                       # 找单次最慢的调用
strace -e trace=%file -f -p <pid>      # 只看文件路径相关
ltrace -p <pid>                        # 库函数层（比 strace 更上层）
cat /proc/<pid>/syscall                # 不 attach 查看"此刻正卡在哪个系统调用+参数"
```

> **生产环境警示**：strace ptrace 机制在高 QPS 进程上会显著放大延迟；优先用 `perf trace`（基于 tracepoint，开销低一个量级）或 `/proc/<pid>/syscall` 抓现场。

---

## 7. sar 全景：从"当下"到"历史回放"

sar 的价值在于**系统性采集（sysstat 每 10 分钟）+ 历史回放（/var/log/sa/saXX）**——故障已过、现场不在时的唯一线索。关键子命令与机制章节的映射：

| 子命令 | 指标族 | 对应章节 |
|--------|--------|----------|
| `sar -q` | runq-sz、plist-sz、load | 第 1 章 调度 |
| `sar -w` | cswch/s、proc/s | 第 1 章 调度 |
| `sar -r` `-R` | 内存、页释放 | 第 2 章 内存 |
| `sar -B` `-W` | 缺页、换页 | 第 2 章 内存 |
| `sar -b` `-d` | IOPS、块设备 | 第 4 章 IO |
| `sar -n DEV` | 网卡收发（rxkB/s、txkB/s、%ifutil） | 第 0 章总览/网络 |
| `sar -u ALL` | 含 %guest/%steal 的完整 CPU 账目 | 第 1 章 |

排查历史故障的标准动作：`sar -A -f /var/log/sa/sa15 | less`，先定位异常时刻，再按本手册各章逐项归因。

---

## 8. 八大典型案例：分析与动手复现

每个案例采用统一结构：**故障案例**（现象 → 假设与验证 → 数据解读 → 根因 → 修复与机制复盘）+ **动手复现**（原理 → 复现步骤 → 逐工具预期观察 → 机制验证点 → 清理）。所有命令输出均为典型化示例（数值经过简化），但推理链条与生产环境一致；复现实验请使用第 0.2 节准备好的专用虚拟机。

### 8.1 案例 1：load 飙高但 CPU 大量空闲（D 状态 / IO 饱和）

#### 8.1.1 故障案例

**现象**：业务接口大量超时，`top` 显示 `load average: 32.5`（机器 8 核），但 `%Cpu(s): 3.0 us, 5.0 sy, 40.0 id, 50.0 wa`。

**假设与验证**：load 高 + wa 高 + id 也不低 → CPU 不是瓶颈，任务都堵在 D 状态。验证 D 状态与卡点：

```bash
ps -eo state,pid,wchan:32,comm | awk '$1=="D"'
#  D   12345 __wait_on_page_bit    mysqld
#  D   12346 submit_bio_wait       java
iostat -x 1
#  Device  r/s   w/s   w_await  aqu-sz  %util
#  sdb       0  8200    180.00   24.50  100.00
```

**数据解读**：
- 大量进程 wchan 停在 `__wait_on_page_bit`（等脏页/页回写）与 `submit_bio_wait`——都是等块设备 I/O 完成；
- iostat：w_await 180ms（机械盘病态）、aqu-sz 24.5（排队严重）、%util 100%。**结论：磁盘写入饱和，load 被 D 状态任务推高**（参见第 1.2 节：load = runqueue + D 状态）。

**根因**：日志级别误开为 DEBUG，日志写入量超盘能力；且该盘同时承载 MySQL 数据文件。

**修复**：恢复日志级别，MySQL 迁移到独立 SSD 卷。

**机制复盘**：wa 的记账本质是"CPU 空闲但有任务在等 I/O"；load average 把 D 状态计入分子——所以 **load 高 ≠ CPU 瓶颈**，必须配合 wa 和 D 状态判断。

#### 8.1.2 动手复现

**原理**：用 systemd-run 的 cgroup IO 限速把数据盘压成"慢盘"，再用 fio 大深度写入制造排队 → 大量任务陷入 D 状态 → load 被 D 状态推高而 CPU 空闲。

```bash
# 终端 A：限速 1MB/s 写（人为制造慢盘）+ fio 4 任务 × iodepth 16 顺序写
systemd-run --scope -p IOWriteBandwidthMax=/data 1M -- \
  fio --name=slowio --directory=/data --filename=f1.bin \
      --rw=write --bs=64k --direct=1 --iodepth=16 --numjobs=4 \
      --runtime=300 --time_based --group_reporting
```

> 若你的 systemd 版本不支持按路径限速，改为：`fio ... --rate=1m`（fio 自限速，效果相同但排队发生在应用层，D 状态可见性稍弱）。

**逐工具预期观察**：

**top**（终端 B）——load 飙升但 us 低、wa 高：

```bash
top -d 2
# top - 10:00:01 up ...,  4 users,  load average: 33.8, 12.1, 4.2   ← 4 核机器 load 33
# %Cpu(s):  2.1 us,  4.5 sy,  0.0 ni, 43.2 id, 50.1 wa,  0.0 hi,  0.1 si  ← id 和 wa 并存
```

**vmstat**——关键是 `b` 列（blocked，D 状态任务数）远大于 `r`：

```bash
vmstat 2
# procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
#  r  b   swpd   free   buff  cache     si   so    bi    bo   in   cs us sy id wa
#  0 60      0 298000 123400 1200000      0    0     4  2048  520  890  2  4 43 51
#   ↑  ↑
#   │  └── 60 个任务阻塞在 IO（D 状态）——load 的真正来源
#   └────── r=0：没人等 CPU，CPU 并不忙
```

**ps 抓 D 状态与内核卡点**：

```bash
ps -eo state,pid,wchan:30,comm | awk '$1=="D"' | head
# D  18342  io_schedule              fio
# D  18343  io_schedule              fio
# D  18350  bit_wait_io              kworker/...
```

**iostat**——排队深度大、await 病态、util 打满：

```bash
iostat -x 2 /dev/vdb
# Device  r/s  w/s   wkB/s  wrqm/s w_await aqu-sz wareq-sz %util
# vdb     0.0  16.0  1024.0   0.0   3800.0   60.2    64.0  100.00
#                                ↑ 限速 1MB/s → 每请求排队近 4 秒
```

**机制验证点**：

1. load average 数值 ≈ `b` 列（D 状态）+ `r` 列 —— 验证第 1.2 节"load 含 D 状态"；
2. `wa` 与 `id` 同时存在 —— 验证 iowait 是"空闲的另一种记账"；
3. `w_await` ≈ 队列深度 ÷ 实际 IOPS × 请求延迟，手动代入数字可互相印证 —— 验证第 4.1 节 await 构成。

**清理**：

```bash
pkill fio; rm /data/f1.bin
```

### 8.2 案例 2：cs 十万级 + sy 高（锁竞争导致上下文切换风暴）

#### 8.2.1 故障案例

**现象**：Java 服务吞吐量上不去，CPU 已打满。`vmstat 1`：

```bash
#  r   cs      in    us  sy  id
#  8   142000  98000  55  40   5
pidstat -w 1 | sort -k4 -n | head -3
#  pid      cswch/s  nvcswch/s
#  12345    88000    4200      java
perf record -F 99 -g -p 12345 -- sleep 10; perf report --no-children
#  38.2%  native_queued_spin_lock_slowpath
#  12.1%  futex_wait_queue_me
```

**数据解读**：单进程 cswch 8.8 万/秒；热点函数是内核自旋锁慢路径与 futex 等待——**线程在锁上排队：自旋失败 → futex 睡眠 → 被唤醒 → 再自旋**，每一次循环都是一次上下文切换，全部记入 sy。

**根因**：应用内一个全局共享计数器被高频更新（热点锁）。

**修复**：分段锁/sharded counter 降低争用；切换次数回落至数千级，sy 降至 8%。

**机制复盘**：`cswch/s` 高 = 频繁"主动放弃 CPU"（阻塞在 futex/pipe/sleep）；配合 `perf` 锁热点可直接定位到争用点——这是第 1 章（切换）与第 6 章（futex 指纹）的联动案例。

#### 8.2.2 动手复现

**原理**：stress-ng 的 futex 压测器让 N 个线程在同一把锁上排队：自旋失败 → futex 睡眠 → 唤醒 → 再抢，每次循环都是上下文切换，全部计入 sy。

```bash
# 终端 A：8 个线程争抢同一 futex，跑 5 分钟
stress-ng --futex 8 --futex-ops 0 --timeout 300s --metrics
```

**逐工具预期观察**：

**vmstat**——cs 暴涨、sy 高：

```bash
vmstat 2
#  r  b  ... ---io---  --system--  ----cpu----
#  4  0  ...  bi  bo    in    cs    us sy id wa
#  4  0  ...   0   0   980 410000   12 78 10  0
#                          ↑ 每秒 41 万次上下文切换（基线约 1—2 千）
```

**pidstat -w**——切换归因到进程：

```bash
pidstat -w 2 | grep stress
# UID  PID   cswch/s nvcswch/s  Command
# 0    20114 210000  95000      stress-ng-futex    ← 单进程贡献绝大部分切换
# 0    20115  52000  23000      stress-ng-futex
```

**top**——sy 主导：

```bash
# %Cpu(s): 12.0 us, 78.0 sy, 10.0 id,  0.0 wa    ← 内核态占大头：切换/锁路径都在内核
```

**perf**——热点落在锁等待路径（比故障案例的应用级锁更"内核"）：

```bash
perf record -F 99 -g -p $(pgrep -f stress-ng-futex | head -1) -- sleep 10
perf report --no-children --stdio | head -15
# # Overhead  Symbol
# # 41.2%     [k] native_queued_spin_lock_slowpath     ← futex 哈希桶自旋锁
# # 28.6%     [k] futex_wake
# # 15.1%     [k] futex_wait_queue_me
# #  9.8%     [k] __schedule                          ← 切换本身也烧 CPU
```

**机制验证点**：

1. cs 数量 = 各线程 cswch/s 之和 —— 验证切换记账到 task（线程）级；
2. sy 高而 us 不高 —— 锁竞争的开销在内核路径；
3. `perf report` 中 `__schedule` 自身也占 CPU —— **上下文切换不是免费的**。

**清理**：

```bash
pkill stress-ng
```

### 8.3 案例 3：容器被 OOM Kill（cgroup 限额 vs 系统内存）

#### 8.3.1 故障案例

**现象**：K8s Pod 反复重启，`kubectl describe pod` 显示 `Reason: OOMKilled, Exit Code: 137`，但登录宿主机 `free -g` 显示还有 40G 空闲。

**验证**：

```bash
dmesg -T | grep -i 'oom'
#  oom-kill:constraint=CONSTRAINT_MEMCG,nodes=0...,oom_memcg=/kubepods/burstable/pod-xxxx
#  Tasks state : 143 runnable, 0 killed  Memory cgroup stats for ...
```

**数据解读**：`constraint=CONSTRAINT_MEMCG` 说明触发的是**内存 cgroup 限额**，不是物理内存不足（系统级 OOM 的 constraint 是 NONE）。第 2.2 节 OOM 行的两种形态在此分野。

**根因**：容器 limit 设为 2G，而 JVM 堆 2G + 元空间 + 堆外（DirectByteBuffer）实际需要 ~3.5G。宿主机空闲与此无关。

**修复**：容器化 JVM 必须**感知 cgroup 限额**设置堆大小（JDK 8u191+ 的 `-XX:+UseContainerSupport`，或显式 `-Xmx`），并把 limit 上调到 堆+堆外+安全余量。

**机制复盘**：cgroup 内存记账（RSS+page cache 归属）触发的 OOM 与系统级 OOM 走同一条 `oom_kill` 代码路径，但约束源不同——**看 dmesg 的 constraint 字段是分流关键**。

#### 8.3.2 动手复现

**原理**：用 systemd-run 把 stress-ng 关进 MemoryMax=256M 的 cgroup，然后申请 1G 内存 —— 宿主机内存充足，但 cgroup 内触发 OOM，验证"两种 OOM"的分野。

```bash
# 终端 A：一次性 scope，OOM 后自动退出
systemd-run --scope -p MemoryMax=256M -- \
  stress-ng --vm 1 --vm-bytes 1G --vm-hang 0 --timeout 60s
```

**逐工具预期观察**：

**执行现场**——被杀，退出码 137：

```bash
# stress-ng: info:  [20320] dispatching hogs: 1 vm
# stress-ng: info:  [20320] unsuccessful run completed ...
# stress-ng: error: [20350] process killed by signal 9  ← SIGKILL = 128+9 = 137
```

**dmesg**——确认是 MEMCG 约束而非系统级：

```bash
dmesg -T | tail -5
# [ 8123.456789] memcg OOM: Killed process 20350 (stress-ng-vm) ...
#                total-vm:1090124kB, anon-rss:253120kB ...
# 确认字段（不同内核版本措辞不同）：
dmesg -T | grep -iE 'oom|memory cgroup' | tail
# oom-kill:constraint=CONSTRAINT_MEMCG ...    ← 关键：cgroup 限额触发
# （系统级 OOM 时这里是 constraint=NONE）
```

**对照观察**——宿主机内存完全健康：

```bash
free -m
#               total   used   free ...  avail
# Mem:           3812   1020   2100 ...   2600   ← 系统级远未到 OOM
sar -r 1 3       # kbavail 平稳，无 swap 活动（sar -W 全 0）
```

**验证 cgroup 记账**（OOM 前）——memory.current 逼近 memory.max：

```bash
# 在另一终端趁进程存活时：
ls /sys/fs/cgroup/system.slice/run-*.scope/ -d | tail -1 | xargs -I{} cat {}/memory.{current,max}
# 261013504      ← 249M，贴近 max
# 268435456      ← 256M 上限
```

**机制验证点**：

1. 宿主机 `free` 充足与 OOM 同时成立 —— OOM 的判定单位是 **cgroup**，不是整机；
2. `constraint=CONSTRAINT_MEMCG` 是与系统级 OOM 分流的确诊字段（第 2.2 节 OOM 行）；
3. 被 kill 的不一定是"吃内存最多"的进程，而是该 cgroup 内 oom_score 最高者。

**清理**：无需清理（进程已死）；如需反复实验直接重跑命令。

### 8.4 案例 4：df 显示 100% 但 du 找不到大文件（被删文件仍被持有）

#### 8.4.1 故障案例

**现象**：`df -h /data` 显示 100%，紧急删除了 20G 日志后依然 100%。

**验证**：

```bash
lsof +L1
#  COMMAND   PID  USER   FD   SIZE/OFF NLINK  NAME
#  java     12345   app    4w  21G             0 /data/app/logs/app.log (deleted)
```

**数据解读**：`NLINK=0`（文件已删）但 FD 仍被 java 进程持有，SIZE 21G——**inode 引用计数不为 0，空间不会释放**（第 3.2 节机制）。

**修复**：标准动作是重启该进程或截断 fd 临时缓解：

```bash
# 不重启进程的止血法（截断被持有的已删文件）
: > /proc/12345/fd/4
```

**机制复盘**：`df` 读文件系统的块统计，`du` 遍历目录树——两者数据源不同，**任何"删了没释放"问题第一反应用 `lsof +L1`**。

#### 8.4.2 动手复现

**原理**：让 dd 持续写一个文件，增长到 2G 后 `rm` —— inode 因 fd 引用不为 0 无法释放，df 不降、du 找不到。

```bash
# 终端 A：dd 持续写（速度受限，避免写满数据盘）
dd if=/dev/zero of=/data/hold.log bs=1M count=40960 oflag=dsync &
# 等待 ~2 分钟让它长到 2G 左右：
sleep 120; ls -lh /data/hold.log          # 约 2G

# 终端 B：模拟"紧急删日志"
rm /data/hold.log
```

**逐工具预期观察**：

**df 不降、du 找不到**：

```bash
df -h /data
# /dev/vdb  5.0G  3.2G  1.8G  64% /data     ← 删除前 3.2G
# （删除后再次 df，used 依旧 ~3.2G）
du -sh /data 2>/dev/null
# 1.1G                                          ← du 看不见被删文件
```

**lsof 确诊**：

```bash
lsof +L1
# COMMAND  PID   USER  FD  SIZE/OFF NLINK   NODE NAME
# dd      20488  root   1w  2188M       0 12345 /data/hold.log (deleted)
#                                            ↑ NLINK=0：已删；SIZE 仍在涨
```

**止血验证**（不杀进程截断 fd）：

```bash
: > /proc/20488/fd/1
df -h /data
# /dev/vdb  5.0G  1.1G  3.9G  22% /data       ← 空间立即回收（文件仍在写，会再涨）
```

**机制验证点**：

1. df（读文件系统块统计）与 du（遍历目录树）数据源不同；
2. 删除只把 inode 链接计数清零，**引用（fd）未关闭则 inode 与数据块都不释放**；
3. 截断 `/proc/<pid>/fd/N` 之所以有效：它写入的是同一 inode，长度归零后块被释放——与"文件是否还被打开"无关。

**清理**：

```bash
kill %1    # 结束 dd
```

### 8.5 案例 5：周期性写入抖动（脏页写回风暴）

#### 8.5.1 故障案例

**现象**：业务每 30 秒左右出现一次写入延迟尖峰。`sar -d 1` 抓到规律：w_await 平时 5ms，尖峰时 200ms；`sar -r 1` 显示 kbcommit 正常。

**验证**：

```bash
watch -n1 'grep -E "Dirty|Writeback" /proc/meminfo'
#  Dirty:         2621440 kB   → 稳步上涨 → 写回 → 归零 → 再上涨（周期约 30s）
sysctl vm.dirty_ratio vm.dirty_background_ratio
#  vm.dirty_ratio = 20            # 物理内存的 20%——64G 机器即 12.8G 脏页！
#  vm.dirty_background_ratio = 10
```

**数据解读**：脏页堆积到 background_ratio（10%≈6.4G）才触发后台写回，write() 一直“假快”；堆积到 dirty_ratio 后**写线程与业务写 I/O 抢占设备 + 部分进程在 write 路径上被同步冲刷**，形成周期尖峰。

**修复**：大批量顺序写场景调小阈值平滑写回：

```bash
sysctl -w vm.dirty_background_bytes=268435456   # 256M
sysctl -w vm.dirty_bytes=536870912              # 512M
```

**机制复盘**：write-back 机制决定了 **write() 的延迟与落盘延迟是两回事**；脏页水位（Dirty）与 iostat 的 w_await 抖动同步出现，是写回风暴的确诊依据（第 3、4 章联动）。

#### 8.5.2 动手复现

**原理**：调大脏页阈值，让 write() 长时间“假快”地堆脏页；一旦越过 dirty_ratio，写回集中爆发 + 写路径同步冲刷 → iostat 周期性尖峰。

```bash
# 终端 A：记录基线 → 放大阈值（4G 内存机器上 40% = 1.6G 脏页容忍量）
sysctl vm.dirty_background_ratio vm.dirty_ratio        # 默认通常 10 / 20
sysctl -w vm.dirty_background_ratio=40 vm.dirty_ratio=80

# 终端 B：开始观察（见下方预期观察），然后回终端 A 启动缓冲写：
dd if=/dev/zero of=/data/dirty.bin bs=1M count=3072     # 3G 缓冲写，不加 direct
```

**逐工具预期观察**：

**/proc/meminfo**——脏页爬坡再“跳水”：

```bash
watch -n1 'grep -E "^(Dirty|Writeback)" /proc/meminfo'
# Dirty:           524288 kB    ← 稳步上涨（write 返回快，因为只进了缓存）
# Dirty:          1310720 kB
# Dirty:          1638400 kB    ← 触及 background_ratio(40%)，开始后台写回
# Dirty:          1720320 kB
# Dirty:           983040 kB    ← 写回生效，回落
# Dirty:                 0 kB   ← 写完归零；dd 结束后必有一次“最后一刷”
```

**dd 的假象**——写入端“飞快”：

```bash
# dd 完成时报告 3G "秒级写完" —— 但此时数据并未真正落盘
# （对照：oflag=dsync 的案例 1 实验里同样数据要写数分钟）
```

**iostat**——w_await 随写回爆发尖峰：

```bash
iostat -x 2 /dev/vdb
# Device   w/s   wkB/s  w_await  aqu-sz  %util
# vdb      0.0     0.0    0.00    0.00    0.00   ← 脏页堆积期：磁盘闲
# vdb    512.0 65536.0   18.50   14.20  100.00   ← 写回爆发：突然打满
# vdb    512.0 65536.0  120.00   28.70  100.00   ← 高峰：排队恶化
# vdb      0.0     0.0    0.00    0.00    0.00   ← 写完又静默（周期形态）
```

**vmstat**——bo（块写出）同步爆发：

```bash
vmstat 2
#  ... -----io---- ...
#  ...   bi   bo ...
#  ...    0    0     ← 堆积期
#  ...    0 65536    ← 写回期 bo 飙升（单位 KB/s）
```

**机制验证点**：

1. **write() 返回快 ≠ 落盘**：dd 报告速度与 iostat 真实写盘速度的时间差就是 write-back 机制本身；
2. 脏页水位（Dirty）与 iostat 的 w_await 尖峰**同步**出现——写回风暴确诊依据；
3. 缩小 `vm.dirty_background_bytes / vm.dirty_bytes` 重做一遍，可看到尖峰变平缓（生产修复手法）。

**清理**：

```bash
rm /data/dirty.bin
sysctl -w vm.dirty_background_ratio=10 vm.dirty_ratio=20    # 恢复默认
sync                                                        # 冲刷残余脏页
```

### 8.6 案例 6：单核 100%（软中断绑核不均）

#### 8.6.1 故障案例

**现象**：整体 CPU 40%，但 `top` 按 `1` 展开后 **CPU1 持续 100%，其中 si 占 85%**，其他核空闲。网卡流量约 8 Gbps。

**验证**：

```bash
cat /proc/interrupts | grep eth
#            CPU0    CPU1    CPU2    CPU3
#  eth0-TxRx-0   0  9876543   0      0        ← 全部中断落在 CPU1
cat /proc/softirqs | grep NET_RX   # 同样集中
```

**数据解读**：网卡 RSS/中断亲和（irqbalance 未生效或网卡单队列）把所有收包软中断压在一个核上——**si 的内核路径是 NET_RX 软中断处理**（第 1.2 节 si 行），单核成为流水线短板。

**修复**：开启多队列网卡 RSS、设置中断亲和 `echo <mask> > /proc/irq/<n>/smp_affinity`、启用 RPS/RFS 把软中断分散到多核；或启用 irqbalance。

**机制复盘**：**整机平均 CPU 掩盖单核饱和**——看 CPU 永远展开到每核；si 高的本质是软中断（收包、tasklet）在内核态的时间记账。

#### 8.6.2 动手复现

**原理**：VM 的 virtio-net 通常单队列，所有收包软中断落在一个 CPU；用 iperf3 多流打满收包路径，观察软中断单核集中。

> 双机/双虚拟机环境最理想（iperf3 跨机才有真实网络栈路径）；单机也可用两个 network namespace + veth 对模拟。

```bash
# 服务器端（VM-2 或同机另一终端）：
iperf3 -s

# 单机模拟方案（可选）：
ip netns add srv; ip link add veth0 type veth peer name veth1
ip link set veth1 netns srv; ip addr add 10.99.0.1/24 dev veth0
ip netns exec srv ip addr add 10.99.0.2/24 dev veth1
ip link set veth0 up; ip netns exec srv ip link set veth1 up
ip netns exec srv iperf3 -s

# 客户端：16 流持续打 5 分钟（打收包方向 → 服务器侧观察 NET_RX）
iperf3 -c 10.99.0.2 -P 16 -t 300
```

**逐工具预期观察**：

**确认网卡队列数**——单队列是软中断集中的前提：

```bash
ethtool -l veth0 2>/dev/null || cat /proc/interrupts | grep -E 'virtio|veth' 
# Combined: 1     ← 单队列：只有一个收包硬中断入口
```

**top 按 1 展开**——单核 si 独高（在**服务器侧**观察）：

```bash
top -d 2     # 按 1 键展开每核
# %Cpu0  :  5.0 us,  6.0 sy,  0.0 ni, 20.0 id,  0.0 wa,  0.0 hi, 69.0 si   ← si 独占
# %Cpu1  :  4.0 us,  3.0 sy, ... 88.0 id,  0.0 wa,  0.0 hi,  1.0 si
# %Cpu2  :  3.0 us,  2.0 sy, ... 90.0 id,  0.0 wa,  0.0 hi,  1.0 si
# %Cpu3  :  4.0 us,  3.0 sy, ... 89.0 id,  0.0 wa,  0.0 hi,  1.0 si
```

**mpstat 精确量化**：

```bash
mpstat -P ALL 2 3
# CPU   %usr  %sys  %soft  %idle
# all    4.0   3.5   18.0   74.0    ← 整机平均 si 18%，掩盖单核 69%
# 0      5.0   6.0   69.0   20.0    ← 真相在每核视图
# 1      4.0   3.0    1.0   88.0
```

**/proc/interrupts / softirqs**——中断计数只在一个核增长：

```bash
watch -d -n2 'grep -E "veth|virtio" /proc/interrupts'
#            CPU0    CPU1    CPU2    CPU3
# veth0-rx    984213  0       0       0     ← 只在 CPU0 增长（watch -d 高亮）
grep NET_RX /proc/softirqs                    # NET_RX 同样集中于 CPU0 列
```

**机制验证点**：

1. **整机平均 CPU 掩盖单核饱和**——`top` 不按 1 展开会完全漏判；
2. si 的高值 = NET_RX 软中断在内核态的时间记账，与 `/proc/interrupts` 的分布互为印证；
3. 打开 RPS 把软中断分散后再测：`echo f0 > /sys/class/net/veth0/queues/rx-0/rps_cpus`，观察 CPU0 的 si 下降、其余核上升——**直接验证软中断可调度性**。

**清理**：

```bash
pkill iperf3; ip netns del srv; ip link del veth0 2>/dev/null
```

### 8.7 案例 7：CPU 60% 花在 EAGAIN 空转（syscall 风暴）

#### 8.7.1 故障案例

**现象**：自研网关 QPS 不升反降，CPU 虚高。`strace -c -p <pid>` 采 10 秒：

```bash
#  % time    calls      syscall
#  ------    ------     ---------
#  58.2      4210000    recvfrom
#   3.1      4200000    epoll_wait
strace -p <pid> 2>&1 | head
#  recvfrom(5, 0x7f..., 1024, MSG_DONTWAIT, ...) = -1 EAGAIN
#  recvfrom(5, ... ) = -1 EAGAIN   ← 每秒 42 万次
```

**数据解读**：非阻塞 fd 无数据仍反复调用 recvfrom（EAGAIN 指纹，见第 6.2 节）——每秒 42 万次系统调用进出内核，切换与 syscall 开销吞掉大半 CPU。

**根因**：代码里非阻塞 read 失败后未挂事件循环，直接忙轮询。

**修复**：改为 epoll 事件驱动（或复用现成框架）——阻塞事件等待（epoll_wait 睡眠），syscall 次数从每秒 42 万降到数千，CPU 从 60% 降到 6%。

**机制复盘**：I/O 模型（第 6 章）直接决定 syscall 数量级：轮询 = 空转烧 CPU，多路复用 = 睡眠等事件。strace 的 `-c` 账单是识别此类问题的最快入口。

#### 8.7.2 动手复现

**原理**：写一个 10 行的 C 程序对非阻塞 socket 死循环 recv —— 每次都返回 EAGAIN，syscall 次数决定一切。

```bash
cat > /root/busy.c <<'EOF'
#include <sys/socket.h>
#include <fcntl.h>
int main(void) {
    int s = socket(AF_INET, SOCK_DGRAM, 0);
    fcntl(s, F_SETFL, O_NONBLOCK);          /* 非阻塞 */
    for (;;) recv(s, 0, 0, 0);              /* 永远 EAGAIN 的忙轮询 */
}
EOF
gcc -O2 /root/busy.c -o /root/busy

# 终端 A：跑起来（占满一个核）
/root/busy &
```

**逐工具预期观察**：

**strace -c**——syscall 账单（先看账单再开细节）：

```bash
strace -c -p $(pgrep busy) 2>&1 &
sleep 10; kill %1
# % time     seconds  usecs/call  calls     errors  syscall
# ------     -------- ----------- ---------  ------  ----------------
#  85.2      4.260000        0.42  10123456 10123456  recvfrom
#                                       ↑            ↑
#                                千万次调用，100% 失败（EAGAIN 全计入 errors 列）
```

**strace 细节**——EAGAIN 指纹：

```bash
strace -p $(pgrep busy) 2>&1 | head -3
# recvfrom(3, NULL, 0, NULL, NULL) = -1 EAGAIN (Resource temporarily unavailable)
# recvfrom(3, NULL, 0, NULL, NULL) = -1 EAGAIN (Resource temporarily unavailable)
# ← 每秒百万级：CPU 全烧在"进内核-查队列-空手而归-出内核"的往返上
```

**vmstat / top**——us 与 cs 同高（模式与案例 2 不同：切换不那么多，用户态时间被系统调用切走）：

```bash
vmstat 2
#  r  b  ...  in     cs     us  sy  id  wa
#  1  0  ...  1010000 25000   45  42  13   0   ← in(中断)≈syscall 次数（时钟采样下近似）
top -p $(pgrep busy)
# %Cpu: 45.0 us, 42.0 sy   ← 一次忙轮询的账：一半用户态(循环) 一半内核态(recv路径)
```

**perf**——热点即系统调用入口本身：

```bash
perf record -F 99 -g -p $(pgrep busy) -- sleep 5; perf report --no-children --stdio | head -8
# # Overhead  Symbol
# # 30.1%     [k] do_syscall_64            ← 进程在内核里做的唯一的事
# # 18.4%     [k] __sys_recvfrom
# # 12.0%     [k] syscall_exit_to_user_mode
# #  9.5%     busy  [.] main                ← 应用逻辑本身几乎不耗 CPU
```

**机制验证点**：

1. **“次数极多的慢”与“单次耗时的慢”**在账单上的区别：本例 usecs/call 只有 0.42μs，但 calls 是千万级；
2. `in` 列与 syscall 频率同量级 —— 每次系统调用都伴随陷入/返回开销；
3. perf 显示热点全在 syscall 入口路径 —— **瓶颈不是计算，是“进出的门”**。改造方向（epoll 事件驱动）使 syscall 从每秒百万降到每秒数千。

**清理**：

```bash
pkill busy; rm /root/busy /root/busy.c
```

### 8.8 案例 8：CPU 不忙但请求慢（off-CPU 等待链）

#### 8.8.1 故障案例

**现象**：API P99 从 50ms 恶化到 800ms，但机器 CPU 仅 15%、iowait≈0、内存充裕——**所有常见指标健康**。

**验证路径**（on-CPU 分析失效，转向等待链归因）：

```bash
# 1) 卡在哪个系统调用？抓一个慢请求线程的现场
cat /proc/<tid>/syscall
#  66 0x11 0x7f... 0x1000 0x0 ...   ← syscall 66 = sendto（网络发送）
# 2) 谁在对端？
ss -tnp | grep <tid>
#  ESTAB ... pid=..., tgid=<pid> ... peer: 10.2.3.4:6379     ← 下游 Redis
# 3) 下游侧确认
redis-cli --latency -h 10.2.3.4     # 平均 650ms
```

**数据解读**：瓶颈在本机指标之外——线程 87% 的时间**睡眠在 sendto 等 Redis 响应**（off-CPU），本机 CPU/iostat 自然健康。

**根因**：Redis 实例 AOF fsync 策略被改为 always，每次写命令同步刷盘。

**修复**：恢复 everysec；同时给网关加上游超时与熔断，避免下游慢拖垮整体。

**机制复盘**：**on-CPU 分析只覆盖“在 CPU 上跑的时间”；CPU 空闲≠系统健康**。慢的三种归宿——等 CPU（第 1 章）、等 I/O 与内存（第 2—4 章）、等外部依赖（本案例，用 off-CPU/网络视角归因）。这是本手册覆盖范围的边界：网络链路归因请衔接《学习指南》第 3 层网络原理（tcpdump/ss/mtr）。

#### 8.8.2 动手复现

**原理**：服务端用 `pv -L 1k` 限速 1KB/s 读管道 → TCP 窗口关闭 → 客户端发送进程**阻塞在 write() 上**（off-CPU）。整机所有常规指标健康，但任务巨慢。

```bash
# 终端 A（服务端）：慢速读——nc 只有在 pv 接受数据时才从 socket 读
nc -l 9999 | pv -L 1k > /dev/null

# 终端 B（客户端）：发 512MB
dd if=/dev/zero bs=1M count=512 | nc 127.0.0.1 9999 &
```

**逐工具预期观察**：

**整机体检——一切正常**：

```bash
vmstat 2
#  r  b  ...  in   cs    us  sy  id  wa
#  0  0  ...  120  350    0   0 100   0    ← CPU 全闲
iostat -x 2 | grep -v loop | tail -3        # 无磁盘活动
free -m                                      # 内存充裕
```

**抓客户端发送进程现场**——卡在 write：

```bash
CPID=$(pgrep -f 'nc 127.0.0.1'); echo $CPID
cat /proc/$CPID/syscall
# 1 0x7f8a2c000000 0x40000 0x7f8a2c000000 0x40000 0x0 0x0 0x7ffd... 0x7f...
# ↑ 第一个字段 1 = syscall 1 = write —— 此刻正阻塞在 write()，buf=512KB 的零数据
cat /proc/$CPID/wchan
# sk_stream_wait_memory                      ← 等发送缓冲区腾出空间
cat /proc/$CPID/stack | head -3              # 等待链：write→tcp_sendmsg→等待
# [<0>] sk_stream_wait_memory+0x... 
# [<0>] tcp_sendmsg_locked+0x...
```

**ss 佐证**——发送队列堆满（对端不收货）：

```bash
ss -tnp | grep 9999
# State  Recv-Q  Send-Q    Local:Port     Peer:Port   Process
# ESTAB       0  425984    127.0.0.1:41322 127.0.0.1:9999  pid=...,fd=0
#              ↑ Send-Q ≈ 发送缓冲已满（默认 tcp_wmem 上限），流量被对端限速卡死
```

**strace 计时**——单次 write 耗时极长（次数极少，与案例 7 恰好相反）：

```bash
strace -T -e trace=write -p $CPID 2>&1 | head -3
# write(1, "\0\0\0\0...", 87380) = 87380 <0.023>       ← 23ms
# write(1, "\0\0\0\0...", 87380) = 87380 <25.689>      ← 25.7 秒！
#                                                          ← <...> 即该次调用墙上时间
```

**off-CPU 视角**——CPU 利用率是 0%，但任务 99% 时间在睡眠等数据可写：

```bash
pidstat -u -p $CPID 2 3        # %CPU ≈ 0
pidstat -w -p $CPID 2 3        # cswch/s 极低（一次 write 睡几十秒）
```

**机制验证点**：

1. **on-CPU 工具（perf/top）对本案完全失效**——进程不缺 CPU，缺的是“对端收货速度”；
2. `/proc/<pid>/syscall` + `wchan` 是不 attach、零开销的现场快照——生产环境抓慢进程的第一动作；
3. `strace -T` 的 `<时间>` 揭示“单次耗时长”型慢（对照案例 7 的“次数多”型慢）——两种慢的处置方向完全不同；
4. `ss` 的 Send-Q 堆满 + 对端连接存在 = 流量控制在生效，瓶颈在对端/网络路径——**本机无解，去查下游**（与故障案例的 Redis 场景同构）。

**清理**：

```bash
pkill nc; pkill pv; pkill dd
```

---

## 9. 结语：把手册压成一张卡片

| 现象 | 第一眼指标 | 对应机制章节 | 典型案例与实验 |
|------|-----------|--------------|----------------|
| load 高、CPU 空闲 | wa、D 状态、iostat | 第 1/4 章 | 8.1 |
| CPU sy 高、切换多 | cs、perf 锁热点 | 第 1/6 章 | 8.2 |
| 进程被杀、内存“还有” | dmesg constraint、si/so | 第 2 章 | 8.3 |
| 删了文件不释放 | lsof +L1 | 第 3 章 | 8.4 |
| 周期性写延迟尖峰 | Dirty 水位、w_await | 第 3/4 章 | 8.5 |
| 单核 100%、si 高 | /proc/interrupts | 第 1 章 | 8.6 |
| CPU 虚高、syscall 多 | strace -c 的 calls | 第 6 章 | 8.7 |
| 指标全绿但慢 | /proc/pid/syscall、off-CPU | 第 5/6 章 | 8.8 |

最后的方法论（源自 Brendan Gregg 的 USE 方法，融入本手册的机制映射）：

1. **对每个资源（CPU/内存/磁盘/网络）依次检查 Utilization（利用率）、Saturation（饱和度：runqueue、swap、队列深度）、Errors（错误：dmesg、丢包）**；
2. 指标异常时**永远追问“哪个机制”**，用本手册的对照表落到调度/内存/文件/IO/中断五条主线；
3. on-CPU 与 off-CPU 两条腿走路：**CPU 忙看 perf，CPU 闲看等待链**；
4. 平均值会撒谎，**直方图（biolatency）与长尾（P99）才是真相**；
5. 工具会不断换代（sar→perf→eBPF），但指标背后的机制——调度器、页缓存、写回、块层、五类 I/O 模型——就是《学习指南》所说的“根”，**根不变，手册就不过时**。

---

## 附录 A：实验期间持续采集（养成习惯）

任何实验开始前，先起一个 sar 高频采集，实验后回放：

```bash
sar -A -o /root/lab.sar 1 300 >/dev/null 2>&1 &    # 每秒采样，持续 5 分钟
# 实验结束后回放：
sar -u ALL -f /root/lab.sar      # CPU 账目（含 steal）
sar -q -f /root/lab.sar          # load / runq
sar -B -W -f /root/lab.sar       # 缺页 / 换页
sar -r -f /root/lab.sar          # 内存
sar -d -p -f /root/lab.sar       # 块设备
```

把每次实验的 sar 回放数据与**第 1—7 章对照表**逐行核对，是本手册的设计闭环。

## 附录 B：安全注意事项

1. **全部实验在专用 VM 上做**：案例 1/4/5 的实验会写穿数据盘，案例 5 实验放大脏页阈值在断电时有一致性风险；
2. **不要在生产机上调 `vm.dirty_*`、`drop_caches`、中断亲和**——本手册所有 sysctl 修改在实验后均已给出恢复命令；
3. strace attach 生产进程前先评估 QPS 影响（第 6.3 节警示），实验环境无所谓；
4. cgroup 实验用 `--scope` 一次性运行，避免残留 slice 占资源；实验后可 `systemctl reset-failed` 清理失败单元记录。

## 附录 C：八实验 × 工具矩阵（动手验收清单）

| 实验 | top | vmstat | iostat | sar | perf | strace | 专用命令 |
|------|-----|--------|--------|-----|------|--------|----------|
| 1 IO 饱和 | load↑ wa↑ | **b 列↑** | **w_await↑ aqu-sz↑** | -d 回放 | - | - | ps wchan (D) |
| 2 锁竞争 | sy↑ | **cs↑** | - | -w | **锁热点** | futex | pidstat -w |
| 3 cgroup OOM | - | - | - | -r 对照 | - | - | **dmesg constraint** |
| 4 被删文件 | - | - | - | - | - | - | **lsof +L1** |
| 5 写回风暴 | - | bo 爆发 | **w_await 周期尖峰** | -d 回放 | - | - | **/proc/meminfo Dirty** |
| 6 软中断集中 | **按 1：单核 si** | in↑ | - | -n DEV | - | - | **/proc/interrupts** |
| 7 syscall 风暴 | us+sy↑ | in≈syscall 数 | - | - | **syscall 入口热点** | **-c 账单** | - |
| 8 off-CPU | 全绿 | 全绿 | 全绿 | 全绿 | （失效） | **-T 单次耗时** | **/proc/pid/syscall, ss** |

> 完成全部实验后回到第 9 章的速查卡：此时每一条“现象 → 指标 → 机制”都应该有你亲手跑出来的数据作证——这比读十遍手册更接近“掌握”。
