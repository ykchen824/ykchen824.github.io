---
title: 把 Paint-RL 搬回本地后，我才看清开放式 RL 的五个暗礁
date: 2026-12-27
math: true
summary: 在本地 RTX 4050 上复现并迭代开放式强化学习 Paint-RL（微调 GLM 5.3 Flash 学画 p5.brush 水彩）的实战复盘：本地 D3D11 WebGL 把单画渲染从 23.92s 压到 1.15s，抓包揪出 GLM-5.3-Flash 将 `>` 与字母合并为 `>B` 的 BPE 暗坑并让 logprob 命中率从 0% 跃升至 100%；改用解耦 Advantage 与融合 PPO 裁剪后，Held-out 得分在 Step 20 冲至 0.6020（编译率 86.7%）；同时完整复盘了 Step 31–65 发生的冷 AdamW 重复复读坍缩、100k token 超时、托管 Checkpoint promote 陷阱与评测截断偏差。
keywords:
  - Paint-RL
  - Open-Ended RL
  - LLM-as-a-Verifier
  - PPO
  - GRPO
  - GLM-5.3-Flash
  - Repetition Collapse
  - Reward Hacking
---

> **写在前面**：OpenVerify 提出的 **Paint-RL**（[Kwok et al., 2026a](#ref-kwok-2026a); [OpenVerify AI, 2026](#ref-paint-rl-2026)）将 **LLM-as-a-Verifier**（[Kwok et al., 2026b](#ref-kwok-2026b)）接入强化学习循环——让多模态推理模型 **GLM 5.3 Flash**（[Zhipu AI, 2026](#ref-zai-2026)）编写 `p5.brush` JavaScript 代码绘制水彩画，渲染后再由同一个模型充当 20 级（`A`–`T`）细粒度自验证器两两比稿打分、驱动策略更新。整个实验的云端 LoRA 微调与采样均托管在 Fireworks AI 的免费 Serverless 训练服务（[Fireworks AI, 2026](#ref-fireworks-2026)）上，无需租用云端 GPU。
>
> 最初在 Colab CPU 上跑通的 30 步初版实验（v1）虽然把编译通过率从 `33.3%` 拉到了 `60.0%`，却留下了一串让人心里痒痒的悬念——为什么日志里 `lp` 全程是 `0.00`？为什么编译率还在涨、单张画质却在掉？为什么复杂一点的向日葵永远卡在超时线上？于是我把渲染与编排搬回了本地的 **Windows + 24 核 CPU + RTX 4050**，准备把这些问题一个个掘地三尺。没想到这一掘，不仅真的把 **logprob 命中率拉到了 `100%`、Held-out 分数推到了 `0.6020`（编译率 `86.7%`）**，还在 Step 31 之后亲眼撞上了一场教科书级别的**重复复读坍缩（Repetition Collapse）**。这篇文章想把这段从排障、起飞到失稳复盘的技术细节，按时间顺序娓娓道来。

<div class="prl-metrics tex2jax_ignore" aria-label="核心实验指标">
  <div class="prl-metric">
    <div class="prl-metric-val">23.92s → 1.15s</div>
    <div class="prl-metric-lbl">本地 D3D11 单画渲染耗时（提速 20×）</div>
  </div>
  <div class="prl-metric">
    <div class="prl-metric-val">0% → 100%</div>
    <div class="prl-metric-lbl">修复 <code>&gt;B</code> 合并后 logprob 命中率</div>
  </div>
  <div class="prl-metric">
    <div class="prl-metric-val">0.6020</div>
    <div class="prl-metric-lbl">Step 20 Held-out 综合分（编译率 86.7%）</div>
  </div>
  <div class="prl-metric">
    <div class="prl-metric-val prl-metric-val--warn">87% 截断</div>
    <div class="prl-metric-lbl">Step 31–65 冷 AdamW 重复坍缩峰值</div>
  </div>
</div>

<figure>
  <img src="/assets/images/paint_rl_glm5p3_v2/fig1_hero_gallery.png" alt="Paint-RL v2 微调后的 GLM 5.3 Flash 生成的 9 幅精选水彩画" loading="lazy" />
  <figcaption>Figure 1. 本地 v2 实验前 30 步产出的 9 幅精选 <code>p5.brush</code> 水彩画（均由独立评估器 <code>deepseek-v4p1-flash</code> 评出满分 1.00）。其中珊瑚桃、蓝紫葡萄、炭灰向日葵、蓝紫热气球与天蓝葡萄均出自 Step 30——水彩晕染的层次感与边缘通透度相比初版实验（v1）有了肉眼可见的跃迁。</figcaption>
</figure>

## 一、先从初版 Colab 实验留下的两条线索说起

回到初版 Colab 实验（v1，30 步 GRPO）的日志，有两行数字越看越不对劲。

第一行是评测表：从 Step 20 到 Step 30，编译通过率明明从 `53.3%` 涨到了 `60.0%`，综合分却从 `0.2963` 滑回 `0.2691`。把 `总分 ÷ 编译率` 拆开一看，**编译成功画作的条件均分从 `0.582` 一路掉到了 `0.449`**，同时生成代码的平均长度从 `4,358` 字符缩水到 `3,184` 字符。打开失败样本的报错文本，真相几乎写在脸上：

```text
TimeoutError: Page.set_content: Timeout 60000ms exceeded
Uncaught SyntaxError: Failed to execute 'write' on 'Document': missing )
```

原来我们为了省事，把 `1.05 MB` 的 `p5.min.js` 和 `36 KB` 的 `p5.brush.js` 直接内联进 HTML 字符串，再调用 `page.set_content()` 塞给纯 CPU 的 SwiftShader Chromium。渲染稍微复杂一点的水彩笔触，动辄 `23.92s` 起步，稍不留神就撞穿超时墙拿 `0.00` 分。模型很快悟出了这个环境的“潜规则”：**与其费劲画精致的图层，不如把代码写短、安全交卷**——这正是开放式环境里最典型的代理指标捷径（[Reward Hacking](/writing/reward_hacking_survey/)，[Chen, 2026](#ref-rh-survey)）。

第二行是训练日志里的 `lp=0.00`——整整 30 步，没有一次成功提取到 `top_logprobs`。当时我以为是托管视觉接口根本不返回 logprobs。

带着这两个疑问，我放弃了 Colab，把代码重构成一个干净的本地 Python 包（`local_paint_rl`），顺手用本地的 RTX 4050 给渲染引擎做了次“换心手术”：

- 在 `127.0.0.1` 的随机端口起了一个极轻量的 `ThreadingHTTPServer`，把 `p5.min.js` 和 `p5.brush.js` 挂成带 `immutable` 缓存的静态资源；
- 浏览器不再用 `page.set_content()` 硬灌上百万字符的脚本，而是走 `page.goto()`，同时在 `context.route("**/*", ...)` 里**拦死所有非本地外部域名**，沙盒隔离一点没放松；
- 在 harness 里强制注入 `pixelDensity(1)`，防止高分屏放大画布白白拖垮 WebGL；
- 在 Windows 上默认启用 **ANGLE D3D11 硬件 WebGL**（失败时自动回退 SwiftShader）。

改动完跑第一张测试画的时候，终端打印出来的耗时让我愣了一下：

```text
[Render] OK=True | mode=GPU (D3D11 ANGLE) | brush_calls=10 | time=1.15s | err=None
```

同样的画布、同样的 10 次 `brush.*` 调用，从 Colab CPU 的 **`23.92s`** 直接压到了 **`1.15s`**——**快了整整 20 倍以上**。从此以后，浏览器超时基本从我们的报错字典里消失了，RL 循环终于可以安心地去和模型本身、奖励信号较劲了。

## 二、抓包抓出来的 BPE 小把戏：`>B` 吃掉了我们的 logprobs

渲染通了以后，我去排查第二个老问题：为什么 `GLM 5.3 Flash` 的自验证始终返回 `used_logprobs=False`？

第一步很快发现：OpenAI 兼容视觉端点默认 `--max-logprobs` 上限是 `5`，初版代码直接请求 `top_logprobs=20` 会触发 HTTP 400，被兜底逻辑静默降级成了 `logprobs=False`。于是我把请求上限改成 `5`，并加上了 `5 → 2 → None` 的显式阶梯回退。

可当我兴冲冲地重跑 smoke test，看到的日志却让人更困惑了：

```text
HTTP Request: POST /inference/v1/chat/completions "HTTP/1.1 200 OK"
[Verifier] OK | score_A=0.9473684210526316 | used_logprobs=False | lp_cap=5
```

明明返回了 `HTTP 200`，也没有触发降级，为什么还是 `used_logprobs=False`？我索性把一次真实请求的 `choices[0].logprobs.content` 整段打印出来，谜底瞬间揭晓：

```python
TOKENS: ['</think>', '<', 'score', '_A', '>B', '</', 'score', '_A', '>', '<|user|>']
TOP_LOGPROBS: [
    {'token': '>B', 'logprob': -0.000373},
    {'token': '>A', 'logprob': -9.250374},
    {'token': '>C', 'logprob': -9.375374},
    {'token': '>',  'logprob': -9.375374},
    {'token': '>D', 'logprob': -10.125374},
]
```

**GLM-5.3-Flash 的 BPE 分词器把 XML 的闭尖括号 `>` 和后面的字母 `B` 合并成了一个单独的 token：`'>B'`！** 而在我们的解析器里，有一行看起来天衣无缝、实则致命的校验：

```python
tok = str(cand.get("token", "")).strip().upper()
if len(tok) == 1 and tok in val_map:   # len('>B') == 2 -> 全军覆没！
    weights[tok] = max(weights.get(tok, -1e9), lp)
```

就这么一个小字符，把 `>A`、`>B`、`>C`、`>D` 全部挡在了门外。把那一行改成 `tok = raw_tok.lstrip(">* ").strip()` 后，再跑一次 smoke test，屏幕上终于亮起了期待已久的连续期望分：

```text
[Verifier] OK | score_A=0.9344678722882162 | used_logprobs=True | lp_cap=5
```

随后的 30 步正式训练里，`env/all/scorer/logprob_frac` 稳稳地钉在 **`99.7%–100%`**。**LLM-as-a-Verifier 的灵魂——用 token 概率分布算出的连续期望值——这一刻才算真正接通。**

## 三、给 Advantage 做“解耦手术”：别让烂画搭“能编译”的顺风车

在初版实验（v1）里，我们用的是最朴素的组内中心化：先算复合奖励 $R_i = 0.05 c_i + 0.05 l_i + 0.90 q_i$（其中 $c_i \in \{0, 1\}$ 为编译门控：代码无报错、调用至少 3 种不同的 `brush.*` 绘图函数且画布非空白；$l_i \in \{0, 1\}$ 表示代码长度落在 `[300, 8000]` 字符区间；$q_i \in [0, 1]$ 为组内两两循环赛得到的自验证画质分），再直接减去组内均值 $R_i - \bar{R}$。这在编译率很高时没问题，但在早期（编译率只有 30%–60%）却会悄悄引入一种**Advantage 污染**：

假设一道题采样了 4 次，2 次编译失败（得 0），1 次编译成功但画得一塌糊涂（$q = 0.40$），1 次画得非常漂亮（$q = 0.85$）。按朴素 GRPO 算下来，这组平均分是 $0.35$，于是那张**平庸甚至偏丑的 `q=0.40` 画作竟然拿到了 `+0.13` 的正 Advantage**！如果一组里只有 1 张画编译成功，哪怕它画得像团乱麻（$q=0.20$），依然会因为“同行都挂了”拿到 **`+0.21`** 的强正奖励。

<figure>
  <img src="/assets/images/paint_rl_glm5p3_v2/fig5_decoupled_advantage.png" alt="朴素 GRPO Advantage 与解耦加质量门控 Advantage 的对比" loading="lazy" />
  <figcaption>Figure 2. 两种 Advantage 计算方式的直观对比。Case A（两败一平庸一优秀）中，朴素 GRPO 误把平庸画作（q=0.40）推为 +0.13，解耦后精准归位到 −0.01；Case B（三败一低分独苗）中，质量门控把 q=0.20 的退化独苗从 +0.21 压至 −0.11，切断了“只要能跑起来就能涨分”的捷径。</figcaption>
</figure>

在 v2 里，我把 Advantage 明确拆成了两笔账来算：

$$a_i^{\text{comp}} = w_c \cdot \Big((c_i - \bar{c}) + \lambda_l (l_i - \bar{l})\Big)$$

$$a_i^{\text{qual}} = \begin{cases} w_q \cdot (q_i - \bar{q}_{\text{compiled}}), & c_i = 1 \text{ 且 } \lvert \mathcal{C} \rvert \ge 2 \\ w_q \cdot \alpha_{\text{solo}} \cdot (q_i - 0.5), & c_i = 1 \text{ 且 } \lvert \mathcal{C} \rvert = 1 \\ 0, & c_i = 0 \end{cases}$$

其中 $w_c = 0.25$、$w_q = 0.75$、$\lambda_l = 0.30$、$\alpha_{\text{solo}} = 0.50$。有三个细节在实操里非常关键：

1. **画质优势只在编译成功的子集 $\mathcal{C}$ 内中心化**：这样“能编译”归编译管，“画得好不好”只在能渲染出来的画之间比高下，互不串味。
2. **独苗不再盲填 `0.5`**：初版代码里只要 $\lvert \mathcal{C} \rvert = 1$ 就硬编码 `score = 0.5`（第 2、6、7、8、21 步日志里满屏 `sc=0.500`）。现在改成调用单图 20 级 A–T logprob 评分器（`score_single`），拿到真实绝对分后再与 `0.5` 作差。
3. **质量门控（Quality Gate）**：如果某张编译成功的画得分低于 `0.35`，强制把它的编译正优势截断为 `min(0.0, c_adv)`——防止模型在后期同行截断时靠输出退化涂鸦骗分。

算法底座也同步升级了三处：
- 损失函数从无裁剪的 `importance_sampling` 换成了训练后端原生融合的 **`ppo`**（`clip_low_threshold=0.8`, `clip_high_threshold=1.2`）；
- 学习率改为 **`2.5e-5 → 1.0e-5` 的 Cosine 衰减**（带 3 步线性 warmup），批次扩大到 **`6 prompts × 5 rollouts = 30`**；
- 在 RL 正式起跳前加入了一段 **RFT 冷启动 SFT 预热**（`rft-warmup`）：从 `step-0000` 采样 `16×4`，只保留编译通过且自验证分 $\ge 0.55$ 的代码做 2 epoch `cross_entropy` 预热。

另外，为了让评测不陷入“自己夸自己”，我还把 Held-out Evaluator 切到了同平台可用的第三方模型 **`deepseek-v4p1-flash`**（每点评测 `25 prompts × 3 rollouts = 75` 幅画），并同时追踪整体分 `score` 与条件画质 `score_if_compiled`。

## 四、黄金前 30 步：当一切齿轮咬合在一起

修完渲染、打通 `logprobs`、换上解耦 PPO 之后，前 30 步的曲线简直让人神清气爽：

| Step | Checkpoint | Held-out 综合分 ↑ | 编译通过率 ↑ | 条件均分 ↑ | 样本数 |
| ---: | --- | ---: | ---: | ---: | ---: |
| 0 | `step-0000` (Base) | `0.4516` | `64.0%` | `0.7056` | 75 |
| 0 | `rft-warmup` | `0.4365` | `64.0%` | `0.6821` | 75 |
| 10 | `step-0010` | `0.5057` | `74.7%` | `0.6772` | 75 |
| **20** | **`step-0020`** | **`0.6020`** | **`86.7%`** | **`0.6946`** | 75 |
| 30 | `step-0030` | `0.5370` | `77.3%` | `0.6944` | 75 |

<figure>
  <img src="/assets/images/paint_rl_glm5p3_v2/fig3_v1_vs_v2_heldout.png" alt="Paint-RL v1 (Colab CPU) 与 v2 (Local RTX 4050) 在前 30 步上的三项核心指标对比" loading="lazy" />
  <figcaption>Figure 3. v1（Colab CPU，<code>lp=0%</code>，<code>60s</code> 超时）与 v2（本地 RTX 4050，<code>lp=100%</code>，解耦 PPO）在前 30 步上的并排对比。（注：两者使用不同独立评审与渲染环境，重点看各自趋势：v1 在 Step 20→30 出现明显的条件质量滑坡 <code>0.582 → 0.449</code>，而 v2 的条件画质始终稳在 <code>0.694</code> 左右。）</figcaption>
</figure>

在训练集上，编译通过率从 Step 1 的 `63%` 一路飙到 `90%–93%`，**截断率几乎全程为 `0%`–`3%`**，单步耗时也从 Colab 的 `532s`（且只有 `16` 条样本）压到了 **`~360s`（`30` 条样本，单条吞吐提升近 3 倍）**。

更让我欣慰的是 **Figure 4** 里的画作对比（尽管这里也藏着一个我们马上要坦白交代的评测小 bug）：

<figure>
  <img src="/assets/images/paint_rl_glm5p3_v2/fig2_before_after.png" alt="Held-out 提示词在 Base (Step 0) 与 Step 30 上的画作并排对比" loading="lazy" />
  <figcaption>Figure 4. 5 个 Held-out 提示词在 Step 0（上行）与 Step 30（下行）上的最好画作横向对比。<strong>第一列（Golden Sunflower）</strong>最直观地暴露了旧评测预算的盲区：Step 0 只画了一根光秃秃的绿竖线，却因推理链截断被旧 <code>max_tokens=1024</code> 误标为 <code>1.00*</code>；而 Step 30 画出了完整饱满的金黄向日葵。<strong>第三列（Crimson Rose）</strong>从散落的红圆点与方框蜕变为柔美分层的水彩红玫瑰。</figcaption>
</figure>

坦诚交代那个评测 bug：**`deepseek-v4p1-flash` 的思维链很长，当时我们沿用了 `evaluator_max_tokens=1024`，导致 `failed_frac` 高达 `61%–71%`**（许多没输出 `<score>` 标签的调用被回退到了 `0.5` 或未计入均值）。第一行左图里，Base 只画了一根绿线却显示 `eval=1.00`，就是小样本 + 截断放大了噪声。好在 `step-0000` 到 `step-0030` 全部渲染好的 PNG 都完整保存在本地，后续只需把 `evaluator_max_tokens` 提到 `4096` 离线重打分即可修正，完全不需要重新采样。

## 五、Step 31 之后的失稳复盘：一次教科书级的重复复读坍缩

本来故事到这里可以完美收官了，但我想继续推到 80 步，看看画质还能不能再上一个台阶——然后就接连撞上了四堵墙，也把整个工程最值钱的教训全撞了出来。

<figure>
  <img src="/assets/images/paint_rl_glm5p3_v2/fig4_full_65step_anatomy.png" alt="Paint-RL v2 从 Step 1 到 Step 65 的完整动力学解剖：前 30 步健康上升，Step 31 冷 AdamW 续训后陷入重复复读坍缩" loading="lazy" />
  <figcaption>Figure 5. 完整 65 步训练动力学解剖（红色虚线为 Step 30 后切换至冷 AdamW 续训的分界线）。左侧健康区间内编译率稳居 70%–93%、截断率低于 10%、Verifier logprob 命中率几乎全程 100%；右侧续训后，截断率一路飙升至 87%，编译率坍缩到 0%–3%，平均代码长度从 9,480 字符断崖式跌至 404 字符。</figcaption>
</figure>

### 1. raw-sum RL loss 叠加超长批次，一脚踩进 `APITimeoutError`

把视线拉到 **Figure 5(d)** 紫色曲线的最后一点：从 Step 1 到 Step 31，生成代码的平均长度从 `4,491` 字符一路爬到了 **`9,480` 字符**，`length_ok` 暴跌至 `23.3%`。原因藏在训练 API 的 `optim_step` 默认行为里：

> RL 的损失函数返回的是 **raw sum**（按 token 求和）而不是均值；如果不显式传入 `grad_accumulation_normalization="num_loss_tokens"`，长序列天然会拿到成倍放大的梯度权重。

到了 Step 32，30 条超长 Datum（合计超过 **100k tokens**）一口气塞进单次 `forward_backward`，直接触发 `httpx.ReadTimeout` / `APITimeoutError`。更尴尬的是，我原本在 `run_rl_forward_backward` 里写了一个宽泛的 `except Exception`，把超时误判成“不支持 `ppo`”，又在已经进入 poisoned 状态的 Trainer 上重试 `importance_sampling`，瞬间炸出：

```text
RuntimeError: Training request sequence failed; unload this model and reconnect
```

修复很干脆：**按 `fb_micro_batch_size=6` 分片提交梯度累积**，在 `optim_step` 里显式打开 `grad_accumulation_normalization="num_loss_tokens"`，并对超 `8,000` 字符的编译代码加一条平滑惩罚 `-min(0.25, 0.25 * excess / max_code_chars)`；同时只在 `TypeError`/`ValueError`/HTTP 400/422 这类能力报错时回退，超时错误一律原样抛出交由外层重连。

### 2. 托管 Checkpoint 续训的“双轨制”接口

准备从 `step-0030` 续训时，又踩了训练 SDK 的一个接口分叉。直接调用 `service.promote_checkpoint(...)` 会直接报错：

```text
RuntimeError: Control-plane checkpoint operations require a provisioned trainer.
```

翻开 SDK 源码才发现，`service.promote_checkpoint` 是给**专属集群（Dedicated Trainer）**用的；而**托管训练会话**必须走客户端的另一套三步曲：

1. 调用 `fc.list_training_session_checkpoints(session_name)` 找到 4 段式资源名 `accounts/<acct>/trainingSessions/<sid>/checkpoints/<run_id>-<suffix>`；
2. 调用 `fc.promote_session_checkpoint(name=..., output_model_id=..., base_model=...)` 把它升格为 PEFT 模型资源；
3. 再在新会话的 Trainer 上调用 `trainer.load_adapter(model_name)`。

同时为了下次不用再费劲 promote，每保存一次 sampler checkpoint，都应该顺手调 `trainer.save_state(...)` 把带优化器状态的 DCP checkpoint 一起落盘。

### 3. 冷 AdamW 撞上已微调 LoRA → 无限复读 `[73.8,-11.3]`

千辛万苦从 `step-0030` 续上 `step 31` 后，真正的“隐形杀手”来了。因为旧会话只存了权重（`sampler_path`）没存优化器状态，新会话里的 **AdamW 一阶矩 $m$ 和二阶矩 $v$ 全是零**。在**没有任何 LR warmup** 的情况下，我们直接把 `lr=2.1e-5` 拍在了已经微调了 30 步的 LoRA 权重上。

结果就在 **Figure 5(a)(b)** 里上演了一场典型的 **Repetition Collapse**：
- Step 31–45：编译率从 `87%` 掉到 `43%`，截断率从 `3%` 爬升到 `23%`；
- Step 46–65：截断率失控飙升至 **`87%`**，编译率跌到 **`0%–3%`**（Step 62 甚至出现 30 条全军覆没、Verifier 调用数为 0，对应 Figure 5(c) 里那根孤零零掉到 0 的深绿尖刺）。

打开 Step 55 的一条原始输出（长度 `21,263` 字符），里面清清楚楚写着坍缩长什么样：

```text
...[73.8,-11.3], [73.8,-11.3], [73.8,-11.3], [73.7,-11.3], [73.6,-11.3],
[73.5,-11.3], [73.4,-11.3], [73.4,-11.3], [73.5,-11.3], [73.7,-11.3],
[73.9,-11.3], [74.1,-11.3], [74.3,-11.3], [74.5,-11.3], [74.7,-11.3]...
```

模型被困在一段无穷无尽的多边形坐标循环里，直到把 `max_tokens=8192` 彻底填满，单步耗时也从 `363s` 暴涨到了 **`1,376s`**。

这一课的代价很直观，但也把三个防坍缩护栏永久写进了代码：
1. 只要是 `load_adapter` 这种冷优化器续训，强制加上 **5 步温和 warmup**（`3e-6 → min(lr, 1e-5)`）；
2. **早停熔断**：连续 3 步 `truncated_frac >= 0.45` 或 `compile_ok <= 0.15` 时立即停机止损，绝不让坍缩空转烧时间与预算；
3. **保存 Checkpoint 时必须同步保存 DCP `state_path`**，从源头杜绝冷优化器重启。

### 4. ~8 小时托管会话回收与配额中断

最后，在跑了大约 8–9 小时后，托管会话 `ts-4dac8bcc...` 被平台回收，先报 `503 session_heartbeat: trainer route not found`，再报 `404 forward_backward: session or run not found`；随后我们想给健康的 `step-0000`–`step-0030` 本地 PNG 做 `max_tokens=4096` 离线重评时，也碰到了接口配额暂停拦截（`HTTP 412: PRECONDITION_FAILED`）。我第一时间取消了重评任务——幸运的是，**整个健康区间 `step-0000`、`rft-warmup`、`step-0010`、`step-0020`、`step-0030` 的权重、指标、代码和 PNG 早已全部安全落在本地硬盘上**。

## 六、如果从零再跑一次，我会带走什么经验？

把从初版 Colab（v1）到本地 RTX 4050（v2）踩过的所有坑，压缩成一张最实在的工程清单：

| 环节 | 最容易踩的坑 | 实测有效的解法 |
| --- | --- | --- |
| 渲染环境 | 内联 1 MB JS + `set_content()` 触发超时与短代码作弊 | 本地 `127.0.0.1` HTTP 静态缓存 + `route` 拦外网 + GPU D3D11（`23.92s → 1.15s`） |
| 日志与 logprobs | `--max-logprobs=5` 上限 + GLM 合并 BPE token `>B` | 请求 `top_logprobs=5` + 阶梯回退 + `lstrip(">* ")` + 实时盯住 `logprob_frac` |
| Advantage 设计 | 朴素 GRPO 让烂画搭“能编译”便车；独苗盲填 `0.5` | 编译/画质解耦 + 单图 20 级 A–T 兜底 + `qual < 0.35` 质量门控 |
| 长序列稳定性 | raw-sum loss 推长代码 → 100k token `forward_backward` 超时 | `fb_micro_batch_size=6` 分片 + `num_loss_tokens` 归一化 + 超长平滑惩罚 |
| 托管会话续训 | 只存权重冷重启 AdamW → 重复复读坍缩；dedicated promote 报错 | 同步存 DCP `state_path`；冷启动强制 5 步低 LR warmup + 截断率早停熔断 |
| 评测预算 | 推理模型 `max_tokens=1024` 截断导致 `failed_frac > 60%` | `evaluator_max_tokens >= 4096`，同时保存本地 PNG 支持随时离线重评 |

回头看这场实验，真正让人着迷的地方反而不在那个 `0.6020` 的峰值上，而在于**开放式强化学习里每一个看起来微不足道的工程细节——一个 BPE 合并的 `>` 符号、一段内联的 JS 字符串、一次没有预热的优化器重启——都会被梯度放大器无限倍地放大，最后直接写在模型画出来的那一朵向日葵和那一串死循环的坐标里。**

下一步的实验路线也很明确：先用本地已存好的 PNG 跑完 `max_tokens=4096` 的干净重评（无需重新采样），再从健康的 `step-0020` 分叉，带着新装好的解耦门控、微批归一化、冷 AdamW 温和预热与早停熔断，看看它能不能稳稳地画过 80 步。

---

## References

<ol class="references">
  <li id="ref-rh-survey">Chen, Y. (2026). <a href="/writing/reward_hacking_survey/">迈向真正的学习：Reward Hacking 综述</a>. <em>ykchen824.github.io</em>.</li>
  <li id="ref-fireworks-2026">Fireworks AI. (2026). <a href="https://docs.fireworks.ai/fine-tuning/training-api/free-training">Free Serverless Training &amp; Training API Documentation</a>. <em>Fireworks AI Docs</em>.</li>
  <li id="ref-kwok-2026a">Kwok, J., Narreddi, S., Franz, C., Wu, N., &amp; Guo, S. (2026a). <a href="https://open-verify.com/open-ended-rl/">Scaling Self-Verification and RL for Open-Ended Tasks</a>. <em>OpenVerify Blog</em>.</li>
  <li id="ref-kwok-2026b">Kwok, J., Li, S., Atreya, P., Liu, Y., Jiang, Y., Finn, C., Pavone, M., Stoica, I., &amp; Mirhoseini, A. (2026b). <a href="https://arxiv.org/abs/2607.05391">LLM-as-a-Verifier: A General-Purpose Verification Framework</a>. <em>arXiv:2607.05391</em>.</li>
  <li id="ref-paint-rl-2026">OpenVerify AI. (2026). <a href="https://github.com/OpenVerify-AI/Paint-RL">Paint-RL: Scaling Self-Verification and RL for Open-Ended Tasks (Code)</a>. <em>GitHub</em>.</li>
  <li id="ref-zai-2026">Zhipu AI (zai-org). (2026). <a href="https://huggingface.co/zai-org/GLM-5.3-Flash">GLM-5.3-Flash Model Card</a>. <em>Hugging Face</em>.</li>
</ol>
