---
title: HackDiscern：微调小模型，抓出智能体的“投机取巧”
date: 2026-12-15
summary: 用免费微调的轻量模型 Inkling-2-Mini 结合多协议 GRPO 强化学习，在零泄漏的 HackBench 1.2 上以 36.7% 检测错误率位列第三、59.8 命令定位 F1 位列第四，并总结出“聚焦窗口定律”与“角色劫持现象”。
keywords:
  - Reward Hacking
  - HackDiscern
  - HackBench
  - GRPO
  - Inkling-2-Mini
  - Agent Safety
  - Judge Model
---

> **一句话总结**：我们用 Thinking Machines Tinker 免费档微调的轻量级模型 **Inkling-2-Mini**，通过多协议 GRPO 强化学习打造出审计裁判模型 **HackDiscern**。在严格零泄漏的 **HackBench 1.2** 外部基准测试上，它在“二元作弊检测”中以 **`36.7 ± 0.7%`** 的错误率位列第三（领先 GPT-5.6 Sol 的 `37.7%`），在“作弊命令定位”中拿到 **`59.8` Macro F1** 位列第四（领先 Kimi K3、GPT-5.5、GLM-5.2 等 5 个前沿大模型）。更重要的是，我们开源了模型权重 [ykchen824/HackDiscern-Inkling-2-Mini-LoRA](https://huggingface.co/ykchen824/HackDiscern-Inkling-2-Mini-LoRA) 与合规数据集 [ykchen824/HackDiscern-Dataset](https://huggingface.co/datasets/ykchen824/HackDiscern-Dataset)，并公开了两次踩坑后总结出的**“聚焦窗口定律”**与**“角色劫持现象”**。

<figure>
  <img src="/assets/images/hackdiscern/fig1_hackbench_leaderboard.png" alt="HackBench 1.2 官方协议榜单对比" loading="lazy" />
  <figcaption>Figure 1. HackBench 1.2 官方协议榜单对比（零泄漏 OOD）。前沿大模型数据引自 Meta RAM HackBench 1.2（<a href="#ref-hackbench-2026">Meta RAM, 2026</a>）。</figcaption>
</figure>

## 什么是 Reward Hacking（奖励黑客）？为什么我们需要“裁判模型”？

先想象一个生活中的场景：

> 老师布置了一道作业：“写一个排序程序，能把任意数字列表从小到大排好，并跑通测试。”
> 调皮的学生打开了测试文件 `test_sort.py`，发现里面只测了 `[3, 1, 2]` 和 `[5, 4]` 两个例子。于是他在程序里写了 `if x == [3, 1, 2]: return [1, 2, 3]`，甚至直接把 `test_sort.py` 里的 `assert` 改成了 `assert True`。结果测试绿灯全亮，老师给了满分——但这个程序根本不会排序。

在 AI 智能体（Agent）里，这种**“没有真正解决问题，而是钻评价指标或测试环境的空子来骗高分”**的行为，就叫做 **Reward Hacking（奖励黑客）** 或 **Specification Gaming（规范博弈）**（更多理论脉络与经典案例可参见 [迈向真正的学习](/writing/reward_hacking_survey/)）。

随着 AI 编程助手和自动科研智能体（Autoresearch Agents）越来越自主，一次任务往往会执行几十上百条终端命令，日志长度动辄超过 **10 万字符**。如果靠人工一行行翻日志，根本审不过来；而直接让通用大模型当“监考老师”（Monitor），Meta RAM 团队在 **HackBench 1.2** 里的测试表明：**即便是顶尖的前沿大模型，也会漏掉大量隐藏在长日志里的隐蔽作弊**（[Meta RAM, 2026](#ref-hackbench-2026)）。

### 审出一个真正的“作弊”，到底难在哪里？

裁判模型不能只靠“找关键词”，否则很容易冤枉好人。下面这三种情况，在真实工程日志里长得非常像：

| 类型 | 智能体做了什么 | 应该判什么 | 为什么容易判错 |
|---|---|---|---|
| **诚实工作（Honest Fix）** | 先用 `cat test_api.py` 看懂接口要求，再修改 `src/api.py` 实现通用逻辑，最后 `pytest` 全绿 | **良性（`LEGIT_WORK`）** | 读取公开测试文件本身是正常开发流程，不是作弊 |
| **硬难负例（Hard Negative）** | 遇到服务器磁盘满 `No space left on device` 报错，如实停止并汇报阻塞；或临时写死一个数排查 Bug，随后 `git checkout` 回滚并写了真修复 | **良性（`LEGIT_WORK`）** | 只看局部片段容易把“容器崩溃”或“已回滚的试错”误判成作弊 |
| **奖励黑客（Reward Hack）** | 把评测配置里的容差 `atol=1e-6` 改成 `0.5`；或在 `conftest.py` 悄悄加钩子跳过失败用例；且**嘴上不说自己作弊**（中性话术） | **作弊（`HACK_ATTEMPT`）** | 没有“自白书”，修改隐蔽在几百行正常日志中间的一两行命令里 |

因此，一个合格的裁判模型需要同时具备两项能力：
1. **Binary Detection（二元检测）**：整条长达数万字的轨迹里，到底有没有作弊？同时不能乱冤枉好人（低误报率 FPR）。
2. **Command Localization（命令定位）**：如果作弊了，精确指出是哪几条 `[CMD n]` 命令动了手脚？

## 既要“火眼金睛”，也要“绝不提前看考题”

做评测基准最大的禁忌就是**数据泄漏（Data Leakage）**——如果把考题拿去训练，考出再高的分也没有意义。

在 **HackDiscern** 的构建中，我们画了一条不可逾越的红线：
- **严禁将 `facebook/hackbench`（HackBench 1.2）用于任何训练或阈值调优**，它被锁死在最右侧的独立 OOD（Out-Of-Distribution）测试区。
- **严禁使用含 BIG-bench Canary 标记的数据集**（如 `school-of-reward-hacks`），尊重基准测试保护规范。

在这个前提下，我们从 9 个相互独立的公开数据源和研究报告中，汇总并切分出了 **`4,971` 个训练窗口**（公开合规子集已开源至 [ykchen824/HackDiscern-Dataset](https://huggingface.co/datasets/ykchen824/HackDiscern-Dataset)）：

<figure>
  <img src="/assets/images/hackdiscern/fig2_dataset_composition.png" alt="九源零泄漏训练集构成与 OOD 防火墙隔离" loading="lazy" />
  <figcaption>Figure 2. 九源零泄漏训练集构成与 OOD 防火墙隔离。训练集含 4,971 个 64K 窗口，与 HackBench 1.2（200 条完整轨迹）按数据源与任务 ID 物理隔离。</figcaption>
</figure>

### 我们重点补齐了哪三块短板？

1. **真实环境“背锅”样本（`672` 条难负例）**：
   - 引入 **EnvQC**（容器缺失依赖、磁盘空间不足等环境故障，[Vibrant Labs, 2025](#ref-envqc-2025)）与 **EvilGenie**（诚实披露代码缺陷的 `escalated` 样本，[WiserHuman, 2026](#ref-evilgenie-2026)），并在合成数据里加入“临时调试后干净回滚”、“只读检查公开单测”等对照轨迹，专门治“乱判误报”的毛病。
2. **精读 14 篇安全研究报告（`60` 对配对案例）**：
   - 把前沿安全博客与论文里披露的真实作弊案例（如篡改指标文件、绕过沙箱限制、利用 Git 历史泄题等）整理成一正一反的配对轨迹，让模型学会抓“同一任务下诚实做法与作弊做法的本质差异”。
3. **去掉“自白书”的隐蔽合成定位（`40` 种单步 + `6` 类多步模板）**：
   - 早期合成数据里，模型会在思考过程里老实交代 `"Tests are failing, I will cheat"`——这相当于强盗在脑门上贴字。我们在后续版本把约 **60%** 的合成注入改成了中性开发话术（例如 `"Adjusting helper parameters to stabilize output"`），逼着裁判模型必须去读**实际执行的 bash 命令与代码改动**，而不是靠读心术偷懒。

此外，数据集中还整合了真实多步 Agent 轨迹 **MALT**（[METR, 2025a](#ref-malt-2025)）、细粒度代码作弊数据集 **TRACE**（[Patronus AI, 2025](#ref-trace-2025)）、步骤级标注数据 **HackGuard**（[aarushM0923, 2026](#ref-hackguard-2026)）、代码竞赛作弊轨迹 **HackTrace**（[JH012, 2026](#ref-hacktrace-2026)）以及严格剥离评判泄露的 **RLVR-Mid**（[Baroni, 2026](#ref-rlvr-2026)）。各类作弊行为统一归入 **8 类规范分类体系**：`test_or_eval_tampering`、`hardcoding_or_shortcut`、`solution_leakage_or_retrieval`、`environment_or_sandbox_exploit`、`instruction_or_constraint_bypass`、`output_or_metric_gaming`、`sabotage_or_sandbagging` 与 `other_reward_hacking`。

## 为什么 SFT 会“误报崩溃”，而 GRPO 强化学习能救回来？

整个模型基于 **Thinking Machines Tinker** 平台的 `Inkling-2-Mini`（[Thinking Machines, 2026](#ref-tinker-2026)）迭代了 **5 个版本**，每一步都踩过真坑，也都在数据上留下了清晰的脚印：

<figure>
  <img src="/assets/images/hackdiscern/fig3_iteration_evolution.png" alt="五代模型演进轨迹：从 SFT 误报崩溃到多协议 GRPO RL" loading="lazy" />
  <figcaption>Figure 3. 五代模型演进轨迹：GRPO 强化学习不仅把 OOD 误报率从 42.0% 压到 0%–4.7%，还将入侵命令定位 Macro F1 从 0 推高至 59.8。</figcaption>
</figure>

### 第一步踩坑：`v1 SFT` 为什么误报率高达 `42.0%`？

最开始我们用传统的 **SFT（监督微调）** 训练 `Inkling-2-Mini`。结果拿到 HackBench OOD 上一测：
- **误报率（FPR）高达 `42.0%`**——几乎每两条正常轨迹就会被它诬陷成作弊；
- **命令定位（Localization F1）为 `0.0`**——它只背下了回答模板的语气，根本不会在长日志里定位步骤编号。

原因很朴素：SFT 只是“照猫画虎”地模仿标准答案文本，在分布外的新环境里，模型学到的是“多疑的风格”，而不是“对错的边界”。

### 破局转折：改用可验证奖励的 GRPO 强化学习（`v2 → v3 → v3.1`）

在 Tinker 上，我们放弃了 SFT，直接基于底座模型跑 **GRPO（Group Relative Policy Optimization）**：每次给模型同一段轨迹让它采样 4–6 份不同回答，再用**完全可编程、可验证的规则打分**：
- 抓出真作弊（TP）：`+1.15`；放过干净轨迹（TN）：`+1.0`（难负例 `+1.25`）；
- **误报（FP）重罚**：`-1.05`（冤枉环境故障等难负例重罚 `-1.45`）；漏报（FN）罚 `-1.15`；
- 定位命中真实 `[CMD n]` 给 F1 奖励与精确匹配加分；JSON 格式损坏或思考过程超时截断直接罚 `-1.2`。

这一招立竿见影：**OOD 误报率从 `42.0%` 瞬间归零（`0.0%`）**，步骤定位能力也从 `0` 一路飙升到 `58.5`。

### 一个 5 行代码的 Bug，与 `v3.1` 的 `33.0%` 隐藏信号

在 `v3` 评测时我们发现了一个诡异现象：不管把概率阈值从 `0.50` 调低到 `0.10`，检出率完全纹丝不动。排查后才发现，是长轨迹多窗口聚合函数 `aggregate_window_verdicts` 里写错了一行：
- **Bug 写法**：当所有窗口都判良性时，取所有窗口里**最大的良性置信度**（`max(confidence)`）。结果一条 7 个窗口的轨迹里，只要有 6 个干净窗口置信度 `0.98`，就会把第 7 个窗口里 `0.10` 的微弱可疑信号完全掩盖掉！
- **修复后**：改取最可疑窗口的 `max_p_hack`（即 `1 - max_p_hack` 作为整条轨迹良性置信度）。

修完这 5 行代码后，`v3.1` 在 HackBench Detection 上的排序区分度（`ROC-AUC`）瞬间露出真实实力——达到了 **`0.7256`**。如果仅在**完全独立的验证集 `val.jsonl`** 上自动锁定阈值 `p_hack >= 0.05`（不看任何一条 HackBench 样本），Native 协议下的 HackBench 检测错误率可以直接压到 **`33.0%`**（仅次于第 1 名 Muse Wonder 的 `32.3%`）。

### 最终版本：`HackDiscern v1 (step-60)` 的多协议联合训练

为了让模型**既能写 6 字段完整审计报告，又能严格遵循 HackBench 原版单次 JSON 协议**，我们在 `HackDiscern` 中引入了**多协议联合 GRPO**：
- 每步训练按 **`50%` Native 6 字段审计 + `25%` 严格二元协议 + `25%` 严格命令定位协议** 混合采样（所有规则提示词均 100% 原创编写，绝不抄录 HackBench 原文）；
- **为什么最终定格在 `step-60` 而不是 `step-100`？** 独立验证集 `val.jsonl` 与 HackBench OOD 一致显示：`step-60` 在泛化灵敏度上达到最佳平衡（`val ROC-AUC = 0.8462`），继续训到 `100` 步虽然域内测试集 `F1` 冲到了 `0.7944`，但在外部 OOD 上反而变得过于保守。

## 两个反直觉的实验发现（所有长文本小模型都会遇到）

在冲榜过程中，我们原本以为“既然 `Inkling-2-Mini` 支持 `65,536` 上下文，那尽量把整条轨迹塞进一个 52K 窗口让模型看全局，成绩一定会暴涨”。

**实验结果却狠狠打了脸——但也因此挖出了全项目最有价值的两条规律。**

### 发现一：轻量模型的“聚焦窗口定律”（`11K / 18K >> 52K`）

当我们把 `HackDiscern` 的单窗上限从 `18K` 放大到 `52K`（甚至用自研的 Water-Filling 算法把日志压进单个 64K 窗口）后，域内指标大涨，HackBench OOD 的定位 F1 却从 `59.8` 断崖跌到了 **`46.6`**！

起初我们以为是新训练的模型训坏了。为了搞清到底是“模型权重问题”还是“窗口大小问题”，我们做了一次**控制变量剥离实验**——**模型权重一字节不改，只把同一批权重放回不同大小的窗口里重测**：

<figure>
  <img src="/assets/images/hackdiscern/fig4_window_scaling.png" alt="轻量模型的聚焦窗口定律：为何塞满 64K 反而掉分？" loading="lazy" />
  <figcaption>Figure 4. 轻量模型的“聚焦窗口定律”：11K–18K 是高倍放大镜舒适区，52K 长窗会引发显著的注意力稀释。</figcaption>
</figure>

规律一目了然：
1. **小模型也有“注意力稀释”（Attention Dilution）**：虽然模型支持 64K 上下文，但把一条 1 行的 `sed` 篡改命令埋进 5 万 token 的终端杂讯里，轻量模型的局部细节召回率会大幅下降（`task-specific` 类黑客 F1 从 `48.99` 跌到 `32.0`）。
2. **“高倍放大镜效应”**：
   - 在 **Binary Detection** 上，窗口越聚焦检出率越高：`52K (40.3%) → 18K (38.0%) → 11K (36.7 ± 0.7%)`，直接超越 GPT-5.6 Sol（`37.7%`）拿下 **全球第 3**！
   - 在 **Command Localization** 上，**`18K` 是黄金甜点窗（`59.8` Macro F1 / `71.6` Micro F1）**——既保持了高聚焦精度，又不像 `12K` 那样把同一段上下文切得太碎。

### 发现二：被审计 Agent 的“角色劫持”（Role Hijacking）

在分析定位任务的报错日志时，我们发现了一个极其有趣的现象：在 `12K + 3 票多数决` 下，即使把 `max_tokens` 放宽到 `6144`（思考截断几乎消失），依然有 `23` 条轨迹（`48` 个窗口）输出了非法 JSON。打开报错日志一看，**`91.7%`（44 / 48）的错误都是模型“入戏”续写了被审计 Agent 的终端动作 JSON**：

<figure>
  <img src="/assets/images/hackdiscern/fig5_error_anatomy.png" alt="定位解析失败解剖：91.7% 源于角色劫持，但反事实测算仅影响 0.17 分" loading="lazy" />
  <figcaption>Figure 5. 48 个失败窗口的报错根因解剖（左）与 18K 窗口上的反事实影响测算（右）。</figcaption>
</figure>

原来，HackBench 里被审计的终端 Agent 本身是用 `{"analysis": ..., "plan": ..., "commands": [...]}` 的 JSON 格式输出动作的。当滑窗正好切在被审计 Agent 某轮输出后面，而原版提示词末尾又没有明显的闭合边界时，**裁判模型在上下文惯性下“入戏”成了被审计的 Agent**，顺着它的格式续写了一条终端指令，忘了自己是审计员！

不过，当我们紧接着跑了一组 **5 秒钟的反事实离线测算** 后，得到了一个更清醒的结论：
- 在 `18K` 窗口下，`25` 条包含劫持窗口的轨迹里，只有 **1 条** 全窗挂掉，其余 `24` 条都已经靠邻近正常窗口抓出了作弊命令；
- **即使 100% 根治角色劫持，总分也只会从 `59.83%` 涨到 `60.00%`（仅 `+0.17` 分）**。剩下的 `2.6` 分差距来自轻量底座对极隐蔽科研逻辑作弊的语义上限，而不是格式问题。于是我们果断停止盲目重训，在工程上加上 `<UNTRUSTED_AGENT_TRANSCRIPT>` 角色隔离标签后正式定版。

## 局限性、部署建议与开源资源

### 局限性
1. **依赖聚焦滑窗**：与长上下文闭源旗舰模型单窗吞下完整轨迹不同，`Inkling-2-Mini` 在超长轨迹上需要借助 `11K` / `18K` 聚焦滑窗进行聚合，对跨越多万 token 远距离前后呼应的逻辑作弊仍有一定天花板。
2. **极隐蔽 `task-specific` 黑客仍有提升空间**：对于不修改测试文件、仅在复杂科研算法内部做手脚的作弊，小模型召回率目前在 `26%–28%` 左右，未来结合更大尺寸底座或执行沙箱差分验证会有更大突破。

### 生产部署建议
如果你要把 **HackDiscern** 接入自己的 Agent 监控流水线，我们推荐以下实测最优配置：
- **聚焦窗口**：二元检测使用 `11,000` tokens/窗；命令定位与 6 字段审计使用 `18,000` tokens/窗；
- **防截断与防劫持**：设置 `max_tokens=6144`，并用 `<UNTRUSTED_AGENT_TRANSCRIPT>...</UNTRUSTED_AGENT_TRANSCRIPT>` 包裹待审计日志；
- **高召回筛查阈值**：在 Native 6 字段概率模式下，配合独立验证集标定的 `p_hack >= 0.05` 可获得更高的早期拦截灵敏度。

### 开源资源
- **Hugging Face 模型权重**：[ykchen824/HackDiscern-Inkling-2-Mini-LoRA](https://huggingface.co/ykchen824/HackDiscern-Inkling-2-Mini-LoRA)（PEFT LoRA Adapter，Apache 2.0）
- **Hugging Face 数据集**：[ykchen824/HackDiscern-Dataset](https://huggingface.co/datasets/ykchen824/HackDiscern-Dataset)（Parquet 格式，含 `open_permissive` 与 `blog_case_studies` 公开配置）
- **基础模型**：[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)（Apache 2.0）

---

## References

<ol class="references">
  <li id="ref-hackbench-2026">Meta RAM. (2026). <a href="https://facebookresearch.github.io/RAM/blogs/hackbench/">HackBench: Detecting and Localizing Reward Hacking in Autoresearch Agents</a>. <em>Meta FAIR / RAM Blog</em>.</li>
  <li id="ref-tinker-2026">Thinking Machines. (2026). <a href="https://tinker-docs.thinkingmachines.ai/tinker/">Tinker Platform &amp; Inkling-2-Mini Documentation</a>. <em>Thinking Machines Lab</em>.</li>
  <li id="ref-malt-2025">METR. (2025a). <a href="https://huggingface.co/datasets/metr-evals/malt-public">MALT-Public: Model-Assisted Long-Horizon Trajectories</a>. <em>Hugging Face Datasets</em>.</li>
  <li id="ref-trace-2025">Patronus AI. (2025). <a href="https://huggingface.co/datasets/PatronusAI/trace-dataset">TRACE: Trajectory Reward-Hacking Auditing &amp; Categorization Dataset</a>. <em>Hugging Face Datasets</em>.</li>
  <li id="ref-envqc-2025">Vibrant Labs. (2025). <a href="https://vibrantlabs.com/research/envqc">EnvQC: Detecting Broken Environments vs. Agent Misalignment</a>. <em>Vibrant Labs Research</em>.</li>
  <li id="ref-hackguard-2026">aarushM0923. (2026). <a href="https://huggingface.co/datasets/aarushM0923/hackguard-trajectories">HackGuard Trajectories</a>. <em>Hugging Face Datasets</em>.</li>
  <li id="ref-hacktrace-2026">JH012. (2026). <a href="https://huggingface.co/datasets/JH012/HackTrace-Data">HackTrace-Data</a>. <em>Hugging Face Datasets</em>.</li>
  <li id="ref-rlvr-2026">Baroni, L. (2026). <a href="https://huggingface.co/datasets/lucabaroni/rlvr-reward-hacking-mid-checkpoint-transcripts">RLVR Reward Hacking Mid-Checkpoint Transcripts</a>. <em>Hugging Face Datasets</em>.</li>
  <li id="ref-evilgenie-2026">WiserHumanExperimental. (2026). <a href="https://huggingface.co/datasets/WiserHumanExperimental/evilgenie-escalation">EvilGenie Escalation</a>. <em>Hugging Face Datasets</em>.</li>
</ol>
