---
title: 大模型评测科学
date: 2026-11-15
math: true
summary: 当静态榜单因污染、风格偏见与脚手架混淆接连失真，并反向塑造出模型参差不齐的能力表现，本文梳理当代 AI 评测失灵的根源，回溯安全科学、软件验证与心理测量学的底层约束，提出从系统解耦走向能力基本结构拆解与定向数据增强的评测路径。
keywords: [LLM评测, 评测科学, 任务结构, 能力原语, 长上下文检索推理, 数据增强, 脚手架, 构念效度]
---

2026 年 2 月，OpenAI 停用了软件工程基准 SWE-bench Verified（[OpenAI, 2026](#ref-openai-2026)）。同一时期，人类盲测榜单 Chatbot Arena 被证实深受回复长度影响（[LMSYS, 2024](#ref-lmsys-2024)）。在 MMLU-Pro 与 GPQA 上总分相同的顶尖模型，也会在相当比例的推理题上给出相反答案（[Benchmark Illusion, 2026](#ref-benchmark-illusion-2026)）。

过去十年，机器学习社区习惯把“跑通排行榜”等同于“证明能力”。这套自 1980 年代沿用至今的通用任务框架（Common Task Framework, CTF），依赖固定公开数据集与单一标量指标驱动迭代（[Raji et al., 2021](#ref-raji-2021)）。在语音识别、机器翻译等边界清晰的任务里，这套机制运转良好。可当被测对象变成写代码、调工具、做长程规划的通用智能体时，静态榜单的测量效度正在瓦解。

更深的问题在于，评测从来不只是事后读数，它本身就是强训练信号。当后训练优化、强化学习奖励与发布决策都围绕粗粒度静态榜单运转，现有评测机制便会反向塑造模型的能力分布。凡是容易写成自动验证题库的能力，如竞赛数学、短程代码补全和字面大海捞针，分数会被迅速推高至接近饱和。一旦任务结构变化、缺乏自动判分或进入多步长程交互，模型表现便急剧回落，呈现出参差不齐的“锯齿状”轮廓。

要扭转这种失衡，单靠给旧榜单加难度并不够。我们需要先把模型能力与执行系统拆开，再把单项能力进一步拆解为底层的基本结构，以此诊断现有评测的盲区，并围绕薄弱结构定向生产增强数据。

## 为什么造出“偏科模型”

2024 至 2026 年的多项独立审计表明，主流大模型榜单自身的噪声与系统偏差，已经超过了前沿模型之间的分差。问题集中暴露在四个方向：

1. **测试设计缺陷与训练污染**：2026 年 2 月 [OpenAI 停用 SWE-bench Verified](#ref-openai-2026) 时，工程师逐一审计了 138 道难题，发现至少 **59.4%** 存在测试缺陷。其中 **35.5%** 因强行绑定特定实现细节而误杀正确解，**18.8%** 考核了题面并未说明的功能。同时，15 轮自适应红队探测证实，所有受测前沿模型都回忆出了标准补丁或发行说明。独立研究测算，剔除污染样本后，头部提交在 1–4 小时子集上的相对解决率下降超过 **20%**（[arXiv:2610.19447](#ref-swebench-contam-2026)）。
2. **风格偏见与榜单套利**：[LMSYS（2024）](#ref-lmsys-2024) 在 Chatbot Arena 的回归分析中剥离格式与长度因素后发现，回复长度是最强的无关干扰项，长度系数达 0.249，比列表（0.031）与粗体（0.019）高出一个数量级，剥离风格后多名高排名轻量模型的名次随之回落。NeurIPS 2025 论文[《The Leaderboard Illusion》（Singh et al., 2025）](#ref-singh-2025) 审计了 200 万场对战与 243 个模型，进一步揭示了平台数据的不对称。头部闭源厂商可在发布前私测多达 27 个变体并撤回低分结果；OpenAI（20.4%）与 Google（19.2%）两家占走了近四成平台对战数据，而 83 个开源模型合计仅分到 29.7%，少量平台分布反馈即可带来高达 112% 的过拟合涨幅。
3. **总分掩盖分歧与统计失范**：[Benchmark Illusion（2026）](#ref-benchmark-illusion-2026) 指出了一种比分数饱和更隐蔽的失真。在 MMLU-Pro 与 GPQA 上总分相同的模型，会在 **16%–66%** 的题目上互有对错，顶尖前沿模型间仍有 16%–38%；把同等基准得分的模型换入社会科学复现实验，估计出的处理效应可波动超 **80%** 甚至反转正负号。此外，[Evan Miller（2024）](#ref-miller-2024) 证明，忽视阅读理解题组的段落相关性会让标准误被低估 **3 倍以上**。斯坦福 [BetterBench（NeurIPS 2024）](#ref-betterbench-2024) 审计 24 个主流基准后也确认，多数榜单并未满足基本的统计显著性与复现规范。
4. **权重与脚手架的归因混杂**：[Yunbei Zhang 等人（2026）](#ref-zhang-2026) 发现，当底层前沿模型能力接近时，负责上下文管理、工具交互与重试策略的执行脚手架（Harness）比模型权重更能决定最终成败。脚手架带来的方差可达模型方差的数倍，甚至直接翻转榜单排名。

当研发周期和算力预算持续向这些有偏、易饱和的公开指标倾斜，模型自然顺着评估信号的坡度生长：可验证局部快速拉满，而基准覆盖不到的结构缝隙则长期空心化。

## 他山之石

安全科学、软件验证与心理测量学在过去半个世纪里都遇到过类似的测量困境。抛开繁复的学科细节，三门学科各自留下的核心教训都能直接照见今天的问题。

### 安全科学：系统涌现与职责分离

传统 AI 评测常隐含一种还原论假设：只要孤立模型在安全和能力题库上拿高分，接入真实应用便可靠。但 Charles Perrow 在[《Normal Accidents》（1984/1999）](#ref-perrow-1984) 中指出，当系统组件之间存在紧密耦合与非线性交互时，原本正常的局部小故障会沿意外路径级联为系统事故。2025–2026 年的实证审计印证了 AI 领域的同类盲区：高达 **83%** 的智能体评测依然只盯着孤立指标，忽视组件交互与级联风险（[Safety Under Scaffolding, 2026](#ref-scaffolding-2026)；[Cascading Effects, 2026](#ref-cascading-2026)）。

Nancy Leveson 提出的控制论安全框架（STAMP）进一步指出了软件系统失效的根源：只要控制器内部维护的环境状态与现实世界脱节，即便每个模块严格按局部规则执行，系统仍会发出漏给、误给或错时的危险控制动作（[Leveson & Thomas](#ref-leveson-stpa)；[arXiv:2503.12043](#ref-stpa-ai-2025)）。而在制度层面，[波音 737 MAX 两起空难的调查报告](#ref-boeing-2020)留下了最沉痛的警示：当适航认证被过度外包给商业厂商自己，研发与验收合一就会把形式合规变成系统盲区。这说明，评测不仅要覆盖运行系统，而且诊断优化与独立验收必须职责分离。

### 软件验证：测试上限与预言机难题

Edsger Dijkstra 在 [EWD 249（1969）](#ref-dijkstra-1969) 中划下了软件测试的数学边界：测试只能证明缺陷存在，永远无法证明没有缺陷。他在同一份手稿里提醒了串联任务的衰减规律：若一条执行链由 $$N$$ 步串联构成、单步正确率为 $$p$$，整条链跑通的概率近似为 $$P_{\text{system}} = p^N$$。哪怕智能体单步准确率高达 $$0.98$$，连续执行 50 步后的整体成功率也会跌到 $$0.364$$。即便单个模块在旧环境里充分测过，一旦进入分布外场景依然会瞬间失效——1996 年 [Ariane 5 火箭首飞 40 秒自毁](#ref-ariane5-1996)，正是因为直接复用了前代已验证的导航代码，却未覆盖新火箭更高的水平加速度。

对于开放式 AI 任务，更大的卡点在于预言机难题：在没有昂贵人工介入时，缺乏自动判断输出对错的标准答案（[Barr et al., 2015](#ref-barr-2015)）。软件验证界绕开精确真值的一条核心思路是蜕变测试（[Segura et al., 2016](#ref-segura-2016)）。既然算不出绝对标准答案，就去核验输入经过等价或受控变换后，输出之间是否满足必须成立的不变关系，例如检索条件变严格时返回结果不应增多。

### 心理测量学：构念效度与指标腐化

“推理能力”或“长程记忆”都不是能用尺子直接度量的物理量，而只能通过具体题目上的作答表现去反推背后的潜在能力（[Cronbach & Meehl, 1955](#ref-cronbach-1955)）。[Messick（1995）](#ref-messick-1995) 总结了这类测量最容易出现的两类污染。一类是构念代表不足，即题库覆盖面过窄，漏掉了目标能力的核心维度；另一类是构念无关变异，即最终分数被回复长度、排版套路等与目标能力无关的特征带偏。

当高利害决策绑定在单一代理分数上时，测量工具还会加速自我腐化。社会学家 Donald Campbell 早在 1979 年就指出，一个量化指标越是被直接用于决策考核，它就越容易在优化压力下扭曲自己本应监测的过程（[Campbell, 1979](#ref-campbell-1979)）。深度神经网络里的捷径学习正是这一定律的翻版：模型极易抓住数据集中与真实能力无关的虚假信号拿高分，比如靠角落里的医院水印而非肺部病变去判断 X 光片（[Geirhos et al., 2020](#ref-geirhos-2020)）。

这些教训指向同一个判断：只靠把静态考卷出难、把榜单数量堆多，既解不开归因混杂，也挡不住应试窄化。评测必须下沉到任务与能力的内部结构。

## 任务结构与能力原语

### 能力“基”与脚手架控制回路

为什么在单轮考题上接近满分的模型，进入 50 步长程任务后却频繁崩塌？[Alex Zhang（2026）](#ref-alex-zhang-2026) 提出的任务结构视角给出了直观解释：复杂自然语言与工程任务的解法，本质上是一组底层能力“基（Basis of Capabilities）”的模块化组合。

从这个视角看，许多超长上下文与超长视野难题拆到底，是一串更短、更常规的子任务。决定成败的分水岭在于执行路径的选择。如果采用端到端轨迹，把原始需求、多轮查询、冗长工具输出和中间草稿全部塞进同一上下文窗口，整条轨迹很快就会超出训练分布，失败后也很难分辨是上下文干扰拖垮了注意力，还是底层能力本身不足。如果借助脚手架按需检索、调用代码沙盒或派生子任务，就能把长程任务切分成一系列模型在分布内早已熟练的短调用。

因此，智能体的表现与安全性不是裸模型单方面决定的，而是模型本身、执行脚手架与交互环境三者耦合的结果（[Zhang et al., 2026](#ref-zhang-2026)）。严肃评测的第一步，是把混杂的端到端总分拆回三条彼此独立的测量轴：

1. **底层能力轴**：跳出粗糙的学科分类，直接刻画裸模型在原子认知维度上的能力上限。例如 [ADeLe（2025）](#ref-burden-2025) 尝试用 18 项通用的认知需求刻度，从具体任务表现中反推模型的底层能力剖面。
2. **脚手架控制轴**：采用 [VERA（2026）](#ref-vera-2026) 的单轴冻结做法，先固定脚手架比较不同模型，再固定模型比较不同脚手架在上下文管理、工具纠错与安全控制上的优劣。
3. **自主组合轴**：专门考察模型充当编排者的能力，看它能否自主卸载上下文、合理拆分子步骤，并在超出自身能力边界时主动求助或中止。

### 把单项能力评测拆解为基本结构

完成系统层面的解耦之后，评测还可以往能力内部再推进一层。既然粗粒度评测正在反向塑造模型参差不齐的能力轮廓，那么针对某一具体能力的评测，就不应止步于给出一个黑盒总分，而应当把这项能力拆解为底层的“基本结构”。

这种拆解同时改变了评测的两个面向。向内看，对照基本结构图谱审视现有基准，能够直接看出测试集在哪些结构上过度采样、制造了虚假饱和，又在哪些结构及其组合上几乎空白、留下了真实场景的盲区。向外看，当结构化评测定位出模型在某个基本结构上明显偏弱时，数据生产便不再需要盲目堆砌同质语料，而是可以围绕这一薄弱结构构造多样化的增强数据，把评测暴露的缺口转化为补齐能力的定向输入。

这里立刻会遇到一个源自坎贝尔定律的质疑：依据评测结构生产训练数据，与“对着考纲刷合成题”的边界究竟在哪里？

分界线在于操作的对象是表层任务模板，还是跨任务复用的底层能力原语。以评估模型玩游戏的能力为例：如果模型在某款游戏基准上得分偏低，直接采集这款游戏的通关轨迹或合成相似关卡做强化学习，分数很快就会上升。但模型记住的只是特定地图与规则的局部套路，换一款机制不同的游戏仍会失效，这正是典型的表层过拟合。

如果把“玩游戏”继续拆解到基本结构，就会发现它依赖一组更底层的通用原语，其中关键的一项是对时间的感知。这种感知具体体现为理解动作的冷却周期、把握并行事件的先后次序，以及在倒计时窗口内提前规划行动。围绕“时间感知”本身去检查现有评测的覆盖缺口，并跨场景构造时序估算与时间窗对齐的增强数据，所修补的就不再是某张考卷的答案，而是一种能够迁移到多款游戏、任务调度乃至真实交互中的基础能力。

与此同时，这条路径必须守住安全科学里职责分离的红线：用于诊断短板与生产增强数据的结构探针，必须与最终验收评测硬隔离。驱动数据生成的“时间感知”模板不得原样进入终审榜单。判断结构增强是否生效的唯一依据，是看模型在未见过的下游任务与陌生领域中，是否出现了跨任务的能力迁移。

## 案例：用“长上下文检索推理”走通评测→数据闭环

### 1. 表层高分与真实长程推理的断层

过去两年，以“大海捞针（Needle-in-a-Haystack, NIAH）”及其变体为代表的长上下文基准，主导了长窗口能力的评估与优化方向。这类测试把长上下文压缩成了一个单一动作：在数万乃至上百万 token 的无关背景文本中，定位一句与提问字面重合的“针”。

在榜单驱动下，前沿模型很快在这一指标上接近满分。但将这些长窗口高分模型接入真实的跨文件代码排障、长合同合规审阅或数十轮工具调用轨迹分析后，表现往往迅速分化。只要目标线索与提问不再字面重合、需要跨段落拼接逻辑，或者后文的修订条款推翻了前文的默认设定，准确率便大幅下滑。瓶颈并不在上下文窗口的物理容量，而在单一形态的字面检索评测，把模型的长上下文能力塑造成了一种偏科的关键词检索器。

### 2. 长上下文检索推理的基本结构

要穿透这种高分低能的表象，可以把“长上下文检索推理”拆解为五项可独立观测、也可受控组合的基本结构：

1. **跨语义隐式定位**：目标证据与查询之间没有字面重合。模型必须依靠概念等价、别名映射或跨段指代链条，才能在长文中找到有效信息。
2. **多跳依赖与跨段绑定**：答案并不完整存在于单一位置。模型需要把分散在上下文不同区间的多条局部事实按逻辑或实体关系桥接起来，例如先从 A 段查出实体编号，再去 B 段查对应权限规则，最后结合 C 段的当前配置得出结论。
3. **动态状态追踪与冲突消解**：真实长文档与多轮交互包含持续的状态演进，前文确立的变量值、政策条款或诊断结论，可能在后文被补丁、修订通知或例外条款推翻。模型必须维护随位置演进的状态表并识别版本优先级，而不被前文高频出现的过时信息误导。
4. **强诱饵与近似干扰抑制**：上下文中存在大量格式相同、实体名相近、仅在某个限定条件（如时间、适用范围或否定词）上不同的近似干扰项。这一结构用来区分精确的边界核对与浅层的语义猜测。
5. **全局聚合与负样本弃权**：全局聚合要求扫描全窗口完成计数、排序、极值比较或矛盾排查，不能只靠局部命中。负样本弃权则要求在目标信息缺失或条件不足时诚实判定无法得出，抑制强行缝合幻觉的倾向。

### 3. 对照基本结构审视现有基准

用这五项基本结构去对照现有的长上下文基准，测试集本身的缺陷会变得相当明确。

首先是结构过采样带来的虚假饱和。传统单针或多针检索基准将多数样本集中在字面显式定位与单跳抽取上，鲜少覆盖构造成本更高的冲突消解与全局聚合，导致榜单在模型能力远未完整时就提前触顶。

其次是复合结构与负样本的系统性缺失。真实工程任务很少是单一结构的孤立考题，更常见的是“近似诱饵 + 动态状态覆盖 + 跨段多跳”的复合形态。现有基准大多在静态背景噪声中插入彼此独立的线索，既缺少随篇幅演化的因果状态链，也普遍缺少“证据不足时应拒答”的负样本比例，无形中放大了模型在长窗口下的过度自信。

最后是无关特征造成的捷径。部分基准把关键线索固定在特定相对位置，或使用与背景文本语域格格不入的插入句。这让模型得以依靠识别文风突兀的段落拿高分，却测不出它在同语域长文档中的真实检索推理能力。

### 4. 定向数据增强与隔离迁移验收

当结构化诊断定位出模型在显式定位上已经饱和，但在动态状态追踪与冲突消解、强诱饵抑制上明显薄弱时，评测结果便可以直接指导数据生产。

针对动态状态追踪与冲突消解，做法不是模仿某套评测题的表层问法，而是先抽取这一结构的抽象过程：系统先设定初始状态，随后经历多次局部更新、条件覆盖或撤销，最后要求查询终态并溯源依据。接着，把这套抽象过程映射到彼此无关的真实语域中，例如代码仓库里的配置覆盖与变量重赋值、长篇制度文档中的修订条款与例外豁免，或者长程实验日志里的参数回滚。生成数据时受控调节上下文长度、更新次数、覆盖间隔与同语域诱饵密度，迫使模型真正学会维护长程状态，而不是记忆固定话术。

验收环节则必须守住隔离边界。所有参与数据合成的模板族、领域脚本与自动生成规则，都应排除在最终验收集之外。评估成效不看同源合成验证集的分数涨幅，而是将模型放回未见过的真实长上下文下游任务中，例如开源项目的跨文件缺陷定位、真实财报正文与附注的交叉核对，或陌生领域的长对话状态一致性评测。通过观察原本由状态遗忘或近义干扰引发的错误率是否显著下降，并做回归对照确认没有损伤基础检索与其他能力，才能确认结构增强真正发生了迁移。

## 结语

大模型进入软件工程、科研与复杂业务流之后，评测的意义早已超出发布会上的榜单名次。把模型与脚手架拆开，把模糊的大类能力拆解到可复用的基本结构，再把诊断造数据与独立验收严格隔开，评测才能同时做好两件事：如实标定智能体的能力边界，并把暴露出的结构缺口转化为培育更均衡能力的工程依据。

---

## 参考文章

<ol class="references">
  <li id="ref-alex-zhang-2026">Zhang, A. (2026). <a href="https://csailmit.substack.com/p/can-alternate-bets-on-ai-progress">Can alternate bets on AI progress uncover the fundamental structure of “tasks?”</a>. <em>MIT CSAIL Substack</em>.</li>
  <li id="ref-ariane5-1996">Lions, J. L., et al. (1996). <a href="http://www.cs.unibo.it/~laneve/papers/ariane5rep.html">ARIANE 5 Flight 501 Failure: Report by the Inquiry Board</a>.</li>
  <li id="ref-barr-2015">Barr, E. T., Harman, M., McMinn, P., Shahbaz, M., &amp; Yoo, S. (2015). <a href="https://eecs481.org/readings/testoracles.pdf">The Oracle Problem in Software Testing: A Survey</a>. <em>IEEE Transactions on Software Engineering</em>.</li>
  <li id="ref-benchmark-illusion-2026">Benchmark Illusion. (2026). <a href="https://arxiv.org/html/2602.11898v1">Disagreement among LLMs and Its Scientific Consequences</a>. <em>arXiv:2602.11898</em>.</li>
  <li id="ref-betterbench-2024">Reuel, A., et al. (2024). <a href="https://arxiv.org/abs/2411.12990">BetterBench: Assessing AI Benchmarks, Uncovering Issues, and Establishing Best Practices</a>. <em>NeurIPS</em>.</li>
  <li id="ref-boeing-2020">U.S. House Committee on Transportation &amp; Infrastructure. (2020). <a href="https://democrats-transportation.house.gov/imo/media/doc/final_boeing_737_max_report1.pdf">Final Committee Report: Design, Development &amp; Certification of the Boeing 737 MAX</a>.</li>
  <li id="ref-burden-2025">Burden, J., Hernández-Orallo, J., et al. (2025). <a href="https://arxiv.org/abs/2503.06378">General Scales Unlock AI Evaluation with Explanatory and Predictive Power (ADeLe)</a>.</li>
  <li id="ref-campbell-1979">Campbell, D. T. (1979). <a href="https://ideas.repec.org/a/eee/epplan/v2y1979i1p67-90.html">Assessing the impact of planned social change</a>. <em>Evaluation and Program Planning</em>, 2(1), 67–90.</li>
  <li id="ref-cascading-2026">Cascading Effects. (2026). <a href="https://arxiv.org/pdf/2603.00088">Cascading Effects in LLM Agent Evaluations</a>. <em>arXiv:2603.00088</em>.</li>
  <li id="ref-cronbach-1955">Cronbach, L. J., &amp; Meehl, P. E. (1955). <a href="https://pubmed.ncbi.nlm.nih.gov/13245896/">Construct validity in psychological tests</a>. <em>Psychological Bulletin</em>, 52(4), 281–302.</li>
  <li id="ref-dijkstra-1969">Dijkstra, E. W. (1969/1970). <a href="https://www.cs.utexas.edu/~EWD/transcriptions/EWD02xx/EWD249/EWD249.html">Notes on Structured Programming (EWD 249)</a>.</li>
  <li id="ref-geirhos-2020">Geirhos, R., et al. (2020). <a href="https://arxiv.org/abs/2004.07780">Shortcut Learning in Deep Neural Networks</a>. <em>Nature Machine Intelligence</em>.</li>
  <li id="ref-leveson-stpa">Leveson, N., &amp; Thomas, J. <a href="https://www.icao.int/sites/default/files/SMI/TrainingDocs/Chapter%202%20Safety%20Management%20Fundamentals/2.6-05-SRM-Methodology-STPA.pdf">Safety Risk Management Methodology: STAMP &amp; STPA</a>. <em>ICAO Training Documentation</em>.</li>
  <li id="ref-lmsys-2024">LMSYS. (2024). <a href="https://www.lmsys.org/blog/2024-08-28-style-control/">Style Control in Chatbot Arena</a>.</li>
  <li id="ref-messick-1995">Messick, S. (1995). <a href="https://files.eric.ed.gov/fulltext/ED380496.pdf">Validity of Psychological Assessment</a>. <em>American Psychologist</em> / ERIC ED380496.</li>
  <li id="ref-miller-2024">Miller, E. / Anthropic. (2024). <a href="https://arxiv.org/abs/2411.00640">Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations</a> &amp; <a href="https://www.anthropic.com/research/statistical-approach-to-model-evals">Anthropic Research</a>.</li>
  <li id="ref-openai-2026">OpenAI. (2026). <a href="https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/">Why we no longer evaluate SWE-bench Verified</a>.</li>
  <li id="ref-perrow-1984">Perrow, C. (1984/1999). <a href="https://maritimesafetyinnovationlab.org/wp-content/uploads/2021/04/Normal-Accidents-Living-With-High-Risk-Technologies-Perrow.pdf">Normal Accidents: Living with High-Risk Technologies</a>. <em>Princeton University Press</em>.</li>
  <li id="ref-raji-2021">Raji, I. D., Bender, E. M., Paullada, A., Denton, E., &amp; Hanna, A. (2021). <a href="https://arxiv.org/html/2111.15366v1">AI and the Everything in the Whole Wide World Benchmark</a>. <em>NeurIPS Datasets and Benchmarks</em>.</li>
  <li id="ref-scaffolding-2026">Safety Under Scaffolding. (2026). <a href="https://arxiv.org/html/2603.10044v1">Safety Under Scaffolding in Autonomous LLM Agents</a>. <em>arXiv:2603.10044</em>.</li>
  <li id="ref-segura-2016">Segura, S., Fraser, G., Sanchez, A. B., &amp; Ruiz-Cortés, A. (2016). <a href="https://eprints.whiterose.ac.uk/id/eprint/110335/1/segura16-tse.pdf">A Survey on Metamorphic Testing</a>. <em>IEEE Transactions on Software Engineering</em>.</li>
  <li id="ref-singh-2025">Singh, S., et al. (2025). <a href="https://arxiv.org/abs/2504.20879">The Leaderboard Illusion</a>. <em>NeurIPS</em>.</li>
  <li id="ref-stpa-ai-2025">STPA for AI Systems. (2025). <a href="https://arxiv.org/html/2503.12043v1">Applying System-Theoretic Process Analysis to LLM Agents</a>. <em>arXiv:2503.12043</em>.</li>
  <li id="ref-swebench-contam-2026">SWE-bench Contamination Study. (2026). <a href="https://arxiv.org/html/2610.19447">Measuring Data Contamination on Software Engineering Benchmarks</a>. <em>arXiv:2610.19447</em>.</li>
  <li id="ref-vera-2026">VERA. (2026). <a href="https://arxiv.org/html/2610.05923v1">Single-Axis Decoupled Evaluation of Models and Harnesses</a>. <em>arXiv:2610.05923</em>.</li>
  <li id="ref-zhang-2026">Zhang, Y., et al. (2026). <a href="https://arxiv.org/abs/2605.23950">Stop Comparing LLM Agents Without Disclosing the Harness</a>. <em>arXiv:2605.23950</em>.</li>
</ol>
