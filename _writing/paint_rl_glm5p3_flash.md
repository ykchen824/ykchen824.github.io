---
title: 零卡复现 Paint-RL：用 Fireworks 免费微调 GLM 5.3 Flash 学画水彩
date: 2026-12-25
math: true
summary: 仅用 Colab CPU 与 Fireworks 免费 Serverless 微调服务，对 GLM 5.3 Flash 跑通 30 步自验证 GRPO 强化学习（总费用仅 0.17 美元：Input 0.09 + Output 0.08）；Serverless Checkpoint Sampling 评测显示 Held-out 综合分从 0.1938 升至 0.2963（Step 20）/ 0.2691（Step 30），编译通过率从 33.3% 翻倍至 60.0%，全程顶分同分率 0.00，并复盘四个实测发现与工程暗坑。
keywords:
  - Paint-RL
  - LLM-as-a-Verifier
  - Self-Verification
  - GRPO
  - GLM-5.3-Flash
  - Fireworks AI
  - Serverless Checkpoint Sampling
  - Open-Ended RL
---

> **一句话总结**：我们没有租用任何一块本地或云端 GPU，只靠 **Google Colab CPU** 驱动无头浏览器渲染，结合 **Fireworks AI 免费 Serverless 微调服务**（`training_tier="free"`），对多模态推理模型 **GLM 5.3 Flash** 复现了 OpenVerify 的 [**Paint-RL**](https://open-verify.com/open-ended-rl/)（**GRPO + 细粒度自我验证**）。在短短 **30 步** 训练后，通过 **Serverless Checkpoint Sampling** 对 7 个阶段性 Checkpoint 进行 Held-out 评测：模型生成 `p5.brush` 水彩画代码的**编译通过率从 `33.3%` 升至 `60.0%`**，**Held-out 综合得分从 `0.1938` 跃升至 `0.2963`（Step 20，+52.9%）并在 Step 30 稳定在 `0.2691`（+38.9%）**，训练全程组内顶分同分率保持 **`0.00`**，且**整个实验（30 步训练 + 7 个 Checkpoint 评测）的 Fireworks 总账单仅 `$0.17`**（`Input (uncached)` `$0.09` + `Output` `$0.08`）。更有趣的是，这次零卡实验还挖出了四个对开放式强化学习很实用的现象——包括“代码瘦身”捷径、托管视觉 API 的 `top_logprobs` 静默降级、浏览器渲染超时的根因，以及 Fireworks 免费层的并发清理暗坑。

<figure>
  <img src="/assets/images/paint_rl_glm5p3/fig1_hero_gallery.png" alt="微调后的 GLM 5.3 Flash 通过纯 JavaScript 生成的 9 幅 p5.brush 水彩画精选" loading="lazy" />
  <figcaption>Figure 1. GLM 5.3 Flash（<code>accounts/fireworks/models/glm-5p3-flash</code>）生成并经无头 Chromium 渲染的 9 幅精选 <code>p5.brush</code> 水彩画（按独立评审分数排序，最高 0.89）：珊瑚桃、青绿百合、橄榄绿邮箱、紫罗兰风车、品红雏菊、蓝紫葡萄、棕褐郁金香、炭灰向日葵与祖母绿石榴。</figcaption>
</figure>

## 开放式任务为什么难用强化学习？从 Paint-RL 说起

过去一年，RLVR（带可验证奖励的强化学习）在数学证明和单元测试里大放异彩——只要代码能跑通 `pytest`、答案能对齐标准值，模型就能拿到干净、客观的 `0/1` 奖励。

但现实世界里大量有价值的任务没有标准答案。比如让模型**写一段 JavaScript 代码（`p5.brush`）来画一幅水彩画**：
- 怎么才算“像一朵珊瑚色郁金香”？
- 怎么才算“水彩晕染自然、留白舒服”？

常规做法是请一个 **LLM-as-a-Judge**（大模型裁判）给每张画打 1–10 的离散分（如 `A`–`J`）。问题很快就会出现：在组内相对优化（GRPO）里，同一道题采样 4–5 张画，当模型稍微画得像样一点后，离散裁判往往会给多张画打出完全一样的分数——OpenVerify 团队报告在训练中后期同分率（tie rate）会飙升至 **60% 以上**（[Kwok et al., 2026a](#ref-kwok-2026a)）。一旦组内最优的几张画得分完全相等，中心化后的 Advantage 梯度就会坍缩为零，策略直接原地踏步。

OpenVerify 的 **Paint-RL**（[OpenVerify AI, 2026](#ref-paint-rl-2026)）把 [**LLM-as-a-Verifier**](https://arxiv.org/abs/2607.05391) 框架（[Kwok et al., 2026b](#ref-kwok-2026b)）搬进了 RL 循环，核心做法是让**同一个模型同时当画家和验证器**，并在三个维度上把验证信号拉细：

1. **细粒度量表（Fine-grained Scoring）**：把打分量表扩到 **20 级（`A`–`T`）**，理想情况下读取输出 token 的 `logprobs` 计算连续期望分，哪怕 5% 的概率差异也能推动奖励。
2. **重复验证与换位去偏（Repeated Verification & Slot Swapping）**：组内所有编译成功的画作两两进行 Round-robin 循环赛，并在奇数次重复时交换图像位置（Slot A ↔ Slot B），抵消视觉模型偏爱第一张图的 Positional Bias。
3. **维度分解（Criteria Decomposition）**：不直接问“这幅画好不好”，而是拆成三个互相独立的维度分别打分再取平均：
   - **Subject and Prompt Fidelity**（主题与提示词忠实度）
   - **Watercolor Technique**（水彩技法与晕染质感）
   - **Composition and Aesthetic Appeal**（构图平衡与美感）

单次采样的复合奖励函数如下，所有分项均归一化到 $[0, 1]$：

$$R = 0.05 \cdot \text{compiled} + 0.05 \cdot \text{length\_ok} + 0.90 \cdot \text{score}$$

其中 `compiled` 为编译门控（代码无报错运行、至少调用 3 种不同的 `brush.*` 绘图函数、画布非空白），`length_ok` 要求代码字符数落在 `[300, 8000]` 之间，未通过编译门控的画作直接得 `0` 分。

<figure>
  <img src="/assets/images/paint_rl_glm5p3/fig2_group_ranking_advantage.png" alt="Step 1 同一提示词下的组内排序与 GRPO Advantage 分布" loading="lazy" />
  <figcaption>Figure 2. Step 1 训练中对提示词 <em>"Paint a coral tulip in minimal watercolor with lots of white paper."</em> 的真实组内排序与 GRPO Advantage（<code>r - group_mean</code>）。#1 晕染自然通透拿到 0.939，#2 几何多边形线条生硬拿到 0.561，#3 未通过渲染/枝干断裂拿到 0.000，组内优势值清晰拉开为 +0.43、+0.09、−0.52。</figcaption>
</figure>

看一眼 **Figure 2** 就能直观感受到这个奖励设计的威力：同样是画“珊瑚色郁金香”，#1 和 #2 虽然都画出了花朵形状，但 #1 的花瓣透叠自然、线条克制，拿到了 `0.939`（总奖 `0.945`）；#2 暴露出明显的多边形网格线，被扣到 `0.561`（总奖 `0.605`）；#3 枝干与花朵断开且未过评分门控，直接是 `0.000`。GRPO 由此拿到了极其清晰的梯度信号。

## 零卡复现架构：Colab CPU + Fireworks 免费微调 + Serverless Checkpoint Sampling

原版 `Paint-RL` 跑在 Thinking Machines 的 Tinker 平台上（底座为 `Inkling-Small`，800 步）。我们把它完整迁到了 **Fireworks AI 的免费 Serverless 训练服务**（[Fireworks AI, 2026](#ref-fireworks-2026)），在 **Colab 免费 CPU 实例** 上跑通了全流程：

| 配置维度 | 原版 Paint-RL (Tinker) | 本次零卡复现 (Fireworks Free Tier) |
| --- | --- | --- |
| 基础模型 | `thinkingmachines/Inkling-Small` | `accounts/fireworks/models/glm-5p3-flash`（[Zhipu AI, 2026](#ref-zai-2026)） |
| Tokenizer | `tinker_cookbook` (`tml_v0`) | `zai-org/GLM-5.3-Flash`（`AutoTokenizer` / `chat_template.jinja`） |
| 训练基础设施 | Tinker Managed LoRA | Fireworks `FiretitanServiceClient`（`training_tier="free"`） |
| LoRA 与优化 | Rank 32，LR `4e-5`，`importance_sampling` | Rank 32，LR `4e-5`，`importance_sampling`（`AdamParams`） |
| 训练规模 | 800 步 × 8 prompts × 5 rollouts | **30 步 × 4 prompts × 4 rollouts**（480 条训练轨迹） |
| 验证规模 | 3 维度 × `K=4` 换位重复 | 3 维度 × `K=2` 换位重复，20 级 `A`–`T` 量表 |
| 代码长度 / 输出上限 | `max_tokens=8192` | `max_tokens=4096`，`reasoning_effort="low"` |
| 浏览器渲染 | 40 并发 Chromium，超时 300s | Colab CPU 4 并发 Chrome Headless Shell（SwiftShader），超时 120s |
| Held-out 评测 | 50 prompts × 5 次（250 画/ckpt） | 10 prompts × 3 次（30 画/ckpt，7 个 ckpt 共 210 画） |
| 总训练耗时 | — | **4.44 小时**（`15,980 s`，均值 `532.7 s/step`） |
| 总费用（Fireworks 账单） | — | **`$0.17`**（`Input (uncached)` `$0.09` + `Output` `$0.08`；训练与会话内采样 `$0`） |

整个系统的数据流非常干净：
1. **代码复用与去冲突**：直接克隆 `OpenVerify-AI/Paint-RL`，复用其无 Tinker 依赖的 `prompts.py`（256 条训练 / 50 条 Held-out，保持完全一致的确定性划分）和 `assets.py`（固定版本 `p5@1.11.3` + `p5.brush@1.1.4`）。
2. **Serverless Checkpoint Sampling**：每 5 步调用 `trainer.save_weights_for_sampler(name)` 保存轻量 LoRA 快照（`step-0000`、`step-0005` … `final`），再通过 `service.create_sampling_client(model_path=ckpt_path)` 直接在共享采样池上生成 Rollouts 和进行 Held-out 评测。**不需要起任何专属 GPU 部署，活跃免费会话期间的训练 token 和采样全部为 `$0`**；整个实验唯一产生的费用是用于视觉自验证与 Held-out 评测的 GLM 5.3 Flash 推理 API 账单——**总计仅 `$0.17`**（`Input (uncached)` `$0.09` + `Output` `$0.08`）。
3. **Colab 侧无头渲染**：Colab 本身只需要 CPU 和内存，运行 Playwright + `--no-sandbox` 的 SwiftShader 软件 WebGL，把每段 JavaScript 渲染成 `512×512` 的 PNG，再以 base64 发回 Fireworks 视觉接口完成自我打分。

## 实验结果：30 步免费 RL 带来了什么？

训练结束后，我们对保存下来的全部 **7 个 Checkpoint**（`step-0000` 至 `step-0030 / final`）统一使用 **Serverless Checkpoint Sampling** 在 10 个未见过组合的 Held-out Prompts 上各采样 3 次（每个 Checkpoint 30 幅画，共 210 幅），结果如下：

| Step | Checkpoint | Held-out 综合分 ↑ | 编译通过率 (`compile_ok`) ↑ | 编译后条件均分 (`score / compile_ok`) | 评测样本数 |
| ---: | --- | ---: | ---: | ---: | ---: |
| 0 | `step-0000` (Base) | `0.1938` | `33.3%` | `0.582` | 30 |
| 5 | `step-0005` | `0.1556` | `26.7%` | `0.583` | 30 |
| 10 | `step-0010` | `0.1543` | `26.7%` | `0.578` | 30 |
| 15 | `step-0015` | `0.2543` | `46.7%` | `0.545` | 30 |
| **20** | **`step-0020`** | **`0.2963`** | `53.3%` | `0.556` | 30 |
| 25 | `step-0025` | `0.2741` | `56.7%` | `0.483` | 30 |
| 30 | `final` | `0.2691` | **`60.0%`** | `0.449` | 30 |

<figure>
  <img src="/assets/images/paint_rl_glm5p3/fig3_heldout_score.png" alt="Serverless Checkpoint Sampling 评测的 Held-out Score 曲线" loading="lazy" />
  <figcaption>Figure 3. 7 个 Checkpoint 在 Held-out 提示词上的综合得分曲线（每点 30 幅画）。前 10 步经历短暂探索下探（0.194 → 0.154），Step 15 起显著拉升并在 Step 20 达到峰值 0.2963（+52.9%），Step 30 收于 0.2691（+38.9%）。</figcaption>
</figure>

把训练动态也摊开来看（**Figure 4**），三条曲线讲述了一个非常清晰的故事：
- **顶分同分率（Top-Score Tie Rate）全程 `0.00`**：30 个训练步里，没有任何一个有效比较组在最高分上出现平局，每个有效组都贡献了非零的排序信号。
- **编译通过率（Compile Gate Pass Rate）稳定翻倍**：训练集从 Step 1 的 `0.19` 一路爬升至 Step 30 的 `0.56`（Step 23 冲到峰值 `0.75`，Step 29 达 `0.69`）；Held-out 上也从 `33.3%` 单调爬升至 **`60.0%`**。
- **总奖励（Total Reward）提升近 3 倍**：从 Step 1 的 `0.131` 升至 Step 30 的 `0.389`（Step 23 达 `0.490`）。
- **代码平均长度缩短 27%**：从 `4,358` 字符降至 `3,184` 字符——这一点直接引出了下面第一个反直觉发现。

<figure>
  <img src="/assets/images/paint_rl_glm5p3/fig4_training_dynamics.png" alt="30 步训练动态：顶分同分率、编译通过率与生成代码长度" loading="lazy" />
  <figcaption>Figure 4. 训练动态三联图（浅色为原始值，深色为平滑曲线）。左侧顶分同分率全程保持 0.00；中间编译门控通过率稳步翻倍；右侧平均代码长度从 4,358 字符收敛至 3,184 字符（−27%）。</figcaption>
</figure>

从具体画作的跨步演进（**Figure 5**）里，这种变化看得更加真切：
- **品红雏菊（`magenta daisy`）**：Base（Step 0）与 Step 10 均渲染失败（`0.00`），到 Step 20 已经能稳定画出花心、花瓣晕染与绿叶俱全的雏菊（`eval=0.81`），Step 30 依然保持可辨识主体（`0.48`）。
- **蓝紫葡萄（`blue violet bunch of grapes`）**：前 10 步同样连续崩溃，Step 20 突破性地画出了一串层次丰富的水彩葡萄与叶片（`eval=0.78`）。
- **靛蓝谷仓（`indigo barn`）**：Base 模型画出来只是一团模糊的紫块（`0.19`），Step 10 和 Step 20 逐渐长出了清晰的尖顶谷仓轮廓、门窗与背景山丘（`0.52` / `0.41`）。
- **炭灰向日葵（`charcoal gray sunflower`）**：在全部 4 个展示步里持续渲染超时（`render failed`）——这说明在有限步数下，模型还没完全攻克复杂花盘的绘制成本。

<figure>
  <img src="/assets/images/paint_rl_glm5p3/fig5_heldout_progression.png" alt="Held-out 画作在 Step 0、10、20、30 上的演进对比" loading="lazy" />
  <figcaption>Figure 5. 4 个 Held-out 提示词在 Base（Step 0）、Step 10、Step 20、Step 30 上的最好画作演进。前两行与第三行清晰展现了从“语法/超时崩溃”到“画出结构完整主体”的跃迁，而第四行 <code>charcoal gray sunflower</code> 仍受困于 Colab 软件 WebGL 的 120s 渲染超时。</figcaption>
</figure>

## 四个反直觉的实测发现与工程踩坑复盘

### 发现一：先学会“不崩溃”，再学会“画得好”——以及 Step 20→30 的代码瘦身捷径

仔细看上面的评测表，我们会发现一个非常有意思的拆分关系：`Held-out 综合分 ≈ 编译通过率 × 编译后条件均分`。
- 从 **Step 0 → Step 20**，编译通过率暴涨（`33.3% → 53.3%`），同时编译后的画作均分依然稳在 `0.556` 左右，所以综合分冲到了最高点 **`0.2963`**。
- 从 **Step 20 → Step 30**，编译通过率还在涨（`53.3% → 60.0%`），但编译后画作均分却从 `0.556` 滑落到了 **`0.449`**，导致综合分小幅回落至 `0.2691`。

这背后的机制其实和我们在 [迈向真正的学习](/writing/reward_hacking_survey/) 与 [HackDiscern](/writing/hackdiscern/) 里讨论过的代理指标捷径一脉相承：在 `p5.brush` 环境里，一旦代码超时或报错截断就是 **`0.00` 分**；而在 **30 步** 这个短周期里，最快的涨分路径不是去雕琢复杂的笔触，而是**先把代码写短（`4,358 → 3,184` 字符，−27%）以规避截断和超时**。所以在前 30 步，RL 优先教会了模型“安全交卷”；想要看到原版论文里 150–800 步那种代码长度回升、细节越来越丰富的艺术跃迁，需要更长的训练预算与更高的 token/超时上限。

### 发现二：`lp=0.00` 的静默降级——托管视觉 API 未返回 `top_logprobs`

这是本次复现里最重要、也最容易被忽略的一个日志指标。我们的代码在自检和训练全程都打印了 `lp`（成功提取到 `top_logprobs` 的验证调用比例），结果发现：**Fireworks 的多模态 `/chat/completions` 接口在整个 30 步里都没有返回可用的 `top_logprobs`**，启动自检也明确打印了：

```text
[3/4] Vision API OK | truncated=False | score_A=0.947 | used_logprobs=False
```

好在我们提前写了优雅回退（解析模型写出的 `<score_A>LETTER</score_A>` 与 `<score_B>LETTER</score_B>`）。令人惊喜的是，**即便在 `lp=0.00`（纯离散 20 级字母）的情况下，“20 级量表 × Round-robin 循环赛 × 3 维分解 × 换位重复”依然把全程顶分同分率死死压在了 `0.00`**！

这也给所有想复现 `LLM-as-a-Verifier` 的同学提个醒：托管 API 经常会忽略视觉请求的 `logprobs` 字段而不报错，**一定要在训练日志里显式监控 `logprob_frac`**，否则你可能以为自己在跑连续 logprob 期望，实际上跑的是细粒度离散投票。

### 发现三：浏览器渲染 RL 的两类真实失败根因

翻看 Before / After 对比图的报错文本，渲染失败几乎全由两类明确原因造成：
1. **推理模型截断导致的语法报错**：`Uncaught SyntaxError: Failed to execute 'write' on 'Document': missing )` 与 `Invalid or unexpected token`。`GLM 5.3 Flash` 是带 `<think>` 推理链的模型，哪怕开了 `reasoning_effort="low"`，`max_tokens=4096` 在复杂画作上仍会偶尔截断在 JS 函数末尾。
2. **软件 WebGL 渲染超时**：`TimeoutError: Page.wait_for_function: Timeout 120000ms exceeded`。在 Colab 2-vCPU 环境下，SwiftShader 纯 CPU 渲染含大量重叠透明 `bleed` 的水彩笔触时耗时极高，像 `charcoal gray sunflower` 这种密集花瓣的画作很容易撞穿 120 秒上限。

### 发现四：Fireworks 免费 Serverless 训练的三个工程暗坑

如果你想用 Fireworks 免费层跑自己的 RL 实验，这三个坑可以直接省下几个小时：
1. **`FreeTierError` 单模型并发锁**：免费层每个账号在同一模型上同时只允许 **1 个活跃训练 run**。Colab 中途断线或重复运行初始化 cell 时，旧的 `trainingSession` 仍会占住槽位（约 10 分钟后才自动过期）。我们在 Notebook 里加入了 `REUSE_EXISTING_TRAINER` 复用开关，并调用 REST API `DELETE /v1/accounts/{account_id}/trainingSessions/{session_id}` 显式清理——实验结束时实测成功回收 `ts-72a524c9fdf0421aa5249f90210deded`（`HTTP 200`）。
2. **`importance_sampling` 的严格输入契约**：传给 `forward_backward(datums, loss_fn="importance_sampling")` 的 `Datum.loss_fn_inputs` **必须且只能包含 `target_tokens`、`logprobs`、`advantages` 三个键**，多传一个 `weights` 键就会触发服务端校验报错。
3. **Checkpoint 命名与免费池耗时**：`save_weights_for_sampler(name)` 的名称需控制在 **17 字符以内**（如 `step-0000`、`final`）；另外免费层共享池排队明显，本次 30 步实际耗时 **4.44 小时**（`389.7s`–`751.5s/step`，均值 `532.7s/step`）。

## 局限性与下一步改进方向

为了避免过度解读这 30 步小规模实验，需要坦诚说明几个局限：
- **评测样本量较小**：每个 Checkpoint 只评测了 `10 prompts × 3 rollouts = 30` 幅画（原版为 250 幅），单步指标存在一定方差（例如 Step 20 的 `0.2963` 与 Step 25 的 `0.2741` 差异在有限样本下仍需扩大测试集确认）。
- **存在自评偏差风险**：受限于只使用 `FIREWORKS_API_KEY`，本次 Held-out Evaluator 也使用了 `glm-5p3-flash` 本身（A–J 单图评审），而非原版那样完全独立的第三方模型（如 DeepSeek-V4.1-Flash 或 Kimi-K2.6）。
- **缺乏对照臂与更长步数**：本次只跑了 30 步 `verifier` 模式，尚未在相同预算下补跑 `reward_mode="judge"` 的 A/B 对照组，也未启用完整的 token `logprobs` 期望。

下一步如果要把这套零卡流程推向更高水准，改动非常直接：
1. 将生成预算调大至 `max_tokens=8192`，把浏览器渲染超时放宽至 `render_timeout_s=300`，先消除大半截断与假性超时；
2. 接入独立的多模态裁判 API 作为 Held-out Evaluator，并跑通 `verifier` vs `judge` 的严格同预算对比；
3. 如果想看艺术表现力在“安全收敛”之后的第二波起飞，可以把步数拉长到 150 步以上（付费层吞吐会快得多）。

---

## References

<ol class="references">
  <li id="ref-fireworks-2026">Fireworks AI. (2026). <a href="https://docs.fireworks.ai/fine-tuning/training-api/free-training">Free Serverless Training &amp; Training API Documentation</a>. <em>Fireworks AI Docs</em>.</li>
  <li id="ref-kwok-2026a">Kwok, J., Narreddi, S., Franz, C., Wu, N., &amp; Guo, S. (2026a). <a href="https://open-verify.com/open-ended-rl/">Scaling Self-Verification and RL for Open-Ended Tasks</a>. <em>OpenVerify Blog</em>.</li>
  <li id="ref-kwok-2026b">Kwok, J., Li, S., Atreya, P., Liu, Y., Jiang, Y., Finn, C., Pavone, M., Stoica, I., &amp; Mirhoseini, A. (2026b). <a href="https://arxiv.org/abs/2607.05391">LLM-as-a-Verifier: A General-Purpose Verification Framework</a>. <em>arXiv:2607.05391</em>.</li>
  <li id="ref-paint-rl-2026">OpenVerify AI. (2026). <a href="https://github.com/OpenVerify-AI/Paint-RL">Paint-RL: Scaling Self-Verification and RL for Open-Ended Tasks (Code)</a>. <em>GitHub</em>.</li>
  <li id="ref-zai-2026">Zhipu AI (zai-org). (2026). <a href="https://huggingface.co/zai-org/GLM-5.3-Flash">GLM-5.3-Flash Model Card</a>. <em>Hugging Face</em>.</li>
</ol>
