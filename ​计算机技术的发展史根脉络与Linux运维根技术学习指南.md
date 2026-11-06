# 计算机技术的发展史根脉络与 Linux 运维根技术学习指南

> 面向 Linux 运维技术人员。目的：从技术演化的"根"出发，理清哪些知识是不变的底层根基，哪些是表层易变的枝叶，从而建立一条"少走弯路"的学习主线。

---

## 一、为什么要追"根"

运维领域有个显著特点：**表层技术更新极快，底层原理几十年不变**。

- 今天你在学 Kubernetes，五年前大家学 OpenStack，十年前大家学虚拟化，二十年前大家学物理机装系统——但支撑这一切的，始终是同一套东西：**冯·诺依曼体系、操作系统原理、TCP/IP 协议、UNIX 哲学**。
- 遇到"CPU 飙高、磁盘 IO 瓶颈、TIME_WAIT 堆积、OOM killer 杀进程"这类问题时，能救你的从来不是某个工具的用法，而是你对操作系统和网络原理的理解。

**一句话：学"根"，工具只是根上长出来的枝叶。**

---

## 二、计算机技术发展的根脉络

整部计算机发展史，可以浓缩为五条主线。它们层层依赖、环环相扣，构成一棵技术树。

### 主线 1：理论奠基期（1936—1950）——"计算"被数学定义

| 时间 | 事件 | 意义 |
|------|------|------|
| 1936 | 图灵提出"图灵机"模型 | 定义了"什么是可计算的"，一切计算机的理论祖先 |
| 1937—1948 | 香农《通信的数学理论》 | 用 0/1（比特）统一了信息的表示与传输，数字电路的理论基础 |
| 1945 | 冯·诺依曼体系结构报告 | **存储程序**思想：程序和数据同存于内存，顺序执行。至今所有计算机仍是这个架构 |
| 1940s | ENIAC / EDVAC / UNIVAC | 从"程序接线"到"存储程序"的第一代电子计算机 |

**根脉结论：现代计算机的一切，都建立在"图灵可计算性 + 二进制信息论 + 存储程序体系结构"这三块基石上。**

### 主线 2：硬件代际演进（1950—至今）——摩尔定律驱动

1. **电子管**（1946—1957）：房间大小、耗电巨大。
2. **晶体管**（1947 发明，1957—1964）：体积缩小、可靠性提升。IBM 7000 系列。
3. **集成电路**（1958 发明，1964—1971）：IBM System/360——**首次提出"体系结构"概念，软硬件分离、指令集兼容**，这是"平台化"思想的源头。
4. **微处理器**（1971，Intel 4004）：CPU 集成于单芯片，个人计算机成为可能。
5. **多核与异构计算**（2005—）：单核频率撞墙后转向多核、NUMA、GPU/专用加速器——**这也是今天运维必须理解 CPU 拓扑、缓存一致性、NUMA 调度的原因**。

**根脉结论：硬件的每次代际跃迁，都直接催生新的软件形态（分时系统→PC→互联网→云计算），并最终落到运维要面对的架构问题上。**

### 主线 3：操作系统的进化（1950—1991）——Linux 的血统来源

这是运维人员最应精读的一段历史：

1. **批处理系统**（1950s）：一次运行一批作业，人机完全隔离。
2. **分时系统（Time-Sharing）**（1961，CTSS；1969 前后 Multics）：多用户通过终端共享一台主机。**Multics 过度设计失败，但其思想孕育了 UNIX**。
3. **UNIX 诞生**（1969，Bell 实验室，Thompson & Ritchie）：
   - 1973 年用 **C 语言重写**——操作系统第一次脱离具体硬件，成为可移植软件，这是"软件定义一切"的起点。
   - 确立了** UNIX 哲学**：一个程序只做一件事并做好；程序的输入输出是文本流；用程序组合解决复杂问题。
   - 1977 年起分裂为 System V（AT&T）与 BSD（伯克利）两大分支，两者在**网络栈（BSD 的 socket/TCP/IP 实现）、打印、Shell 语法**等方面的差异，至今仍体现在 RHEL 系与 Debian 系发行版的细微不同中。
4. **自由软件运动**（1983，Richard Stallman 发起 GNU 项目；1985 FSF 成立；1989 GPL 协议）：目标是重写一个完整的自由 UNIX——内核（GNU Hurd）迟迟未成，其余工具链（gcc、bash、coreutils）全部就绪。
5. **Linux 诞生**（1991，Linus Torvalds）：GNU 工具 + Linux 内核 = **GNU/Linux 完整系统**；GPL 协议 + 互联网协作，开创了开源开发模式，最终形成 Debian（1993）、Red Hat（1994）等发行版生态。

**根脉结论：Linux 不是凭空发明，它是"分时系统思想 + C 语言可移植性 + UNIX 哲学 + GNU 自由软件 + 互联网协作"五个历史条件的交汇。理解这段血统，就理解了 Linux 的设计为什么是现在这个样子。**

### 主线 4：网络的进化（1969—至今）——从 ARPANET 到云原生

1. **ARPANET**（1969）：分组交换（packet switching）取代电路交换，互联网的物理起点。
2. **TCP/IP**（1974—1983）：Vint Cerf 与 Bob Kahn 设计；1983 年 ARPANET 全面切换，**TCP/IP 成为互联网统一语言**。BSD UNIX 率先实现 socket API，使网络能力进入操作系统。
3. **DNS**（1983）：分层分布式命名系统——至今仍是你排查"解析问题"的对象。
4. **Web**（1989—1991，Tim Berners-Lee）：HTTP + HTML + URL，互联网从学术走向大众。
5. **互联网商业化与 LAMP 时代**（1995—2005）：Linux + Apache + MySQL + PHP，开源第一次证明能支撑商业级大规模服务，也是现代"互联网运维"这个职业的起点。
6. **数据中心与云计算**（2006，AWS EC2）：**虚拟化技术（源于 1960s IBM CP/CMS 的分时思想回归）+ Web 服务化**，催生 DevOps 与"基础设施即代码"。
7. **容器与云原生**（2013 Docker；2014 Kubernetes；cgroup/namespache 源自 2007—2008 内核特性）：容器本质是**内核 namespace + cgroup 的用户态封装**——云原生看似全新，其内核技术在 Linux 里已存在十余年。

**根脉结论：从 ARPANET 到 Kubernetes，变的是形态，不变的是 TCP/IP 分层模型与"端到端原则"。网络的根，始终是那四层/七层协议栈。**

### 主线 5：数据与工程方法的演进

- **数据库**：文件系统（1950s）→ 层次/网状数据库 → **关系模型**（1970，Codd）与 SQL → MySQL/PostgreSQL → NoSQL（2000s，互联网规模驱动）→ 分布式/NewSQL。
- **软件工程**：结构化编程（1968"软件危机"）→ 面向对象 → 敏捷/DevOps（运维与开发边界消融的源头）。
- **分布式系统**：CAP 定理（2000）、Google 三论文（GFS 2003 / MapReduce 2004 / Bigtable 2006）——**整个大数据与分布式存储生态（Hadoop、HBase、后来的 etcd 等）都源于这三篇论文**。

### 技术树总览

```
图灵机 / 信息论 / 冯·诺依曼结构            ← 数学与体系根基
        │
   晶体管 → 集成电路 → 微处理器 → 多核/NUMA   ← 硬件根基
        │
   批处理 → 分时 → UNIX(C语言) → GNU/Linux   ← 操作系统根基 ★
        │
   ARPANET → TCP/IP → DNS/Web → 云计算       ← 网络根基 ★
        │
   关系数据库 → 分布式系统 → 容器/云原生       ← 数据与应用形态
```

（★ 标注的两条，正是 Linux 运维的血统主线。）

---

## 三、Linux 运维人员应学的"根技术"知识体系

对照上述脉络，按"越靠下越不朽、越应优先"的原则，分为五层。

### 第 1 层：计算机体系结构基础（对应主线 1、2）

学习目标：看懂硬件在做什么，能与硬件团队对话。

- 冯·诺依曼结构与程序执行过程（取指—译码—执行）
- CPU：指令集（x86-64 / ARM64）、多级缓存、分支预测、多核与超线程
- 内存：物理内存、MMU 与虚拟地址、页表、NUMA 拓扑
- 存储：磁盘结构与 IOPS/吞吐、SSD 原理、RAID
- 总线与设备模型：PCIe、中断、DMA
- **运维视角**：`lscpu`、`lstopo`（NUMA 拓扑）、`dmidecode`、`/proc/cpuinfo`、`iostat` 输出的每一列都能对应到上述概念。

### 第 2 层：操作系统原理（对应主线 3）——运维的核心根基

学习目标：性能问题 80% 落在这层，必须做到"看到现象能推到机制"。

- **进程管理**：进程/线程/协程、上下文切换、调度器（CFS）、进程状态、信号机制、进程间通信（IPC：管道、共享内存、消息队列、socket）
- **内存管理**：虚拟内存、页式管理、缺页中断、页面回收（LRU）、swap、OOM killer、页缓存（page cache）
- **文件系统**：VFS 抽象层、inode、ext4/xfs 原理、日志（journaling）、挂载、tmpfs
- **I/O**：五种 I/O 模型（阻塞/非阻塞/多路复用/信号驱动/异步）、epoll 本质、Direct I/O、零拷贝
- **引导过程**：BIOS/UEFI → bootloader(GRUB) → 内核 → systemd → login，每一步在做什么
- **运维视角**：`ps`/`top`/`vmstat`/`sar`/`perf`/`strace`/`lsof`/`/proc`、`/sys` 的每个指标都能对应到上述机制；CPU 高→查调度与上下文切换，内存涨→区分 RSS/page cache，卡顿→查 runqueue 与 iowait。

### 第 3 层：网络原理（对应主线 4）——第二大根基

学习目标：不借助工具也能在脑中"推演"一个报文的完整旅程。

- **TCP/IP 分层模型**：每层职责、封装与解封装过程
- **IP 层**：路由、子网划分、ARP/ICMP、NAT、路由表
- **TCP**：三次握手/四次挥手、滑动窗口、拥塞控制（慢启动/拥塞避免）、keepalive、TIME_WAIT 的意义、连接队列（SYN flood 与 backlog）
- **UDP 与 QUIC**：无连接的取舍
- **应用层基础协议**：DNS 解析全过程（递归/迭代）、HTTP/1.1→2→3 演进、TLS 握手
- **Linux 网络栈**：网卡→软中断→协议栈→ socket 的收发路径、netfilter/iptables 五链四表、conntrack、网桥与 vxlan（容器的网络根基）、tc/qos 基础
- **运维视角**：`ip`/`ss`/`tcpdump`/`mtr`/`dig`/`conntrack`；抓一次 tcpdump，能独立解释每个包为什么出现。

### 第 4 层：UNIX 哲学与文本处理——运维的方法论

学习目标：把"组合小工具解决大问题"内化为本能。

- **Shell 深入**：bash 脚本（不只是语法，还包括退出码、信号捕获、子进程与管道中的变量作用域）
- **文本三剑客**：`grep`（正则）、`sed`、`awk`——这是 UNIX 哲学的直接体现
- **管道与重定向**：stdin/stdout/stderr、FIFO、进程替换
- **经典工具链**：`find`/`xargs`/`sort`/`uniq`/`cut`/`jq`
- **一门系统级语言**：C 的基本概念（指针、内存布局——用于看懂 strace/perf 输出与故障案例）+ 一门现代语言（Go 是云原生时代的事实标准，Python 是运维自动化事实标准）
- **版本控制 Git**：现代协作的根，无论开发还是运维。

### 第 5 层：分布式与云原生（对应主线 4、5 的当代形态）

学习目标：理解每个新名词背后的"旧原理"。

- **虚拟化与容器原理**：KVM/虚拟机 vs namespace + cgroup（容器），OCI 规范
- **Linux 容器三件套**：namespace（隔离视图）、cgroup（资源限额）、overlayfs（镜像分层）
- **服务化基础**：负载均衡（L4/L7）、反向代理（Nginx/HAProxy）、服务发现、健康检查
- **分布式共识的常识**：CAP 取舍、Raft 共识（etcd/Kubernetes 的心脏）、幂等与重试
- **可观测性**：指标（Prometheus）、日志（ELK/Loki）、追踪（OpenTelemetry）——本质是把第 2、3 层的系统指标"服务化"
- **基础设施即代码**：Ansible/Terraform + Git 工作流——把运维操作变成可版本化、可回滚的代码

### 知识分层速查表

| 层级 | 内容 | 变化速度 | 优先级 |
|------|------|----------|--------|
| 体系结构 | CPU/内存/IO 原理 | 十年级 | ★★★★★ |
| 操作系统 | 进程/内存/文件/IO 模型 | 数十年不变 | ★★★★★ |
| 网络 | TCP/IP/DNS/HTTP | 协议数十年稳定 | ★★★★★ |
| 方法论 | UNIX 哲学、Shell、文本处理 | 数十年不变 | ★★★★☆ |
| 分布式/云原生 | 容器、K8s、可观测性 | 3—5 年一代 | ★★★☆☆（但其原理仍是前四层） |
| 具体工具/平台 | 某产品某版本的用法 | 1—2 年一换 | ★★☆☆☆（用到再学） |

---

## 四、学习路径建议（按阶段）

### 阶段一：夯实根基（约 6—12 个月，与日常工作并行）

1. 通读一本计算机系统入门书（见推荐书单第 1、2 本），建立整机概念。
2. 通读操作系统原理（第 3 本），每章对应做 Linux 实验（如用 `stress` 压测并观察 `vmstat`）。
3. 通读 TCP/IP（第 4 本），配合 tcpdump 抓包验证。
4. 日常工作中的每次故障，都强迫自己回答："底层机制上，这是为什么？"

### 阶段二：纵深与自动化（持续）

1. 精读《UNIX 编程环境》或《Shell 脚本学习指南》，文本处理形成肌肉记忆。
2. 学 Go 或 Python，把重复工作写成工具。
3. 深入 Linux 网络栈（netfilter/conntrack/vxlan）与性能分析（perf/bpftrace 初步）。

### 阶段三：面向架构（成为 SRE/平台专家）

1. 系统学习 Kubernetes——但始终追问每个概念对应内核的什么机制（Pod → namespace+cgroup，Service → iptables/ipvs 规则）。
2. 学分布式系统原理（CAP、Raft、一致性），读 Google 三论文 + SRE 书。
3. 培养架构判断力：任何新技术到手，先问"它解决了根技术中的哪个痛点，代价是什么"。

### 贯穿始终的习惯

- **读一手资料**：man 手册、内核文档（kernel.org Documentation/）、RFC、经典论文，优先于二手博客。
- **做实验**：一台虚拟机 / 一份 LiveCD，随时验证猜想；重要结论动手复现。
- **写复盘**：每次故障写时间线 + 根因（技术根因 + 流程根因），这是最快的学习闭环。

---

## 五、推荐书单（按根技术分层）

**根基类（必读）**
1. 《深入理解计算机系统》（CSAPP）——把主线 1、2、3 浓缩成一本，运维第一书。
2. 《编码：隐匿在计算机软硬件背后的语言》——从电报继电器讲到 CPU，理解"根中的根"。
3. 《操作系统导论》（OSTEP）——开源免费，现代操作系统原理最佳入门。
4. 《TCP/IP 详解 卷 1》——网络原理的圣经。

**Linux 实战类**
5. 《鸟哥的 Linux 私房菜》——入门与日常操作。
6. 《Linux 性能观测》（Brendan Gregg, Systems Performance）——性能分析的体系化方法论。
7. 《UNIX 编程环境》（K&P）——UNIX 哲学的原典。

**历史与思想类（建立"根脉"视野）**
8. 《UNIX 传奇》（The UNIX-HATERS 视角之外的正史，Kernighan 著）——理解主线 3。
9. 《只是为了好玩》（Linus 自传）——Linux 诞生的第一视角。
10. 《大教堂与集市》（Eric Raymond）——开源协作模式的思想总结。

**进阶类**
11. 《Linux 内核设计与实现》——不写内核也值得读，理解机制。
12. 《Site Reliability Engineering》（Google SRE）——运维走向工程化的方法论。
13. Google 三论文（GFS/MapReduce/Bigtable）——分布式世界的源头文献。

---

## 六、结语：一张判断力的地图

技术史告诉我们一个规律：**每一次"革命性新概念"，几乎都是旧原理在新约束下的重新组合**——

- 云计算 = 分时系统思想（1960s）+ 虚拟化 + 网络；
- 容器 = chroot（1979）+ namespace（2002）+ cgroup（2007）的封装；
- Kubernetes 编排 = 进程调度思想在集群尺度的重演。

掌握根技术的人看到新事物，问的是"它映射到哪条根上"；只学枝叶的人背概念、追版本，永远疲于奔命。这份文档列出的五层体系，就是那张把万千新名词映射回根源的地图——**工具会退役，协议会迭代，但图灵机、存储程序、TCP/IP、UNIX 哲学这四条根，在你的整个职业生涯里都不会过时。**

---
---

# 第二部分：高级运维工程师学习文档

> **定位**：工作 3—5 年的中级运维 → 高级运维 / SRE。
> **分水岭**：初中级运维"会操作工具"，高级运维"懂原理、能定界、可架构、带方法论"。遇到未知故障，不再依赖搜索引擎逐条试，而是用系统方法把问题**定位到某一层**（硬件？内核？网络？应用？），再逐层收敛。
> **本文与第一部分的关系**：第一部分是"知识地图"，本文是"纵深施工图"——每一章都向下钻到机制，向上连到架构。

---

## A1. 高级运维能力模型：先明确"高级"高在哪

### A1.1 初中级 vs 高级的行为对照

| 维度 | 初中级运维 | 高级运维 |
|------|-----------|----------|
| 故障处理 | 搜索报错 → 逐条尝试 | 先分类（哪一层）→ 假设-验证 → 收敛定位 |
| 性能优化 | 改参数、重启、加机器 | 先测量（建立基线）→ 找瓶颈（USE 方法）→ 针对性优化 → 验证 |
| 操作方式 | 手工逐台执行 | 幂等脚本 / 自动化平台 / IaC，操作可审计可回滚 |
| 对系统的理解 | 知道命令怎么用 | 知道命令输出的每个数字对应内核哪个计数器 |
| 架构视角 | 单机视角 | 故障域、容量、爆炸半径、依赖链视角 |
| 知识获取 | 博客、教程 | man、内核文档、RFC、源码、论文 |
| 事后动作 | 解决即结束 | 复盘（技术根因 + 流程根因）→ 落成监控规则 / 自动化 |
| 沟通 | "服务器挂了" | 时间线 + 影响面 + 当前状态 + 预计恢复（面向管理层可读） |

### A1.2 能力分层总览（本部分的目录）

| 编号 | 模块 | 依赖的根技术（第一部分） | 权重 |
|------|------|--------------------------|------|
| A2 | Linux 系统深度与性能分析 | 第 2 层 OS 原理 | ★★★★★ |
| A3 | 存储体系深度 | 第 2 层文件系统 / IO | ★★★★☆ |
| A4 | 网络深度进阶 | 第 3 层网络原理 | ★★★★★ |
| A5 | 数据库运维 | 第 2、5 层 | ★★★★☆ |
| A6 | 中间件与网关 | 第 3、5 层 | ★★★★☆ |
| A7 | 虚拟化与云原生深度 | 第 5 层 | ★★★★☆ |
| A8 | 可观测性体系 | 第 2、3、5 层 | ★★★★★ |
| A9 | 安全运维 | 第 2、3 层 | ★★★☆☆ |
| A10 | 高可用与容灾架构 | 全部 | ★★★★★ |
| A11 | 故障处理方法论（SRE） | — | ★★★★★ |
| A12 | 容量规划与成本 | 全部 | ★★★☆☆ |
| A13 | 12 个月进阶路径与资源 | — | — |

---

## A2. Linux 系统深度与性能分析（核心中的核心）

> 高级运维与初级运维最直观的差距就在这里：同一台"卡"的服务器，初级看到的是 top 里一个高数字，高级看到的是一整套可量化的资源使用模型。

### A2.1 先建立性能分析的"方法论"（比工具重要）

**方法一：USE 方法（Brendan Gregg，资源角度）**——对每个资源回答三问：

- **U**tilization（使用率）：资源忙的时间比例
- **S**aturation（饱和度）：资源排队/等待的程度（队列长度、等待时间）
- **E**rrors（错误）：错误计数

**方法二：RED 方法（微服务角度）**——对每个服务看：
- **R**ate（请求速率）、**E**rrors（错误率）、**D**uration（耗时分布）

**方法三： workload characterization（负载画像）**——回答"谁在用、用多少、怎么用的"：
- 是 CPU 密集还是 IO 密集？读多写少还是写多读少？随机还是顺序？大包还是小包？

**方法四：60 秒快速体检（Gregg 的 Linux 性能分析 60 秒）**——顺序执行，形成习惯：

```bash
uptime            # 1/5/15 分钟负载，负载是否超过 CPU 核数
dmesg | tail      # 内核错误：OOM、I/O error、硬件告警
vmstat 1          # r/b 列：CPU 排队与不可中断睡眠（IO 等待）
mpstat -P ALL 1   # 各核负载是否均衡、%soft 软中断占比
pidstat 1         # 找出消耗 CPU/内存/IO 的进程
iostat -xz 1      # %util、await：磁盘是否饱和
free -m           # available 才是关键，不是 free
sar -n DEV 1      # 网卡吞吐与 PPS
sar -n TCP,ETCP 1 # 重传、主动/被动连接数
top               # 综合确认
```

这 10 条命令的价值不在于"执行"，而在于**每条命令的每个输出列你都能解释它对应内核的哪个机制**——这正是第一部分第 2 层知识的用武之地。

### A2.2 CPU 专题：从现象推到机制

**必须掌握的机制**：
- CFS 调度器（新内核为 EEVDF）：vruntime、权重（nice 值）、CPU 亲和性
- 上下文切换：自愿（等 IO/锁）vs 非自愿（被抢占）——`vmstat` 的 `cs` 列
- 运行队列：`vmstat` 的 `r` 列 > CPU 核数 → CPU 饱和
- 中断：硬中断 / 软中断（网络收包的 NET_RX）、中断亲和性（`/proc/irq/*/smp_affinity`）
- CPU 迁移与缓存：进程在核间跳动导致的 cache miss

**排查决策树**：

```
CPU 使用率高（top / vmstat us+sy 高）
├── us 高 → 用户态计算：perf top 找热点函数 → 是否死循环/低效算法/正则回溯
├── sy 高 → 内核态：strace -c 看系统调用频率
│            ├── 频繁 read/write 小块 → IO 模式问题（改缓冲/批量）
│            ├── 频繁 fork/exec → 进程创建风暴（检查脚本/监控 agent）
│            └── 频繁 epoll_wait → 高并发正常形态，看连接数
├── si 高 → 软中断：网络 PPS 高 → 网卡多队列/RSS、RPS/RFS 调优
├── wa 高 → 不是 CPU 问题！是 IO 等待 → 转到 IO 专题
└── st 高 → 虚拟化 steal：宿主机超卖 → 云环境找云厂商或迁虚机
```

**工具链**：`perf top` / `perf record -g` + 火焰图、`pidstat -w`（上下文切换）、`mpstat`、`strace -c -p PID`、`turbostat`（频率与功耗，看 CPU 是否降频）。

**eBPF 初步**（高级必备）：`bpftrace` 一行式定位，例如统计哪个进程在调用哪个系统调用：

```bash
# bpftrace 统计进程级系统调用计数（10 秒）
bpftrace -e 'tracepoint:raw_syscalls:sys_enter { @[comm] = count(); } interval:s:10 { exit(); }'

# off-CPU 分析：谁在睡眠等待（比 on-CPU 更常被忽略）
bpftrace -e 'kprobe:finish_task_switch { @[pid, comm] = count(); }'
```

### A2.3 内存专题：分清三种"内存高"

**必须掌握的机制**：虚拟内存 vs RSS、page cache（页缓存是"可回收的好人"）、匿名页与文件页、LRU 双链表（active/inactive）、swap 与 swappiness、OOM killer 的打分规则（`/proc/[pid]/oom_score_adj`）、THP 透明大页（数据库场景常需关闭）。

**三种"内存高"的判别**（这是面试与实战高频题）：

| 现象 | 判别方法 | 本质 | 处置 |
|------|---------|------|------|
| available 低 + swap 用了 + si/so 持续非零 | `vmstat 1` 看 si/so | 真实内存不足 | 加内存 / 查泄漏 / 调进程内存参数 |
| free 低但 available 高 | `free -m` | page cache 占用（正常且有益） | 不处理 |
| OOM killer 杀进程 | `dmesg -T \| grep -i "out of memory"` + journalctl | 内存耗尽或 cgroup 限额触发 | 看被杀进程与触发源（系统级还是 cgroup 级：K8s 中 Pod 内存 limit 触发的是 cgroup OOM） |

**工具链**：`free`、`vmstat`、`smem -r`（按 PSS 统计真实占用）、`ps aux --sort=-rss`、`pmap -x PID`、`slabtop`（内核 slab）、`/proc/meminfo` 逐行含义（Cached/Dirty/Writeback/SReclaimable…）。

### A2.4 IO 与文件系统专题

**必须掌握的机制**：
- IO 栈全景：`应用 write() → page cache（脏页）→ writeback 内核线程 → 块层（调度器 mq-deadline/bfq/none）→ 设备队列 → 磁盘`
- 三种 IO 模式：缓冲 IO / Direct IO（数据库常用，绕过 page cache）/ 同步 IO（fsync 保证落盘）
- 关键指标：IOPS、吞吐（MB/s）、延迟（await）、队列深度（queue depth 与 NVMe 的关系）
- 文件系统：ext4/xfs 的区别（xfs 更适合大文件高并发、延迟分配；ext4 更保守）、journal 三种模式（data=ordered/writeback/journal）
- 删除大文件不释放空间：文件被打开时 unlink 只减链接数，`lsof | grep deleted` 找到进程

**排查工具链**：

```bash
iostat -xz 1          # %util（利用率）、await（响应 ms）、aqu-sz（队列）
iotop -o              # 哪个进程在产生 IO
pidstat -d 1          # 进程级读写速率（kB_rd/s kB_wr/s）
lsblk -o NAME,TYPE,SIZE,ROTA,SCHED   # 设备布局、是否机械盘、IO 调度器
fio --name=t --filename=/data/t --size=2G --rw=randread \
    --bs=4k --direct=1 --runtime=30 --time_based   # 基准测试（勿在生产数据盘做）
df -hT / df -i        # 空间与 inode（inode 满也会报 No space left）
```

**性能判断经验值**（机械盘随机 4K 约 100—200 IOPS；SATA SSD 数万；NVMe 数十万—百万级；await 机械盘 > 20ms、SSD > 5ms 即需关注——先建立自己环境的基线，绝对值仅供参考）。

### A2.5 内核参数调优：理解而非背诵

高级运维调 sysctl 的原则：**先测量，有假设，改后验证，并记录到配置管理**。最常被问的几组参数：

```bash
# /etc/sysctl.conf 常见条目及其真实含义
net.ipv4.tcp_tw_reuse = 1        # 允许复用 TIME_WAIT（仅客户端方向,4.12+）
net.core.somaxconn = 4096        # listen backlog 上限（应用 backlog 取两者较小值）
net.ipv4.tcp_max_syn_backlog     # 半连接队列
net.core.netdev_max_backlog      # 网卡收包至协议栈的队列
net.ipv4.ip_local_port_range     # 主动连接的源端口范围（出口代理机需调大）
vm.swappiness = 10               # 页面回收时倾向回收 page cache 而非匿名页
vm.overcommit_memory = 0/1/2     # 内存分配策略（Redis 需 1，数据库慎用）
vm.dirty_ratio / dirty_background_ratio   # 脏页比例，影响写入突发与延迟
fs.file-max / fs.nr_open         # 系统级文件句柄；ulimit -n 是进程级
```

**根脉提示**：每个参数都对应第 2 层的一个机制（TIME_WAIT→TCP 状态机；somaxconn→连接队列；swappiness→LRU 回收策略）。不理解机制就调参数 = 玄学。

### A2.6 高级故障排查的通用流程（内化为肌肉记忆）

```
1. 界定范围：影响面多大？何时开始？是否有变更？（80% 故障与变更相关）
2. 建立时间线：监控图表上的拐点 = 故障开始时刻，对照变更记录/发布记录
3. 分层定位：硬件 → 内核 → 系统 → 网络 → 应用 → 依赖（外部服务）
4. 证据优先：先收集（sar 历史、journalctl、tcpdump、perf）再操作，
   避免破坏现场（重启前先抓 vmcore / 保留日志）
5. 恢复优先 vs 根因优先：业务紧急时先恢复（回滚/切流/扩容），再查根因
6. 复盘闭环：根因 → 五问法（连问五个为什么到流程层）→ 改进项落到监控/自动化/规范
```

**SSH 远程排查的惯用证据收集组合**（只读，可放心执行）：

```bash
date; uptime; who -b                      # 当前时间、负载、上次启动时间
ps auxf --sort=-%cpu | head -20           # 进程树 + CPU top
journalctl -p err --since "-2h" --no-pager | tail -50
dmesg -T --level=err,warn | tail -30
ss -s                                     # socket 总览（TCP/UDP 计数）
sar -A -f /var/log/sysstat/saDD           # 当天全部历史指标（sar 的价值在"事后"）
```

### A2.7 systemd 深度：现代 Linux 的"1 号进程"（原版缺失，必须补上）

**为什么重要**：systemd 是 PID 1，它同时承担服务管理、依赖编排、日志（journald）、cgroup 资源管控四大职责——一大半"服务起不来"类故障的答案都在这。

- **Unit 类型全景**：`service`（服务）、`timer`（定时器，替代 crontab 的现代方案——支持 Persistent 补跑错过的任务）、`socket`（按需激活）、`target`（状态分组）、`mount`/`path`
- **服务排障三板斧**：

```bash
systemctl status myapp.service -l --no-pager   # 状态 + 最近日志 + cgroup 内进程
journalctl -u myapp.service -b                 # 本次开机以来该服务全部日志
systemctl cat myapp.service                    # 看实际生效的 unit 文件（含 drop-in 覆盖）
journalctl -u myapp -p err --since "1 hour ago"
journalctl --vacuum-time=7d                    # 日志膨胀治理（或改 /etc/systemd/journald.conf 的 SystemMaxUse）
```

- **"服务挂了自动拉起"的完整真相**：`Restart=on-failure` + `RestartSec=5` + `StartLimitBurst`/`StartLimitIntervalSec`（默认 5 次/10s 内反复失败会进入 failed 不再拉起——很多人配了 Restart 却仍挂，根因在此）
- **常见"起不来"根因清单**（按出现频率）：
  1. unit 文件改了没 `daemon-reload`
  2. `Type=forking` 与实际行为不符（脚本前台运行却声明 forking → systemd 认为启动失败）
  3. `After=/Requires=` 依赖不成立（网络没就绪就启动：加 `After=network-online.target` + `Wants=network-online.target`）
  4. ExecStart 路径/权限/SELinux 上下文问题（`ausearch -m avc` 查拒绝）
  5. 资源限额触发：unit 内 `MemoryMax=` → cgroup OOM（journalctl 里看 memory cgroup OOM）
- **用 systemd 做资源管控**（比手工调 cgroup 正规）：unit 里写 `CPUQuota=200%`（双核）、`MemoryMax=2G`、`LimitNOFILE=65535`、`TasksMax=512`
- **写一个规范的 unit 文件**是高级运维的基本功：

```ini
[Unit]
Description=My App
After=network-online.target
Wants=network-online.target

[Service]
Type=simple                      # 前台进程用 simple；脚本 fork 到后台才用 forking
User=app
ExecStart=/opt/myapp/bin/server --config /etc/myapp/config.yaml
Restart=on-failure
RestartSec=5
StartLimitBurst=0                # 需要无限重试时显式关闭限速
KillSignal=SIGTERM               # 优雅退出信号（默认即 TERM，但显式写出便于审查）
TimeoutStopSec=30                # 超时强杀前给应用的宽限期
MemoryMax=2G
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

### A2.8 硬件层诊断（上层一切诡异问题的最后一层"根"）

**判断原则**：软件层排查无果、多机同时异常、现象"不符合逻辑"（如校验错、随机的段错误）——就要怀疑硬件。诊断顺序：CPU/内存 → 磁盘 → 链路 → 传感器/固件。

```bash
# 磁盘健康（SMART）：重定位扇区数、通电时间、介质错误
smartctl -a /dev/sda | grep -E 'Reallocated|Pending|Uncorrect|Power_On|result'
smartctl -t short /dev/sda && smartctl -l selftest /dev/sda   # 后台自检

# 带外管理（IPMI/BMC）：不需要 OS 活着也能看——硬件故障排查的"上帝视角"
ipmitool sensor list            # 温度/电压/风扇/电源
ipmitool sel list               # 系统事件日志（硬件层的 journalctl）

# 内存错误：ECC 报错会被内核记录（EDAC 框架）
dmesg | grep -iE 'edac|ecc|mce|hardware error'
rasdaemon / ras-mc-ctl --errors     # 持久化的硬件错误统计
journalctl -k | grep -i 'machine check'   # MCE：CPU/内存硬件级故障信号

# PCIe 设备与链路（GPU/NVMe 掉卡排查第一步）
lspci -vvv -s <slot> | grep -E 'LnkSta|LnkCap'   # 链路速率与宽度是否降级（x16 跑成 x1 = 接触/固件问题）
dmesg | grep -iE 'pcieport.*error|AER'            # PCIe 高级错误报告

# GPU（NVIDIA 平台，如 Thor 等计算平台）
nvidia-smi -q | grep -iE 'ecc|retired|remapped'   # 显存 ECC 与坏块重映射
nvidia-smi --query-gpu=temperature.gpu,clocks.sm,power.draw --format=csv -l 5   # 降频/功耗墙监控

# 温度与传感器
sensors                        # CPU/主板温度，过热降频（throttling）的直接证据
```

**硬件故障的典型指纹**（经验法则）：
- 随机进程段错误且机器不定 → 优先怀疑内存（跑 `memtester` 或换位插槽交叉验证）
- IO 延迟周期性飙高 + smart 重定位计数增长 → 磁盘即将损坏，**提前摘盘**而不是等彻底坏
- 网络忽好忽坏无规律 → 换线/换口/看 `ethtool` 的链路协商速率是否在反复跳变
- 整机重启且 OS 日志戛然而止（无 panic 记录）→ 电源/过热/主板问题，看 IPMI SEL

---

## A3. 存储体系深度

### A3.1 全景图：从块设备到业务数据

```
业务数据（文件/对象/表）
  │  文件系统层：ext4 / xfs —— inode、目录项、日志
  │  汇聚层：LVM（PV→VG→LV，快照、在线扩容的来源）
  │  多路径：multipath（SAN 场景路径冗余）
  │  块设备抽象：RAID（软 raid/mdadm 或硬 RAID 卡）
  │  物理设备：HDD / SATA SSD / NVMe
```

**根脉提示**：无论本地盘、云盘（EBS/CBS）还是分布式存储（Ceph RBD），向上暴露的都是"块设备"这一层——这是 UNIX"一切皆文件 + 分层抽象"哲学的直接体现。云盘本质是网络块设备，所以云盘延迟必然高于本地 NVMe，这不是缺陷是物理。

### A3.2 LVM（必须熟练）

```bash
pvcreate /dev/sdb /dev/sdc        # 物理卷
vgcreate vg_data /dev/sdb /dev/sdc  # 卷组（磁盘池）
lvcreate -L 500G -n lv_mysql vg_data      # 线性逻辑卷
lvcreate -i 2 -I 64K -L 1T -n lv_fast vg_data  # 条带卷（类 RAID0）
lvcreate -s -L 50G -n lv_snap /dev/vg_data/lv_mysql  # 快照（备份的前提）
lvextend -r -L +200G /dev/vg_data/lv_mysql  # 在线扩容（-r 同时扩文件系统）
```

高级要点：LVM 快照是 COW（写时复制），快照期间原卷写入放大；快照空间写满即失效；理解这些才知道"为什么快照不能当备份的替代品"。

### A3.3 分布式存储：Ceph（理解架构即可，不要求部署小集群之外的生产调优）

- **核心思想**：CRUSH 算法——数据放置不查中心表，而是**可计算的哈希 + 拓扑感知**（这是"无中心元数据"设计的经典案例）
- 组件：MON（集群成员/Paxos）、OSD（实际存数据，每盘一进程）、MDS（仅 CephFS 需要）
- 三种接口：RBD（块，给虚拟机/云盘）、RGW（对象，S3 兼容）、CephFS（文件）
- 副本 vs 纠删码（EC）的空间/可靠性/性能取舍
- 运维要点：PG 状态健康度（`ceph -s` 中 active+clean 才是健康）、慢盘踢出、reblance 期间的性能下降窗口

### A3.4 备份体系（高级运维的"底线能力"）

- **3-2-1 原则**：3 份数据、2 种介质、1 份异地
- 备份的三个层次：全量 / 增量 / 差异；恢复目标两个指标：**RTO**（多久能恢复）与 **RPO**（能容忍丢多少数据）
- **没验证过恢复的备份等于没有备份**——备份必须定期演练恢复（数据库 restore 演练、整机重建演练）
- 常见工具：`tar`/`rsync`（文件级）、`xtrabackup`/`pg_dump`+WAL（数据库）、`restic`/`borg`（去重加密）、`etcdctl snapshot`（etcd —— K8s 集群的"备份即备份数据库"）

### A3.5 NFS 与网络存储（K8s 共享存储的常客）

- **挂载参数决定行为**：`hard`（默认，IO 失败无限重试——服务端断了客户端进程全部 D 状态挂死）vs `soft`（超时报错——数据一致性风险）；`timeo/retrans`；加 `noatime` 减少元数据写
- 经典故障三件套：
  1. **NFS server 宕机 → 客户端全体 D 状态**：`ps` 里大量 uninterruptible sleep，负载飙高（ uninterruptible 计入 load）——这是"负载 300 但 CPU 空闲"的经典根因之一
  2. **stale file handle**：服务端 export 变更/重启后客户端句柄失效，需重新挂载
  3. **umount 挂死**：有进程占用，`umount -f` → `umount -l`（懒卸载）分级处理
- 排障：`nfsstat -rc`（重传率）、`mount | grep nfs`（确认实际生效的挂载选项）、`rpcinfo -p server`（RPC 服务在不在）

### A3.6 性能测试矩阵（fio）与文件系统修复

**fio 测试矩阵**——评估任何存储（本地盘/云盘/Ceph/NFS）用同一组用例，结果才有可比性：

| 用例 | 参数 | 模拟什么 |
|------|------|----------|
| 4K 随机读 | `--rw=randread --bs=4k --iodepth=32` | 数据库/缓存负载 |
| 4K 随机写 | `--rw=randwrite --bs=4k --iodepth=32` | OLTP 写入 |
| 1M 顺序读 | `--rw=read --bs=1M` | 备份/日志回放 |
| 1M 顺序写 | `--rw=write --bs=1M` | 大文件落盘 |
| 混合 70/30 | `--rw=randrw --rwmixread=70` | 真实业务画像 |

统一加 `--direct=1`（绕过 page cache 才是测设备）与 `--runtime=60 --time_based`（稳态测量，排除缓存预热干扰）。解读时同时看 IOPS、带宽、**延迟 p99**——只看平均延迟的测试报告都是自欺。

**文件系统损坏修复（高危操作，务必先确认再执行）**：

```bash
# 修复前的标准动作：先看日志再决定，修复前能做块级备份最好
dmesg | grep -iE 'ext4|xfs.*error'     # 内核已报告的文件系统错误
xfs_info /data                          # XFS 挂载中只读检查

# ext4：必须卸载（或 ro 挂载）后 fsck
umount /dev/vg/lv && fsck -f /dev/vg/lv        # 交互式，逐项确认
# xfs：xfs_repair（先尝试只读 xfs_check；日志脏时挂载一次让日志回放，再修复）
umount /data && xfs_repair /dev/vg/lv
# 修复失败的最后手段（有备份前提）：xfs_repair -L（丢弃日志，可能丢数据）
```

**df 与 du 结果不一致**：df 大于 du → 已删除但仍被占用的文件（`lsof +L1` 定位）或稀疏文件；du 大于预期 → 稀疏文件实际占用、目录项本身巨大（百万小文件的目录 `rm` 都会卡很久）。

---

## A4. 网络深度进阶

### A4.1 内核网络收发包路径（理解一切网络调优的根）

```
收包：网卡(DMA 到 ring buffer) → 硬中断 → NAPI 软中断(NET_RX)
      → ip_rcv → netfilter PREROUTING → 路由判断
      → 本机：INPUT 链 → socket 接收队列 → 应用 read()
      / 转发：FORWARD 链 → POSTROUTING → dev_queue_xmit
```

每个丢包点都有对应的计数器：`ethtool -S eth0`（驱动级 drop、fifo）、`ip -s link`（RX/TX dropped、overrun）、`netstat -s` 或 `nstat -az`（协议栈级：listen drop、tcp reorder、PRF 快速路径/慢速路径）。

**丢包定位三板斧**：

```bash
ethtool -S eth0 | grep -iE 'drop|err|fifo|miss'   # 网卡/驱动层
ip -s link show eth0                               # qdisc 层
nstat -az | grep -iE 'drop|fail|overflow|listen'   # 协议栈层
tc -s qdisc show dev eth0                          # 队列规则
```

### A4.2 高级抓包分析（高级运维的硬功夫）

目标：拿到一个 pcap，不依赖专家系统也能讲出"谁、何时、为何"。

**必练场景**（在测试环境制造并抓包验证，是最高效的学习方式）：

1. **完整 TCP 生命周期**：握手 → 数据 → 指数退避重传 → 四次挥手 → TIME_WAIT
2. **慢启动与拥塞窗口增长**：观察数据段节奏的变化
3. **连接被拒**：RST 的两种来源（端口未监听 vs 防火墙 REJECT）——包长与内容特征不同
4. **静默丢包**：无 RST，只是客户端反复重传 SYN 或数据——通常是中间设备 DROP（安全组/防火墙默认丢弃）
5. **MTU 问题**：大包卡死小包正常，`ping -M do -s 1472` 探测路径 MTU，抓包看是否依赖分片或被丢
6. **DNS 故障**：响应延迟、NXDOMAIN vs SERVFAIL vs 超时的区别
7. **TLS 握手失败**：ClientHello 后无 ServerHello（中间拦截）、协议版本/套件不匹配

```bash
# 常用抓包模板
tcpdump -i eth0 -nn -w /tmp/issue.pcap port 443 and host 10.0.0.5   # 先落盘再分析
tcpdump -i eth0 -nn 'tcp[tcpflags] & (tcp-rst) != 0'                 # 只看 RST
tcpdump -i any -nn port 53                                           # DNS（注意 -i any 在 SSH 场景会抓到自己）
```

**经验**：线上抓包先 `-w` 保存再离线分析；加 `-s 0`（默认已是）取完整包；限定 host/port/filter 缩小范围，避免高流量场景把机器抓挂。

### A4.3 云原生网络：运维新战场

- **容器网络模型**：veth pair + 网桥（docker0）是根；`docker network`/CNI 都是它的编排封装
- **K8s 网络插件三大流派**：
  - overlay：Flannel VXLAN（封包解包开销 ~10% 上下，跨主机通用）
  - 三层路由：Calico BGP（无封包开销，要求机房支持 BGP 或全互联）
  - ebpf：Cilium（绕过 iptables/conntrack，性能与可观测性兼得）
- **Service 的实现**：kube-proxy 的 iptables 模式 vs ipvs 模式（为什么大规模集群必须换 ipvs：iptables 规则线性匹配，规则数上千后更新与匹配都变慢）
- **conntrack 表满**是容器集群经典故障：`dmesg` 报 `nf_conntrack: table full`，调 `nf_conntrack_max` 或换 Cilium
- 排障命令链：`crictl logs` → Pod IP 直连测试 → `ipvsadm -Ln` / `iptables-save | grep -i <svc>` → 宿主机 tcpdump 对比进出

### A4.4 DNS 与证书排障（被低估的高频故障源）

```bash
# DNS 全链路：本地 hosts → nsswitch → resolver → 缓存 → 递归
dig +short www.example.com            # 结果
dig www.example.com +trace            # 从根开始完整递归过程
dig @10.0.0.2 www.example.com         # 指定 DNS 服务器对比（区分权威/缓存问题）
dig -x 1.2.3.4                        # 反向解析
# 证书三件套
openssl s_client -connect host:443 -servername host 2>/dev/null | openssl x509 -noout -dates -subject -issuer
echo | openssl s_client -connect host:443 2>/dev/null | grep -E 'Verify return code'
```

经验：证书问题的 90% 是时间不对（NTP）、SAN 不匹配、中间证书缺失、链不完整这四类。

### A4.5 链路层与多网卡：bonding / bridge / vlan

- **bond（链路聚合）七种模式实战只记三种**：
  - `active-backup`（主备，最常用——不要求交换机配置，容错首选）
  - `802.3ad`（LACP，需要交换机侧同步配置，带宽叠加）
  - `balance-rr`（轮询，看似带宽叠加但会产生**乱序**，TCP 性能反而可能下降——慎用）
- **网桥（bridge）**：虚拟化/容器的宿主机标配——物理网卡挂到网桥，虚拟机/容器 veth 再挂网桥，本质是软件交换机（`brctl show` / `bridge link`）
- **vlan 子接口**：`eth0.100` 命名，vlan id 与交换机 trunk 口对应；K8s 里 Flannel host-gw、Calico BGP 都直接跑在物理网上
- 排障要点：`ethtool bond0`（看主备状态）、`cat /proc/net/bonding/bond0`（每次切换事件都有记录——网络"闪断"的取证处）

### A4.6 全链路排障流程图（"这台机器连不上那个服务"总纲）

```
第一层 应用：curl -v --connect-timeout 3 http://target:8080/test
  ├── connection refused   → 对端没监听 / 防火墙 REJECT → 跳到第三层
  ├── timeout              → 静默丢包（安全组/路由不通） → 跳到第二层
  └── 能连但 5xx/慢        → 不网络问题，转应用层排查
第二层 本机出口：
  ip route get <target>            # 路由选路对不对
  ping <target>                    # IP 层可达性（先看 ICMP 是否被禁）
  mtr -n -c 20 <target>            # 逐跳看丢包在哪一跳（区分本端/中间/对端）
  ip link show; ethtool eth0       # 本机链路状态、错包计数
第三层 对端与中间设备：
  对端 ss -lntp | grep 8080        # 真的在监听？监听 127.0.0.1 还是 0.0.0.0？
  对端 nstat -az | grep -i drop    # 协议栈是否丢（backlog 满/conntrack 满）
  防火墙规则核对（iptables-save / 云安全组 / K8s NetworkPolicy 三处都要查）
第四层 实锤取证：
  两端同时 tcpdump -w 各抓一份，按五元组过滤对比
  —— 有去无回 = 回程路由/防火墙；有回未到 = 中间丢；
  —— 握手成功数据重传 = 链路质量（MTU/丢包/缓冲区）
```

这张图的用法：任何"连不通"都从第一层进入，按返回信号分流，**每一步的结论都是可验证的假设**，而不是碰运气换命令。

---

## A5. 数据库运维（MySQL 为主，兼通 PostgreSQL）

### A5.1 MySQL/InnoDB 核心机制（运维必须懂的部分）

- **页与行**：16KB 页、B+ 树聚簇索引（主键即数据）——这解释了为什么"主键最好自增"（顺序插入避免页分裂）和"为什么不推荐 select \*"（回表与传输）
- **redo log / undo log / binlog** 三种日志的职责：
  - redo（InnoDB 层，崩溃恢复，WAL 机制）
  - undo（回滚 + MVCC 旧版本）
  - binlog（Server 层，复制与恢复的根）
  - 两阶段提交保证 redo/binlog 一致
- **MVCC 与隔离级别**：RR 下的间隙锁、长事务的危险（undo 链膨胀、锁持有）——`information_schema.innodb_trx` 查长事务是日常
- **刷脏与 IO**：innodb_io_capacity、change buffer、double write——数据库 IO 调优都在这几个参数上

### A5.2 运维核心操作（必须形成 SOP）

```sql
-- 只读巡检的常用 SQL（安全，可直接用）
SHOW ENGINE INNODB STATUS\G        -- 死锁、脏页、信号量等待
SELECT * FROM information_schema.INNODB_TRX ORDER BY trx_started;  -- 长事务
SELECT * FROM sys.statement_analysis ORDER BY exec_count DESC LIMIT 10;  -- TOP SQL（sys schema）
SHOW MASTER STATUS\G / SHOW SLAVE STATUS\G   -- 复制位点与延迟（8.0.22+ 为 SHOW REPLICA STATUS）
SHOW GLOBAL STATUS LIKE 'Threads_%';         -- 连接水位
```

- **备份恢复**：xtrabackup 物理备份原理（redo 追赶 + 全量拷贝）、mysqldump 适用小库、binlog 点恢复（`mysqlbinlog --start-position --stop-position | mysql`）
- **主从复制排障**：`Seconds_Behind_Master` 反映的是 **SQL 线程回放延迟**（按事件时间戳估算）；IO 线程断开时它不再增长、会**低估真实延迟**——判断复制健康要同时看 `Slave_IO_Running / Slave_SQL_Running / Retrieved_Gtid_Set 与 Executed_Gtid_Set 的差值`；主从数据漂移检查 `pt-table-checksum`、修复 `pt-table-sync`
- **慢查询分析**：slow log + `pt-query-digest`，先看 rows_examined/rows_sent 比值判断索引问题
- **连接数打满**：先 `kill` 空闲 Sleep 连接救急（需授权），根因常是应用连接池未释放或突增流量

### A5.3 Redis 运维要点

- 内存淘汰策略 8 种（noeviction/allkeys-lru/volatile-lru…）与业务匹配
- 持久化：RDB（快照）与 AOF（追加）取舍、aof 重写 fork 的内存翻倍风险（`info memory` 看 `latest_fork_usec`）
- 大 key / 热 key 排查：`redis-cli --bigkeys`、`--hotkeys`
- 主从 + 哨兵（sentinel）的故障转移过程；集群模式 slot 迁移的运维坑
- 经典故障：`KEYS *` 造成阻塞（用 SCAN）、swap 被触发导致延迟雪崩（Redis 必须绑定内存且关 swap）

### A5.4 PostgreSQL（与 MySQL 对照着学，效率翻倍）

**架构差异速记**（理解了差异就理解了两者的运维重心不同）：

| 维度 | MySQL/InnoDB | PostgreSQL |
|------|--------------|------------|
| 旧版本数据 | undo log（回滚段） | **新版本行直接留在表内**（元组多版本） |
| 代价 | 回滚快 | **VACUUM 必须清理死元组**（PG 运维的核心矛盾） |
| 复制 | binlog 逻辑复制为主 | 物理复制（WAL 流）为主 + 逻辑复制 |
| 扩展性 | 插件生态一般 | 类型/算子/扩展极强（PostGIS、TimescaleDB） |

**PG 运维必须盯的三件事**：

1. **autovacuum 是否跟上**：长事务会阻止 vacuum 清理旧版本 → 表膨胀（bloat）。`pg_stat_user_tables` 的 `n_dead_tup`、`SELECT * FROM pg_stat_activity WHERE state <> 'idle'` 查长事务（`xact_start` 很久的）——**长事务是 PG 的头号杀手**
2. **复制槽（replication slot）积压**：`pg_replication_slots` 的 `wal_keep` 持续增长说明备库没消费——磁盘最终被 WAL 撑爆（经典事故：备库下线忘删 slot）
3. **连接模型**：PG 每连接一个进程（不像 MySQL 线程），几千裸连接会把内存/进程数打爆 → **必须前置 PgBouncer**（连接复用）

```sql
-- 只读巡检常用
SELECT pid, now()-xact_start AS xact_age, state, query FROM pg_stat_activity
  WHERE xact_start IS NOT NULL ORDER BY xact_age DESC LIMIT 5;   -- 长事务
SELECT relname, n_live_tup, n_dead_tup FROM pg_stat_user_tables
  ORDER BY n_dead_tup DESC LIMIT 10;                             -- 死元组/膨胀
SELECT slot_name, active, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn))
  FROM pg_replication_slots;                                     -- 复制槽积压
```

- 备份与 PITR：`pg_basebackup`（物理基线）+ WAL 归档（`archive_command`）= 任意时间点恢复；逻辑备份 `pg_dump -Fc`（小库）
- 高可用事实标准：**Patroni + etcd**（自动故障转移，与 K8s 生态亲和）；云上用托管服务时重点看复制延迟与连接数水位

---

## A6. 中间件与网关

### A6.1 Nginx：从配置工到理解模型

高级阶段要能回答"这条配置为什么这样写"而不是"抄这份配置"：

- **进程模型**：master + 多 worker（每个 worker 单线程 epoll 事件循环）——理解了这个，就理解了 `worker_processes auto`（匹配核数）、`worker_connections`（单 worker 连接上限）、为什么 reload 平滑（master 重建 workers，旧 worker 处理完存量连接退出）
- **反向代理与缓冲**：`proxy_buffering on` 时 Nginx 先收满再转发的意义（保护后端慢消费者）；`proxy_read_timeout` 与后端慢接口的关系（504 的来源链：`client ← nginx(60s) ← upstream`）
- **keepalive 到上游**：`upstream` 块中的 `keepalive` + `proxy_http_version 1.1` + `proxy_set_header Connection ""`——不做这条，高 QPS 下后端 TIME_WAIT 堆积是必然
- **排障路径**：`error_log` 的 level、`$upstream_response_time` 与 `$request_time` 的差值 = Nginx 自身处理耗时（定位是后端慢还是网关慢的关键字段，必须写进 log_format）
- 四层负载（stream 模块）、TLS 终止、限流（`limit_req` 令牌桶）与熔障（`max_fails`/`fail_timeout`）

### A6.2 负载均衡技术选型对比（面试与架构高频）

| 维度 | LVS(DR/NAT) | Nginx(stream) | HAProxy |
|------|-------------|---------------|---------|
| 层级 | L4 内核级(netfilter) | L4 用户态 | L4/L7 |
| 性能 | 最高（内核转发不进用户态） | 高 | 高 |
| 功能 | 简单（转发为主） | 一般 | 最强（健康检查/统计/ACL） |
| 常见用法 | 最前端抗量 | 已有 Nginx 顺带四层 | 中间层精细控制 |

架构惯例：**LVS/云 SLB（四层）→ Nginx/HAProxy（七层）→ 应用**，逐层收窄、职责分离。

### A6.3 消息队列（Kafka / RabbitMQ）

- Kafka 运维核心概念：partition（并行单位）、replica（AR/ISR）、offset、rebalance；**消费延迟（lag）是核心监控指标**（`kafka-consumer-groups.sh --describe` 或 Burrow/exporter）
- RabbitMQ：queue 长度、unacked、内存/磁盘水位 alarm（触发会阻塞发布）；`rabbitmqctl list_queues name messages consumers`
- 通用故障模式：消费者 hang → unacked 堆积 → 队列雪崩；分区脑裂（Kafka 旧版依赖 ZK 的场景）；磁盘满 broker 拒绝写入

### A6.4 Elasticsearch 与 ZooKeeper（日志平台与协调服务的底座）

**Elasticsearch 运维三查**：

```bash
curl -s localhost:9200/_cluster/health?pretty    # green/yellow/red（分片副本是否齐全）
curl -s localhost:9200/_cat/indices?v&s=store.size:desc | head   # 哪个索引在吃磁盘
curl -s localhost:9200/_cat/nodes?v&h=name,heap.percent,disk.used_percent,cpu  # 资源水位
```

- 必懂的机制：分片（shard）是移动与恢复的单位（规划好主分片数，建后不可改）、master 节点专职（防脑裂：`discovery.zen.minimum_master_nodes` 或 7.x 自动）、**磁盘水位线**（85% 停分配新分片、90% 迁移分片、95% 全部只读——"突然写不进"的经典根因，解锁：`PUT _all/_settings {"index.blocks.read_only_allow_delete": null}` 后先清磁盘）
- **mapping 爆炸**：字段数无上限增长（日志字段没治理）→ cluster state 膨胀 → master 不稳定；治理：索引模板限制 `index.mapping.total_fields.limit`、日志侧结构化收敛字段
- ILM（索引生命周期）：hot→warm→cold→delete 自动流转，日志场景必配

**ZooKeeper / 协调服务常识**（Kafka 旧版、HBase、不少自研系统的依赖）：
- 数据模型：znode 树 + watch 通知；session 超时与临时节点（服务发现的根：节点挂 → session 过期 → 临时 znode 自动删除）
- 经典故障：**GC 停顿/session 超时导致"假死"**——进程活着但被集群除名（客户端报 "session expired"）；ensemble 半数以上存活才可用，3/5 节点部署，**千万不要偶数台**
- 排障：`echo srvr | nc zk1 2181`（四字命令看角色与延迟）、`echo stat | nc zk1 2181`

---

## A7. 虚拟化与云原生深度

### A7.1 虚拟化原理（容器时代仍需理解的老根）

- CPU 虚拟化：硬件辅助（Intel VT-x / AMD-V）+ KVM 内核模块
- 内存虚拟化：EPT/NPT 影子页表；I/O 虚拟化：virtio 半虚拟化（性能优于全模拟）
- QEMU/KVM/libvirt 三者关系：KVM（内核态加速）+ QEMU（用户态设备模拟）+ libvirt（管理 API，virsh 命令）
- 热迁移原理：内存预拷贝 + 脏页追踪 + 最后一次极短停顿切换

### A7.2 Kubernetes 进阶：每个概念问一句"底层是什么"

| K8s 概念 | 底层实现 | 排障入口 |
|----------|----------|----------|
| Pod | 一组共享 network namespace 的容器进程 | `crictl ps -a`、宿主机 `ps` |
| 资源限制 | cgroup v2（cpu.max / memory.max） | 宿主机 `/sys/fs/cgroup/.../cpu.max`、OOM 事件 |
| Service | iptables/ipvs 规则 + kube-proxy | `ipvsadm -Ln`、`iptables-save` |
| Ingress | Ingress-Controller（本质是 Nginx 等） | controller Pod 日志 |
| ConfigMap/Secret | tmpfs 卷挂载（volumeMount） | 容器内对应路径文件 |
| scheduler | 谓词/打分（亲和性、污点容忍、资源请求） | `kubectl describe pod` 的 Events |
| etcd | Raft 共识的 KV 存储 | `etcdctl endpoint health`、磁盘 IO！ |

**Pod 排障标准流程**（脑中要有这张图）：

```
kubectl get pod → 状态分类：
├── Pending     → describe 看 Events：调度失败？资源不足/亲和不满足/PVC 未绑定
├── CrashLoopBackOff → 上一个容器退出：logs --previous 看退出原因（代码崩溃/配置错/OOMKilled）
├── ImagePullBackOff → 镜像名/凭证/仓库网络
├── Running 但不通 → exec 进去自测 → Service/Endpoints 是否就绪（readinessProbe 未过则 endpoints 为空）
└── OOMKilled → describe 里 lastState 看 exit code 137；宿主机 dmesg 看 cgroup OOM
```

**集群级三大经典故障**：
1. etcd 磁盘 IO 慢 → 整个集群 API 变慢/抖动（etcd 对 fsync 延迟极敏感）
2. 大量节点 NotReady → kubelet 问题/容器运行时卡死/网络组件挂
3. DNS（CoreDNS）故障 → 一切"服务发现失败"类表象的常见根因（Pod 内 nslookup 验证）

### A7.3 K8s 安全基线

- RBAC：最小权限原则，禁止把 `cluster-admin` 绑给 ServiceAccount；定期审计 `kubectl get clusterrolebindings`
- PodSecurity：禁止 privileged/hostNetwork/hostPath 滥用
- 准入控制：镜像仓库白名单、必填资源限制（LimitRange/ResourceQuota）
- Secret 加密：etcd 静态加密 + KMS 接入

### A7.4 Docker 深度：镜像、分层与运行时（K8s 之前必须先吃透这层）

- **镜像 = 分层只读 tar + 元数据清单**：每条 Dockerfile 指令生成一层；容器 = 镜像只读层 + 一个可写层（写时复制）。**分层缓存规则**：层内容不变（指令与上下文文件 hash 不变）才复用——所以 Dockerfile 里"少变的放前面（装依赖），常变的放后面（拷代码）"不是风格而是性能工程
- **运行时架构**：`docker` 命令（CLI）→ `containerd`（容器生命周期守护进程）→ `containerd-shim`（每容器一进程，dockerd 重启容器不死）→ `runc`（真正调 namespace/cgroup 创建容器）。K8s 世界里 dockerd 被去掉，kubelet → CRI → containerd（或 CRI-O）。**排查容器问题最终都要落到 `crictl`/`ctr` 与宿主机 `runc` 层**
- **日常深排障命令**：

```bash
docker inspect --format '{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}' <ctr>  # 退出原因三要素
docker inspect <ctr> | grep -A5 LogConfig      # 日志驱动与大小上限
nsenter -t $(docker inspect -f '{{.State.Pid}}' <ctr>) -n ss -antp   # 不进容器直接看它的网络栈
docker events --since 10m                      # daemon 实时事件（被谁 kill 的取证）
du -sh /var/lib/docker/overlay2/* | sort -h | tail   # 磁盘被哪个容器可写层吃掉
```

- **日志膨胀经典事故**：默认 json-file 驱动**无轮转**，狂写日志的容器把宿主机磁盘打满 → 全机服务异常。根治：`/etc/docker/daemon.json` 配 `{"log-driver":"json-file","log-opts":{"max-size":"100m","max-file":"3"}}` 后重启（注意该配置只对新容器生效）
- 磁盘治理：`docker system prune -af --volumes`（高危：连卷一起删，执行前列出确认）分项清理：`image prune -a`（无容器引用的镜像）、`builder prune`（构建缓存）、`volume ls -f dangling=true`
- 无 root 环境与安全替代：Podman（rootless、无守护进程）、**别再挂 /var/run/docker.sock 进容器**（等于给容器宿主机 root）

### A7.5 K8s 存储与弹性伸缩

**存储（PV/PVC/StorageClass）**：
- 流转关系：PVC（应用申请）→ StorageClass（动态供给模板）→ PV（实际卷）；`accessModes`（RWO/ROX/RWX）与底层实现能力必须匹配（多数块存储只支持 RWO——两 Pod 挂同一 RWO 卷就会 Multi-Attach 报错卡 Pending）
- StatefulSet 的 `volumeClaimTemplates`：每副本一个独立 PVC，Pod 重建重调度后**数据跟随 PVC 而不是 Pod**——有状态应用上 K8s 的关键
- CSI 是一切存储插件的接口规范（Ceph CSI、云盘 CSI、NFS CSI）；排障链：`kubectl describe pvc`（绑定卡在哪）→ `kubectl get volumeattachment`（Attach 阶段）→ 节点 kubelet 日志（Mount 阶段）
- **节点 NotReady 后卷的"悬挂"**：默认 6 分钟（volumeattachment 的 timeouts）才强制分离——这就是"Pod 迁移后新节点一直 ContainerCreating"的常见根因

**弹性伸缩三件套**：
- **HPA**（横向）：基于 CPU/内存/自定义指标（QPS）自动扩缩副本；关键参数 `targetCPUUtilizationPercentage` 与行为（scaleDown 默认很保守，5 分钟稳定窗口——理解这个就不会觉得"HPA 不灵"）
- **VPA**（纵向）：调 request（会重启 Pod，一般只用于推荐值不自动应用）
- **KEDA**：基于消息队列 lag 等外部指标伸缩（消费者场景的正解）
- 前提文化：**没有 request/limit 的 Pod 不许上线**——它既是调度依据，也是 QoS 分级依据（Guaranteed > Burstable > BestEffort，节点资源紧张时从 BestEffort 开始驱逐）

---

## A8. 可观测性体系（高级运维的"日常主战场"）

### A8.1 三大支柱的本质

```
Metrics（指标）  —— 回答"现在系统什么状态"（聚合值、低成本、适合告警与趋势）
Logging（日志）  —— 回答"某次请求/事件发生了什么"（明细、高成本、适合定位）
Tracing（追踪）  —— 回答"这次请求慢在哪一环"（跨服务因果链）
```

三者成本与用途相反：指标便宜适合全天候，日志昂贵适合事后取证，追踪解决跨服务定位。选型永远先问"要回答什么问题"。

### A8.2 Prometheus 体系深入

- **拉模型与 export 范式**：一切可监控对象最终表现为 HTTP `/metrics` 文本——这又是 UNIX 文本流哲学的回归
- 四种指标类型（Counter/Gauge/Histogram/Summary）与**为什么平均耗时是谎言**（必须用 Histogram 分位数，p99 才代表尾部体验）
- PromQL 必练：

```promql
# 服务 5 分钟窗口的 P99 延迟
histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service))

# QPS 与错误率
sum(rate(http_requests_total[5m])) by (service)
sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))

# 单机 CPU 饱和度（USE 方法落地）
sum(rate(node_cpu_seconds_total{mode!="idle"}[5m])) by (instance) / count by (instance)(node_cpu_seconds_total{mode="idle"})
```

- 服务发现：static → file_sd → consul/kubernetes_sd → 远端动态注入——监控对象随环境自动伸缩
- 长期存储：VictoriaMetrics / Thanos / Mimir 的取舍（远程存储接口是统一抽象层）

### A8.3 告警体系设计（比采集更难的是"该叫谁"）

- **告警分级**：P0（打电话，SLO 燃尽加速）→ P1（IM 群 @）→ P2（工单）→ P3（周报复盘）
- **告警必须基于症状而非原因**（用户可见的失败才叫人：错误率、延迟、可用性；CPU 高这种原因型指标放 dashboard 不放告警）
- **SLO 与错误预算**：定义 99.9% 可用 → 30 天预算 43 分钟不可用；预算燃尽 → 冻结发布优先修稳定性——这是 SRE 与传统运维的分水岭实践
- 反模式清单：告警风暴（一个根因 500 条告警）、只升不降的阈值、无人认领的告警（应自动静默或删除）
- 现代实践：告警即代码（Alertmanager/Rule 存 Git，评审后生效）、基于日志的告警（Loki Ruler）、告警自带 runbook 链接

### A8.4 日志体系

- 采集：Filebeat/Fluent Bit（轻量）→ Kafka（削峰）→ Logstash/Vector（解析富化）→ ES/Loki（存储检索）
- **Loki 与 ELK 的取舍**：Loki 只索引标签不索引全文、便宜、与 Prometheus 标签体系一致；ELK 全文检索强但成本高——大流量场景混合用（Loki 机器日志 + ES 业务审计）
- 结构化日志规范（JSON 字段统一：time/level/service/trace_id/…）比任何工具选型都重要——这是从源头治理

### A8.5 OpenTelemetry（可观测性的统一根）

三大信号（metrics/logs/traces）统一 SDK + 统一 Collector + 统一 `trace_id` 关联。趋势已定：新项目直接上 OTel，不绑定任何后端厂商。运维要掌握：部署 Collector、配置采样策略（头部/尾部采样——尾部采样才能保留错误请求全量链路）。

---

## A9. 安全运维

### A9.1 安全基线（CIS Benchmark）

- 最小化安装、关闭无用服务（`systemctl list-unit-files --state=enabled` 定期审）
- SSH 加固：禁 root 直接登录、禁密码认证（仅公钥）、限制来源 IP、`MaxAuthTries`、必要场景跳板机/堡垒机
- 账号治理：删除无用账号、密码策略（`chage`、pam pwquality）、sudo 精细化授权（`visudo`、白名单命令）
- 内核参数加固：`kernel.kptr_restrict`、`randomize_va_space=2`、禁用核心转储给不可信用户

### A9.2 漏洞与补丁管理流程

```
漏洞情报（CVE 订阅/厂商通告）→ 影响面盘点（哪些机器装了受影响组件，依赖 CMDB/资产库）
→ 评估（可利用性/暴露面/业务影响分级）→ 测试环境验证补丁 → 变更窗口灰度更新
→ 复扫确认 → 记录闭环
```

经验：运维的护城河不是"会打补丁"，而是**资产台账准确**（不知道自己有什么，就永远在救火）。

### A9.3 审计与入侵排查（IR 基础）

```bash
# 只读排查组合（怀疑主机被入侵时，先保全证据再分析，切勿急着重启）
last -F / lastb                  # 登录成功/失败记录
grep -i accepted /var/log/auth.log        # SSH 成功登录的来源
journalctl -u ssh --since "-7d"
ls -lat /etc/cron* /var/spool/cron/       # 计划任务篡改（挖矿最常见持久化点）
cat ~/.ssh/authorized_keys                # 新增公钥后门
ps auxf | grep -vE '\[' ; netstat -antp  # 异常进程与外连（挖矿/反弹shell）
find / -mtime -3 -type f -perm -u+x 2>/dev/null | grep -vE '^/(proc|sys)'  # 近 3 天新增可执行文件
auditctl / ausearch             # auditd 细粒度审计（高级）
rpm -Va / debsums               # 包完整性校验
```

### A9.4 防火墙与网络策略

- nftables（iptables 的继任者，规则集原子加载）；容器/云原生场景的 NetworkPolicy（默认拒绝、按命名空间放行）
- 证书体系：内网 CA（自建或 Vault PKI）、证书自动轮换（cert-manager）、mTLS（服务间双向认证，Istio/Linkerd 的底层能力）

---

## A10. 高可用与容灾架构

### A10.1 可用性的数学（先会算，再谈设计）

- N 个 9 的真实含义：99.9% = 年停机 8.76 小时；99.99% = 52.6 分钟；99.999% = 5.26 分钟
- **串联可用性相乘、并联可用性补集**：A总 = 1 − Π(1 − Ai)。前端 99.9% × DB 99.9% = 99.8%——依赖越多越脆弱，**可用性上限由最弱的依赖决定**
- 结论：想上 4 个 9，靠单点加固不可能，必须冗余 + 自动切换

### A10.2 高可用设计原则

- **消除单点**：无状态层（横向冗余 + 负载均衡 + 健康检查自动剔除）；有状态层（主从复制 + 自动故障转移：MySQL MGR/Orchestrator、Redis Sentinel、etcd/Patroni for PG）
- **故障域隔离**：机房 → 可用区 → 机架 → 主机 → 实例，跨域部署；防止"同机房断电一锅端"
- **爆炸半径控制**：发布分批、灰度比例、功能开关（feature flag）随时降级
- **超时与重试体系**（微服务故障雪崩的头号根因）：所有调用必须设超时；重试必须有限次数 + 指数退避 + 抖动（jitter），且**只重试幂等操作**；级联故障的解药：熔断（circuit breaker）、舱壁隔离（bulkhead）、快速失败
- **优雅启停**：启动要 readiness probe（没就绪不接流量）；停止要处理 SIGTERM（处理完存量请求再退，K8s 默认给 30s 宽限期）

### A10.3 容灾（DR）与演练

- 容灾等级：冷备（数据定期复制，恢复按天计）→ 温备（设备就绪，恢复按小时）→ 热备（双活，分钟级）→ 同城双活 / 异地多活
- RTO/RPO 是设计输入不是口号：按业务分级（核心交易 RPO≈0、边缘查询 RPO 可小时级）
- **混沌工程**：把"故障一定发生"当公理，主动注入故障验证韧性（ChaosBlade/Chaos Mesh/LitmusChaos）；先在测试环境、从"杀单 Pod"这种最小爆炸半径开始

### A10.4 keepalived 实战（自建集群 VIP 漂移的标准件）

```
# /etc/keepalived/keepalived.conf（MASTER 侧，BACKUP 把 state/priority 调低即可）
vrrp_instance VI_1 {
    state MASTER              # 初始角色，真正决定谁是主的是 priority
    interface eth0
    virtual_router_id 51      # 同一广播域内多组 keepalived 必须唯一
    priority 100              # 抢占仲裁值（BACKUP 设 90）
    advert_int 1              # 心跳间隔 1s
    authentication { auth_type PASS auth_pass <secret> }
    virtual_ipaddress {
        192.168.1.100/24 dev eth0    # 对外服务的虚拟 IP（VIP）
    }
    notify_master "/etc/keepalived/notify.sh master"   # 漂移时钩子（切换日志/触发重载/发通知）
    notify_backup "/etc/keepalived/notify.sh backup"
}
```

**keepalived 三个经典坑**：
1. **脑裂**：两台都认为自己是 MASTER（交换机禁用了 VRRP 组播）→ 修法：`unicast_src_ip/unicast_peer` 改单播，或用仲裁脚本
2. **VIP 漂移了但服务没跟上**：keepalived 只管 IP 不管应用——必须配 `vrrp_script`（真实健康检查，如 `curl -f localhost:8080/healthz`）+ `track_script`，检查失败主动降级
3. **云环境广播限制**：公有云 VPC 大多不允许 VRRP——用云厂商的 SLB/浮动 IP 方案，不要硬上 keepalived

**验证方式（只读）**：`ip addr show eth0` 看 VIP 是否在本机；`tcpdump -i eth0 vrrp` 看心跳报文；拔线/停服务（在测试环境）观察切换时间是否达到设计值。

---

## A11. 故障处理方法论（SRE 实践）——高级运维的"软实力硬标准"

### A11.1 事件响应流程

```
告警触发 → 确认与升级（响应 SLA：P0 电话 5 分钟）
→ 止血优先（回滚/切流/扩容/降级——按预案执行）
→ 明确事件指挥（IC）与沟通角色：处理人专心修，沟通人对外同步
→ 定时广播进展（P0 每 30 分钟一条，固定模板）
→ 解决与验证 → 复盘
```

**对外通报模板**（背下来，紧急时直接填空）：

> 【P1】XX 服务部分用户请求失败
> 影响：影响范围 X% 用户，自 HH:MM 起
> 现状：已定位为 XXX，正在执行 XXX
> 下次更新：HH:MM

### A11.1.1 事件分级标准（先分级，才能谈响应 SLA）

| 级别 | 定义 | 典型例子 | 响应要求 | 通报要求 |
|------|------|----------|----------|----------|
| P0 | 核心功能全量不可用/资损/数据丢失 | 支付全挂、机房级故障 | 电话叫醒，5 分钟响应，全员到位 | 立即通报管理层，30 分钟一次进展 |
| P1 | 核心功能部分用户不可用，无绕过方案 | 某机房 30% 请求失败 | IM @值班 + 电话备份，10 分钟 | 通报相关方，1 小时一次 |
| P2 | 非核心功能异常或有绕过方案 | 报表慢、某边缘接口报错 | 工作时间处理，30 分钟 | 记录工单，无需实时通报 |
| P3 | 隐患类 | 磁盘水位 80%、证书 30 天到期 | 排期处理 | 周报汇总 |

**升级原则写进制度**：值班员 15 分钟内无法判断影响面 → 无条件升一级；宁可事后降级，不可事后追认"其实早就该叫人"。

### A11.2 无责复盘（Blameless Postmortem）

复盘对象是**系统与流程**，不是人（一旦追责，之后没人敢报告问题，组织就失去了故障数据的来源）。模板五要素：

1. 时间线（检测 → 响应 → 处置动作 → 恢复，标注各环节耗时）
2. 影响面（量化：错误率、用户数、资损）
3. 根因分析（五问法连问到流程/设计层；区分"技术根因"与"流程根因"）
4. 做得好的 / 不够好的（检测是否及时？预案是否存在？）
5. 改进项（负责人 + 截止日期；**必须落成代码/配置/监控**，否则下次复发）

复盘金句：**故障是预先存在的设计缺陷，触发条件只是让它现形。**

### A11.3 On-call 与 toil 治理

- on-call 轮值：双人制（主/副）、交接文档、recurring 死循环告警必须治理
- **toil（琐事）统计**：手工、重复、无长期价值的事务若占 >30% 工时，就必须自动化——这是"运维 → 运维开发"转型的原始驱动力（见第三部分）

---

## A12. 容量规划与成本优化

- 容量方法：压测（定位单实例极限）→ 建模（QPS/实例 → 集群容量）→ 水位线（安全水位 60—70%，留出单机故障 + 流量抖动余量）→ 提前扩容（资源交付有周期，容量规划的本质是"提前量管理"）
- 常用压测工具：`wrk`/`hey`（HTTP）、`sysbench`（DB）、`k6`（场景化脚本）
- 成本优化三板斧：资源画像（低利用率机器缩配/回收）、混部（离线任务填低谷）、存储分级（热 NVMe/温 SSD/冷对象存储）
- FinOps 意识：云账单按团队/服务分摊展示，让人人看见成本——看不见的成本永远不会被优化

---

## A13. 高级运维 12 个月进阶路径

| 阶段 | 月份 | 主攻 | 产出验收标准 |
|------|------|------|--------------|
| 一 | 1—3 | A2 性能分析体系 | 能独立完成一次线上性能问题全流程定位并写出带火焰图的复盘报告 |
| 二 | 4—6 | A4 网络 + A8 可观测性 | 搭一套 Prometheus + Grafana + Loki + Alertmanager；能用 tcpdump 独立解释一次连接异常 |
| 三 | 7—9 | A7 云原生 + A10 高可用 | 搭三节点 K8s 并注入一次故障（NotReady/cgroup OOM）完成定位；设计一个服务的高可用方案并评审 |
| 四 | 10—12 | A5 数据库 + A11 方法论 | 主导一次故障复盘输出五要素文档；完成一次数据库备份恢复演练 |

### 推荐资源（本部分）

- 书：《Systems Performance》(Brendan Gregg，性能圣经)、《Site Reliability Engineering》+《SRE 工作手册》（Google 两部曲）、《TCP/IP 详解 卷1》、《高性能 MySQL》、《数据库系统概念》（选读存储与事务章节）
- 实操： Brendan Gregg 个人站（性能工具谱系图）；Killercoda / iximiuz Labs 在线环境；LPI / CKA 认证作为阶段验收
- 一手资料：`man 8` 各命令、内核文档 `Documentation/admin-guide/`、`Documentation/networking/`、CIS Benchmark PDF

---
---

# 第三部分：运维开发工程师学习文档

> **定位**：运维开发（DevOps 开发 / SRE 工具开发 / 平台工程）= **用软件工程的方法解决运维问题**。
> 能力公式：**运维开发 ≈ 50% 运维领域知识（前两部分）+ 35% 软件开发能力（本文）+ 15% 产品与协作意识**。
> 为什么要转型/复合：手工运维的天花板 = toil 的总量；每一次自动化都是把重复劳动编译成代码——**脚本解决一次问题，平台解决一类问题**。

---

## B1. 能力模型与三大方向

| 方向 | 日常产出 | 侧重技术 | 典型职位名 |
|------|----------|----------|-----------|
| 自动化/工具链开发 | CLI 工具、巡检系统、批量执行平台、CMDB | Python/Go、SSH 协议、Agent 架构 | 运维开发工程师 |
| CI/CD 与发布工程 | 流水线、制品管理、发布系统、环境管理 | GitLab CI/Jenkins、Docker、K8s | DevOps 工程师 |
| 平台工程 | 内部开发者平台（IDP）、K8s 门槛封装、自助化门户 | Go、K8s 二开、前端基础 | 平台工程师 |

共同底座：编程语言 ×2（Python + Go）、Linux 系统编程常识、数据库、API 设计、测试与协作工程素养。

---

## B2. 编程语言：Python 与 Go（两大标配）

### B2.1 Python（运维自动化事实标准）

**必须达到的水平**：不只是写脚本，而是写"工程"——有入口、有配置、有日志、有异常处理、有测试、可打包分发。

核心进阶清单：

```python
# 1) 并发：IO 密集用线程池/异步，别再串行 for 循环批量 SSH
from concurrent.futures import ThreadPoolExecutor, as_completed
with ThreadPoolExecutor(max_workers=50) as ex:
    futs = {ex.submit(ssh_check, host): host for host in hosts}   # submit(函数, 参数)
    for fut in as_completed(futs):
        ...

# 2) 异步（高并发采集/调用 API 场景）
import asyncio, httpx
async def probe(url): ...
async def main(): await asyncio.gather(*[probe(u) for u in urls])

# 3) subprocess 正确姿势（运维代码 90% 的 bug 源）
import subprocess
p = subprocess.run(cmd, shell=False, capture_output=True, text=True, timeout=30)
# 要点：shell=False 防注入、timeout 必须有、判断 returncode、text=True

# 4) 结构化日志 + CLI 化 + 类型标注
import logging, structlog  # 结构化 JSON 日志
import typer               # 3 行得到 --help 的专业 CLI
def main(host: str = typer.Option(...), port: int = typer.Option(22)): ...
```

必练第三方库（按用途记）：
- 远程执行/传输：`paramiko`/`asyncssh`（SSH 协议）、`fabric`（之上封装）、`requests`/`httpx`（HTTP）
- 配置与数据：`pydantic`（配置模型校验）、`jinja2`（模板渲染——一切配置生成的根）、`yaml`/`toml`
- CLI/发布：`typer`/`click`、`poetry`/`uv`（依赖与打包）、`ruff`（lint+format）
- 测试：`pytest` + `pytest-mock` + `responses`（mock HTTP）

### B2.2 Go（云原生时代的事实标准）

选择 Go 的理由（面试也要会答）：静态编译单二进制（分发零依赖，交叉编译到 linux/arm64 极易）、原生并发（goroutine/channel 即"CSP 模型"）、云原生生态（Docker/K8s/Prometheus 全家都是 Go 写的）。

学习主线（按序）：

1. 语法核心：interface（隐式实现——Go 的多态根）、error 就是个值（`if err != nil` 文化）、defer/panic/recover
2. 并发：goroutine、`sync.WaitGroup`、`sync.Mutex`、channel（带缓冲/无缓冲的语义差异）、`context.Context`（超时与取消传递的标准载体——所有网络调用第一个参数）
3. 工程化：`go mod` 依赖管理、项目布局（cmd/internal/pkg）、`golangci-lint`、表驱动测试
4. 交叉编译（对你的多架构环境直接有用）：

```bash
# 在 x86 开发机上编译出 aarch64/ARM64 可执行文件（如 Thor 平台机器人）
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -o tool-arm64 ./cmd/tool
```

5. 运维场景必学库：`cobra`（CLI 框架）、`zap`/`slog`（日志）、`client-go`（K8s API）、`prometheus/client_golang`（埋点）、`gin`（Web 框架）

### B2.3 Shell 工程化（别丢掉，但要"圈养"）

原则：**50 行以内、一次性的用 Shell；要长期维护、有逻辑分支、要测试的用 Python/Go 重写**。Shell 工程化三件套：`set -euo pipefail`（错误即停）、`shellcheck`（静态检查）、`shfmt`（格式化）。

### B2.4 Git 深入（运维开发每天都在用，却很少真的会）

- **救命的三个命令**（先练熟，生产事故时按秒计价）：
  ```bash
  git reflog                  # 本地所有 HEAD 移动记录——reset 错了/分支"消失"了的后悔药
  git bisect start            # 二分找坏提交：自动化场景配 `git bisect run make test`
  git checkout -- <file>      # 丢弃工作区改动（不可逆，先 diff 确认）
  ```
- **Hooks 体系**（团队纪律的自动化执行者）：pre-commit（提交前跑 lint/密钥扫描，`pre-commit` 框架管理）、pre-push（跑测试）、server 端 pre-receive（中央仓库强制卡点：禁止直推 main、必须关联 issue、提交信息格式校验）
- **架构选型**：monorepo（一套 CI、跨项目原子变更、依赖最新版，代价是 CI 要做增量路径过滤）vs 多仓库（边界清晰、权限独立，代价是跨库变更要排版本）——运维工具链适合 monorepo（工具+playbook+dashboard 一起演进）
- **submodule vs subtree**：引入外部依赖仓库的两种方式；submodule 是"指针"（忘记 update 就错位），subtree 是"拷贝合并"（历史干净但体积大）——能用包管理（pip/go mod）就别用这两者
- **语义化提交**：`feat:/fix:/refactor:/chore:/docs:` 前缀 → 生成 CHANGELOG、自动计算版本号（配合 semantic-release / release-please）全自动
- **运维专属用法**：把 etcd 快照、配置导出、数据库 schema 定期 dump 进专用 Git 仓库 = 最便宜的"配置审计 + 时间机器"（注意排除敏感字段）

---

## B3. 数据结构与算法（运维开发实用向）

不为刷题，为写出不把机器搞挂的代码：

| 结构/算法 | 运维场景 | 不懂会犯的错 |
|-----------|----------|--------------|
| 哈希表 | CMDB 索引、去重、缓存 | 用 list 全表扫描 O(n) 导致巡检越跑越慢 |
| 堆（优先队列） | Top-N 统计（最慢接口/最大文件） | 全量排序 O(n log n) 且内存爆炸 |
| 字典树 Trie | IP 网段匹配、日志关键字 | 前缀匹配写成嵌套循环 |
| 滑动窗口 | 限流（固定/滑动窗口）、速率统计 | 简单计数器在窗口边界被绕过 |
| 令牌桶 | 限流标准算法 | 只会 sleep(1/n) 突发打死后端 |
| 时间复杂度意识 | 一切批量操作 | 在万台规模上写了 O(n²) 的对账脚本 |
| 布隆过滤器 | 海量 URL/日志去重预筛 | 用 Set 装几十亿条目直接 OOM |

---

## B4. Linux 系统编程常识（看懂工具底层的根）

目标不是写系统级软件，而是**读懂你所用工具的实现，从而理解它们的行为与边界**：

- 文件与 fd：open/read/write、fd 传承（unix socket 的 `SCM_RIGHTS` 辅助消息传 fd——ssh-agent 与 systemd socket activation 的实现根）、为什么"文件被删但空间不释放"
- 进程族：fork/exec 分离（shell 管道的实现根）、僵尸进程成因（父进程不 wait）、孤儿进程过继给 init/systemd
- 信号：SIGTERM（可捕获优雅退出）vs SIGKILL（9 号不可捕获——kill -9 不给清理机会是最后手段）；`trap` 的本质
- socket 编程：五元组、listen backlog 与 accept 队列、SO_REUSEADDR（为什么服务重启不报 Address in use）
- epoll：为什么 Nginx/Redis 单线程能扛几万连接（IO 多路复用 vs 每连接一线程）
- daemon 化：setsid、重定向三个标准 fd、systemd Type=forking/simple 的区别

**动手验证法**：用 `strace` 跟踪自己的程序，把每个系统调用与《OSTEP》章节对上——这是把"读过的书"变成"手上的功夫"的最短路径。

### B4.7 Agent—Server 架构模式（运维平台的"骨架"选型）

自建运维平台绕不开的第一个架构决策：**推（push）还是拉（pull）？**

| 模式 | 代表 | 原理 | 优劣 |
|------|------|------|------|
| SSH 推模式 | Ansible、自研批量工具 | 中心逐台 SSH 连上去执行 | 零客户端、上手快；万台规模 SSH 风暴、弱网/跳板场景难 |
| Agent 拉模式 | SaltStack、宝塔类、自研 agent | 机器常驻进程反向连中心领任务 | 规模化、跨网络区域、可做文件分发与实时监控；要解决 agent 自身的部署/升级/安全 |

**自研 Agent 的最小设计清单**（面试与实战通用）：
1. **注册与认证**：首启用 token/一次性 Enrollment 注册，之后 mTLS 双向认证；每主机独立证书（可吊销）
2. **任务协议**：中心下发任务 → agent 执行 → 流式回报日志/退出码；任务必须带**幂等键与超时**；agent 重启后能续传未完成任务
3. **自升级**：agent 自己也要能被平台升级（灰度分批 + 版本回滚，否则一次发版=全员失联）
4. **资源控制**：并发上限、CPU/内存限额（cgroup 或进程内限制）——agent 把宿主机搞挂是自研平台第一大事故来源
5. **安全红线**：任务命令白名单/审批高危命令、执行全程审计（谁、何时、哪台、什么命令、什么结果）、绝不内置"任意命令执行"后门接口

---

## B5. 数据库与缓存编程（运维平台的后端根基）

- **SQL 进阶**：JOIN 类型与执行计划（`EXPLAIN`/`EXPLAIN ANALYZE`）、索引设计（联合索引最左前缀、覆盖索引）、分页优化（游标式 `WHERE id > ? LIMIT n` 优于 `OFFSET`）
- **Python/Go 访问库**：SQLAlchemy 2.x（含 async）、`database/sql` + `sqlx`；**必须用连接池**并理解池参数（max_open/max_idle/max_lifetime——连接池耗尽的表象是 "too many connections" 或获取超时）
- **Migration 管理**：schema 变更纳入版本控制（`alembic`/`golang-migrate`/`goose`），生产变更走审批 + 回滚脚本
- **设计惯例**：ORM 用于 90% 增删改查，性能关键路径手写 SQL；时间一律 UTC 存储；表必备 `id/created_at/updated_at`；杜绝物理删除（加 `deleted_at` 软删）
- **缓存模式**：Cache-Aside（读：先查缓存→miss 查库回填；写：先写库再删缓存）及其经典问题（击穿/穿透/雪崩 → 互斥重建 / 空值缓存 / 过期时间加抖动）

---

## B6. API 设计与 Web 服务开发

### B6.1 REST 设计规范（团队协作的公约数）

- 资源化 URL（名词复数：`/api/v1/tasks`），方法表达动作（GET/POST/PUT/PATCH/DELETE），过滤分页用查询参数（`?status=running&page=2`）
- 统一响应体：`{"code": 0, "message": "ok", "data": {...}}`；错误码分段（0 成功；4xxxx 客户端错；5xxxx 服务端错）；分页返回 `{"items": [...], "total": 100}`
- 幂等：PUT/DELETE 天然幂等，POST 需要时用幂等键（`Idempotency-Key` 头）
- 版本化（URL 前缀 `/v1/`），废弃接口给出 `Sunset` 头——运维平台的 API 一旦有人用，就进入了"接口即契约"的世界

### B6.2 认证与授权（运维平台的门禁）

- JWT：无状态、签名防篡改；access token 短时效 + refresh token；**JWT 无法主动失效** → 敏感操作配合服务端会话或黑名单
- OAuth2/OIDC：对接公司统一身份（LDAP/SSO）的标配；内部服务间用 client_credentials 流
- RBAC 权限模型落地：用户—角色—权限三级表设计 + 资源范围（本环境/本项目）；运维平台的审计日志（谁在何时对哪台机器执行了什么）不是加分项是底线

### B6.3 框架起步

- Python：FastAPI（自动 OpenAPI 文档、pydantic 校验、async 原生）
- Go：Gin 或标准库 `net/http`（Go 1.22+ 路由增强后标准库已够用）
- 模板起步顺序：日志中间件 → recovery 中间件（panic 转 500）→ 认证中间件 → 请求追踪 ID → metrics 中埋点（RED 三个指标）

### B6.4 任务调度与消息可靠性（运维平台的心脏设计）

**先内化一个分布式系统公理**：消息系统只有 **at-least-once**（至少一次）投递，"exactly-once" 是幻象。所以正确姿势永远是：**at-least-once + 消费端幂等**（用任务 ID 做幂等键，处理前查"做过没有"，做完打标记）。

**定时任务平台的五个设计要点**（对应 B12 项目 4）：
1. **misfire 策略**：错过的任务补跑还是跳过？（备份任务补跑，报表任务跳过）——必须显式配置而不是默认行为
2. **并发控制**：同任务同参数默认互斥（分布式锁：etcd/Redis `SET NX PX`），防止上一轮没跑完下一轮又起
3. **失败处理**：指数退避重试 N 次 → 进死信队列（DLQ）+ 告警人工介入，绝不无限重试
4. **依赖编排**：任务 DAG（A 成功才跑 B）——Celery canvas、Airflow、或自研状态机
5. **可观测**：每次执行的开始/结束/耗时/输出落库，失败任务 dashboard 一眼可见

技术选型速记：Python 生态 `Celery`（重）、`APScheduler`（轻、进程内）、`arq`（asyncio 原生）；Go 生态 `asynq`（Redis 队列 + Web UI）、`robfig/cron`（进程内）；K8s 原生答案是 CronJob + 独立 Job（天然有重试与历史，配合 `concurrencyPolicy: Forbid`）。

---

## B7. 自动化与 IaC 工程（从"写脚本"到"建系统"）

### B7.1 Ansible 深入与二次开发

- **执行模型**：SSH 连接 → 传临时脚本（Python）→ 远程执行 → 收结果——理解这个模型，就理解了 Ansible 的速度瓶颈（SSH 往返）与 `pipelining`/`mitogen` 加速原理
- 工程化：inventory 多源（静态 → 动态脚本 → CMDB API 拉取）、role 的标准结构（defaults/vars/tasks/handlers/templates）、`--check` 干跑、vault 加密敏感变量
- **开发自己的模块/插件**（从使用者到开发者）：自定义 module（放 `library/` 目录即是本地模块）、callback 插件（把执行结果回写 CMDB/工单系统——这是把 Ansible 变成平台执行引擎的关键一步）

**一个工程化 role 的标准长相**（直接抄这个骨架起步）：

```
roles/nginx/
├── defaults/main.yml      # 可被覆盖的默认变量（低优先级）
├── vars/main.yml          # 内部变量（高优先级，不该被外部覆盖）
├── tasks/main.yml         # 主流程：install → config → service
├── handlers/main.yml      # 被 notify 触发（如 config 变更才 restart——幂等的实现根）
├── templates/nginx.conf.j2
├── files/  meta/main.yml  # 依赖声明
└── molecule/              # 测试！（见下）
```

```yaml
# tasks/main.yml —— 注意每一步都是幂等的：重复执行结果不变
- name: 安装 nginx（包管理器天然幂等）
  ansible.builtin.apt: {name: nginx, state: present}
  when: ansible_facts.os_family == "Debian"

- name: 渲染配置（模板变更即 changed → 触发 handler）
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    validate: "nginx -t -c %s"      # 部署前语法校验，防止把坏配置推上线
  notify: restart nginx             # 只有 changed 才触发，不是每次都重启

- name: 确保运行（幂等的服务状态声明）
  ansible.builtin.service: {name: nginx, state: started, enabled: true}
```

**Ansible 也要有测试**（多数团队缺的这一课）：Molecule 框架——拉起临时容器跑 role、用 `ansible.builtin.assert` 校验结果（端口在听、文件内容正确）、销毁。把 role 当代码测，才能放心让流水线自动执行它。

### B7.2 Terraform / IaC 思想

- 核心模型：**期望状态（代码） vs 实际状态（云） → 生成 diff → apply 收敛**——这个"声明式收敛"思想与 K8s 同根，值得内化
- state 文件管理：远程 backend（S3/OSS + 锁）防并发冲突；state 即敏感数据（含密码），权限要收紧
- 工程结构：模块化（每个环境一个目录，共用 modules）、`plan` 结果评审后才 `apply`；生产环境禁止人肉 apply（走 CI 流水线执行）
- 声明式 vs 命令式：Ansible（过程式，靠幂等）vs Terraform（声明式，靠 diff）——知道何时用哪个

---

## B8. CI/CD 工程深度（运维开发的主战场）

### B8.1 流水线设计原则（先于工具学）

```
代码提交 → 静态检查(lint/安全扫描) → 单元测试 → 构建 → 制品入库
→ 部署(测试) → 自动化验证 → 部署(预发) → 审批 → 部署(生产,分批灰度) → 生产验证
```

- **一切从制品开始**：构建一次、处处部署（同一镜像/二进制走完全部环境），杜绝"每个环境各自构建结果不同"的玄学
- **快是硬指标**：流水线 >10 分钟大家就会绕过它。手段：缓存（依赖/maven/pip/go-mod）、并行（测试矩阵分片）、增量构建、分层 Dockerfile（依赖层在前，代码层在后）
- **失败要早、信息要准**：lint 与快速测试放最前；失败通知携带"谁、哪个 commit、哪一步、日志链接、如何修复"

### B8.2 GitLab CI 详解（对照官方文档逐项练）

```yaml
# .gitlab-ci.yml 骨架（记住结构：stages → jobs → 每job三要素 script/image/rules）
stages: [check, build, test, deploy]

variables:
  IMAGE: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA

lint:                        # 静态检查
  stage: check
  image: golangci/golangci-lint:latest
  script: [golangci-lint run]
  rules:                     # MR 与主干推送时必跑（合法语法必须是 - if 列表）
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == "main"'

build-image:
  stage: build
  image: docker:27
  services: [docker:27-dind]
  script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - docker buildx build --platform linux/amd64,linux/arm64 -t $IMAGE --push .
  cache:                      # 依赖缓存加速（Go 需配合 GOMODCACHE 变量指向该目录）
    key: go-mod
    paths: [.go-mod-cache]
  variables: {GOMODCACHE: "$CI_PROJECT_DIR/.go-mod-cache"}

deploy-staging:
  stage: deploy
  script: [./deploy.sh staging $CI_COMMIT_SHORT_SHA]
  environment: {name: staging, url: https://staging.example.com}
  rules: [{if: '$CI_COMMIT_BRANCH == "main"'}]

deploy-prod:
  stage: deploy
  script: [./deploy.sh prod $CI_COMMIT_SHORT_SHA]
  when: manual                # 生产手动放行（也可改为审批)
  environment:
    name: production
    deployment_tier: production
```

必须吃透的概念：runner（共享/专用，executor 选 shell/docker/docker+socket 的安全差异）、`rules` vs `only/except`（新语法）、`cache` vs `artifacts`（缓存加速 vs 阶段间传递产物）、`needs`（DAG 并行）、environment 与 deployment 记录（发布历史即审计）、protected branch/variable（生产密钥只暴露给受保护分支）。

### B8.3 Jenkins（存量巨大，必须会维护）

- 核心思想：**Pipeline as Code（Jenkinsfile）**，从自由风格 Job 迁移到声明式 pipeline：

```groovy
pipeline {
  agent { kubernetes { yamlFile 'pod-template.yaml' } }   // 动态 Pod 构建，用完即毁
  stages {
    stage('Build') { steps { sh 'make build' } }
    stage('Test')  { parallel { ... } }
    stage('Deploy') {
      steps { input(message: '批准发布生产?', submitter: 'release-managers') }
    }
  }
  post { failure { ... } always { junit '**/test-*.xml' } }
}
```

- 共享库（Shared Library）：把各项目 Jenkinsfile 的公共逻辑抽成 Groovy 库版本化管理——运维开发的典型 Jenkins 工作
- 维护要点：插件最小化+定期升级（Jenkins 的安全问题 90% 是过期插件）、凭据用 Credentials 绑定不落明文、agent 弹性（K8s 动态 agent 按 pod template 创建）

### B8.4 多技术栈构建要点（对应你的环境）

| 技术栈 | 构建要点 | 加速手段 |
|--------|----------|----------|
| Go | `go build` 静态单二进制 | GOMODCACHE 缓存/`GOFLAGS=-buildvcs=false`；CGO_ENABLED=0 交叉编译出多架构制品 |
| C++ | 依赖地狱是主要成本（apt/源码/vcpkg/Conan） | ccache、ccache+远程缓存、分层镜像装好工具链 |
| Python | 打包成 wheel + 锁定依赖 | `uv`/pip 缓存、`pip install -r requirements.txt --cache-dir` |
| Java | Maven/Gradle | `.m2` 依赖缓存（JVM 生态缓存收益最大）、分层镜像依赖先行 |
| Android | SDK/NDK 体积巨大、许可证交互 | 预制镜像内装好 SDK、`gradle` 缓存、产物拆 apk/aab |
| ROS2 (colcon) | 依赖源码包多、workspace 构建模型 | `--merge-install`、ccache、rosdep 预热镜像、按包增量构建 `colcon build --packages-select <pkg>` |

### B8.5 制品管理与镜像工程

- 制品仓库：镜像用 Harbor（含漏洞扫描 Trivy、镜像签名 cosign、GC 策略）；语言包与二进制用 Nexus/Artifactory
- **镜像三原则**：多阶段构建（builder 与运行时分离）、非 root 用户运行、最小基础镜像（distroless/scratch/alpine 取舍：alpine musl 与 glibc 的兼容坑）
- 镜像供应链安全：digest 固定引用（`@sha256:...` 而非 tag）、SBOM（软件物料清单）、签名验证（cosign + 策略准入）

### B8.6 GitOps 与部署策略

- **GitOps = 声明状态存 Git + 控制器自动收敛**（ArgoCD/Flux）：Git 是唯一可信源，变更走 MR 审批，回滚 = git revert——把"发布"变成"提交代码"
- 四种部署策略的取舍：

| 策略 | 原理 | 代价 | 适用 |
|------|------|------|------|
| 滚动 | 逐步替换实例 | 平滑 | 常规默认 |
| 蓝绿 | 两套环境切流量 | 双倍资源 | 需秒级回滚 |
| 金丝雀 | 小流量验证再放量 | 需流量按比例能力 + 指标自动判断 | 高风险变更 |
| 影子(mirror) | 复制流量到新版本不影响用户 | 成本高、数据副作用 | 重大重构验证 |

### B8.7 把安全扫描焊进流水线（DevSecOps 的落地最小集）

| 扫描类型 | 查什么 | 常用工具 | 卡点建议 |
|----------|--------|----------|----------|
| 密钥泄漏 | 提交里有没有密码/私钥/token | gitleaks、trufflehog | **硬卡**：全历史扫描，发现即拒绝合并 |
| 依赖漏洞（SCA） | 第三方依赖的已知 CVE | `govulncheck`、`pip-audit`、Trivy | 高危卡点，中低危记录跟踪 |
| 静态代码（SAST） | 注入、硬编码、空指针 | semgrep（规则可读可写，运维代码首选） | 高置信度规则卡点 |
| 容器镜像 | 镜像内包的漏洞 + 是否 root/特权 | Trivy、Grype + Dockerfile lint（hadolint） | Critical 卡点 + 非白名单基础镜像卡点 |
| 动态（DAST） | 运行中的服务的常见漏洞 | ZAP 基线扫描（部署到测试环境后） | 报告不卡点，趋势跟踪 |

原则：**前两类零误报成本且收益最高，先做**；扫描结果必须带"如何升级/豁免到什么时候"的可执行建议，否则只是制造告警疲劳。

### B8.8 版本纪律与发布文化（工程化的最后一公里）

- **语义化版本（SemVer）**：`主版本.次版本.修订号` = 破坏性变更.新功能.缺陷修复。对内服务间接口同样适用——**接口一旦有第二个消费者，它的破坏性变更就不再是你一个人说了算**
- 制品命名规范：`<name>-<semver>+<git_sha>`（镜像 tag 同时带版本与短 SHA，追溯不用猜）；**禁止用 latest tag 部署生产**（latest 不可追溯、不可回滚）
- 变更日志自动生成：semantic-release / release-please 从提交信息生成 CHANGELOG——**写好提交信息的人，未来会感谢自己**
- 发布节奏制度化：固定发布窗口（如每周二）、冻结期（大促/关键节点只允许 P0 修复）、每次发布附"回滚方法 + 观测指标 + 何为成功"
- 环境晋升顺序即质量门禁：dev（随时）→ staging（自动部署 + 自动化验证）→ prod（审批 + 分批）；**任何跳过 staging 直上 prod 的行为都要留下审批记录**

---

## B9. 平台工程与 Kubernetes 扩展开发

### B9.1 Operator / Controller 模式（云原生二次开发的根）

- **核心思想**：控制循环 `观察实际状态 → 对比期望状态（CRD spec）→ 执行动作 → 收敛`——与 Terraform、进程调度器同源的"负反馈收敛"思想，是分布式系统最重要的设计模式之一
- 实现路径按投入产出排序：
  1. Helm Chart + Kustomize（无代码，先用模板沉淀规范）
  2. **kubebuilder/operator-sdk 脚手架**写 Go Operator：定义 CRD → Reconcile 函数 → 部署 controller
  3. Webhook：`MutatingWebhook`（注入默认值/代理容器）与 `ValidatingWebhook`（规范校验）——平台治理的抓手
- 典型练手 Operator：自动化部署一个有状态应用（如自动创建 PVC + Service + 定时备份 Job + 失败自愈），从 0 到 1 体会"把运维知识编码进软件"

### B9.2 client-go 编程基础

informer 机制（ListWatch + 本地缓存，避免轮询打爆 API Server）、workqueue 与限速重试、leader election（controller 高可用）——理解这些之后，一切"基于 K8s API 的平台"（发布系统、CMDB 同步器）对你都是透明的。

### B9.3 内部开发者平台（IDP）与 Backstage

- 平台工程的目标：**把"高门槛基础设施"封装成开发者自助产品**（申请环境一键完成、部署填两个参数、日志监控免配置）
- 黄金路径（Golden Path）设计：为新服务提供脚手架模板（代码框架 + CI 模板 + 监控模板 + 部署清单一起生成）
- Backstage（Spotify 开源）：软件目录（谁拥有哪个服务）+ 模板脚手架 + 插件生态；先建目录（盘点服务）再上模板，顺序反了没人用
- 平台成功的唯一指标：**开发者不用来找你，也能安全地自助完成日常操作**

---

## B10. 可观测性工程开发（从"装 Prometheus"到"写 Exporter"）

- **自定义 Exporter**：主程序内嵌 `/metrics`（`prometheus/client_golang` / `prometheus_client`）；采集外部系统（数据库/设备/业务指标）写独立 exporter——掌握指标命名惯例（`<namespace>_<subsystem>_<name>` + `_total`/`_seconds` 后缀语义）
- 告警即代码：告警规则、静默规则、routing（哪个告警找谁）全部进 Git 仓库、CI 校验（promtool check rules）、评审合入——告警变更从此有审计有回滚
- Grafana Dashboard 也版本化（JSON 进 Git，`grafana-dashboards` 目录约定）或用 `grafana-operator` 管理
- 日志管道开发：用 Vector/Fluent Bit 配置 VRL/Lua 做字段富化（注入环境、机房、服务负责人标签）；写一个"日志异常检测"太远，先做到"关键字告警"工程化
- 一个完整的练手闭环：给你的运维平台本身埋 RED 指标 → 建 dashboard → 配 SLO 告警 → 注入延迟故障验证告警触发——吃自己的狗粮

---

## B11. 代码质量与工程素养（运维开发最容易缺的一课）

- **测试金字塔落地**：单元测试（mock 掉 SSH/DB/网络）→ 集成测试（docker 起真实依赖：`testcontainers`）→ 冒烟测试；CI 不跑测试的代码等于裸奔
  - Go：表驱动测试 + `httptest` + testcontainers-go
  - Python：pytest fixtures + responses/mock ssh server
- **防御性编码**（运维代码跑在生产上，杀伤力大于业务代码）：所有外部操作必须超时（SSH/HTTP/DB）；批量操作必须限速与分批；写操作必须有 dry-run 模式；破坏性命令二次确认与白名单机器校验
- **安全编码**：绝不拼接命令字符串（`shell=True` 禁令）；密钥不进代码与日志（用环境变量/secret 挂载/Vault）；依赖漏洞扫描进 CI（`govulncheck` / `pip-audit` / Trivy）
- **文档与可发现性**：README（what/why/quickstart）、runbook（挂了怎么办——接告警的人第一眼要看的东西）、CHANGELOG；代码注释解释 why 而非 what
- **协作流程**：MR/PR 制度 + 至少一人 review + CI 全绿才可合入；提交信息写清楚 why（`fix: 缩短 SSH 超时避免巡检阻塞` 优于 `fix bug`）

---

## B12. 项目实战清单（由小到大，做完全部 = 一份完整的作品集）

| # | 项目 | 核心技术 | 验收标准 |
|---|------|----------|----------|
| 1 | 批量巡检 CLI（Python） | 并发、subprocess、结构化输出 | 500 台 1 分钟内出 JSON/表格报告，异常项高亮 |
| 2 | SSH 批量执行工具（Go） | golang.org/x/crypto/ssh、并发、超时 | 支持命令下发/文件分发，全程有审计日志 |
| 3 | CMDB / 资产管理服务 | FastAPI + MySQL + RBAC | 动态 inventory：Ansible 能从它拉主机列表 |
| 4 | 定时任务平台 | 任务编排、锁、失败重试告警 | 替代散落各机器的 crontab，执行历史可查 |
| 5 | 自定义 Exporter | prometheus client | 采集一个内部系统，配告警规则 |
| 6 | 配置中心/配置下发系统 | Git 单一可信源 + 渲染 + diff 审批 | 所有 nginx/中间件配置变更走系统不走人 |
| 7 | 一站式 CI/CD 流水线 | GitLab CI/Jenkins + Harbor | 覆盖 2 种以上语言（如 Go+Python）多架构构建 |
| 8 | 发布系统 | 灰度分批、回滚、审批流 | 生产发布全程有记录，一键回滚 < 1 分钟 |
| 9 | 运维平台门户（整合 3/4/6/8） | 前端基础 + API 聚合 | 新人自助完成"申请机器→部署服务→看监控" |
| 10 | K8s Operator | kubebuilder + CRD | 自动化运维一个有状态服务（含备份与自愈） |

**建议**：1—3 用 Python 快速交付；2、5、10 用 Go 吃透云原生栈；第 9 项前端不必精通，能改 React/Vue 模板即可（运维开发的前端要求是"能组装"，不是"能设计"）。

---

## B13. 运维开发学习路径（12 个月）与资源

| 阶段 | 月份 | 主攻 | 里程碑 |
|------|------|------|--------|
| 一 | 1—3 | B2 语言（Python 工程化 + Go 入门）+ B4 系统编程 | 完成项目 1、2；Python/Go 代码全部过 lint+test 进 CI |
| 二 | 4—6 | B5/B6 后端开发 | 完成项目 3、4（FastAPI 或 Gin，RBAC + 审计日志齐全） |
| 三 | 7—9 | B7/B8 自动化与 CI/CD | 完成项目 6、7；把公司现有 CI 迁移/重构一遍 |
| 四 | 10—12 | B9/B10 平台与可观测 | 完成项目 8、10；平台门户串联核心流程 |

### 推荐资源（本部分）

- 书：《Python 自动化运维》（基础工具面）、《流畅的 Python》（进阶）、《The Go Programming Language》（Go 圣经）、《Go 语言设计与实现》（draven 著，免费在线）、《Designing Data-Intensive Applications》（DDIA，理解分布式系统数据问题的最佳一本）、《Team Guide to Software Releasability》（发布工程）、《Fundamentals of Platform Engineering》
- 动手：kubernetes 官方教程 + kubebuilder 书（book.kubebuilder.io）；killercoda 免费 K8s/CI 环境
- 一手资料：GitLab CI 官方文档（`.gitlab-ci.yml` 关键字全量）、Jenkins Pipeline Syntax 页面、Prometheus client 库 README、OpenTelemetry 规范

---

## 结语：三个角色的进化树

```
初级运维（会操作）
   │  懂原理、能定界、可架构
   ▼
高级运维（懂系统、带方法论）─────────────┐
   │  把重复劳动编译成代码                  │ 向上：技术专家路线
   ▼                                      ▼
运维开发（自动化/CI-CD/平台）──────► 平台工程（自助化产品）
                                          ▲
                            软件工程素养 + 产品意识
```

- 高级运维的价值 = **把故障时间线越缩越短**（更快的发现、定位、恢复）；
- 运维开发的价值 = **让同类故障永远不再消耗人的时间**；
- 平台工程的价值 = **让组织里每个人都能安全地做运维**。

三条路线共同的地基，仍然是第一部分那五层根技术：体系结构、操作系统、网络、UNIX 哲学、分布式原理。**工具与平台只是这些根在不同时代的形状——根扎得越深，枝叶换几轮都不慌。**
