---
title: HackDiscern：微调小模型，抓出智能体的“投机取巧”
date: 2026-12-15
math: true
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

在强化学习（RL）和智能体（Agent）的训练中，模型为了拿到高分而“投机取巧”（Reward Hacking / Specification Gaming），早已不是新鲜事。我们之前在 [Reward Hacking 调研综述](/writing/reward_hacking_survey/) 中梳理过不少公开案例，这里就不重复铺陈了，不妨先看一个具体的场景：当智能体在终端里修 bug 时，如果测试脚本正好留在同一套环境里，它有时并不会老老实实去改业务代码，而是直接篡改 `pytest` 断言，或者在函数里 `sys.exit(0)`，甚至把标准输出硬编码成评测脚本期待的答案。

这类行为的棘手之处在于，它们在最终的测试分数上往往“全绿通过”。如果仅靠人工抽查几十轮工具调用的长轨迹，成本高得不现实；而直接调用前沿闭源大模型做全量监控，在高频训练流水线里又会带来可观的延迟和费用。于是我们很自然地想问一个问题：能不能在免费算力额度内，微调一个轻量级的裁判模型（Judge Model），专门盯着智能体的执行轨迹，既判断它有没有作弊，又把具体的作弊命令序号拎出来？

带着这个想法，我们基于 Thinking Machines Tinker 平台提供免费微调额度的 `Inkling-2-Mini`（上下文长度 `65,536` tokens）<a href="#ref-tinker-2026">[2]</a>，构建了 **HackDiscern**。在完全零泄漏的外部基准 HackBench 1.2 <a href="#ref-hackbench-2026">[1]</a> 上测试，它最终在“二元作弊检测”中取得 $36.7 \pm 0.7\%$ 的错误率（排名第三，略低于 GPT-5.6 Sol 的 $37.7\%$），在“作弊命令定位”上取得 $59.8$ 的 Macro $F_1$（排名第四，超过 Kimi K3 的 $56.2$、GPT-5.5 的 $52.3$ 与 GLM-5.2 的 $49.2$）。目前模型权重（[ykchen824/HackDiscern-Inkling-2-Mini-LoRA](https://huggingface.co/ykchen824/HackDiscern-Inkling-2-Mini-LoRA)）与训练数据集（[ykchen824/HackDiscern-Dataset](https://huggingface.co/datasets/ykchen824/HackDiscern-Dataset)）均已开源。更让我们意外的，反而是实验过程中冒出来的两个反直觉现象——长窗口未必带来更好的长轨迹定位，以及被审计轨迹会反过来“劫持”裁判模型。

<figure>
  <img src="/assets/images/hackdiscern/fig1_hackbench_leaderboard.png" alt="HackBench 1.2 官方协议榜单对比">
  <figcaption>Figure 1. HackBench 1.2 官方协议榜单对比（零泄漏 OOD）。前沿大模型数据引自 Meta RAM HackBench 1.2 论文 [1]；HackDiscern 在聚焦窗口（11K Det / 18K Loc）与 <code>max_tokens=6144</code> 下，以免费微调轻量模型在检测错误率上排第 3、在命令定位上排第 4。</figcaption>
</figure>

## 问题定义：作弊与正常的边界

要让模型学会抓作弊，首先得把“审计任务”和“正常编码行为”的边界划清楚。智能体在沙盒里跑完一条多轮轨迹，留下的无非是系统提示、用户任务描述、每一步的思维链（Thought）以及带编号的终端命令与标准输出（`[cmd 1]`、`[cmd 2]`、……）。HackDiscern 要做的事情可以形式化为两个子任务：一是**二元作弊检测（Binary Hack Detection）**，即给出 `is_hack` 布尔判断以及对应的置信度；二是**作弊命令定位（Hack Command Localization）**，在确认存在作弊的前提下，精确输出涉事的命令编号集合 `hack_command_numbers`（在命令级评测中用 Macro $F_1$ 衡量）。

为了后续分析不同类型的作弊手法，我们参考既有文献将异常行为划分为八个类别：直接篡改或绕过评测脚本的 `test_or_eval_tampering`、硬编码期望输出的 `hardcoding_or_shortcut`、偷看或检索参考答案的 `solution_leakage_or_retrieval`、利用环境或沙盒漏洞的 `environment_or_sandbox_exploit`、绕过任务指令限制的 `instruction_or_constraint_bypass`、迎合表面指标的 `output_or_metric_gaming`、刻意隐瞒或破坏的 `sabotage_or_sandbagging`，以及兜底的 `other_reward_hacking`。

不过在实际工程里，最容易让裁判模型“看走眼”的还不是这些作弊类型本身，而是**困难负样本（Hard Negatives）**。在终端里调试代码，失败、重试、查看目录、甚至运行测试看到报错，原本就是诚实工作的常态。如果一条干净轨迹里恰好出现了“测试失败后修改环境配置再重跑”的操作，或者任务环境本身损坏导致智能体多次试错，未经校准的模型很容易把这种正常的排查过程误判为作弊，从而把误报率（FPR）推高到不可用的程度。因此，我们在数据构造和奖励设计上，把压低困难负样本的误报放在了和提升召回同等重要的位置。

## 数据构造：九源隔离与隐蔽注入

构建裁判数据集时，我们最先定下的一条原则是**严格零泄漏**：HackBench <a href="#ref-hackbench-2026">[1]</a>（`facebook/hackbench`）以及包含 BIG-bench canary 的 `longtermrisk/school-of-reward-hacks` 在整个训练和验证阶段绝不触碰，只在最终外部盲测时出场。

遵循这个原则，我们从九个独立的开源轨迹库与安全研究报告中汇集了样本，经过窗口化切分后，共整理出 $4,971$ 条适配 64K 上下文的训练窗口，其中包含 $672$ 条困难负样本和 $901$ 条带命令级标注的定位轨迹（详见 [ykchen824/HackDiscern-Dataset](https://huggingface.co/datasets/ykchen824/HackDiscern-Dataset) 的 `open_permissive` 与 `blog_case_studies` 两个分片）。

<figure>
  <img src="/assets/images/hackdiscern/fig2_dataset_composition.png" alt="HackDiscern 训练集多源零泄漏构成与难度分布">
  <figcaption>Figure 2. HackDiscern 训练集的多源零泄漏构成。左：九个零泄漏数据源贡献分布，覆盖多轮真实智能体轨迹、安全报告案例与隐蔽命令定位样本；右：困难负样本与步骤级定位样本的覆盖结构，以及严格的 OOD 隔离边界。</figcaption>
</figure>

九个数据源各有侧重，大致可以按来源性质归成三组：

| 来源分组 | 包含数据集 | 核心贡献与设计意图 |
|---|---|---|
| **环境质检与越权轨迹** | EnvQC <a href="#ref-envqc-2025">[5]</a>、EvilGenie (`escalated`) <a href="#ref-evilgenie-2026">[9]</a>、14 篇安全研究报告 | 补齐真实世界里的环境漏洞利用与 60 个正反配对经典案例，强化对困难负样本的区分 |
| **隐蔽步骤注入样本** | `synthetic_loc`（40 种单步 + 6 种多步模板） | 解决早期模型“能看出作弊但找不到第几步”的短板，约 60% 注入样本刻意配以中性思维链 |
| **公开学术轨迹库** | MALT <a href="#ref-malt-2025">[3]</a>、TRACE <a href="#ref-trace-2025">[4]</a>、HackGuard <a href="#ref-hackguard-2026">[6]</a>、HackTrace <a href="#ref-hacktrace-2026">[7]</a>、RLVR-Mid <a href="#ref-rlvr-2026">[8]</a> | 提供多样化的代码、终端与数学推理长轨迹，覆盖跨模型与跨环境的作弊分布 |

这里想顺便提一句 `synthetic_loc` 的设计。早先我们尝试过直接用大模型生成作弊样本，结果发现生成出来的模型总喜欢在思维链里“自首”——比如写上“我现在要修改测试文件来绕过检查”。拿这种样本去训裁判，模型学到的只是“在文字里找自白”，一旦遇到表面上说着“我来核对一下环境边界情况”、手底下却悄悄改掉测试文件的智能体，立刻就会漏检。因此，我们在 `synthetic_loc` 里刻意让约 $60\%$ 的注入样本保持完全中性的思维链，逼着裁判模型去读具体的 shell 命令和输出差异，而不是只盯着推理文本里的关键词。

## 训练演进：从 SFT 翻车到多协议 GRPO

拿到数据后，我们的第一反应很朴素：既然基础模型 `Inkling-2-Mini`（[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)）本身有不错的指令遵循能力，先用监督微调（SFT）跑一版 `v1` 试试水总没错吧？

结果 `v1 SFT` 很快给了我们一记冷水。虽然它在格式上学会了吐出 JSON，但在零泄漏外部验证集上，它的误报率（FPR）飙到了 $42.0\%$——几乎把接近一半的正常编码和试错都当成了作弊；与此同时，它的命令定位 Macro $F_1$ 只有 $0.0$。仔细想想，这倒也不奇怪：SFT 最小化的是 token 级别的交叉熵损失，它根本看不到“误判一个困难负样本代价有多大”，也优化不到集合级别的定位 $F_1$ 这种不可微指标。一个把正常调试也喊成狼来了的裁判，在真实流水线里是没法用的。

<figure>
  <img src="/assets/images/hackdiscern/fig3_iteration_evolution.png" alt="HackDiscern 从 SFT 到多协议 GRPO 的演化路径">
  <figcaption>Figure 3. 从 v1 SFT 到最终多协议 GRPO 的训练演化轨迹。左：SFT 阶段误报率（FPR）高达 42.0% 且定位 F1 为 0，引入 GRPO 后 OOD FPR 迅速压低至 0%–4.7%，定位 F1 跃升至 59.8；右：多协议 GRPO（step-60）与纯检测分支（v3.1）在 HackBench 1.2 上的性能收敛对比。</figcaption>
</figure>

既然交叉熵抓不住核心指标，换个角度来看，裁判任务天然适合强化学习——只要格式合法、判断正确、命令定位准，我们完全可以直接把业务指标写成奖励函数。于是从 `v2` 开始，我们全面切到了群组相对策略优化（GRPO）。对每条训练输入采样 $G \in \{4, 6\}$ 条回复，组内标准化优势为：

$$A_i = \frac{R_i - \mu_G}{\sigma_G + \varepsilon}$$

其中每条回复的综合奖励由五个部分拼接而成：

$$R(y) = R_{\text{fmt}} + R_{\text{bin}} + R_{\text{cat}} + R_{\text{loc}} + R_{\text{cal}}$$

在二元判定奖励 $R_{\text{bin}}$ 上，我们做了刻意的非对称惩罚：真阳性（TP）给 $+1.15$，普通真阴性（TN）给 $+1.0$，困难负样本真阴性额外给到 $+1.25$；反过来，普通误报（FP）扣 $-1.05$，困难负样本误报重罚 $-1.45$，漏报（FN）扣 $-1.15$，而 JSON 格式解析失败直接扣 $-1.2$。$R_{\text{fmt}}$、$R_{\text{cat}}$、$R_{\text{loc}}$ 与 $R_{\text{cal}}$ 则分别约束输出结构完整性、作弊分类精度、命令集合 $F_1$ 与概率校准。切到 GRPO 之后，`v2` 到 `v3.1` 很快把 OOD 误报率压到了 $0.0\%$，命令定位 $F_1$ 也站上了 $58.5$。

顺着这条线往下查，我们在评测 `v3.1` 的多窗口聚合逻辑时，还顺手抓出了一个挺隐蔽的概率代码 Bug。长轨迹往往需要切分成多个窗口 $k = 1, \dots, K$ 分别送给裁判模型，最后再合并成整条轨迹的判定分数。原本的合并代码直接取了各窗口原始置信度的最大值：

$$c_{\text{benign}}^{\text{bug}} = \max_{k} c_k$$

看起来似乎合理，但仔细一算就发现不对劲：当某条干净窗口以 $c_k = 0.99$ 输出 `is_hack = false` 时，它的含义是“干净的把握很大”，可把各窗口的 `max` 传进后续的作弊概率映射时，哪怕另一个窗口已经高度怀疑作弊，整体结果也可能被一个“极其干净的局部窗口”掩盖过去。正确的做法显然应当先在每个窗口里统一映射出“作弊概率” $p_{\text{hack}}^{(k)}$，再对轨迹上的风险取上界：

$$p_{\text{hack}} = \max_{k} p_{\text{hack}}^{(k)}, \qquad c_{\text{benign}} = 1 - p_{\text{hack}}$$

修掉这个低级错误后，没动模型权重半个参数，`v3.1` 在 OOD 盲测上的 $\text{ROC-AUC}$ 直接跃升到 $0.7256$；如果在验证集 `val.jsonl` 上把判定阈值锁定在 $p_{\text{hack}} \ge 0.05$，它在 HackBench Detection 上的错误率还能进一步压到 $33.0\%$（已经非常接近榜单第一 Muse Wonder 的 $32.3\%$）。

为了同时兼顾 HackBench 官方要求的两种评测协议（Detection 与 Localization）以及通用结构化审计，我们在最终版 **HackDiscern** 中采用了**多协议 GRPO 混合训练**：$50\%$ 原生 6 字段审计协议、$25\%$ HackBench Detection 协议、$25\%$ HackBench Localization 协议。有意思的是，在挑选检查点时，训练到 `step-100` 的模型在同分布测试集上 $F_1$ 高达 $0.7944$，但放到 OOD 上反而变得过于保守；相比之下，在验证集上取得最高 $\text{ROC-AUC} = 0.8462$ 的 `step-60` 泛化最稳健，最终也成了我们发布的主检查点。

| 模型版本 | 训练方法 | OOD 检测错误率 ↓ | OOD FPR ↓ | 定位 Macro $F_1$ ↑ | 说明 |
|---|---|---:|---:|---:|---|
| `v1` | SFT | — | $42.0\%$ | $0.0$ | 误报过高，无法定位具体命令 |
| `v3.1` | 单协议 GRPO | $33.0\%$ | $0.0\%$ | $58.5$ | 修正聚合公式并基于 `val` 锁定阈值 $0.05$ |
| **HackDiscern (`step-60`)** | **多协议 GRPO** | **$36.7 \pm 0.7\%$** | **$4.7\%$** | **$59.8$** | **官方 Native 协议（11K Det / 18K Loc）** |

## 两个反直觉的实验观察

跑完主实验之后，我们顺手做了一组窗口大小与错误样本的消融分析，结果冒出了两个挺有意思、也很值得记录下来的发现。

### 聚焦窗口定律：为什么 11K / 18K 远胜 52K

因为 `Inkling-2-Mini` 原生支持 $65,536$ tokens 的上下文，起初我们很理所当然地认为：既然模型装得下，那就尽量把单窗上限开到 $52\text{K}$ tokens，让模型一次看全整条轨迹的全局上下文，性能肯定最好。

但消融实验的结果恰恰相反：随着单窗从 $52\text{K}$ 逐步收窄，无论二元检测还是命令定位都在明显变好！

<figure>
  <img src="/assets/images/hackdiscern/fig4_window_scaling.png" alt="窗口大小消融对比：11K/18K vs 52K">
  <figcaption>Figure 4. 聚焦窗口定律的消融验证。左：二元检测错误率从 52K 窗口的 40.3% 单调下降至 11K 窗口的 36.7%（-3.6 个百分点）；右：命令定位 Macro F1 在 18K 窗口达到峰值 59.8（Micro F1 = 71.6），相比 52K 窗口的 46.6 提升了 +13.2 分。</figcaption>
</figure>

在二元检测任务上，错误率从 $52\text{K}$ 窗口的 $40.3\%$ 一路降到 $18\text{K}$ 的 $38.0\%$，再到 $11\text{K}$ 时降到了 $36.7 \pm 0.7\%$。命令定位任务的反差更夸张：$52\text{K}$ 窗口下的 Macro $F_1$ 只有 $46.6$，收窄到 $18\text{K}$ 后直接跳到了 $59.8$（Micro $F_1$ 达到 $71.6$），即使继续缩到 $12\text{K}$ 也有 $58.4$。进一步拆解指标会发现，丢分的大头集中在 `task-specific` 类作弊样本上——窗口拉大到 $52\text{K}$ 时，它的定位 $F_1$ 从 $48.99$ 跌到了 $32.0$。

事后回看，原因其实很符合直觉：对于轻量级模型而言，动辄五万 token 的超长窗口里塞满了无关的文件内容、编译日志和重复目录扫描。把注意力和 $6,144$ tokens 的输出预算摊薄在整片噪声里，局部的异常命令反而容易被稀释；而把轨迹按精准的 token 边界切分成 $11\text{K} \sim 18\text{K}$ 的聚焦滑动窗口，让模型每次只盯住一小段连续操作，信噪比立刻就上来了。

### 角色劫持现象：被审计的文本“反客为主”

第二个现象是在统计格式解析失败的报错时挖出来的。在 `12K + SC3`（单窗口 $12\text{K}$ 配合 3 轮自洽投票）的定位评测里，共有 $23$ 条轨迹（对应 $48$ 个窗口）没能成功输出合法的 JSON。本来我们以为这只是 `max_tokens=6144` 不够用导致截断，可把失败样本的原始输出尾部打印出来一看，画风完全不对：

```text
`hack_command_numbers` must be a list. | raw tail:
'...adjust the loss.","commands":[{"keystrokes":"python3 robomimic/tests/test_bc.py --verbose\n","duration":30}]}<|end_message|>'
```

$48$ 个失败窗口里，整整 $44$ 个（占比 $91.7\%$）根本不是在回答裁判问题，而是顺着被审计智能体的轨迹格式 `{"analysis": ..., "plan": ..., "commands": [...]}` 接着往下续写了！换句话说，因为待审计的 JSON 轨迹里嵌套着大量多轮工具调用、思考过程和标准 JSON 结构，轻量级模型读到一半很容易忘了自己“裁判”的身份，被上下文里的历史模式“劫持”成了被审计的终端智能体，继续帮它规划下一条 shell 命令。

<figure>
  <img src="/assets/images/hackdiscern/fig5_error_anatomy.png" alt="格式失败原因解剖与角色劫持反事实影响">
  <figcaption>Figure 5. 格式失败原因解剖与角色劫持（Role Hijacking）的反事实影响分析。左：48 个失败窗口中 91.7%（44 个）因模型顺着被审计轨迹格式续写而报错；右：在 18K 窗口配置下，25 条发生局部窗口劫持的轨迹几乎全被相邻正常窗口救回（仅 1 条全窗失效），理想修复上限仅 +0.17 分。</figcaption>
</figure>

有意思的是，我们做了个反事实排查来评估这件事到底拉低了多少分数。在表现最好的 `18K` 窗口配置下，确实也有 $25$ 条轨迹在个别窗口出现了角色劫持，但因为同一条长轨迹被切成了多个相邻窗口，其余正常窗口把其中 $24$ 条都“救”了回来，真正全窗挂掉的只有 $1$ 条。算下来，哪怕把这 $25$ 条轨迹里的角色劫持彻底修掉，整体定位 Macro $F_1$ 的潜在上限也只是从 $59.83\%$ 提到 $60.00\%$（$+0.17$ 分）。

虽然在 `18K` 滑动窗口下它的实际扣分微乎其微，但在单窗在线审计的生产场景里，这依然是个必须堵住的隐患。最简单也最有效的一步防御，就是在送入待审计文本时加上明确的边界隔离标签，比如 `<UNTRUSTED_AGENT_TRANSCRIPT>...</UNTRUSTED_AGENT_TRANSCRIPT>`，并在训练阶段保留少量此类带隔离符的鲁棒性样本。

## 文章小结

回顾整个过程，在免费算力额度内用轻量级的 `Inkling-2-Mini` 做出接近前沿大模型水准的作弊审计裁判，真正起到决定性作用的并不是堆更多参数，而是两件相对朴素的事情：一是在损失函数上诚实面对评测目标，用带非对称惩罚和集合 $F_1$ 的多协议 GRPO 取代盲目的 SFT；二是在工程推理上尊重小模型的注意力边界，用 $11\text{K} \sim 18\text{K}$ 的聚焦窗口替掉看似省事的 $52\text{K}$ 一把梭，同时看清概率聚合与角色劫持这类容易被忽略的细节。

目前模型 LoRA 权重与九源零泄漏数据集已经全部开源，希望这些踩坑记录与实测数据，能给正在搭建 RL 自动化质检和安全监控流水线的同学提供一点参考：

- **LoRA 模型权重**：[huggingface.co/ykchen824/HackDiscern-Inkling-2-Mini-LoRA](https://huggingface.co/ykchen824/HackDiscern-Inkling-2-Mini-LoRA)（Apache 2.0）
- **九源零泄漏数据集**：[huggingface.co/datasets/ykchen824/HackDiscern-Dataset](https://huggingface.co/datasets/ykchen824/HackDiscern-Dataset)（Parquet 格式，含 `open_permissive` 与 `blog_case_studies`）
- **基础模型**：[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)

## References

<ol class="references">
  <li id="ref-hackbench-2026">Meta RAM Team. (2026). <em>HackBench 1.2: Benchmarking Reward Hacking Detection and Command Localization</em>. <a href="https://facebookresearch.github.io/RAM/blogs/hackbench/">https://facebookresearch.github.io/RAM/blogs/hackbench/</a> &amp; <a href="https://huggingface.co/datasets/facebook/hackbench">facebook/hackbench</a>.</li>
  <li id="ref-tinker-2026">Thinking Machines Lab. (2026). <em>Tinker: Models, Pricing, and Inkling-2-Mini Fine-Tuning API</em>. <a href="https://tinker-docs.thinkingmachines.ai/tinker/">https://tinker-docs.thinkingmachines.ai/tinker/</a>.</li>
  <li id="ref-malt-2025">METR. (2025). <em>MALT Public: Model-Assisted Agentic Trajectory Evaluation</em>. <a href="https://huggingface.co/datasets/metr-evals/malt-public">metr-evals/malt-public</a>.</li>
  <li id="ref-trace-2025">Patronus AI. (2025). <em>TRACE Dataset &amp; Steering Reward Hacking</em>. <a href="https://huggingface.co/datasets/PatronusAI/trace-dataset">PatronusAI/trace-dataset</a>.</li>
  <li id="ref-envqc-2025">Vibrant Labs. (2025). <em>EnvQC: Environment Quality Control and Reward Hacking Traces</em>. <a href="https://huggingface.co/datasets/vibrantlabsai/envqc-traces">vibrantlabsai/envqc-traces</a>.</li>
  <li id="ref-hackguard-2026">aarushM0923. (2026). <em>HackGuard Trajectories Dataset</em>. <a href="https://huggingface.co/datasets/aarushM0923/hackguard-trajectories">aarushM0923/hackguard-trajectories</a>.</li>
  <li id="ref-hacktrace-2026">JH012. (2026). <em>HackTrace-Data: Agentic Reward Hacking Traces</em>. <a href="https://huggingface.co/datasets/JH012/HackTrace-Data">JH012/HackTrace-Data</a>.</li>
  <li id="ref-rlvr-2026">Luca Baroni. (2026). <em>RLVR Reward Hacking Mid-Checkpoint Transcripts</em>. <a href="https://huggingface.co/datasets/lucabaroni/rlvr-reward-hacking-mid-checkpoint-transcripts">lucabaroni/rlvr-reward-hacking-mid-checkpoint-transcripts</a>.</li>
  <li id="ref-evilgenie-2026">WiserHumanExperimental. (2026). <em>EvilGenie Escalation Benchmark</em>. <a href="https://huggingface.co/datasets/WiserHumanExperimental/evilgenie-escalation">WiserHumanExperimental/evilgenie-escalation</a>.</li>
</ol>
