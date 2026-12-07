---
title: 大模型评测科学
date: 2026-11-15
math: true
summary: 当静态榜单因污染、风格偏见与脚手架混淆接连失灵，甚至反向塑造出模型参差不齐的能力表现，本文从当代 AI 评测危机出发，汲取安全科学、软件验证与心理测量学的底层约束，结合任务结构与能力基本结构拆解，构建从“诊断评测盲区”到“生产结构增强数据”的新一代大模型评测科学。
keywords: [LLM评测, 评测科学, 任务结构, 能力原语, 长上下文检索推理, 数据增强, 脚手架, 构念效度]
---

2026 年 2 月，OpenAI 正式停用软件工程基准 SWE-bench Verified（[OpenAI, 2026](#ref-openai-2026)）；同一时期，人类盲测榜单 Chatbot Arena 被证实深受回复长度左右（[LMSYS, 2024](#ref-lmsys-2024)）；在 MMLU-Pro 与 GPQA 上拿到相同总分的顶尖模型，也会在大量推理题上给出相反答案（[Benchmark Illusion, 2026](#ref-benchmark-illusion-2026)）。

过去十年，机器学习社区习惯把“跑通排行榜”等同于“证明能力”。这套自 1980 年代沿用至今的通用任务框架（Common Task Framework, CTF），依赖固定公开数据集与统一标量指标驱动迭代（[Raji et al., 2021](#ref-raji-2021)）。在语音识别、机器翻译等边界清晰的任务里，它确实高效；可当被测对象变成写代码、调工具、做长程规划的通用智能体时，静态榜单的测量效度正在失效。

更棘手的是：**评测从不只是测量工具，它本身就是训练信号。** 当后训练优化、强化学习奖励与发布决策绑死在粗粒度静态榜单上，现有评测机制反过来塑造了模型参差不齐的“锯齿状”能力轮廓——只要某种能力容易写成可自动验证的题库（如竞赛数学、短程代码补全、字面大海捞针），分数就被迅速推高到接近饱和；一旦换个问题结构、缺乏自动判分或进入长程多步任务，表现便断崖式下跌。

破局的关键，是在系统解耦之后把单项能力拆解为底层基本结构——既用结构图谱反查现有评测的盲区，也围绕薄弱结构定向生产增强数据。

## 为什么造出“偏科模型”

2024 至 2026 年的多项独立实证审计表明，主流大模型榜单自身的噪声与系统偏差，已大过前沿模型间的分差。失灵集中在四个切面：

1. **测试预言机失效与训练污染（SWE-bench Verified）**：2026 年 2 月 [OpenAI 停用 SWE-bench Verified](#ref-openai-2026) 时，工程师逐一审计 138 道难题，发现至少 **59.4%** 存在缺陷——其中 **35.5%** 强行绑定特定实现细节而误杀正确解（过窄测试），**18.8%** 考核题面未说明的功能（过宽测试）。与此同时，15 轮自适应红队探测证实所有受测前沿模型都回忆出了标准补丁或发行说明；独立研究量化显示，剔除污染样本后，头部提交在 1–4 小时子集上的相对解决率下降超过 **20%**（[arXiv:2610.19447](#ref-swebench-contam-2026)）。
2. **风格偏见与榜单套利（Chatbot Arena）**：[LMSYS（2024）](#ref-lmsys-2024) 在 Bradley-Terry 回归中拆出风格协变量后发现，**回复长度**是最强的无关干扰项——长度系数达 0.249，把列表（0.031）与粗体（0.019）甩开一个量级，剥离风格后多名高排名轻量模型名次随之回落。NeurIPS 2025 论文[《The Leaderboard Illusion》（Singh et al., 2025）](#ref-singh-2025) 审计了 200 万场对战与 243 个模型，揭露了更隐蔽的不对称：头部闭源厂商可在发布前私测多达 27 个变体并撤回低分结果；OpenAI（20.4%）与 Google（19.2%）两家拿走了近四成平台数据，83 个开源模型合计只分到 29.7%，少量平台分布反馈就能换来高达 112% 的过拟合涨幅。
3. **基准幻觉与统计失范**：[Benchmark Illusion（2026）](#ref-benchmark-illusion-2026) 揭示了比分数饱和更隐蔽的危机——在 MMLU-Pro 与 GPQA 上总分相同的模型，会在 **16%–66%** 的题目上互有对错（顶尖前沿模型间仍有 16%–38%）；把同等基准得分的模型换进社会科学复现实验，估计出的处理效应会波动超 **80%** 甚至反转正负号。此外，[Evan Miller（2024）](#ref-miller-2024) 指出忽视阅读理解题组的段落聚类相关性会让标准误被低估 **3 倍以上**；斯坦福 [BetterBench（NeurIPS 2024）](#ref-betterbench-2024) 审计 24 个主流基准后也确认，多数榜单未满足基本的统计显著性与复现规范。
4. **权重与脚手架的归因混杂**：[Yunbei Zhang 等人（2026）](#ref-zhang-2026) 提出**约束瓶颈假说**——当底层前沿模型能力接近时，负责上下文管理、工具交互与重试策略的执行脚手架（Harness）比模型权重更能决定成败，其方差可达模型方差的数倍并直接翻转排名。

## 他山之石

**安全科学**、**软件验证**与**心理测量学**划出了三道硬边界：

* **安全科学：系统级涌现与职责分离。** 还原论假设“孤立模型在安全与能力题库上拿高分，装进应用就可靠”，但 Charles Perrow 在[《Normal Accidents》（1984/1999）](#ref-perrow-1984) 证明，一旦系统同时具备高交互复杂性与紧耦合，局部微小异常就会沿隐蔽路径级联成系统事故，单纯堆叠额外校验反而会增加交互不透明性（2025–2026 年的实证审计显示，高达 **83%** 的智能体评测依然只看孤立指标，忽视交互与级联风险，见 [Safety Under Scaffolding, 2026](#ref-scaffolding-2026)；[Cascading Effects, 2026](#ref-cascading-2026)）。James Reason 的[瑞士奶酪模型（2000）](#ref-reason-2000) 指出，系统风险常源自权限、激励与架构里的**潜伏条件**，而非单次表层失误；MIT 教授 Nancy Leveson 的 **STAMP/STPA** 则将安全重构为控制论问题——只要控制器对外部状态的内部**过程模型（Process Model）**与现实脱节，即便每个模块 100% 按局部规则运行，系统仍会发出漏给、误给、错时或错序的四类不安全控制动作（[Leveson & Thomas](#ref-leveson-stpa)；[arXiv:2503.12043](#ref-stpa-ai-2025)）。航空（[波音 737 MAX 监管外包教训](#ref-boeing-2020)）、核电与制药（[FDA Sentinel 主动药物警戒](#ref-fda-clinical)）共同沉淀出两条铁律：**测试必须覆盖系统闭环并延伸到上线后持续监测，且发展与独立认证必须职责分离。**
* **软件验证：可测试性上限与预言机难题。** Edsger Dijkstra 在 [EWD 249（1969）](#ref-dijkstra-1969) 划下了测试的数学底线：“测试只能证明缺陷存在，永远无法证明没有缺陷。”当智能体执行 $$N$$ 步串联任务、单步正确率为 $$p$$ 时，整条链的成功率按 $$P_{\text{system}} = p^N$$ 衰减——哪怕单步高达 $$0.98$$，50 步后也会跌到 $$0.364$$。[莱斯定理](#ref-rice-theorem) 进一步证明程序非平凡语义属性不可判定，而 [Ariane 5 首飞解体（1996）](#ref-ariane5-1996) 说明，在旧分布里充分验证过的模块，一旦进入分布外环境依然会瞬间崩溃。面对开放式 AI 输出缺乏唯一标准答案的**预言机难题**（[Barr et al., 2015](#ref-barr-2015)），软件验证界绕开精确真值的三条路径极具启发：用**蜕变测试**检验输入变换下的输出不变量（[Segura et al., 2016](#ref-segura-2016)），用**基于属性的测试**检验通用代数约束（[QuickCheck, 2000](#ref-quickcheck-2000)），用**增量变异测试**反向审计测试套件本身的检出能力（[Google, Petrović et al., 2021](#ref-petrovic-2021)），并用**运行时验证（RV）**（[Leucker & Schallhart, 2009](#ref-leucker-2009)）与**混沌工程**（[Basiri et al., 2016](#ref-basiri-2016)）把验证延伸到真实生产轨迹。
* **心理测量学：潜在构念、信息量与指标腐化。** “推理能力”“长程记忆”都不是能直接尺量的物理量，而是必须通过理论预测与外部相关性交叉印证的潜在**构念**（[Cronbach & Meehl, 1955](#ref-cronbach-1955)）。[Messick（1995）](#ref-messick-1995) 警示了两类效度污染：**构念代表不足**（题库太窄，漏掉核心维度）与**构念无关变异（CIV）**（分数被回复长度、排版套路带偏），把表面“看起来像”真实场景当成科学证据更是常见误区。方法上，多数 AI 榜单仍停留在样本依赖的等权平均分，而教育测量用**项目反应理论（IRT）**把“题目难度/区分度”与“模型潜变量能力 $$\theta$$”解耦，并用**计算机化自适应测验（CAT）**按费舍尔信息量动态选题以躲开天花板效应（[PMC5875705](#ref-irt-pmc-2018)；[arXiv:2404.00712](#ref-cat-2024)）。更底层的是**坎贝尔与古德哈特定律**（[Campbell, 1979](#ref-campbell-1979)；[Manheim & Garrabrant, 2018](#ref-manheim-2018)）：一旦高利害决策绑定单一量化代理指标，优化压力便会沿回归、极端、因果或对抗路径将指标腐化——从识别医院水印的“聪明的汉斯”捷径学习（[Geirhos et al., 2020](#ref-geirhos-2020)）到“全宇宙基准谬误”（[Raji et al., 2021](#ref-raji-2021)），AI 社区把教育史上的应试窄化重演了一遍。

单靠把静态考卷出难、多加几个基准，无法打破这些结构约束；破局必须进入任务与能力内部的结构。

## 任务结构与能力原语

### 能力“基”与脚手架控制回路

要解释“为什么单轮考题全对的模型，一进 50 步长程任务就频繁崩塌”，[Alex Zhang（2026）](#ref-alex-zhang-2026) 提出的**任务结构（Structure of Tasks）**提供了清晰的剖面：复杂自然语言与工程任务的解法，本质上是一组底层**能力“基（Basis of Capabilities）”**的模块化组合。

沿着这条思路，“超长上下文”与“超长视野”难题拆到底是一串更短、更常规的子任务。决定成败的分水岭在于两条执行路径：
* **端到端分布外轨迹**：把原始需求、多轮查询、冗长工具输出和中间草稿全塞进同一个上下文窗口。整条轨迹远超训练分布，一旦失败，分不清是上下文干扰拖垮了注意力，还是底层能力本身不足。
* **局部在分布内组合**：借助脚手架（按需检索、代码沙盒、子智能体派生），把长程任务切分成一系列模型在分布内熟练的短调用。

结合 Leveson 的控制论与 [Yunbei Zhang 等人（2026）](#ref-zhang-2026) 的框架，智能体的表现与安全性由模型策略 $$\pi_{\text{LLM}}$$、脚手架控制器 $$\mathcal{H}$$ 和交互环境 $$\mathcal{E}$$ 三者耦合决定。因此，严肃评测的第一步是把混杂的端到端总分拆回三条正交测量轴：
1. **底层能力“基”轴**：跳出粗糙的学科大类，刻画 $$\pi_{\text{LLM}}$$ 在原子认知维度上的分布内上限（如 [ADeLe 18 项不饱和通用需求量表](#ref-burden-2025) 与贝叶斯三角测量）；
2. **脚手架控制回路轴**：采用 [VERA（2026）](#ref-vera-2026) 的单轴冻结协议——固定 $$\mathcal{H}$$ 测 $$\pi_{\text{LLM}}$$，再固定 $$\pi_{\text{LLM}}$$ 测 $$\mathcal{H}$$ 的上下文管理、容错与 STPA 控制安全性；
3. **自主组合元能力轴**：考察模型自己充当编排者的能力——能否自主卸载上下文、拆分子步骤，并在越出自身分布内边界时主动求助或中止。

### 把单项能力评测拆解为基本结构

既然粗粒度评测正在反向塑造模型参差不齐的能力表现，**单项能力评测就不应止步于黑盒总分，而应拆解为底层的“基本结构”。**

结构拆解有两项直接用途：
1. **诊断评测自身的不足**：对照能力的基本结构图谱审视现有基准，能直接看出测试集在哪些结构上过采样（制造虚假饱和），又在哪些结构及其组合上空白（留下真实场景盲区）。
2. **定向生产结构增强数据**：当结构化评测暴露出模型在某个基本结构上偏弱时，研发团队不再堆砌同质数据，而是直接围绕该薄弱结构生成多样化的**结构增强训练数据**，补齐短板。

**按评测结构造训练数据，和“对着考纲刷合成题（teaching to the test）”有什么区别？**

分界线在于，你操作的是**表层任务模板**，还是**跨任务复用的底层能力原语**。

拿评估模型**玩游戏**的能力打个比方。如果某款游戏评测里模型得分很低，最偷懒的做法是采集这款游戏的通关轨迹或批量合成相似关卡去刷强化学习——分数很快就会上去，但它记住的只是特定地图和规则的局部套路，换一款机制不同的游戏照样崩塌。这就是典型的古德哈特陷阱。

把“玩游戏”往下拆到基本结构，就会发现它依赖一组更底层的能力原语，其一就是**对时间的感知**——理解动作冷却周期、并行事件的先后次序、倒计时窗口与提前量规划。当你围绕“时间感知”分析现有评测的缺口，并跨场景构造时序估算、状态延迟与时间窗对齐的增强数据时，修补的不再是单张考卷，而是能跨游戏、任务调度与真实交互迁移的通用能力。

这条路线必须守住一条源自安全科学的红线：**诊断与造数据的结构探针，必须与最终验收评测硬隔离。** 用来驱动数据生产的“时间感知”结构模板，不能原样放回最终榜单里自测；检验结构增强是否生效的唯一标准，是看模型在**未见过的下游任务与全新领域**中，是否展现出跨任务的能力迁移。

## 案例：用“长上下文检索推理”走通评测→数据闭环

### 1. 塑偏现状：99% 的表层高分与真实长程推理的断层

过去两年，以“大海捞针（Needle-in-a-Haystack, NIAH）”及其变体为代表的长上下文基准，主导了长窗口能力的宣传与优化。这类测试把长上下文简化成了一个单一动作：在数万乃至上百万 token 的无关文本里，捞出一句和提问字面重合的“针”。

在榜单激励下，前沿模型迅速在这一指标上刷出了满屏绿色的 99%+ 热力图。但一线工程师把这些“百万窗口满分模型”接进真实的跨文件代码排障、长合同合规审阅或几十轮工具调用轨迹分析后，落差立现：只要线索不再和提问字面重合、需要跨段拼合逻辑，或者后文的一句修订推翻了前文设定，准确率就会断崖式滑落。问题不在窗口容量，而在单一形态的字面检索评测把模型训成了“关键词高亮检索器”。

### 2. 拆解基本结构：长上下文检索推理到底由什么构成？

这项能力可拆为五项可独立观测、也可受控组合的基本结构：

1. **跨语义隐式定位**：目标证据与查询之间不存在字面重合，模型必须依赖概念等价、别名映射或跨段指代链条才能命中有效信息。
2. **多跳依赖与跨段绑定**：答案不完整存在于单一位置，必须将分散在上下文不同区间的多条局部事实按逻辑或实体关系桥接起来（例如从 A 段查出实体编号，去 B 段查对应权限规则，再结合 C 段的当前配置得出结论）。
3. **动态状态追踪与冲突消解**：真实长文档与多轮交互充满状态演进——前文确立的变量值、政策条款或诊断结论，可能在后文被补丁、修订通知或例外条款部分推翻。模型必须维护随位置演进的状态表，识别版本优先级，而不是被前文高频出现的过时信息牵着走。
4. **强诱饵与近似干扰抑制**：上下文中存在大量表面格式相同、实体名相近、仅在某个约束条件（时间、适用范围、否定词）上不同的“近义干扰项”。这一结构专门检验模型在做精确边界核对，还是靠浅层语义相似度蒙答案。
5. **全局聚合与负样本弃权**：要求扫描全窗口完成计数、排序、极值比较或矛盾排查，并在目标信息缺失或条件不足时诚实判定“无法得出”，抵制强行缝合幻觉的冲动。

### 3. 反查评测不足：用结构图谱照出基准盲区

用这五项结构对照现有长上下文基准：

* **结构过采样导致的虚假饱和**：传统单针/多针检索基准把多数样本压在了“字面显式定位”甚至单跳抽取上，鲜少覆盖测试成本高昂的冲突消解与全局聚合，导致榜单在模型能力尚且残缺时就提前触顶。
* **关键组合结构的系统性盲区**：真实工程任务多为复合结构——例如“近似诱饵 + 动态状态覆盖 + 跨段多跳”。现有基准大多在静态背景噪声里插入孤立线索，缺乏随篇幅演化的因果状态链，也缺少“证据不存在时应拒答”的负样本比例，纵容了模型在长窗口下的过度自信与幻觉补全。
* **构念无关变异的隐藏干扰**：许多基准把关键线索固定在特定相对位置，或使用与背景文本语域格格不入的插入句，让模型靠“识别文风突兀段”这种捷径拿高分，却测不出同语域长文档下的真实检索能力。

### 4. 定向生产结构增强数据与独立迁移验收

一旦结构化诊断定位出模型在“显式定位”已饱和、但在**动态状态追踪与冲突消解**和**强诱饵抑制**上有短板，评测就可以直接反哺数据生产：

* **围绕薄弱结构做跨领域合成**：针对“动态状态追踪与冲突消解”，直接抽取该结构的抽象图式（初始状态 → 多次局部更新/条件覆盖/撤销 → 终态查询与溯源），映射到不同真实语域——代码仓库里的多次配置覆盖与变量重赋值、长篇法律/制度文档中的修订条款与例外豁免、多轮项目会议纪要里的需求变更、长程实验日志中的参数回滚。生成时主动控制上下文长度、更新次数、覆盖间隔以及同语域强诱饵密度，让模型学会维护长程状态机。
* **用隔离验收守住泛化底线**：所有用于数据合成的模板族、领域脚本和自动生成规则，都排除在最终验收集之外。验收不看同源合成集涨分，而把模型放回**未见过的真实长上下文下游任务**（如真实开源项目的跨文件缺陷定位、真实财报附注与正文的数据核对、陌生领域的长对话状态一致性评测），追踪原本由“状态遗忘”或“近义干扰”引发的错误率是否显著下降，并做回归对照确保没有损伤基础检索或其他认知维度。

## 结语

当大语言模型从聊天框进入软件工程、科研与关键业务流，评测就不再只是发布会幻灯片上的一个名次。把测量扎根进任务结构、底层能力原语、系统控制论与统计计量，让评测既能看清智能体的真实边界，又能反查自身盲区并按基本结构定向补齐短板——唯有把“现实高于公关”落到可证伪、可拆解、可隔离验收的工程闭环里，评测才称得上科学。

---

## 参考文章

<ol class="references">
  <li id="ref-alex-zhang-2026">Zhang, A. (2026). <a href="https://csailmit.substack.com/p/can-alternate-bets-on-ai-progress">Can alternate bets on AI progress uncover the fundamental structure of “tasks?”</a>. <em>MIT CSAIL Substack</em>.</li>
  <li id="ref-ariane5-1996">Lions, J. L., et al. (1996). <a href="http://www.cs.unibo.it/~laneve/papers/ariane5rep.html">ARIANE 5 Flight 501 Failure: Report by the Inquiry Board</a>.</li>
  <li id="ref-barr-2015">Barr, E. T., Harman, M., McMinn, P., Shahbaz, M., &amp; Yoo, S. (2015). <a href="https://eecs481.org/readings/testoracles.pdf">The Oracle Problem in Software Testing: A Survey</a>. <em>IEEE Transactions on Software Engineering</em>.</li>
  <li id="ref-basiri-2016">Basiri, A., et al. (2016). <a href="https://arxiv.org/abs/1702.05843">Chaos Engineering</a>. <em>IEEE Software</em> (arXiv:1702.05843).</li>
  <li id="ref-benchmark-illusion-2026">Benchmark Illusion. (2026). <a href="https://arxiv.org/html/2602.11898v1">Disagreement among LLMs and Its Scientific Consequences</a>. <em>arXiv:2602.11898</em>.</li>
  <li id="ref-betterbench-2024">Reuel, A., et al. (2024). <a href="https://arxiv.org/abs/2411.12990">BetterBench: Assessing AI Benchmarks, Uncovering Issues, and Establishing Best Practices</a>. <em>NeurIPS</em>.</li>
  <li id="ref-boeing-2020">U.S. House Committee on Transportation &amp; Infrastructure. (2020). <a href="https://democrats-transportation.house.gov/imo/media/doc/final_boeing_737_max_report1.pdf">Final Committee Report: Design, Development &amp; Certification of the Boeing 737 MAX</a>.</li>
  <li id="ref-burden-2025">Burden, J., Hernández-Orallo, J., et al. (2025). <a href="https://arxiv.org/html/2309.11975v2">Inferring Capabilities from Task Performance with Bayesian Triangulation</a> &amp; <a href="https://arxiv.org/abs/2503.06378">General Scales Unlock AI Evaluation with Explanatory and Predictive Power (ADeLe)</a>.</li>
  <li id="ref-campbell-1979">Campbell, D. T. (1979). <a href="https://ideas.repec.org/a/eee/epplan/v2y1979i1p67-90.html">Assessing the impact of planned social change</a>. <em>Evaluation and Program Planning</em>, 2(1), 67–90.</li>
  <li id="ref-cascading-2026">Cascading Effects. (2026). <a href="https://arxiv.org/pdf/2603.00088">Cascading Effects in LLM Agent Evaluations</a>. <em>arXiv:2603.00088</em>.</li>
  <li id="ref-cat-2024">Adaptive Testing Research. (2024). <a href="https://arxiv.org/html/2404.00712v4">Computerized Adaptive Testing for Language Models</a>. <em>arXiv:2404.00712</em>.</li>
  <li id="ref-cronbach-1955">Cronbach, L. J., &amp; Meehl, P. E. (1955). <a href="https://pubmed.ncbi.nlm.nih.gov/13245896/">Construct validity in psychological tests</a>. <em>Psychological Bulletin</em>, 52(4), 281–302.</li>
  <li id="ref-dijkstra-1969">Dijkstra, E. W. (1969/1970). <a href="https://www.cs.utexas.edu/~EWD/transcriptions/EWD02xx/EWD249/EWD249.html">Notes on Structured Programming (EWD 249)</a>.</li>
  <li id="ref-fda-clinical">U.S. FDA. <a href="https://www.fda.gov/patients/drug-development-process/step-3-clinical-research">Step 3: Clinical Research</a> &amp; <a href="https://www.fda.gov/media/188920/download">Sentinel Initiative Progress Report</a>.</li>
  <li id="ref-geirhos-2020">Geirhos, R., et al. (2020). <a href="https://arxiv.org/abs/2004.07780">Shortcut Learning in Deep Neural Networks</a>. <em>Nature Machine Intelligence</em>.</li>
  <li id="ref-irt-pmc-2018">Item Response Theory Overview. (2018). <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC5875705/">Item Response Theory and Its Applications</a>. <em>PMC5875705</em>.</li>
  <li id="ref-leucker-2009">Leucker, M., &amp; Schallhart, C. (2009). <a href="https://christian.schallhart.net/publications/2009--jlap--a-brief-account-of-runtime-verification.pdf">A Brief Account of Runtime Verification</a>. <em>Journal of Logic and Algebraic Programming</em>.</li>
  <li id="ref-leveson-stpa">Leveson, N., &amp; Thomas, J. <a href="https://www.icao.int/sites/default/files/SMI/TrainingDocs/Chapter%202%20Safety%20Management%20Fundamentals/2.6-05-SRM-Methodology-STPA.pdf">Safety Risk Management Methodology: STAMP &amp; STPA</a>. <em>ICAO Training Documentation</em>.</li>
  <li id="ref-lmsys-2024">LMSYS. (2024). <a href="https://www.lmsys.org/blog/2024-08-28-style-control/">Style Control in Chatbot Arena</a>.</li>
  <li id="ref-manheim-2018">Manheim, D., &amp; Garrabrant, S. (2018). <a href="https://arxiv.org/abs/1803.04585">Categorizing Variants of Goodhart's Law</a>. <em>arXiv:1803.04585</em>.</li>
  <li id="ref-messick-1995">Messick, S. (1995). <a href="https://files.eric.ed.gov/fulltext/ED380496.pdf">Validity of Psychological Assessment</a>. <em>American Psychologist</em> / ERIC ED380496.</li>
  <li id="ref-miller-2024">Miller, E. / Anthropic. (2024). <a href="https://arxiv.org/abs/2411.00640">Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations</a> &amp; <a href="https://www.anthropic.com/research/statistical-approach-to-model-evals">Anthropic Research</a>.</li>
  <li id="ref-openai-2026">OpenAI. (2026). <a href="https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/">Why we no longer evaluate SWE-bench Verified</a>.</li>
  <li id="ref-perrow-1984">Perrow, C. (1984/1999). <a href="https://maritimesafetyinnovationlab.org/wp-content/uploads/2021/04/Normal-Accidents-Living-With-High-Risk-Technologies-Perrow.pdf">Normal Accidents: Living with High-Risk Technologies</a>. <em>Princeton University Press</em>.</li>
  <li id="ref-petrovic-2021">Petrović, G., et al. (2021). <a href="https://arxiv.org/html/2102.11378v2">Practical Mutation Testing at Scale: A view from Google</a>. <em>IEEE TSE</em> (arXiv:2102.11378).</li>
  <li id="ref-quickcheck-2000">Claessen, K., &amp; Hughes, J. (2000). <a href="https://www.cs.tufts.edu/~nr/cs257/archive/john-hughes/quick.pdf">QuickCheck: A Lightweight Tool for Random Testing of Haskell Programs</a>. <em>ACM ICFP</em>.</li>
  <li id="ref-raji-2021">Raji, I. D., Bender, E. M., Paullada, A., Denton, E., &amp; Hanna, A. (2021). <a href="https://arxiv.org/html/2111.15366v1">AI and the Everything in the Whole Wide World Benchmark</a>. <em>NeurIPS Datasets and Benchmarks</em>.</li>
  <li id="ref-reason-2000">Reason, J. (2000). <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC1117770/">Human error: models and management</a>. <em>BMJ</em>, 320(7237), 768–770.</li>
  <li id="ref-rice-theorem">Wikipedia. <a href="https://en.wikipedia.org/wiki/Rice%27s_theorem">Rice's theorem</a>.</li>
  <li id="ref-scaffolding-2026">Safety Under Scaffolding. (2026). <a href="https://arxiv.org/html/2603.10044v1">Safety Under Scaffolding in Autonomous LLM Agents</a>. <em>arXiv:2603.10044</em>.</li>
  <li id="ref-segura-2016">Segura, S., Fraser, G., Sanchez, A. B., &amp; Ruiz-Cortés, A. (2016). <a href="https://eprints.whiterose.ac.uk/id/eprint/110335/1/segura16-tse.pdf">A Survey on Metamorphic Testing</a>. <em>IEEE Transactions on Software Engineering</em>.</li>
  <li id="ref-singh-2025">Singh, S., et al. (2025). <a href="https://arxiv.org/abs/2504.20879">The Leaderboard Illusion</a>. <em>NeurIPS</em>.</li>
  <li id="ref-stpa-ai-2025">STPA for AI Systems. (2025). <a href="https://arxiv.org/html/2503.12043v1">Applying System-Theoretic Process Analysis to LLM Agents</a>. <em>arXiv:2503.12043</em>.</li>
  <li id="ref-swebench-contam-2026">SWE-bench Contamination Study. (2026). <a href="https://arxiv.org/html/2610.19447">Measuring Data Contamination on Software Engineering Benchmarks</a>. <em>arXiv:2610.19447</em>.</li>
  <li id="ref-vera-2026">VERA. (2026). <a href="https://arxiv.org/html/2610.05923v1">Single-Axis Decoupled Evaluation of Models and Harnesses</a>. <em>arXiv:2610.05923</em>.</li>
  <li id="ref-zhang-2026">Zhang, Y., et al. (2026). <a href="https://arxiv.org/abs/2605.23950">Stop Comparing LLM Agents Without Disclosing the Harness</a>. <em>arXiv:2605.23950</em>.</li>
</ol>
