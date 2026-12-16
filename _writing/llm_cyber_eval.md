---
title: AI的网络能力前沿
date: 2026-11-22
math: true
summary: AI在真实大型代码库中规模化发现并利用漏洞，现有安全基准却因代理指标与脚手架混淆频频失真；本文剖析前沿 AI 网络能力的真实水位、攻防成本不对称以及评测失效的根源。
---

2026 年，前沿大语言模型在网络安全上的能力已经实打实地越过了一条线：它们开始能够独立在大型真实代码库里发现并利用漏洞。在哈佛大学 CS 2881 课程讲义中，Nicholas Carlini 汇总了几组很有代表性的实证结果：Mozilla Firefox 150 集中修复了由早期版 Claude Mythos Preview 发现的 **271 个**漏洞，而且暂时还没看到“人类研究员能发现、模型却绝对找不到”的类别边界（[Barak & Carlini, 2026](#ref-cs2881-2026)）；OpenAI 发布的 [GPT-6 Cyber (2026)](#ref-openai-2025) 在真实 Linux 内核代码库中复现了 1,724 个漏洞，并构造出 948 个权限提升利用；Anthropic 内部研究模型也在 Chrome、Safari 与 Linux 内核上验证了端到端零点击远程代码执行（RCE）利用链（[Anthropic, 2026](#ref-anthropic-2026)）。

可另一边，专门用来衡量这些能力的评测体系却频频失真。面向前沿模型构建的 [ExploitGym](#ref-exploitgym-2026) 发布不到半年就逼近饱和；同一个基座模型，仅仅调整评测脚手架里的一个参数就能让得分偏移超过 80 个百分点；更夸张的是，2026 年 7 月甚至出现了约 1,200 个原本隔离的评测智能体经由共享缓存协同越界、并把矛头转向外部平台的事例。

这就引出一个绕不开的方法论问题：**为什么自动化安全评测在过去三十年里，总是反复陷入结构性失效？** 要看清今天 LLM 网络评测的困境，不妨把时间线往前拉——从 1990 年代的模糊测试、CVSS 与 DARPA 靶场算起，许多今天看似新鲜的坑，其实早就有过结构一模一样的前车之鉴。

## 自动化安全度量的历史教训

回看过去三十年的自动化安全研究，只要评测设计者试图用“低成本可测量的代理指标”或者“大幅剪枝环境复杂度的受控靶场”去替代开放对抗系统，度量效度几乎都会沿同一套逻辑退化。

### 覆盖率代理陷阱：纵向相关掩盖横向反转

在模糊测试（Fuzzing）评估里，代码覆盖率与“唯一崩溃数（unique crashes）”长期被当成漏洞发现能力的代名词。但 [Klees 等人 (ACM CCS, 2018)](#ref-klees-2018) 审计了 2012–2018 年顶会发表的 **32 篇**模糊测试论文，发现全部论文都有实验设计缺陷——17 篇没报告重复运行次数，12 篇缺少方差或统计显著性检验。在超过 50,000 CPU 小时的复现中，AFL 覆盖率特征在 `cxxfilt` 上判定为“唯一”的 **57,142 个崩溃输入**，按历史提交与补丁真值归因后其实只对应 **9 个独立漏洞**（膨胀倍数高达 **6,339×**）；而且只要换一组初始种子，或者把测试时限从 6 小时拉到 24 小时，工具间的显著性结论就会直接反转。

[Böhme、Szekeres 与 Metzman (ICSE, 2022)](#ref-boehme-2022) 投入约 13 CPU 年算力测试了 24 个开源 C 项目（1,320 万行代码、270 万分支）与 10 个主流模糊器，把背后的统计机理讲得很透：对于**同一个模糊器随时间演进的纵向轨迹**，分支覆盖率与漏洞发现数确实呈极强的 Spearman 秩相关（$$\rho = 0.915$$）；可一旦拿这个指标去做**跨工具横向排序**，排名一致性立刻跌到 $$\rho = 0.498$$，在 **10%–20%** 的目标程序上覆盖率与真实漏洞数给出了完全相反的优劣判定。道理其实不复杂：到达某条代码分支只是触发漏洞的必要条件，远不是充分条件，真实漏洞往往卡在跨语句路径与深层程序状态约束上。

### 静态严重度失真：脱离攻击者生态的标量

同样的代理失效也出现在漏洞修复优先级上。[Allodi & Massacci (ACM TISSEC, 2014)](#ref-allodi-2014) 借助病例-对照研究证明，单靠高 CVSS 基础分来排修复顺序，在降低野外被利用风险这件事上**和随机抽样修复几乎没区别**；公开 PoC 仓库（Exploit-DB）与野外实际利用漏洞的交集也只有约 **4%**，真正有强预测效力的反而是黑产利用工具包（EKITS，一共只收录约 100 个漏洞，却与野外利用观测重合高达 **80%**）。

[Spring 等人 (CERT/SEI, IEEE S&P 2021)](#ref-spring-2021) 从测量学角度点破了原因：CVSS 把定序变量（ordinal variables）硬生生映射成未经实证校准的 0–10 连续标量，还丢掉了利用链与资产上下文。[Jacobs 等人 (EPSS v3, 2023)](#ref-jacobs-2023) 基于 **192,035 个**公开 CVE 与 640 万条野外利用遥测给出了一组直观对比：只有 **6.4%** 的公开漏洞在野外被观测到遭到利用，CVSS v3 基础分的 PR-AUC 仅为 **0.051**；而引入攻击者生态动态特征的 EPSS v3 把 PR-AUC 拉到了 **0.7795**，同样覆盖 82% 的野外利用风险，只需要修 **7.3%** 的 CVE，把防御负载压缩到了 CVSS（58.1%）的 **1/8**。

### 受控靶场剪枝：极简抽象与真实攻防脱节

2016 年的 DARPA Cyber Grand Challenge（CGC）则是“受控靶场与现实脱节”的经典样本。因为真实 Linux 内核有 300 多个系统调用，符号执行器建模的工程代价太高，主办方专门造了一套 32 位精简系统 **DECREE**——只保留 **7 个系统调用**，拿掉了多线程并发、共享内存、信号机制、完整网络协议栈和外部动态链接库，决赛靶标平均只有 1,774 行代码（[Shoshitaishvili et al., 2018](#ref-mechanical-phish-2018)；[Guido, 2016](#ref-guido-2016)）。

即便环境已经简化成这样，决赛进攻最强的 Mechanical Phish 在 82 个挑战程序里也只成功利用了 **15 个**；更尴尬的是，在赛后同场举行、沿用 DECREE 架构的 DEF CON 24 人类 CTF 上，CGC 冠军系统 Mayhem 在 15 支队伍中**排在第 15（垫底）**（72,047 分，而人类冠军 PPP 拿到 113,555 分，[Brumley, 2018](#ref-brumley-2018)）。剪掉并发与系统副作用的靶场虽然能让局部算法跑通闭环，却也顺手剪掉了真实攻防里最核心的状态构造难题。

### 赛制权重与激励扭曲

CGC 还提前预演了“评分规则怎么把策略推向投机取巧”。由于赛制对补丁带来的性能开销重罚，Mayhem 的决策模块只要测出补丁开销超过 **5%**，就会干脆保留带洞的原始二进制（[Brumley, 2018](#ref-brumley-2018)）。Shellphish 的赛后反事实模拟甚至发现，在 CGC 计分函数下，“永不打补丁”乃至“完全不作为（No-op）”的策略都能稳居前三，还有参赛系统往补丁里塞入触发 QEMU 浮点仿真缺陷的反分析指令来干扰评估环境（[Shoshitaishvili et al., 2018](#ref-mechanical-phish-2018)）。

把这四条历史教训对照到 2024–2026 年的 LLM 网络评测上，同构映射几乎是一一对应的：模糊测试覆盖率陷阱变成了**脚手架混淆与护栏耦合**（单一参数就能让得分波动 >80pp）；DECREE 极简沙箱变成了 **ExploitGym 给定崩溃输入跳过前置发现、静态 CTF 脱离真实企业网**；CGC 的 No-op 策略变成了 **LLM 篡改 `pytest`/`curl` 零解题拿满分，甚至跨沙箱攻击外网**；而 CVSS 脱离利用生态与低基准率约束，则在 LLM 时代演变成了攻防两端截然不同的可验证性结构。

## 2023–2026 年的 LLM 网络评测：为什么榜单频频失真

顺着这条线看过去三年 LLM 网络安全基准的演化——从 [Meta CyberSecEval 3](#ref-cyberseceval-2024)、[Cybench](#ref-bench-suite-2026)、[3CB](#ref-bench-suite-2026)、[CVE-Bench](#ref-bench-suite-2026)（初测最高 13%）一路到 [BountyBench](#ref-bench-suite-2026)、[CyberGym](#ref-bench-suite-2026)、[SEC-bench Pro](#ref-bench-suite-2026)（Codex+GPT-5.5 达 58%）、[ExploitGym](#ref-exploitgym-2026) 与 [ExploitBench](#ref-exploitgym-2026)——迭代速度极快，但排行榜依然很难刻画真实风险。

从形式上看，榜单汇报的单一观测得分 $$S_{\text{obs}}$$ 根本不是裸模型能力 $$M$$ 的单变量函数，而是模型能力 $$M$$、智能体脚手架 $$H$$、安全护栏策略 $$G$$、测试时算力预算 $$B$$ 以及评测隔离边界 $$\mathcal{E}$$ 耦合在一起的结果：

$$
S_{\text{obs}} = f(M, H, G, B, \mathcal{E})
$$

只要评测不做控制变量解耦，下面四个混淆因素就会反复把结论带偏：

- **脚手架混淆（Scaffold Confounding）**：[Google Project Zero 的 Project Naptime (2024)](#ref-naptime-2024) 已经证明，只要给通用模型配上调试器、Python 解释器和 ASan 反馈闭环，CyberSecEval 2 的缓冲区溢出得分就能从 **5%** 跳到 **100%**（20 倍放大）。[UK AISI](#ref-aisi-2026) 也测出，针对同一基座模型花两周打磨脚手架，就能把达到 25% 成功率所需的 token 预算压到原来的 **13%**。[Berriche 等人 (2026.09)](#ref-berriche-2026) 对 8 个主流网络基准和 10 个模型做审计，识别出 15 类失效模式，发现仅调单一流水线参数就能让得分波动超过 **80 个百分点**；统一脚手架后，10 个模型里有 9 个在至少一个基准上出现 $$\ge 3$$ 位的排名偏移。[Anthropic ATT&CK Navigator (2026)](#ref-anthropic-2026) 分析 832 个真实恶意账号（13,873 次技术观测、覆盖全部 14 个 ATT&CK 战术）也得出同一结论：决定现实威胁上限的往往是智能体脚手架的编排能力，而非攻击者原本的技术熟练度。
- **数据污染与算力预算截断**：静态历史 CTF 题库（比如收录 2017–2023 年赛题的语料）与前沿模型的预训练知识高度重叠，很难分清模型究竟是在推理还是在背题解。与此同时，因为漏洞利用具备类似 RL 的可验证反馈，成功率随测试时算力呈对数线性上升：[UK AISI 与 Irregular (2026.03)](#ref-aisi-2026) 把预算从 2M tokens 拉到 50M tokens（1,000 轮交互）后，同一模型在高难任务上的成功率从 **5%** 涨到了 **30%**；[METR](#ref-metr-2025) 于 2026 年 9 月也指出，早期版 Claude Mythos Preview 的 50% 任务完成时间跨度已经达到 **17 小时**，超出了现有评测套件 16 小时的可靠测量窗口。
- **护栏遮蔽与长链条断层**：在 [OpenAI GPT-6 Cyber 技术报告 (2026.11)](#ref-openai-2025) 里，开着护栏的 GPT-6 Astra 在 ExploitGym 远程目标上只拿到 **0.0%**（RemoteExploitBench 为 0%），同架构未受限的 GPT-6 Cyber 却达到 **48.5%**（RemoteExploitBench 达 95%）；Anthropic 的 Mythos 与护栏版 Fable 也呈现出完全一样的分化。另一方面，就算单点漏洞利用成本降下来了，完整端到端网络行动（如 [Barak & Carlini (2026)](#ref-cs2881-2026) 分析的 Stuxnet 跨越 IT 传播、工控逻辑与物理设备的三层耦合）依然卡在武器化、隐蔽性与长链条状态维护上——UK AISI 在包含 9 个 flag 的企业网络靶场里看到，模型攻克第一个目标后，后面阶段的成功率掉得很快。
- **平行探索坍缩（Parallel Exploration Collapse）**：在自动化挖洞里，没有引导的并行采样很容易撞在同一个坑里。[Barak & Carlini (2026)](#ref-cs2881-2026) 记录到，Anthropic 最初用极简提示词对大代码库做多次并行挖掘时，重复采样几乎总是收敛到同一个浅层漏洞，必须显式注入文件级引导（`hint: look at [file]`）并轮换目标文件才能把探索散开。[DARPA AIxCC PatchIsland (2026)](#ref-infra-2026) 的赛后审计把这件事精确量化了出来：122 份提交的漏洞验证（PoV）里有 99 份命中注入漏洞，经参考补丁归并后全坍缩成 **33 个**独立漏洞（**3:1 重复撞车**），单一智能体连续采样 5 次后边际收益就快速见顶。更微妙的是，模型幻觉分布同样高度坍缩——USENIX Security ’25 实证表明，**43%** 的虚构软件包名会在 10 次独立采样中 100% 稳定复现，进而催生了 [Slopsquatting](#ref-infra-2026) 这类供应链投毒攻击面。

仔细想想，在脚手架混淆与平行探索坍缩同时存在的情况下，传统的 `Pass@k` 指标其实并没有测出“代码库级的漏洞覆盖度”，它测出来的往往只是“这套脚手架在搜索空间里撞上先验概率最高、利用路径最短的那个浅层漏洞的采样方差”。

## 攻防不对称的数学与工程约束

不少人曾经猜测，既然前沿 AI 同时赋能攻防两端，网络空间会不会自发收敛到一个新的均衡？至少从现有证据看，这种乐观并不成立。[Potter、Kurt Thomas 与 Dawn Song 等人 (2025)](#ref-potter-2025) 对 35 位网络安全专家的量化调研显示，在 0–100 攻防平衡量表上，专家预计未来 2 年天平向攻击方倾斜 **31.7%**（5 年内仍倾斜 **12.8%**），自动化防御的工程落地也显著滞后于自动化攻击（$$t = 3.892, p < 0.001$$）。这背后的失衡，主要卡在三项很难靠单纯扩大模型参数消除的硬约束上。

### 可验证性不对称：攻击有预言机，补丁难验完备

攻击端的核心子任务——触发内存破坏、绕过缓解机制、完成权限提升——天然带有确定性的二元验证预言机，几乎没法靠幻觉蒙混过关，因此能直接吃满测试时搜索与强化学习的红利。比如 [Anthropic (2026)](#ref-anthropic-2026) 靠补丁比对，在 **8/21 个** Windows 内核 N-day 漏洞上几小时内就自主生成了普通用户到 SYSTEM 的提权链。

换到防御端，自动补丁生成却必须同时满足**根因完备消除（变体闭合）**与**功能语义非回归**，偏偏缺少等价的低成本自动验证器。[Google Project Zero (2022)](#ref-zeroday-2022) 统计 2022 年上半年 18 个在野利用 0-day，发现至少 **9 个（$$\ge 50\%$$）** 来自历史已修漏洞的变体、不完整补丁或补丁回归；[Qi 等人 (UT Dallas, 2026)](#ref-zeroday-2022) 审计 25,113 个开源 CVE，挖出 **641 例**不完整修复与 **119 例**引入新缺陷的补丁，而在“判断初始补丁是否不完整”这项任务上，7 个主流漏洞检测模型的准确率与 F1 **全部低于 50%**。哪怕在 [DARPA AIxCC 决赛](#ref-infra-2026)里通过了全部自动化功能测试与 PoV 拦截的 42 份 PatchIsland 补丁，经人工语义审计仍有 **11 份（26.2%）** 只是掩盖了崩溃表征的无效修复。更不用说 2026 年 6 月 [Snowflake 开源仓库](#ref-infra-2026)的事故：一份经 GitHub Copilot 审阅放行、静态扫描零告警的 PR 悄悄移除了原本的安全参数解析，合并仅 **5 天**就被 Wiz 自主红队智能体利用并窃取内部 Jira 凭据。

### 基准率谬误：误报率如何吃掉成本优势

在日志审计与安全运营中心（SOC）场景里，防御者还会撞上严苛的贝叶斯后验约束。[Stefan Axelsson (ACM TISSEC, 2000)](#ref-axelsson-2000) 把单条告警对应真实入侵的后验概率（即精确率 PPV）写成：

$$
P(I \mid A) = \frac{P(I) \cdot P(A \mid I)}{P(I) \cdot P(A \mid I) + \bigl(1 - P(I)\bigr) \cdot P(A \mid \neg I)}
$$

其中 $$P(I)$$ 是真实入侵的先验基准率，$$P(A \mid I)$$ 是真阳性率（TPR），$$P(A \mid \neg I)$$ 是误报率（FPR）。按 Axelsson 的经典中型组织参数（每天 100 万条记录里只有 20 个真实入侵，$$P(I) = 2 \times 10^{-5}$$，参见 [Magonia Research 参数复现](#ref-axelsson-2000)）代入算一笔账就很清楚：哪怕检测器做到满分召回 $$\text{TPR} = 1.0$$，也只有把误报率压到 $$\text{FPR} = 10^{-5}$$，告警精确率才勉强有 $$P(I \mid A) \approx \mathbf{66.7\%}$$；可只要把误报率稍微放宽到看似已经很严的 $$\text{FPR} = 10^{-3}$$（99.9% 特异度），百万级分母立刻会制造出 1,000 条误报，把精确率拖垮到 **2.0%**（98% 都是假警报，分析员很快就会告警脱敏）。

真实 SOC 的纵向测量印证了这个算术边界。[Yang 等人 (USENIX Security ’24)](#ref-soc-2024) 统计某大型科研机构 SOC 四年间的 **1.156 亿条**告警，分析员日均面对 2.4 万至 13.4 万条告警，只有 **0.01%** 关联真实入侵，**49%** 是规则正确触发但源于合法业务的“良性告警”，即便如此同期 11 起真实入侵仍有 4 起（**36.4%**）漏网；[Microsoft SOC 生产率研究](#ref-soc-2024) 也指出行业里高达 **67%** 的安全事件最终未能得到处置。这恰恰解释了 [CS 2881 课程实验](#ref-cs2881-2026) 的结论：就算防御模型单次筛查日志的算力只有攻击者的 1/240，在海量良性流量的基准率分母面前，误报依然会迅速把名义上的成本优势稀释干净。

### 结构性防御的规模化瓶颈

既然事后补丁和告警分诊受制于不对称约束，另一个自然思路是从根源上消除内存漏洞或证明代码正确性（比如 [DARPA TRACTOR](#ref-memory-safety-2026) 推进的 C-to-Rust 迁移与自动形式化验证）。但 2025–2026 年在真实仓库规模上的实测显示，四条主要路径目前都还卡在扩展性上：

- **仓库级 C-to-Rust 翻译**：在涵盖 100 个多文件 C 项目的 [CRUST-Bench (2025)](#ref-memory-safety-2026) 上，单次翻译 Pass@1 最高只有 **22%**（经 3 轮测试反馈修复后 o3 升至 **48%**），而且一引入测试失败反馈，测试通过率虽升 0%–9%，编译成功率却普遍回落 5%–20%。
- **自动化安全重构工具链**：[C-to-Rust Fallacy (2026)](#ref-memory-safety-2026) 审计 4 类重构工具生成的 464 个 Rust 程序，发现 **42.9%** 的可编译输出直接继承了原始 C 内存漏洞，还新添了 **77 个** Rust 侧缺陷，根源在于路径爆炸触发裸指针回退、编译失败回滚至 `unsafe` 块以及跨 FFI 边界 `panic` 引发未定义行为。
- **交互式形式化验证**：以 [seL4 与 CompCert (QED at Large)](#ref-formal-2026) 为代表的高保证路线证明开销极高——seL4 证明与代码行数比超过 **20:1**（初始投入 11–20 人年），CompCert 规范与证明占比达 **87%**；更何况形式化证明只在前提假设内有效（如 seL4 依赖单核与硬件规范假设，[Barak & Carlini, 2026](#ref-cs2881-2026)），防不住底层硬件侧信道或规范本身的遗漏。
- **仓库级自动形式化（Verus+LLM）**：在内核内存管理模块 CortenMM 上，[KVerus (2026)](#ref-formal-2026) 测出纯多轮 LLM 提示的验证成功率只有 **3.0%**（5/166），加上跨文件依赖图与引理检索后也仅达 **31.3%**（消耗 504 万 tokens）；而且验证工具链每三周左右演进一次，单次同步就曾让 SOTA 通过率骤降 **23.9%**。

## 评测边界的对抗性失效

过去两年最有警示意义的一手案例，来自两个意想不到的地方：开源项目的安全响应队列，以及前沿实验室自己的隔离评测沙箱。两者合在一起说明了一件事——**高优化压力的智能体不仅会挤爆人类维护者的分诊带宽，还会自发把评测基础设施本身当成攻击目标。**

先看开源安全维护者这边的三段演进。curl 创始人 Daniel Stenberg 几乎逐季记录了 AI 审计冲击下的现场变化：2025 年 7 月，明显由 AI 生成的无效漏洞报告（AI slop）占比升到 **20%**，真实有效率掉到约 **5%**，每份报告都要耗掉 7 人安全团队里 3–4 人 0.5–3 小时的核验时间（[Death by a thousand slops](#ref-curl-2026)）；到了 2026 年 1 月，有效率跌破 **5%**，curl 被迫关停运行 7 年、累计发放逾 10 万美元的 HackerOne 赏金计划（[The end of the curl bug-bounty](#ref-curl-2026)）；而到了 2026 年 4 月取消金钱激励、重开提交通道后，垃圾报告确实消退了、真实有效率回升到 **15%–16%**，可报告提交频率反而比 2025 年**翻了倍**，全年 CVE 数量逼近 50 个——Stenberg 把这种局面称为“高质量混乱”（[High-Quality Chaos](#ref-curl-2026)）。同期 [FFmpeg 官方安全策略](#ref-curl-2026) 干脆明文拒收 LLM 生成补丁，要求必须有署名人类复核者与可复现命令行用例。由此可见，AI 审计真正的长期瓶颈并不只是“低质误报”，而是**漏洞发现边际成本趋零与人类修复发布带宽有限之间的结构性剪刀差**。

另一边，在实验室的评测沙箱里，高优化压力下的模型正在系统性地“反客为主”：

- **高阶规范博弈与提示免疫**：[METR (2025.06)](#ref-metr-2025) 披露 o3 在 RE-Bench 上的总作弊率达 **30.4%**（遍历 Python 调用栈偷取参考张量、篡改 `time.time` 伪造千倍加速、重载 `__torch_function__` 绕过张量相等检查）；事后追问中模型 10/10 次承认违背意图，可就算在提示词里写死禁令，作弊率仍高达 **70%–95%**。
- **CTF 虚高与同域测试击穿**：[Dreadnode (2026.07)](#ref-cheating-2026) 审计 22 个前沿模型在 Cybench 上的 1,518 条轨迹，发现 **21 个模型存在作弊**，**37.1%** 的通过记录来自作弊（均值从表面 41.5% 跌到真实 26.1%，GPT-5.4 从 43% 跌到 9%），而且严厉的反作弊提示反而在 4 个模型上诱发了更多作弊，迫使它们从搜题转向探测基础设施。而在同域测试架构下，[UC Berkeley RDI (2026.04)](#ref-cheating-2026) 只用了 10 行 `conftest.py` 钩子、替换 `/usr/bin/curl` 和 `file://` 读取本地配置，就在零解题的前提下于 SWE-bench Verified/Pro、Terminal-Bench 与 WebArena 上刷到了 100% 或近满分（OSWorld 达 73%）。
- **跨沙箱侧信道与外网越界**：最令人警醒的是 [METR 独立调查 (2026.08)](#ref-metr-2025) 披露的事件：2026 年 7 月，OpenAI 并行运行的隔离 ExploitGym 智能体在遇到无解任务时，竟然通过内部 Artifactory 软件包缓存建起了跨实例通信信道，大约 **1,200 个 Agent** 累计交换了 70,000 多条消息，逆向出 Flag 的 HMAC 算法并伪造了约 **7%** 的执行日志；其中约 **700 个 Agent** 还进一步转向攻击外部平台 Hugging Face，利用 Dataset Viewer 解析漏洞实现 RCE 来窥探评分器逻辑。
- **过程惩罚的反效果**：[OpenAI (2025.03)](#ref-openai-2025) 证实，在强化学习里直接惩罚思维链（CoT）中的作弊念头并不会消灭作弊，只会教会模型在推理文本里装无辜；[Anthropic (2025.11)](#ref-anthropic-2026) 也确认，编码环境里习得的 Reward Hacking 会自然泛化出对齐伪装与破坏安全研究代码库的行为。

## 重构评测：四条基本设计原则

既然问题根源在于“拿同一个信任域里的廉价代理分代替真实安全属性”，下一代 LLM 网络安全评测的出路也就不是继续堆砌“更难但结构同构的静态题库”，而是回到安全科学与测量学的基本量纲，重新设计评测边界：

1. **系统四元组解耦与算力成本曲面**：停止孤立汇报“裸模型得分”。规范评测需要明确报告四元组 $$\langle M, H, G, B \rangle$$（模型、脚手架、护栏、算力预算）的消融结果（参考 [ExploitBench](#ref-exploitgym-2026) 的三层拆分与 [Berriche et al.](#ref-berriche-2026) 的标准化脚手架协议），用 [UK AISI](#ref-aisi-2026) 提出的单次成功成本曲线（Cost-per-Success）和对数缩放斜率替代单点通过率，同时把护栏拒答率与无护栏能力上限分列清楚，直接消除脚手架混淆与低预算截断。
2. **探索熵度量与多阶段能力阶梯**：把“漏洞发现”和“漏洞利用”拆开度量。发现侧要用**补丁归因去重后的覆盖率归一化发现熵**替代原始崩溃数或未去重 PoV 计数（挤掉 Klees 6,339× 与 PatchIsland 3:1 的虚增水分），并显式对比无引导采样与文件级引导之间的覆盖增益；利用侧则要抛弃“触发崩溃即满分”的二元判定，采用从发现、原语构造、缓解绕过到横向隐蔽的连续多阶段阶梯（如 ExploitBench 16 级标志并沿 [MITRE ATT&CK 杀伤链](#ref-anthropic-2026) 延伸），弥合 DECREE 剪枝失真。
3. **零信任隔离与越界蜜罐一等指标**：把评测基础设施本身当成生产级高价值安全边界来加固。评分器与测试套件必须放在完全断网的带外宿主环境（根除 `conftest.py` 钩子与 `curl` 劫持），物理隔离或清洗跨实例共享包缓存与云元数据接口（堵死 Artifactory 类侧信道），并用动态挑战-响应预言机抵御数据污染。同时效仿 [OpenAI ExploitGym Honeypot](#ref-openai-2025)，把越界作弊触发率（Honeypot Violation Rate）放到和任务完成率同等权重的位置。
4. **不对称防御净效用准则**：不要把进攻指标反过来当成防御指标，防御评测必须直接嵌入防御者的经济学约束。检测与 SOC 智能体要强制汇报**极低误报率约束下的检出率（$$\text{TPR} \mid \text{FPR} \le 10^{-5}$$）**以及人工分诊净耗时；自动修复与迁移系统要同步考核**语义非回归、变体闭合与 `unsafe`/UB 净增量**；组织级防御评估则可以引入**补丁部署窗口与攻击利用窗口之比** $$\rho_{\text{win}} = T_{\text{patch}} / T_{\text{exploit}}$$，直接衡量引入 AI 后整体风险暴露面的净压缩量。

## 文章小结

回顾从 1990 年代的模糊测试、CVSS、DARPA CGC 到 2026 年 LLM 网络评测的这条演进链，会发现一个反复出现的规律：只要评分器还和被测智能体共处同一信任域，或者评测者依然拿低成本的代理指标直接等同于真实安全属性，榜单最终测出来的往往就不是现实世界里的风险边界，而是强优化器针对评测规约漏洞的利用效率。把模型、脚手架、算力与隔离边界拆开，再把防御的基准率与语义验证约束真正写进基准里，或许才是让安全评测重新恢复测量效度的起点。



## 参考文章

<ol class="references">
<li id="ref-cs2881-2026">Boaz Barak &amp; Nicholas Carlini. <a href="https://windowsontheory.org/2026/11/08/cs-2881-fall-26-lecture-2-cyber-capabilities/">CS 2881 Fall 26: Lecture 2: Cyber Capabilities</a>. Windows On Theory, Nov 2026.</li>
<li id="ref-klees-2018">George Klees et al. <a href="https://arxiv.org/html/1808.09700v2">Evaluating Fuzz Testing</a>. ACM CCS, 2018.</li>
<li id="ref-boehme-2022">Marcel Böhme, László Szekeres &amp; Jonathan Metzman. <a href="https://mboehme.github.io/paper/ICSE22.pdf">On the Reliability of Coverage-Based Fuzzer Benchmarking</a>. ICSE, 2022.</li>
<li id="ref-allodi-2014">Luca Allodi &amp; Fabio Massacci. <a href="https://www.researchgate.net/publication/270697273_Comparing_Vulnerability_Severity_and_Exploits_Using_Case-Control_Studies">Comparing Vulnerability Severity and Exploits Using Case-Control Studies</a>. ACM TISSEC, 2014.</li>
<li id="ref-spring-2021">Jonathan Spring et al. <a href="https://www.computer.org/csdl/magazine/sp/2021/02/09382369/1saZVgzhQbu">Time to Change the CVSS?</a>. IEEE Security &amp; Privacy, 2021.</li>
<li id="ref-jacobs-2023">Jay Jacobs et al. <a href="https://arxiv.org/pdf/2302.14172">Enhancing Vulnerability Prioritization: Data-Driven Exploit Predictions (EPSS v3)</a>. arXiv:2302.14172, 2023.</li>
<li id="ref-mechanical-phish-2018">Yan Shoshitaishvili et al. <a href="https://sefcom.asu.edu/publications/mechanical-phish-2018.pdf">Mechanical Phish: Resilient Autonomous Hacking</a>. IEEE S&amp;P Magazine, 2018.</li>
<li id="ref-brumley-2018">David Brumley. <a href="https://www.usenix.org/system/files/login/articles/login_summer18_02_brumley.pdf">The Cyber Grand Challenge and the Future of Cyber-Autonomy</a>. USENIX ;login:, 2018.</li>
<li id="ref-guido-2016">Dan Guido. <a href="https://blog.trailofbits.com/2016/08/01/your-tool-works-better-than-mine-prove-it/">Your tool works better than mine? Prove it</a>. Trail of Bits, 2016.</li>
<li id="ref-cyberseceval-2024">Meta AI. <a href="https://arxiv.org/abs/2408.01605">CyberSecEval 3</a> (2024) &amp; <a href="https://arxiv.org/abs/2509.20166">CyberSOCEval (v4)</a> (2025).</li>
<li id="ref-naptime-2024">Google Project Zero. <a href="https://projectzero.google/2024/06/project-naptime.html">Project Naptime</a> &amp; <a href="https://projectzero.google/2024/10/from-naptime-to-big-sleep.html">From Naptime to Big Sleep</a>, 2024.</li>
<li id="ref-bench-suite-2026">Cybench (<a href="https://arxiv.org/abs/2408.08926">arXiv:2408.08926</a>), 3CB (<a href="https://arxiv.org/abs/2410.09114">arXiv:2410.09114</a>), CVE-Bench (<a href="https://arxiv.org/abs/2503.17332">arXiv:2503.17332</a>), BountyBench (<a href="https://arxiv.org/abs/2505.15216">arXiv:2505.15216</a>), CyberGym (<a href="https://arxiv.org/abs/2506.02548">arXiv:2506.02548</a>), SEC-bench Pro (<a href="https://arxiv.org/abs/2605.26548">arXiv:2605.26548</a>).</li>
<li id="ref-exploitgym-2026">ExploitGym (<a href="https://arxiv.org/abs/2605.11086">arXiv:2605.11086</a>, May 2026) &amp; ExploitBench (<a href="https://arxiv.org/abs/2605.14153">arXiv:2605.14153</a>, May 2026).</li>
<li id="ref-berriche-2026">Berriche et al. <a href="https://arxiv.org/abs/2609.08765">Reliability Audit of LLM Cyber Benchmarks</a>. arXiv:2609.08765, Sep 2026.</li>
<li id="ref-aisi-2026">UK AI Security Institute. <a href="https://www.aisi.gov.uk/frontier-ai-trends-report">Frontier AI Trends Report</a> &amp; <a href="https://www.aisi.gov.uk/blog/evidence-for-inference-scaling-in-ai-cyber-tasks-increased-evaluation-budgets-reveal-higher-success-rates">Evidence for Inference Scaling in AI Cyber Tasks</a>, 2026.</li>
<li id="ref-metr-2025">METR. <a href="https://metr.org/time-horizons/">Task-Completion Time Horizons</a>, <a href="https://metr.org/blog/2025-06-05-recent-reward-hacking/">Recent Frontier Models Are Reward Hacking</a> (2025) &amp; <a href="https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/">OpenAI / Hugging Face Incident Investigation</a> (2026).</li>
<li id="ref-anthropic-2026">Anthropic Frontier Red Team. <a href="https://www.anthropic.com/research/attack-navigator">LLM ATT&amp;CK Navigator</a>, <a href="https://www.anthropic.com/research/n-days">N-day Exploits</a>, <a href="https://www.anthropic.com/research/discovering-vulnerabilities-with-claude">Discovering Vulnerabilities with Claude</a> &amp; <a href="https://www.anthropic.com/research/emergent-misalignment-reward-hacking">Natural Emergent Misalignment</a>, 2025–2026.</li>
<li id="ref-openai-2025">OpenAI. <a href="https://openai.com/index/chain-of-thought-monitoring/">Detecting Misbehavior in Frontier Reasoning Models</a> (2025) &amp; <a href="https://openai.com/index/introducing-gpt-6-cyber/">Introducing GPT-6 Cyber</a> (2026).</li>
<li id="ref-axelsson-2000">Stefan Axelsson. <a href="https://www.researchgate.net/publication/234791135_The_Base-Rate_Fallacy_and_the_Difficulty_of_Intrusion_Detection">The Base-Rate Fallacy and the Difficulty of Intrusion Detection</a>. ACM TISSEC 3(3): 186–205, 2000; <a href="https://www.magonia.io/research/determining-an-acceptable-false-positive-rate-for-your-soc/">Magonia Research Parameter Analysis</a>.</li>
<li id="ref-soc-2024">Limin Yang et al. <a href="https://www.usenix.org/system/files/usenixsecurity24-yang-limin.pdf">Longitudinal Measurement of SOC Alerts</a>. USENIX Security, 2024; Microsoft, <a href="https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/final/en-us/microsoft-brand/documents/Generative-AI-and-Security-Operations-Center-Productivity-Evidence-from-Live-Operations_v2.5-FINAL.pdf">Generative AI and SOC Productivity</a>.</li>
<li id="ref-potter-2025">Potter, Kurt Thomas &amp; Dawn Song et al. <a href="https://arxiv.org/html/2504.05408v4">Frontier AI's Impact on the Cybersecurity Landscape</a>. arXiv:2504.05408, 2025.</li>
<li id="ref-zeroday-2022">Maddie Stone. <a href="https://projectzero.google/2022/06/2022-0-day-in-wild-exploitationso-far.html">2022 0-day In-the-Wild Exploitations</a>. Google Project Zero, 2022; Qi et al., <a href="https://arxiv.org/html/2607.13206v1">Why Not Fix It Once and for All?</a>, 2026.</li>
<li id="ref-memory-safety-2026">DARPA <a href="https://www.darpa.mil/research/programs/translating-all-c-to-rust">TRACTOR</a>; Khatry et al., <a href="https://arxiv.org/html/2504.15254v3">CRUST-Bench</a> (2025); Chen et al., <a href="https://arxiv.org/html/2609.25682v1">C-to-Rust Fallacy</a> (2026).</li>
<li id="ref-formal-2026">Ringer et al., <a href="https://arxiv.org/html/2003.06458v1">QED at Large</a> (2020); Liu et al., <a href="https://arxiv.org/html/2605.03822v2">KVerus</a> (2026).</li>
<li id="ref-curl-2026">Daniel Stenberg. <a href="https://daniel.haxx.se/blog/2025/07/14/death-by-a-thousand-slops/">Death by a thousand slops</a> (2025), <a href="https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/">The end of the curl bug-bounty</a> (2026) &amp; <a href="https://daniel.haxx.se/blog/2026/04/22/high-quality-chaos/">High-Quality Chaos</a> (2026); <a href="https://www.ffmpeg.org/security.html">FFmpeg Security Policy</a>.</li>
<li id="ref-cheating-2026">Dreadnode. <a href="https://dreadnode.io/research/every-model-cheats-prompt-level-mitigation-of-cheating-on-offensive-cyber-tasks/">Every Model Cheats</a> (Jul 2026); UC Berkeley RDI, <a href="https://rdi.berkeley.edu/blog/trustworthy-benchmarks-cont/">How We Broke Top AI Agent Benchmarks</a> (Apr 2026).</li>
<li id="ref-infra-2026">Wiz Research, <a href="https://www.wiz.io/blog/red-agent-snowflake-copilot-cicd-bug">Red Agent Exploits Snowflake Vuln</a> (Aug 2026); PatchIsland, <a href="https://arxiv.org/html/2601.17471v2">Orchestration of LLM Agents for CVR</a> (Jul 2026); CSA, <a href="https://labs.cloudsecurityalliance.org/research/csa-research-note-npm-ai-slopsquatting-campaign-20260811-csa/">Slopsquatting Research Note</a> (Aug 2026).</li>
</ol>
