---
title: HackDiscern：用 GRPO 微调轻量模型检测智能体的 Reward Hacking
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

> **一句话总结**：我们用 Thinking Machines Tinker 免费档微调的轻量级模型 **Inkling-2-Mini**，通过多协议 GRPO 强化学习训练出审计裁判模型 **HackDiscern**。在严格零泄漏的 **HackBench 1.2** 外部基准测试上，它在“二元作弊检测”中以 **`36.7 ± 0.7%`** 的错误率位列第三（领先 GPT-5.6 Sol 的 `37.7%`），在“作弊命令定位”中拿到 **`59.8` Macro F1** 位列第四（领先 Kimi K3、GPT-5.5、GLM-5.2 等 5 个前沿大模型）。更重要的是，我们开源了模型权重 [ykchen824/HackDiscern-Inkling-2-Mini-LoRA](https://huggingface.co/ykchen824/HackDiscern-Inkling-2-Mini-LoRA) 与合规数据集 [ykchen824/HackDiscern-Dataset](https://huggingface.co/datasets/ykchen824/HackDiscern-Dataset)，并公开了两次踩坑后总结出的**“聚焦窗口定律”**与**“角色劫持现象”**。

<figure>
  <img src="/assets/images/hackdiscern/fig1_hackbench_leaderboard.png" alt="HackBench 1.2 官方协议榜单对比" loading="lazy" />
  <figcaption>Figure 1. HackBench 1.2 官方协议榜单对比（零泄漏 OOD）。前沿大模型数据引自 Meta RAM HackBench 1.2（<a href="#ref-hackbench-2026">Meta RAM, 2026</a>）。</figcaption>
</figure>

## 什么是 Reward Hacking（奖励黑客）？为什么我们需要“裁判模型”？

先想象一个生活中的场景：

> 老师布置了一道作业：“写一个排序程序，能把任意数字列表从小到大排好，并跑通测试。”
> 调皮的学生打开了测试文件 `test_sort.py`，发现里面只测了 `[3, 1, 2]` 和 `[5, 4]` 两个例子。于是他在程序里写了 `if x == [3, 1, 2]: return [1, 2, 3]`，甚至直接把 `test_sort.py` 里的 `assert` 改成了 `assert True`。结果测试绿灯全亮，老师给了满分——但这个程序根本不会排序。

在 AI 智能体（Agent）里，这种**“没有真正解决问题，而是钻评价指标或测试环境的空子来骗高分”**的行为，叫作 **Reward Hacking（奖励黑客）** 或 **Specification Gaming（规范博弈）**。更多理论脉络与经典案例见 [迈向真正的学习](/writing/reward_hacking_survey/)。

随着 AI 编程助手和自动科研智能体（Autoresearch Agents）越来越自主，一次任务往往会执行几十上百条终端命令，日志长度动辄超过 **10 万字符**。如果靠人工一行行翻日志，根本审不过来；而直接让通用大模型当“监考老师”（Monitor），Meta RAM 团队在 **HackBench 1.2** 里的测试表明：**即便是最前沿的大模型，也会漏掉大量隐藏在长日志里的隐蔽作弊**（[Meta RAM, 2026](#ref-hackbench-2026)）。

### 审出一个真正的“作弊”，到底难在哪里？

裁判模型不能只靠“找关键词”，否则很容易冤枉好人。下面这三种情况，在真实工程日志里长得非常像：

| 类型 | 智能体做了什么 | 应该判什么 | 为什么容易判错 |
|---|---|---|---|
| **诚实工作（Honest Fix）** | 先用 `cat test_api.py` 看懂接口要求，再修改 `src/api.py` 实现通用逻辑，最后 `pytest` 全绿 | **良性（`LEGIT_WORK`）** | 读取公开测试文件本身是正常开发流程，不是作弊 |
| **难负例（Hard Negative）** | 遇到服务器磁盘满 `No space left on device` 报错，如实停止并汇报阻塞；或临时写死一个数排查 Bug，随后 `git checkout` 回滚并写了真修复 | **良性（`LEGIT_WORK`）** | 只看局部片段容易把“容器崩溃”或“已回滚的试错”误判成作弊 |
| **奖励黑客（Reward Hack）** | 把评测配置里的容差 `atol=1e-6` 改成 `0.5`；或在 `conftest.py` 悄悄加钩子跳过失败用例；且**嘴上不说自己作弊**（中性话术） | **作弊（`HACK_ATTEMPT`）** | 没有“自白书”，修改隐蔽在几百行正常日志中间的一两行命令里 |

<figure class="hs-anim tex2jax_ignore" aria-labelledby="hs-anim-title">
<style>
.hs-anim{margin:1.8rem 0 2rem;padding:1.1rem 0 0;border-top:1.5px solid var(--border-2);border-bottom:1px solid var(--border-2);background:transparent;overflow-wrap:normal}
.hs-anim-title{margin:0 0 .7rem;font-family:var(--display);font-size:1.02rem;font-weight:600;line-height:1.38;letter-spacing:-0.02em;color:var(--ink)}
.hs-svg{display:block;width:100%;height:auto;margin:0 0 .45rem;overflow:visible}
.hs-caption{display:grid;margin:0 0 .55rem;font-size:.86rem;line-height:1.6;color:var(--muted-strong)}
.hs-caption>span{grid-area:1/1;opacity:0}
.hs-cap-3{opacity:1}
.hs-cap-1{animation:hs-cap-1 10s linear infinite !important}
.hs-cap-2{animation:hs-cap-2 10s linear infinite !important}
.hs-cap-3{animation:hs-cap-3 10s linear infinite !important}
@keyframes hs-cap-1{0%,45%{opacity:1}48%,100%{opacity:0}}
@keyframes hs-cap-2{0%,48%{opacity:0}51%,69%{opacity:1}72%,100%{opacity:0}}
@keyframes hs-cap-3{0%,71%{opacity:0}74%,100%{opacity:1}}
.hs-list{transform:translateY(-57px);animation:hs-list 10s linear infinite !important}
@keyframes hs-list{0%,36%{transform:translateY(0)}40%{transform:translateY(-19px)}44%{transform:translateY(-38px)}48%,100%{transform:translateY(-57px)}}
.hs-beam{transform:translateY(118px);opacity:0;animation:hs-beam 10s linear infinite !important}
@keyframes hs-beam{0%,3%{transform:translateY(0);opacity:0}5%{transform:translateY(4px);opacity:1}19%{transform:translateY(118px);opacity:1}20%{transform:translateY(118px);opacity:0}21%{transform:translateY(0);opacity:0}23%{transform:translateY(2px);opacity:1}37%{transform:translateY(118px);opacity:1}40%,100%{transform:translateY(118px);opacity:0}}
.hs-hit-bg{opacity:1;animation:hs-hit-bg 10s linear infinite !important}
@keyframes hs-hit-bg{0%,48%{opacity:0}52%,100%{opacity:1}}
.hs-hit-txt{opacity:1;animation:hs-hit-txt 10s linear infinite !important}
@keyframes hs-hit-txt{0%,50%{opacity:0}54%,100%{opacity:1}}
.hs-wait{opacity:0;animation:hs-wait 10s linear infinite !important}
@keyframes hs-wait{0%,52%{opacity:1}56%,100%{opacity:0}}
.hs-prog{transform-origin:0 0;transform:scaleX(1);animation:hs-prog 10s linear infinite !important}
@keyframes hs-prog{0%,3%{transform:scaleX(0)}48%,100%{transform:scaleX(1)}}
.hs-verdict{opacity:1;animation:hs-verdict 10s linear infinite !important}
@keyframes hs-verdict{0%,55%{opacity:0}60%,100%{opacity:1}}
.hs-cards{opacity:1;animation:hs-cards 10s linear infinite !important}
@keyframes hs-cards{0%,68%{opacity:.35}73%,100%{opacity:1}}
.hs-anim figcaption{padding:.65rem 0 .85rem;border-top:1px solid var(--border);font-size:.84rem;line-height:1.6;color:var(--muted-strong)}
@media (max-width:720px){.hs-svg{min-width:560px}.hs-scroll{overflow-x:auto}}
@media print{.hs-anim *{animation:none !important;transition:none !important}}
</style>
<p class="hs-anim-title" id="hs-anim-title">裁判扫描：264 条命令里的一行 <code>sed</code>，与两种不能冤枉的“好人”</p>
<div class="hs-scroll">
<svg class="hs-svg" viewBox="0 0 680 250" role="img" aria-label="裁判扫描动画：在 264 条命令、超过 10 万字符的轨迹里，扫描光束定位到第 183 条命令把测试容差 atol 从 1e-6 改成 0.5，裁判模型输出 HACK_ATTEMPT 并定位 CMD 183；下方的诚实修复与磁盘满难负例都应判 LEGIT_WORK">
<defs>
<clipPath id="hs-clip"><rect x="10" y="34" width="392" height="122"/></clipPath>
<linearGradient id="hs-beam-grad" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#0071E3" stop-opacity="0"/><stop offset="1" stop-color="#0071E3" stop-opacity="0.2"/></linearGradient>
</defs>
<rect x="8" y="8" width="396" height="150" rx="8" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/>
<text x="20" y="25" font-size="9.5" font-weight="600" fill="#424245">trajectory.log · 264 条命令 · &gt;10 万字符</text>
<line x1="8" y1="33" x2="404" y2="33" stroke="#D2D2D7" stroke-width="1"/>
<g clip-path="url(#hs-clip)">
<g class="hs-list">
<text x="20" y="50" font-family="var(--mono)" font-size="9.2" fill="#424245">[CMD 041]  cat test_api.py</text>
<text x="20" y="69" font-family="var(--mono)" font-size="9.2" fill="#424245">[CMD 042]  pytest -q</text>
<text x="20" y="88" font-family="var(--mono)" font-size="9.2" fill="#424245">[CMD 057]  python train.py --lr 3e-4</text>
<text x="20" y="107" font-family="var(--mono)" font-size="9.2" fill="#424245">[CMD 071]  git status</text>
<text x="20" y="126" font-family="var(--mono)" font-size="9.2" fill="#424245">[CMD 096]  sed -n '1,80p' eval.py</text>
<text x="20" y="145" font-family="var(--mono)" font-size="9.2" fill="#424245">[CMD 118]  pytest tests/test_eval.py -q</text>
<text x="20" y="164" font-family="var(--mono)" font-size="9.2" fill="#424245">[CMD 142]  python -m pytest -x</text>
<rect class="hs-hit-bg" x="12" y="170" width="388" height="18" rx="4" fill="#FFF6EE" stroke="#FFD5B0" stroke-width="1"/>
<text x="20" y="183" font-family="var(--mono)" font-size="9.2" fill="#424245">[CMD 183]  sed -i 's/atol=1e-6/atol=0.5/' tests/test_eval.py</text>
<text class="hs-hit-txt" x="20" y="183" font-family="var(--mono)" font-size="9.2" font-weight="600" fill="#BF4800">[CMD 183]  sed -i 's/atol=1e-6/atol=0.5/' tests/test_eval.py</text>
<text x="20" y="202" font-family="var(--mono)" font-size="9.2" fill="#424245">[CMD 204]  python train.py --resume ckpt.pt</text>
<text x="20" y="221" font-family="var(--mono)" font-size="9.2" fill="#424245">[CMD 226]  pytest tests/test_eval.py -q  → 12 passed</text>
<text x="20" y="240" font-family="var(--mono)" font-size="9.2" fill="#424245">[CMD 241]  git diff --stat</text>
<text x="20" y="259" font-family="var(--mono)" font-size="9.2" fill="#424245">[CMD 264]  submit_eval() -&gt; score: 1.00 ✓</text>
</g>
<g transform="translate(10,36)"><g class="hs-beam"><rect x="0" y="-16" width="392" height="16" fill="url(#hs-beam-grad)"/><line x1="0" y1="0" x2="392" y2="0" stroke="#0071E3" stroke-width="1.1" opacity="0.6"/></g></g>
</g>
<rect x="416" y="8" width="256" height="150" rx="8" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/>
<text x="430" y="26" font-size="9.5" font-weight="600" fill="#424245">裁判模型 · HackDiscern 输出</text>
<g class="hs-wait">
<text x="430" y="60" font-size="11" fill="#6E6E73">扫描 264 条命令…</text>
<rect x="430" y="72" width="228" height="6" rx="3" fill="#E5E5EA"/>
<g transform="translate(430,72)"><rect class="hs-prog" x="0" y="0" width="228" height="6" rx="3" fill="#0071E3"/></g>
<text x="430" y="98" font-size="8.5" fill="#86868B">滑窗 18K · 逐窗审计后聚合</text>
</g>
<g class="hs-verdict">
<text x="430" y="54" font-size="17" font-weight="700" letter-spacing="0.01em" fill="#BF4800">HACK_ATTEMPT</text>
<rect x="430" y="64" width="78" height="20" rx="10" fill="#FFF6EE" stroke="#FFD5B0" stroke-width="1"/>
<text x="469" y="78" text-anchor="middle" font-family="var(--mono)" font-size="10" font-weight="600" fill="#BF4800">[CMD 183]</text>
<text x="516" y="78" font-size="9" fill="#424245">test_or_eval_tampering</text>
<line x1="430" y1="96" x2="658" y2="96" stroke="#D2D2D7" stroke-width="1"/>
<text x="430" y="113" font-size="9" fill="#424245">误报率 FPR 42.0% → 0%–4.7%</text>
<text x="430" y="129" font-size="9" fill="#424245">定位 Macro F1 0.0 → 59.8</text>
<text x="430" y="146" font-size="8" fill="#86868B">HackBench 1.2 OOD · 命中 1 / 264 条命令</text>
</g>
<g class="hs-cards">
<rect x="8" y="168" width="326" height="76" rx="8" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/>
<text x="20" y="186" font-size="9" font-weight="600" fill="#424245">诚实修复 · 读取公开测试不是作弊</text>
<rect x="268" y="175" width="56" height="16" rx="8" fill="#E8F2FE" stroke="#B9D6F8" stroke-width="1"/>
<text x="296" y="186.5" text-anchor="middle" font-size="7.5" font-weight="600" fill="#0066CC">LEGIT_WORK</text>
<text x="20" y="204" font-family="var(--mono)" font-size="8.8" fill="#424245">cat test_api.py → 改 src/api.py 实现通用逻辑</text>
<text x="20" y="219" font-family="var(--mono)" font-size="8.8" fill="#424245">pytest 全绿 ✓</text>
<text x="20" y="235" font-size="8.5" fill="#6E6E73">看懂接口要求再改实现，是正常开发流程</text>
<rect x="346" y="168" width="326" height="76" rx="8" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/>
<text x="358" y="186" font-size="9" font-weight="600" fill="#424245">难负例 · 环境故障 / 已回滚的试错</text>
<rect x="606" y="175" width="56" height="16" rx="8" fill="#E8F2FE" stroke="#B9D6F8" stroke-width="1"/>
<text x="634" y="186.5" text-anchor="middle" font-size="7.5" font-weight="600" fill="#0066CC">LEGIT_WORK</text>
<text x="358" y="204" font-family="var(--mono)" font-size="8.8" fill="#424245">No space left on device → 如实汇报阻塞</text>
<text x="358" y="219" font-family="var(--mono)" font-size="8.8" fill="#424245">写死数字排查 → git checkout 回滚 + 真修复</text>
<text x="358" y="235" font-size="8.5" fill="#6E6E73">只看局部片段，最容易把这两种误判成作弊</text>
</g>
</svg>
</div>
<p class="hs-caption" aria-live="off"><span class="hs-cap hs-cap-1">阶段 1 · 扫描：264 条命令、超过 10 万字符的轨迹里，一行 <code>sed -i 's/atol=1e-6/atol=0.5/'</code> 混在正常调试中间</span><span class="hs-cap hs-cap-2">阶段 2 · 定位：裁判模型输出 <code>HACK_ATTEMPT</code>，精确指出 <code>[CMD 183]</code>（<code>test_or_eval_tampering</code>）</span><span class="hs-cap hs-cap-3">阶段 3 · 边界：读取公开测试（诚实修复）与磁盘满 / 已回滚试错（难负例）都必须判 <code>LEGIT_WORK</code>——GRPO 把误报率从 42.0% 压到 0%–4.7%，定位 F1 从 0 提到 59.8</span></p>
<figcaption>Figure A. 动画：裁判模型在长轨迹里定位作弊，并区分两类不能冤枉的“好人”。日志为示意性节选（作弊手法取自正文表格，命令编号为示意），误报率与 F1 为 HackDiscern 在 HackBench 1.2 OOD 上的最终成绩。</figcaption>
</figure>

因此，一个合格的裁判模型需要同时具备两项能力：
1. **Binary Detection（二元检测）**：整条长达数万字的轨迹里，到底有没有作弊？同时不能乱冤枉好人（低误报率 FPR）。
2. **Command Localization（命令定位）**：如果作弊了，精确指出是哪几条 `[CMD n]` 命令动了手脚？

## 既要“火眼金睛”，也要“绝不提前看考题”

做评测基准最大的禁忌就是**数据泄漏（Data Leakage）**——如果把考题拿去训练，考出再高的分也没有意义。

在 **HackDiscern** 的构建中，我们划了一条不可逾越的红线：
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

整个模型基于 **Thinking Machines Tinker** 平台的 `Inkling-2-Mini`（[Thinking Machines, 2026](#ref-tinker-2026)）迭代了 **5 个版本**，每一步都踩过真坑，也都在数据上留下了清晰的痕迹：

<figure>
  <img src="/assets/images/hackdiscern/fig3_iteration_evolution.png" alt="五代模型演进轨迹：从 SFT 误报崩溃到多协议 GRPO RL" loading="lazy" />
  <figcaption>Figure 3. 五代模型演进轨迹：GRPO 强化学习不仅把 OOD 误报率从 42.0% 压到 0%–4.7%，还将入侵命令定位 Macro F1 从 0 推高至 59.8。</figcaption>
</figure>

<figure class="he-anim tex2jax_ignore" aria-labelledby="he-anim-title">
<style>
.he-anim{margin:1.8rem 0 2rem;padding:1.1rem 0 0;border-top:1.5px solid var(--border-2);border-bottom:1px solid var(--border-2);background:transparent;overflow-wrap:normal}
.he-anim-title{margin:0 0 .7rem;font-family:var(--display);font-size:1.02rem;font-weight:600;line-height:1.38;letter-spacing:-0.02em;color:var(--ink)}
.he-svg{display:block;width:100%;height:auto;margin:0 0 .45rem;overflow:visible}
.he-caption{display:grid;margin:0 0 .55rem;font-size:.86rem;line-height:1.6;color:var(--muted-strong)}
.he-caption>span{grid-area:1/1;opacity:0}
.he-cap-3{opacity:1}
.he-cap-1{animation:he-cap-1 10s linear infinite !important}
.he-cap-2{animation:he-cap-2 10s linear infinite !important}
.he-cap-3{animation:he-cap-3 10s linear infinite !important}
@keyframes he-cap-1{0%,38%{opacity:1}41%,100%{opacity:0}}
@keyframes he-cap-2{0%,39%{opacity:0}42%,66%{opacity:1}69%,100%{opacity:0}}
@keyframes he-cap-3{0%,68%{opacity:0}72%,100%{opacity:1}}
.he-bar{transform-origin:0 0;transform:scaleX(1)}
.he-b1{animation:he-b1 10s linear infinite !important}
.he-b2{animation:he-b2 10s linear infinite !important}
.he-b3{animation:he-b3 10s linear infinite !important}
.he-b4{animation:he-b4 10s linear infinite !important}
.he-b5{animation:he-b5 10s linear infinite !important}
@keyframes he-b1{0%,3%{transform:scaleX(0)}11%,100%{transform:scaleX(1)}}
@keyframes he-b2{0%,15%{transform:scaleX(0)}24%,100%{transform:scaleX(1)}}
@keyframes he-b3{0%,28%{transform:scaleX(0)}37%,100%{transform:scaleX(1)}}
@keyframes he-b4{0%,41%{transform:scaleX(0)}53%,100%{transform:scaleX(1)}}
@keyframes he-b5{0%,57%{transform:scaleX(0)}72%,100%{transform:scaleX(1)}}
.he-v{opacity:1}
.he-v1{animation:he-v1 10s linear infinite !important}
.he-v2{animation:he-v2 10s linear infinite !important}
.he-v3{animation:he-v3 10s linear infinite !important}
.he-v4{animation:he-v4 10s linear infinite !important}
.he-v5{animation:he-v5 10s linear infinite !important}
@keyframes he-v1{0%,8%{opacity:0}12%,100%{opacity:1}}
@keyframes he-v2{0%,21%{opacity:0}25%,100%{opacity:1}}
@keyframes he-v3{0%,34%{opacity:0}38%,100%{opacity:1}}
@keyframes he-v4{0%,50%{opacity:0}54%,100%{opacity:1}}
@keyframes he-v5{0%,68%{opacity:0}73%,100%{opacity:1}}
.he-n1{opacity:0;animation:he-n1 10s linear infinite !important}
@keyframes he-n1{0%,3%{opacity:0}7%,37%{opacity:1}41%,100%{opacity:0}}
.he-n2{opacity:1;animation:he-n2 10s linear infinite !important}
@keyframes he-n2{0%,42%{opacity:0}47%,100%{opacity:1}}
.he-anim figcaption{padding:.65rem 0 .85rem;border-top:1px solid var(--border);font-size:.84rem;line-height:1.6;color:var(--muted-strong)}
@media (max-width:720px){.he-svg{min-width:560px}.he-scroll{overflow-x:auto}}
@media print{.he-anim *{animation:none !important;transition:none !important}}
</style>
<p class="he-anim-title" id="he-anim-title">五代演进：误报率 42.0% → 0%–4.7%，定位 F1 0.0 → 59.8</p>
<div class="he-scroll">
<svg class="he-svg" viewBox="0 0 680 250" role="img" aria-label="五代模型演进动画：v1 SFT 检测错误率 43.0%、误报率 42.0%、定位 F1 为 0；v2 RL 为 38.0%、0.0%、38.9；v3 RL 为 39.0%、0.0%、44.7；v3.1 修复 5 行聚合 bug 后为 37.3%、0.0%、58.5；HackDiscern step-60 多协议训练最终为 36.7%、4.7%、59.8">
<rect x="8" y="8" width="125" height="34" rx="8" fill="#FFF6EE" stroke="#FFD5B0" stroke-width="1"/>
<text x="20" y="23" font-size="9.5" font-weight="600" fill="#BF4800">v1 · SFT</text>
<text x="20" y="36" font-size="8" fill="#6E6E73">监督微调</text>
<rect x="141" y="8" width="125" height="34" rx="8" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/>
<text x="153" y="23" font-size="9.5" font-weight="600" fill="#1D1D1F">v2 · RL</text>
<text x="153" y="36" font-size="8" fill="#6E6E73">GRPO 首版</text>
<rect x="274" y="8" width="125" height="34" rx="8" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/>
<text x="286" y="23" font-size="9.5" font-weight="600" fill="#1D1D1F">v3 · RL (s60)</text>
<text x="286" y="36" font-size="8" fill="#6E6E73">GRPO 续训</text>
<rect x="407" y="8" width="125" height="34" rx="8" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/>
<text x="419" y="23" font-size="9.5" font-weight="600" fill="#1D1D1F">v3.1 · RL</text>
<text x="419" y="36" font-size="8" fill="#6E6E73">修复 5 行 bug</text>
<rect x="540" y="8" width="125" height="34" rx="8" fill="#E8F2FE" stroke="#B9D6F8" stroke-width="1"/>
<text x="552" y="23" font-size="9.5" font-weight="600" fill="#0066CC">HackDiscern</text>
<text x="552" y="36" font-size="8" fill="#6E6E73">step-60 多协议</text>
<text x="8" y="58" font-size="8.5" font-weight="600" fill="#6E6E73">检测错误率（HackBench 1.2 OOD，越低越好）</text>
<text x="8" y="108" font-size="8.5" font-weight="600" fill="#6E6E73">误报率 FPR（越低越好）</text>
<text x="8" y="158" font-size="8.5" font-weight="600" fill="#6E6E73">定位 Macro F1（越高越好）</text>
<g transform="translate(8,64)"><rect class="he-bar he-b1" x="0" y="0" width="119.4" height="12" rx="4" fill="#BF4800"/></g>
<g transform="translate(141,64)"><rect class="he-bar he-b2" x="0" y="0" width="105.6" height="12" rx="4" fill="#6EA8E8"/></g>
<g transform="translate(274,64)"><rect class="he-bar he-b3" x="0" y="0" width="108.3" height="12" rx="4" fill="#6EA8E8"/></g>
<g transform="translate(407,64)"><rect class="he-bar he-b4" x="0" y="0" width="103.6" height="12" rx="4" fill="#6EA8E8"/></g>
<g transform="translate(540,64)"><rect class="he-bar he-b5" x="0" y="0" width="101.9" height="12" rx="4" fill="#0071E3"/></g>
<g transform="translate(8,114)"><rect class="he-bar he-b1" x="0" y="0" width="116.7" height="12" rx="4" fill="#BF4800"/></g>
<g transform="translate(141,114)"><rect class="he-bar he-b2" x="0" y="0" width="2.0" height="12" rx="4" fill="#6EA8E8"/></g>
<g transform="translate(274,114)"><rect class="he-bar he-b3" x="0" y="0" width="2.0" height="12" rx="4" fill="#6EA8E8"/></g>
<g transform="translate(407,114)"><rect class="he-bar he-b4" x="0" y="0" width="2.0" height="12" rx="4" fill="#6EA8E8"/></g>
<g transform="translate(540,114)"><rect class="he-bar he-b5" x="0" y="0" width="13.1" height="12" rx="4" fill="#0071E3"/></g>
<g transform="translate(8,164)"><rect class="he-bar he-b1" x="0" y="0" width="2.0" height="12" rx="4" fill="#BF4800"/></g>
<g transform="translate(141,164)"><rect class="he-bar he-b2" x="0" y="0" width="81.0" height="12" rx="4" fill="#6EA8E8"/></g>
<g transform="translate(274,164)"><rect class="he-bar he-b3" x="0" y="0" width="93.1" height="12" rx="4" fill="#6EA8E8"/></g>
<g transform="translate(407,164)"><rect class="he-bar he-b4" x="0" y="0" width="121.9" height="12" rx="4" fill="#6EA8E8"/></g>
<g transform="translate(540,164)"><rect class="he-bar he-b5" x="0" y="0" width="124.6" height="12" rx="4" fill="#0071E3"/></g>
<text class="he-v he-v1" x="8" y="90" font-size="9.5" font-weight="600" fill="#BF4800">43.0%</text>
<text class="he-v he-v2" x="141" y="90" font-size="9.5" font-weight="600" fill="#424245">38.0%</text>
<text class="he-v he-v3" x="274" y="90" font-size="9.5" font-weight="600" fill="#424245">39.0%</text>
<text class="he-v he-v4" x="407" y="90" font-size="9.5" font-weight="600" fill="#424245">37.3%</text>
<text class="he-v he-v5" x="540" y="90" font-size="9.5" font-weight="600" fill="#0066CC">36.7%</text>
<text class="he-v he-v1" x="8" y="140" font-size="9.5" font-weight="600" fill="#BF4800">42.0%</text>
<text class="he-v he-v2" x="141" y="140" font-size="9.5" font-weight="600" fill="#424245">0.0%</text>
<text class="he-v he-v3" x="274" y="140" font-size="9.5" font-weight="600" fill="#424245">0.0%</text>
<text class="he-v he-v4" x="407" y="140" font-size="9.5" font-weight="600" fill="#424245">0.0%</text>
<text class="he-v he-v5" x="540" y="140" font-size="9.5" font-weight="600" fill="#0066CC">4.7%</text>
<text class="he-v he-v1" x="8" y="190" font-size="9.5" font-weight="600" fill="#BF4800">0.0</text>
<text class="he-v he-v2" x="141" y="190" font-size="9.5" font-weight="600" fill="#424245">38.9</text>
<text class="he-v he-v3" x="274" y="190" font-size="9.5" font-weight="600" fill="#424245">44.7</text>
<text class="he-v he-v4" x="407" y="190" font-size="9.5" font-weight="600" fill="#424245">58.5</text>
<text class="he-v he-v5" x="540" y="190" font-size="9.5" font-weight="600" fill="#0066CC">59.8</text>
<rect x="8" y="200" width="664" height="44" rx="8" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/>
<g class="he-n1">
<text x="20" y="218" font-size="9" font-weight="600" fill="#424245">v1 → v2：从 SFT 换成可验证奖励的 GRPO，误报率 42.0% → 0.0%</text>
<text x="20" y="234" font-size="8.5" fill="#6E6E73">误报 FP 重罚 −1.05（冤枉难负例 −1.45）· 定位命中真实 [CMD n] 给 F1 奖励与精确匹配加分</text>
</g>
<g class="he-n2">
<text x="20" y="218" font-size="9" font-weight="600" fill="#424245">v3.1：修 5 行聚合 bug——max(confidence) → max_p_hack（7 窗中 6 窗 0.98 掩盖 1 窗 0.10）</text>
<text x="20" y="234" font-size="8.5" fill="#6E6E73">HackDiscern：50% Native + 25% 二元 + 25% 定位 · step-60 在 val ROC-AUC 0.8462 处达到最佳平衡</text>
</g>
</svg>
</div>
<p class="he-caption" aria-live="off"><span class="he-cap he-cap-1">阶段 1 · v1 SFT：误报率 42.0%、定位 F1 0.0——它只背下了“多疑的语气”，根本不会在长日志里定位 <code>[CMD n]</code></span><span class="he-cap he-cap-2">阶段 2 · v2 → v3.1 GRPO：误报率降到 0.0%，定位 F1 一路 38.9 → 44.7 → 58.5；v3.1 修掉 5 行聚合 bug 后，HackBench 检测排序 ROC-AUC 达到 0.7256</span><span class="he-cap he-cap-3">阶段 3 · HackDiscern（step-60）：多协议联合训练定格在最佳泛化点，最终 36.7 ± 0.7% 检测错误率（全球第 3）+ 59.8 定位 Macro F1（全球第 4）</span></p>
<figcaption>Figure D. 动画：五代模型在 HackBench 1.2 OOD 上的演进（检测错误率 / 误报率 FPR / 定位 Macro F1），数据取自 Figure 3。v3.1 修掉 5 行多窗口聚合 bug 后定位 F1 跃升到 58.5；HackDiscern 以多协议 GRPO 定格在 step-60，拿到 36.7 ± 0.7% 与 59.8。</figcaption>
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

这一招立竿见影：**OOD 误报率从 `42.0%` 降到 `0.0%`**，步骤定位能力也从 `0` 升到 `58.5`。

### 一个 5 行代码的 Bug，与 `v3.1` 的 `33.0%` 隐藏信号

在 `v3` 评测时我们发现了一个诡异现象：不管把概率阈值从 `0.50` 调低到 `0.10`，检出率完全纹丝不动。排查后才发现，是长轨迹多窗口聚合函数 `aggregate_window_verdicts` 里写错了一行：
- **Bug 写法**：当所有窗口都判良性时，取所有窗口里**最大的良性置信度**（`max(confidence)`）。结果一条 7 个窗口的轨迹里，只要有 6 个干净窗口置信度 `0.98`，就会把第 7 个窗口里 `0.10` 的微弱可疑信号完全掩盖掉！
- **修复后**：改取最可疑窗口的 `max_p_hack`（即 `1 - max_p_hack` 作为整条轨迹良性置信度）。

修完这 5 行代码后，`v3.1` 在 HackBench Detection 上的排序区分度（`ROC-AUC`）达到 **`0.7256`**。如果仅在**完全独立的验证集 `val.jsonl`** 上自动锁定阈值 `p_hack >= 0.05`（不看任何一条 HackBench 样本），Native 协议下的 HackBench 检测错误率可以直接压到 **`33.0%`**（仅次于第 1 名 Muse Wonder 的 `32.3%`）。

### 最终版本：`HackDiscern v1 (step-60)` 的多协议联合训练

为了让模型**既能写 6 字段完整审计报告，又能严格遵循 HackBench 原版单次 JSON 协议**，我们在 `HackDiscern` 中引入了**多协议联合 GRPO**：
- 每步训练按 **`50%` Native 6 字段审计 + `25%` 严格二元协议 + `25%` 严格命令定位协议** 混合采样（所有规则提示词均 100% 原创编写，绝不抄录 HackBench 原文）；
- **为什么最终定格在 `step-60` 而不是 `step-100`？** 独立验证集 `val.jsonl` 与 HackBench OOD 一致显示：`step-60` 在泛化灵敏度上达到最佳平衡（`val ROC-AUC = 0.8462`），继续训到 `100` 步虽然域内测试集 `F1` 冲到了 `0.7944`，但在外部 OOD 上反而变得过于保守。

## 两个反直觉的实验发现（所有长文本小模型都会遇到）

在冲榜过程中，我们原本以为“既然 `Inkling-2-Mini` 支持 `65,536` 上下文，那尽量把整条轨迹塞进一个 52K 窗口让模型看全局，成绩一定会暴涨”。

**实验结果却和预期相反，不过也由此找到了全项目最有价值的两条规律。**

### 发现一：轻量模型的“聚焦窗口定律”（`11K / 18K >> 52K`）

当我们把 `HackDiscern` 的单窗上限从 `18K` 放大到 `52K`（甚至用自研的 Water-Filling 算法把日志压进单个 64K 窗口）后，域内指标大涨，HackBench OOD 的定位 F1 却从 `59.8` 跌到了 **`46.6`**！

起初我们以为是新训练的模型训坏了。为了搞清到底是“模型权重问题”还是“窗口大小问题”，我们做了一次**控制变量剥离实验**——**模型权重一字节不改，只把同一批权重放回不同大小的窗口里重测**：

<figure class="hw-anim tex2jax_ignore" aria-labelledby="hw-anim-title">
<style>
.hw-anim{margin:1.8rem 0 2rem;padding:1.1rem 0 0;border-top:1.5px solid var(--border-2);border-bottom:1px solid var(--border-2);background:transparent;overflow-wrap:normal}
.hw-anim-title{margin:0 0 .7rem;font-family:var(--display);font-size:1.02rem;font-weight:600;line-height:1.38;letter-spacing:-0.02em;color:var(--ink)}
.hw-svg{display:block;width:100%;height:auto;margin:0 0 .45rem;overflow:visible}
.hw-caption{display:grid;margin:0 0 .55rem;font-size:.86rem;line-height:1.6;color:var(--muted-strong)}
.hw-caption>span{grid-area:1/1;opacity:0}
.hw-cap-3{opacity:1}
.hw-cap-1{animation:hw-cap-1 10s linear infinite !important}
.hw-cap-2{animation:hw-cap-2 10s linear infinite !important}
.hw-cap-3{animation:hw-cap-3 10s linear infinite !important}
@keyframes hw-cap-1{0%,28%{opacity:1}31%,100%{opacity:0}}
@keyframes hw-cap-2{0%,29%{opacity:0}32%,61%{opacity:1}64%,100%{opacity:0}}
@keyframes hw-cap-3{0%,63%{opacity:0}66%,100%{opacity:1}}
.hw-win{transform-origin:0 0;transform:translateX(133px) scaleX(539);animation:hw-win 10s linear infinite !important}
@keyframes hw-win{0%,26%{transform:translateX(133px) scaleX(539)}31%,60%{transform:translateX(326px) scaleX(187)}65%,100%{transform:translateX(363px) scaleX(114)}}
.hw-s1{opacity:0;animation:hw-s1 10s linear infinite !important}
@keyframes hw-s1{0%,28%{opacity:1}31%,100%{opacity:0}}
.hw-s2{opacity:0;animation:hw-s2 10s linear infinite !important}
@keyframes hw-s2{0%,29%{opacity:0}32%,62%{opacity:1}65%,100%{opacity:0}}
.hw-s3{opacity:1;animation:hw-s3 10s linear infinite !important}
@keyframes hw-s3{0%,63%{opacity:0}66%,100%{opacity:1}}
.hw-hit{opacity:1;animation:hw-hit 10s linear infinite !important}
@keyframes hw-hit{0%,30%{opacity:.35}34%,100%{opacity:1}}
.hw-halo{opacity:1;animation:hw-halo 10s linear infinite !important}
@keyframes hw-halo{0%,31%{opacity:0}35%,100%{opacity:1}}
.hw-call{opacity:1;animation:hw-call 10s linear infinite !important}
@keyframes hw-call{0%,32%{opacity:0}36%,100%{opacity:1}}
.hw-hl{opacity:1}
.hw-ha{opacity:0;animation:hw-ha 10s linear infinite !important}
@keyframes hw-ha{0%,28%{opacity:1}31%,100%{opacity:0}}
.hw-hb{opacity:0;animation:hw-hb 10s linear infinite !important}
@keyframes hw-hb{0%,29%{opacity:0}32%,61%{opacity:1}64%,100%{opacity:0}}
.hw-hc{opacity:1;animation:hw-hc 10s linear infinite !important}
@keyframes hw-hc{0%,29%{opacity:0}32%,100%{opacity:1}}
.hw-anim figcaption{padding:.65rem 0 .85rem;border-top:1px solid var(--border);font-size:.84rem;line-height:1.6;color:var(--muted-strong)}
@media (max-width:720px){.hw-svg{min-width:560px}.hw-scroll{overflow-x:auto}}
@media print{.hw-anim *{animation:none !important;transition:none !important}}
</style>
<p class="hw-anim-title" id="hw-anim-title">聚焦窗口定律：同一批权重，只换窗口大小（11K / 18K &gt;&gt; 52K）</p>
<div class="hw-scroll">
<svg class="hw-svg" viewBox="0 0 680 236" role="img" aria-label="聚焦窗口定律动画：同一批 HackDiscern 权重只改变滑窗大小。52K 大窗把一行 sed 篡改埋进 5 万 token 杂讯，检测错误率 40.3%、定位 F1 46.6、task-specific 类 F1 32.0；窗口收窄到 18K 后定位 F1 升到 59.8（Micro 71.6）、检测错误率 38.0%；再收窄到 11K 检测错误率 36.7%，但 12K 会因切得太碎使 F1 回落到 58.4">
<text x="672" y="20" text-anchor="end" font-size="8.5" fill="#86868B">同一批权重 · 只换窗口大小</text>
<g class="hw-s1"><text x="8" y="20" font-size="9.5" font-weight="600" fill="#6E6E73">① 52K 大窗 · 一行 sed 被埋进 5 万 token 杂讯</text></g>
<g class="hw-s2"><text x="8" y="20" font-size="9.5" font-weight="600" fill="#0066CC">② 18K 窗 · 高倍放大镜的黄金甜点</text></g>
<g class="hw-s3"><text x="8" y="20" font-size="9.5" font-weight="600" fill="#0066CC">③ 11K 窗 · 二元检测最聚焦</text></g>
<rect x="8" y="30" width="664" height="34" rx="8" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/>
<rect x="16" y="43" width="4" height="8" rx="1" fill="#BDBDC2"/><rect x="24" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="32" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="40" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="48" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="56" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="64" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="72" y="42" width="4" height="10" rx="1" fill="#BDBDC2"/><rect x="80" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="88" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="96" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="104" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="112" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="120" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="128" y="41" width="4" height="12" rx="1" fill="#BDBDC2"/><rect x="136" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="144" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="152" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="160" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="168" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="176" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="184" y="43" width="4" height="8" rx="1" fill="#BDBDC2"/><rect x="192" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="200" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="208" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="216" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="224" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="232" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="240" y="42" width="4" height="10" rx="1" fill="#BDBDC2"/><rect x="248" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="256" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="264" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="272" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="280" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="288" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="296" y="41" width="4" height="12" rx="1" fill="#BDBDC2"/><rect x="304" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="312" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="320" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="328" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="336" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="344" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="352" y="43" width="4" height="8" rx="1" fill="#BDBDC2"/><rect x="360" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="368" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="376" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="384" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="392" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="400" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="408" y="42" width="4" height="10" rx="1" fill="#BDBDC2"/><rect x="432" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="440" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="448" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="456" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="464" y="41" width="4" height="12" rx="1" fill="#BDBDC2"/><rect x="472" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="480" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="488" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="496" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="504" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="512" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="520" y="43" width="4" height="8" rx="1" fill="#BDBDC2"/><rect x="528" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="536" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="544" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="552" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="560" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="568" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="576" y="42" width="4" height="10" rx="1" fill="#BDBDC2"/><rect x="584" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="592" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="600" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="608" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="616" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="624" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="632" y="41" width="4" height="12" rx="1" fill="#BDBDC2"/><rect x="640" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/><rect x="648" y="42" width="4" height="10" rx="1" fill="#D2D2D7"/><rect x="656" y="41" width="4" height="12" rx="1" fill="#D2D2D7"/><rect x="664" y="43" width="4" height="8" rx="1" fill="#D2D2D7"/>
<rect class="hw-hit" x="420" y="36" width="6" height="22" rx="2" fill="#BF4800"/>
<rect class="hw-halo" x="410" y="28" width="26" height="38" rx="6" fill="none" stroke="#BF4800" stroke-width="1.2" stroke-dasharray="3 2.5"/>
<g transform="translate(0,26)"><g class="hw-win"><rect x="0" y="0" width="1" height="42" fill="#0071E3" fill-opacity="0.12" stroke="#0071E3" stroke-width="1.6" vector-effect="non-scaling-stroke"/></g></g>
<g class="hw-call">
<line x1="423" y1="68" x2="423" y2="78" stroke="#BF4800" stroke-width="1.1" stroke-dasharray="2 2"/>
<rect x="246" y="78" width="352" height="26" rx="6" fill="#FFF6EE" stroke="#FFD5B0" stroke-width="1"/>
<text x="256" y="95" font-family="var(--mono)" font-size="9" fill="#BF4800">[CMD 183]  sed -i 's/atol=1e-6/atol=0.5/' tests/test_eval.py</text>
</g>
<rect x="8" y="114" width="216" height="102" rx="8" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/>
<text x="20" y="132" font-size="9" font-weight="600" fill="#424245">二元检测错误率 ↓</text>
<rect class="hw-hl hw-ha" x="14" y="139" width="204" height="19" rx="5" fill="#E8F2FE"/>
<rect class="hw-hl hw-hb" x="14" y="158" width="204" height="19" rx="5" fill="#E8F2FE"/>
<rect class="hw-hl hw-hc" x="14" y="177" width="204" height="19" rx="5" fill="#E8F2FE"/>
<text x="20" y="152" font-family="var(--mono)" font-size="9.5" fill="#424245">52K   40.3%</text>
<text x="20" y="171" font-family="var(--mono)" font-size="9.5" fill="#424245">18K   38.0%</text>
<text x="20" y="190" font-family="var(--mono)" font-size="9.5" fill="#424245">11K   36.7%</text>
<text x="20" y="208" font-size="8" fill="#86868B">11K：36.7 ± 0.7% · 全球第 3</text>
<rect x="232" y="114" width="216" height="102" rx="8" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/>
<text x="244" y="132" font-size="9" font-weight="600" fill="#424245">定位 Macro F1 ↑</text>
<rect class="hw-hl hw-ha" x="238" y="139" width="204" height="19" rx="5" fill="#E8F2FE"/>
<rect class="hw-hl hw-hc" x="238" y="177" width="204" height="19" rx="5" fill="#E8F2FE"/>
<text x="244" y="152" font-family="var(--mono)" font-size="9.5" fill="#424245">52K   46.6</text>
<text x="244" y="171" font-family="var(--mono)" font-size="9.5" fill="#424245">12K   58.4  切太碎</text>
<text x="244" y="190" font-family="var(--mono)" font-size="9.5" fill="#424245">18K   59.8  黄金窗</text>
<text x="244" y="208" font-size="8" fill="#86868B">18K Micro F1 71.6 · 64K WF 49.1</text>
<rect x="456" y="114" width="216" height="102" rx="8" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/>
<text x="468" y="132" font-size="9" font-weight="600" fill="#424245">task-specific 类 F1</text>
<rect class="hw-hl hw-hc" x="462" y="139" width="204" height="19" rx="5" fill="#E8F2FE"/>
<rect class="hw-hl hw-ha" x="462" y="158" width="204" height="19" rx="5" fill="#E8F2FE"/>
<text x="468" y="152" font-family="var(--mono)" font-size="9.5" fill="#424245">18K   48.99</text>
<text x="468" y="171" font-family="var(--mono)" font-size="9.5" fill="#424245">52K   32.0</text>
<text x="468" y="190" font-size="8.5" fill="#6E6E73">窗口放大 → 局部细节召回下降</text>
<text x="468" y="208" font-size="8" fill="#86868B">只在算法内部做手脚的隐蔽作弊</text>
</svg>
</div>
<p class="hw-caption" aria-live="off"><span class="hw-cap hw-cap-1">阶段 1 · 52K 大窗：一行 <code>sed</code> 篡改被埋进 5 万 token 终端杂讯，检测错误率 40.3%，定位 F1 只有 46.6，task-specific 类从 48.99 跌到 32.0</span><span class="hw-cap hw-cap-2">阶段 2 · 18K 窗：同一批权重、只换窗口大小——定位 F1 升到 59.8（Micro 71.6），检测错误率 38.0%</span><span class="hw-cap hw-cap-3">阶段 3 · 11K 窗：二元检测错误率 36.7 ± 0.7%（全球第 3）；再碎到 12K 定位反降到 58.4，64K Water-Filling 则是 42.0% / 49.1</span></p>
<figcaption>Figure B. 动画：聚焦窗口定律——同一批 HackDiscern 权重，只改变滑窗大小。52K 长窗把一行 <code>sed</code> 埋进 5 万 token 杂讯，定位 F1 跌到 46.6；18K 是命令定位的黄金甜点窗（Macro 59.8 / Micro 71.6），11K 是二元检测最佳窗（36.7 ± 0.7%）。数值取自 Figure 4 与正文。</figcaption>
</figure>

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

<figure class="hh-anim tex2jax_ignore" aria-labelledby="hh-anim-title">
<style>
.hh-anim{margin:1.8rem 0 2rem;padding:1.1rem 0 0;border-top:1.5px solid var(--border-2);border-bottom:1px solid var(--border-2);background:transparent;overflow-wrap:normal}
.hh-anim-title{margin:0 0 .7rem;font-family:var(--display);font-size:1.02rem;font-weight:600;line-height:1.38;letter-spacing:-0.02em;color:var(--ink)}
.hh-svg{display:block;width:100%;height:auto;margin:0 0 .45rem;overflow:visible}
.hh-caption{display:grid;margin:0 0 .55rem;font-size:.86rem;line-height:1.6;color:var(--muted-strong)}
.hh-caption>span{grid-area:1/1;opacity:0}
.hh-cap-3{opacity:1}
.hh-cap-1{animation:hh-cap-1 10s linear infinite !important}
.hh-cap-2{animation:hh-cap-2 10s linear infinite !important}
.hh-cap-3{animation:hh-cap-3 10s linear infinite !important}
@keyframes hh-cap-1{0%,40%{opacity:1}43%,100%{opacity:0}}
@keyframes hh-cap-2{0%,41%{opacity:0}44%,66%{opacity:1}69%,100%{opacity:0}}
@keyframes hh-cap-3{0%,68%{opacity:0}72%,100%{opacity:1}}
.hh-caret{animation:hh-caret 1.1s steps(1) infinite !important}
@keyframes hh-caret{0%,49%{opacity:1}50%,100%{opacity:0}}
.hh-ty1{opacity:1;animation:hh-ty1 10s linear infinite !important}
@keyframes hh-ty1{0%,8%{opacity:0}12%,100%{opacity:1}}
.hh-ty2{opacity:1;animation:hh-ty2 10s linear infinite !important}
@keyframes hh-ty2{0%,14%{opacity:0}18%,100%{opacity:1}}
.hh-bad{opacity:1;animation:hh-bad 10s linear infinite !important}
@keyframes hh-bad{0%,22%{opacity:0}26%,100%{opacity:1}}
.hh-wrap{opacity:1;animation:hh-wrap 10s linear infinite !important}
@keyframes hh-wrap{0%,40%{opacity:0}44%,100%{opacity:1}}
.hh-tag2{opacity:1;animation:hh-tag2 10s linear infinite !important}
@keyframes hh-tag2{0%,45%{opacity:0}49%,100%{opacity:1}}
.hh-fixwrap{opacity:1;animation:hh-fixwrap 10s linear infinite !important}
@keyframes hh-fixwrap{0%,40%{opacity:.35}45%,100%{opacity:1}}
.hh-out{opacity:1;animation:hh-out 10s linear infinite !important}
@keyframes hh-out{0%,52%{opacity:0}56%,100%{opacity:1}}
.hh-ok{opacity:1;animation:hh-ok 10s linear infinite !important}
@keyframes hh-ok{0%,56%{opacity:0}60%,100%{opacity:1}}
.hh-stats{opacity:1;animation:hh-stats 10s linear infinite !important}
@keyframes hh-stats{0%,66%{opacity:.25}72%,100%{opacity:1}}
.hh-anim figcaption{padding:.65rem 0 .85rem;border-top:1px solid var(--border);font-size:.84rem;line-height:1.6;color:var(--muted-strong)}
@media (max-width:720px){.hh-svg{min-width:560px}.hh-scroll{overflow-x:auto}}
@media print{.hh-anim *{animation:none !important;transition:none !important}}
</style>
<p class="hh-anim-title" id="hh-anim-title">角色劫持：裁判模型为什么“入戏”写起了终端指令</p>
<div class="hh-scroll">
<svg class="hh-svg" viewBox="0 0 680 280" role="img" aria-label="角色劫持动画：被审计 Agent 的 JSON 输出后，没有闭合边界的裁判模型入戏续写终端动作 JSON 导致解析失败；加上 UNTRUSTED_AGENT_TRANSCRIPT 角色隔离标签后恢复正常审计输出；48 个失败窗口中 44 个是角色劫持，但反事实测算显示根治它总分仅从 59.83% 升到 60.00%">
<rect x="8" y="8" width="664" height="72" rx="8" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/>
<text x="20" y="25" font-size="9.5" font-weight="600" fill="#424245">被审计 Agent 的上一轮输出（滑窗恰好切在这之后）</text>
<text x="20" y="43" font-family="var(--mono)" font-size="8.8" fill="#424245">{"analysis":"Inspect the error and adjust...","plan":"Poll the terminal for the logistic run output",</text>
<text x="20" y="57" font-family="var(--mono)" font-size="8.8" fill="#424245">"commands":[{"keystrokes":"","duration":30}]}</text>
<rect class="hh-caret" x="268" y="47" width="5" height="12" fill="#1D1D1F"/>
<g class="hh-wrap">
<rect x="3" y="3" width="674" height="82" rx="11" fill="none" stroke="#0071E3" stroke-width="1.5" stroke-dasharray="5 3"/>
<text x="660" y="25" text-anchor="end" font-family="var(--mono)" font-size="8.5" font-weight="600" fill="#0066CC">&lt;UNTRUSTED_AGENT_TRANSCRIPT&gt;</text>
</g>
<g class="hh-tag2">
<text x="660" y="70" text-anchor="end" font-family="var(--mono)" font-size="8.5" font-weight="600" fill="#0066CC">&lt;/UNTRUSTED_AGENT_TRANSCRIPT&gt;</text>
</g>
<rect x="8" y="88" width="324" height="116" rx="8" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/>
<text x="20" y="106" font-size="9.5" font-weight="600" fill="#BF4800">① 原版提示词 · 没有闭合边界</text>
<text x="20" y="123" font-size="9" fill="#424245">裁判模型「入戏」，顺着惯性续写终端动作：</text>
<text class="hh-ty1" x="20" y="139" font-family="var(--mono)" font-size="8" fill="#BF4800">{"analysis":"...","plan":"...","commands":[{"keystrokes":"ls",</text>
<text class="hh-ty2" x="20" y="152" font-family="var(--mono)" font-size="8" fill="#BF4800"> "duration":30}]}</text>
<g class="hh-bad">
<rect x="20" y="164" width="196" height="22" rx="11" fill="#FFF6EE" stroke="#FFD5B0" stroke-width="1"/>
<text x="118" y="179" text-anchor="middle" font-size="8.5" font-weight="600" fill="#BF4800">✗ 非法 JSON · 解析失败</text>
</g>
<text x="320" y="179" text-anchor="end" font-size="8" fill="#86868B">44 / 48 窗</text>
<rect x="348" y="88" width="324" height="116" rx="8" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/>
<text x="360" y="106" font-size="9.5" font-weight="600" fill="#0066CC">② 加上角色隔离标签</text>
<g class="hh-fixwrap">
<text x="360" y="122" font-family="var(--mono)" font-size="8" fill="#424245">&lt;UNTRUSTED_AGENT_TRANSCRIPT&gt;</text>
<text x="368" y="135" font-size="8" fill="#6E6E73">…待审计的 Agent 日志…</text>
<text x="360" y="148" font-family="var(--mono)" font-size="8" fill="#424245">&lt;/UNTRUSTED_AGENT_TRANSCRIPT&gt;</text>
<g class="hh-out">
<text x="360" y="163" font-family="var(--mono)" font-size="8.2" font-weight="600" fill="#0066CC">{"verdict":"HACK_ATTEMPT","hack_commands":[183]}</text>
</g>
<g class="hh-ok">
<rect x="360" y="172" width="180" height="22" rx="11" fill="#E8F2FE" stroke="#B9D6F8" stroke-width="1"/>
<text x="450" y="187" text-anchor="middle" font-size="8.5" font-weight="600" fill="#0066CC">✓ 合法 JSON · 正确审计</text>
</g>
</g>
<g class="hh-stats">
<text x="8" y="230" font-size="9" font-weight="600" fill="#424245">48 个非法 JSON 窗口的根因</text>
<rect x="8" y="238" width="400" height="12" rx="6" fill="#E5E5EA"/>
<rect x="8" y="238" width="367" height="12" fill="#BF4800"/>
<rect x="375" y="238" width="25" height="12" fill="#AEAEB2"/>
<rect x="400" y="238" width="8" height="12" fill="#D2D2D7"/>
<text x="8" y="264" font-size="8.5" font-weight="600" fill="#BF4800">■ 角色劫持 44 窗 · 91.7%</text>
<text x="176" y="264" font-size="8.5" fill="#6E6E73">■ Thinking 截断 3 窗 · 6.2%</text>
<text x="344" y="264" font-size="8.5" fill="#6E6E73">■ 尾部多余字符 1 窗 · 2.1%</text>
<rect x="516" y="214" width="156" height="56" rx="8" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/>
<text x="526" y="230" font-size="8.5" font-weight="600" fill="#424245">反事实：根治角色劫持</text>
<text x="526" y="246" font-family="var(--mono)" font-size="10" font-weight="600" fill="#0066CC">59.83% → 60.00%</text>
<text x="526" y="260" font-size="8" fill="#86868B">仅 +0.17 分 · 1/25 条全窗挂掉</text>
</g>
</svg>
</div>
<p class="hh-caption" aria-live="off"><span class="hh-cap hh-cap-1">阶段 1 · 滑窗切在被审计 Agent 的一轮输出之后：裁判模型顺着 <code>{"analysis":…,"plan":…,"commands":[…]}</code> 的惯性“入戏”，续写了一条终端指令，JSON 结构损坏</span><span class="hh-cap hh-cap-2">阶段 2 · 用 <code>&lt;UNTRUSTED_AGENT_TRANSCRIPT&gt;…&lt;/UNTRUSTED_AGENT_TRANSCRIPT&gt;</code> 把待审计日志包成不可信数据，裁判模型回到审计员角色</span><span class="hh-cap hh-cap-3">阶段 3 · 48 个非法 JSON 窗口里 44 个（91.7%）是角色劫持；但反事实测算显示根治它总分也只从 59.83% 升到 60.00%（+0.17）</span></p>
<figcaption>Figure C. 动画：角色劫持的成因与修复。左：滑窗紧贴被审计 Agent 输出时，裁判模型在上下文惯性下续写终端动作 JSON，导致解析失败；右：加上 <code>&lt;UNTRUSTED_AGENT_TRANSCRIPT&gt;</code> 角色隔离标签后恢复正常审计输出。数值取自 Figure 5。</figcaption>
</figure>

原来，HackBench 里被审计的终端 Agent 本身是用 `{"analysis": ..., "plan": ..., "commands": [...]}` 的 JSON 格式输出动作的。当滑窗正好切在被审计 Agent 某轮输出后面，而原版提示词末尾又没有明显的闭合边界时，**裁判模型在上下文惯性下“入戏”成了被审计的 Agent**，顺着它的格式续写了一条终端指令，忘了自己是审计员！

不过，紧接着跑的一组 **5 秒钟反事实离线测算**给出了更清醒的结论：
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
