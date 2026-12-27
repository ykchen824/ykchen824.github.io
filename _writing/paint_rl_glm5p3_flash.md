---
title: VeriPaint-RL：LLM-as-a-Verifier 驱动的开放式水彩绘画 RL
date: 2026-02-23
math: true
summary: 复现 VeriPaint-RL 时，我们先让水彩代码稳定渲染、让验证器真正用上 logprobs，再把编译和画质的训练信号拆开。Step 20 的留出集编译率达到 86.7%，画质仍待重评。一次只恢复权重的续训随后出现了复读坍缩。
keywords:
  - VeriPaint-RL
  - Open-Ended RL
  - LLM-as-a-Verifier
  - PPO
  - GRPO
  - GLM-5.3-Flash
  - Repetition Collapse
  - Reward Hacking
---

这次复现 VeriPaint-RL，最扎实的进步是模型交出了更多能渲染的画。把渲染、评分和奖励接通后，Step 20 的留出集编译率达到 **86.7%**。同一步录得 **0.6020** 的综合分，不过旧评估器频繁截断，画质还有待重评。后来我们只恢复权重继续训练，模型逐渐只会重复写坐标，连图都画不出来了。

## 怎么训练，怎么评估

我们基于 OpenVerify 的 Paint-RL 方案做 VeriPaint-RL 复现，把策略模型换成 GLM-5.3-Flash，让它写 `p5.brush` JavaScript 来画水彩。浏览器把代码渲染成图，同一个模型再以 LLM-as-a-Verifier 的身份两两比稿，给出 `A`–`T` 共 20 级评分，用于策略更新。LoRA 微调和采样走 Fireworks AI 的免费 Serverless 训练服务。渲染和编排先在 Colab CPU 跑，后来搬到本地的 Windows、24 核 CPU 和 RTX 4050。[OpenVerify 方法](#ref-kwok-2026a)、[代码](#ref-veripaint-rl-2026)、[LLM-as-a-Verifier](#ref-kwok-2026b)、[GLM-5.3-Flash](#ref-zai-2026)、[Fireworks AI](#ref-fireworks-2026)

本地训练的每个检查点用 `deepseek-v4p1-flash` 独立评分，每次用 25 个留出提示词，各采样 3 次，共 75 张。我们同时看编译通过率、包含失败样本的综合分 `score`，以及只在编译成功样本上计算的 `score_if_compiled`。Colab 和本地的渲染环境与独立评估器都不同，下面的对照适合看各自的趋势。画廊里的满分也是旧评估器的读数。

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

<figure class="pa-compare tex2jax_ignore" aria-labelledby="pa-compare-title">
<style>
.pa-compare{margin:2rem 0 2.2rem;padding:1.15rem 0 0;border-top:1.5px solid var(--border-2);border-bottom:1px solid var(--border-2);background:transparent;overflow-wrap:normal}
.pa-compare-title{margin:0 0 1rem;font-family:var(--display);font-size:1.06rem;font-weight:600;line-height:1.38;letter-spacing:-0.02em;color:var(--ink)}
.pa-stage{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:0;padding-bottom:.9rem}
.pa-panel{min-width:0}
.pa-panel--colab{padding-right:1.15rem}
.pa-panel--local{border-left:1px solid var(--border);padding-left:1.15rem}
.pa-panel-label{display:flex;align-items:center;gap:.45rem;font-size:.9rem;font-weight:600;line-height:1.35}
.pa-panel-label--colab{color:var(--feature)}
.pa-panel-label--local{color:var(--accent-strong)}
.pa-dot{width:7px;height:7px;border-radius:50%;flex:none}
.pa-dot--colab{background:var(--feature)}
.pa-dot--local{background:var(--accent)}
.pa-panel-svg{display:block;width:100%;height:auto;margin:.6rem 0 .5rem;overflow:visible}
.pa-panel-note{margin:0;font-size:.875rem;line-height:1.55;color:var(--body)}
.pa-note-key{color:var(--muted);font-weight:600}
.pa-caption{display:grid;margin:.15rem 0 .1rem;font-size:.86rem;line-height:1.6;color:var(--muted-strong)}
.pa-caption>span{grid-area:1/1;opacity:0}
.pa-cap-3{opacity:1}
.pa-cap-1{animation:pa-cap-1 10s linear infinite !important}
.pa-cap-2{animation:pa-cap-2 10s linear infinite !important}
.pa-cap-3{animation:pa-cap-3 10s linear infinite !important}
@keyframes pa-cap-1{0%,30%{opacity:1}33%,100%{opacity:0}}
@keyframes pa-cap-2{0%,32%{opacity:0}35%,64%{opacity:1}67%,100%{opacity:0}}
@keyframes pa-cap-3{0%,66%{opacity:0}69%,100%{opacity:1}}
.pa-row-1,.pa-row-2{opacity:.4}
.pa-row-3{opacity:1}
.pa-row-1{animation:pa-row-1 10s linear infinite !important}
.pa-row-2{animation:pa-row-2 10s linear infinite !important}
.pa-row-3{animation:pa-row-3 10s linear infinite !important}
@keyframes pa-row-1{0%,30%{opacity:1}34%,100%{opacity:.4}}
@keyframes pa-row-2{0%,32%{opacity:.4}36%,64%{opacity:1}68%,100%{opacity:.4}}
@keyframes pa-row-3{0%,66%{opacity:.4}70%,100%{opacity:1}}
.pa-bar-c{transform-origin:0 0;transform:scaleX(1);animation:pa-bar-c 10s linear infinite !important}
@keyframes pa-bar-c{0%{transform:scaleX(0)}3%{transform:scaleX(0)}28%{transform:scaleX(1)}100%{transform:scaleX(1)}}
.pa-bar-l{transform-origin:0 0;transform:scaleX(1);animation:pa-bar-l 10s linear infinite !important}
@keyframes pa-bar-l{0%{transform:scaleX(0)}2%{transform:scaleX(0)}12%{transform:scaleX(1)}100%{transform:scaleX(1)}}
.pa-badge{opacity:1;animation:pa-badge 10s linear infinite !important}
@keyframes pa-badge{0%,10%{opacity:0}15%,100%{opacity:1}}
.pa-chip-c{transform:translateX(0);animation:pa-chip-c 10s linear infinite !important}
@keyframes pa-chip-c{0%,31%{transform:translateX(0)}35%{transform:translateX(20px)}37%{transform:translateX(24px)}39%{transform:translateX(17px)}41%{transform:translateX(22px)}43%,92%{transform:translateX(20px)}96%,100%{transform:translateX(0)}}
.pa-cross-c{opacity:1;animation:pa-cross-c 10s linear infinite !important}
@keyframes pa-cross-c{0%,34%{opacity:0}38%,100%{opacity:1}}
.pa-chip-l{transform:translateX(0);animation:pa-chip-l 10s linear infinite !important}
@keyframes pa-chip-l{0%,31%{transform:translateX(0)}35%,38%{transform:translateX(20px)}44%,93%{transform:translateX(104px)}97%,100%{transform:translateX(0)}}
.pa-gate-glow{opacity:1;animation:pa-gate-glow 10s linear infinite !important}
@keyframes pa-gate-glow{0%,34%{opacity:0}38%,64%{opacity:1}67%,100%{opacity:0}}
.pa-check-l{opacity:1;animation:pa-check-l 10s linear infinite !important}
@keyframes pa-check-l{0%,42%{opacity:0}46%,100%{opacity:1}}
.pa-b{transform-origin:0 0;transform:scaleY(1)}
.pa-b1{animation:pa-b1 10s linear infinite !important}
.pa-b2{animation:pa-b2 10s linear infinite !important}
.pa-b3{animation:pa-b3 10s linear infinite !important}
.pa-b4{animation:pa-b4 10s linear infinite !important}
@keyframes pa-b1{0%,66%{transform:scaleY(0)}70%,100%{transform:scaleY(1)}}
@keyframes pa-b2{0%,68%{transform:scaleY(0)}72%,100%{transform:scaleY(1)}}
@keyframes pa-b3{0%,70%{transform:scaleY(0)}75%,100%{transform:scaleY(1)}}
@keyframes pa-b4{0%,72%{transform:scaleY(0)}77%,100%{transform:scaleY(1)}}
.pa-peak{opacity:1;animation:pa-peak 10s linear infinite !important}
@keyframes pa-peak{0%,74%{opacity:0}78%,100%{opacity:1}}
.pa-drop{opacity:1;animation:pa-drop 10s linear infinite !important}
@keyframes pa-drop{0%,70%{opacity:0}75%,100%{opacity:1}}
.pa-shift{border-top:1px solid var(--border);padding:.35rem 0 .25rem}
.pa-shift-head{display:grid;grid-template-columns:3.6rem minmax(0,1fr) minmax(0,1fr);gap:1rem;padding:.45rem 0 .5rem;border-bottom:1px solid var(--border-2);font-size:.8rem;font-weight:600;color:var(--muted)}
.pa-shift-head--colab{color:var(--feature)}
.pa-shift-head--local{color:var(--accent-strong)}
.pa-shift-row{display:grid;grid-template-columns:3.6rem minmax(0,1fr) minmax(0,1fr);gap:1rem;padding:.62rem 0;border-bottom:1px solid var(--border);font-size:.9rem;line-height:1.58;align-items:baseline}
.pa-shift-row:last-child{border-bottom:0}
.pa-shift-dim{font-weight:600;color:var(--ink-2);font-size:.84rem;white-space:nowrap}
.pa-shift-cell{color:var(--body);min-width:0}
.pa-shift-tag{display:none}
.pa-compare figcaption{padding:.7rem 0 .9rem;border-top:1px solid var(--border);font-size:.84rem;line-height:1.6;color:var(--muted-strong)}
@media (max-width:720px){
.pa-stage{grid-template-columns:minmax(0,1fr);gap:1.1rem}
.pa-panel--colab{padding-right:0}
.pa-panel--local{border-left:0;border-top:1px solid var(--border);padding-left:0;padding-top:1rem}
.pa-shift-head{display:none}
.pa-shift-row{grid-template-columns:minmax(0,1fr);gap:.25rem;padding:.65rem 0}
.pa-shift-tag{display:inline-block;margin-right:.4rem;font-size:.78rem;font-weight:600}
.pa-shift-tag--colab{color:var(--feature)}
.pa-shift-tag--local{color:var(--accent-strong)}
}
@media print{.pa-compare *{animation:none !important;transition:none !important}}
</style>
<p class="pa-compare-title" id="pa-compare-title">从 Colab 排障到本地起飞：三处关键修复的对照</p>
<div class="pa-stage">
<div class="pa-panel pa-panel--colab">
<div class="pa-panel-label pa-panel-label--colab"><span class="pa-dot pa-dot--colab" aria-hidden="true"></span><span>Colab CPU · 早期 30 步</span></div>
<svg class="pa-panel-svg" viewBox="0 0 320 156" role="img" aria-label="Colab CPU 早期实验动画：渲染耗时 23.92 秒逼近 60 秒超时线；合并 token 被 len(tok)==1 校验拦下，lp 恒为 0.00；Held-out 条件均分从 0.582 跌到 0.449">
<g class="pa-row pa-row-1">
<text x="6" y="13" font-size="10" fill="#424245">① 渲染 · set_content 内联 JS</text>
<text x="314" y="13" text-anchor="end" font-size="11" font-weight="600" fill="#BF4800">23.92s</text>
<rect x="6" y="21" width="238" height="9" rx="4.5" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/>
<g transform="translate(6,21)"><rect class="pa-bar-c" x="0" y="0" width="95" height="9" rx="4.5" fill="#BF4800"/></g>
<line x1="244" y1="19" x2="244" y2="32" stroke="#BF4800" stroke-width="1.2" stroke-dasharray="2 2"/>
<text x="244" y="42" text-anchor="end" font-size="8.5" fill="#86868B">60s 超时线</text>
</g>
<g class="pa-row pa-row-2">
<text x="6" y="59" font-size="10" fill="#424245">② logprobs · 校验 len(tok)==1</text>
<g transform="translate(6,68)"><g class="pa-chip-c"><rect x="0" y="0" width="30" height="19" rx="4" fill="#FFF6EE" stroke="#BF4800" stroke-width="1.1"/><text x="15" y="13.5" text-anchor="middle" font-family="var(--mono)" font-size="10" font-weight="600" fill="#BF4800">&gt;B</text></g></g>
<rect x="56" y="66" width="40" height="23" rx="6" fill="#F5F5F7" stroke="#BDBDC2" stroke-width="1"/>
<text x="76" y="81" text-anchor="middle" font-size="8" fill="#6E6E73">len=1</text>
<text class="pa-cross-c" x="102" y="82" font-size="11" font-weight="700" fill="#BF4800">✗</text>
<text x="314" y="80" text-anchor="end" font-size="12" font-weight="600" fill="#BF4800">lp = 0.00</text>
<text x="314" y="93" text-anchor="end" font-size="8.5" fill="#86868B">used_logprobs=False</text>
</g>
<g class="pa-row pa-row-3">
<text x="6" y="108" font-size="10" fill="#424245">③ 结果 · Colab Step 20→30</text>
<text x="6" y="125" font-size="10.5" font-weight="600" fill="#BF4800">条件均分 0.582 → 0.449</text>
<text x="6" y="139" font-size="9.5" fill="#6E6E73">综合分 0.2963 → 0.2691</text>
<g class="pa-drop"><rect x="232" y="112" width="82" height="19" rx="9.5" fill="#FFF6EE" stroke="#FFD5B0" stroke-width="1"/><text x="273" y="125" text-anchor="middle" font-size="8.5" font-weight="600" fill="#BF4800">条件画质 −23% ↓</text></g>
</g>
</svg>
<p class="pa-panel-note"><span class="pa-note-key">症状：</span>渲染 23.92s 动辄超时、<code>lp</code> 恒为 0.00、条件画质 −23%</p>
</div>
<div class="pa-panel pa-panel--local">
<div class="pa-panel-label pa-panel-label--local"><span class="pa-dot pa-dot--local" aria-hidden="true"></span><span>本地 RTX 4050 · 解耦 PPO</span></div>
<svg class="pa-panel-svg" viewBox="0 0 320 156" role="img" aria-label="本地 RTX 4050 动画：本地 HTTP 缓存加 D3D11 让渲染降到 1.15 秒；lstrip 修复让大于号 B 通过校验，logprob 命中率 99.7% 到 100%；Step 20 综合分 0.6020，编译率 86.7%">
<g class="pa-row pa-row-1">
<text x="6" y="13" font-size="10" fill="#424245">① 渲染 · 本地 HTTP + D3D11</text>
<text x="314" y="13" text-anchor="end" font-size="11" font-weight="600" fill="#0066CC">1.15s</text>
<rect x="6" y="21" width="238" height="9" rx="4.5" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/>
<g transform="translate(6,21)"><rect class="pa-bar-l" x="0" y="0" width="5" height="9" rx="2.5" fill="#0071E3"/></g>
<g class="pa-badge"><rect x="20" y="18" width="32" height="15" rx="7.5" fill="#E8F2FE" stroke="#B9D6F8" stroke-width="1"/><text x="36" y="28.5" text-anchor="middle" font-size="8.5" font-weight="600" fill="#0066CC">20×</text></g>
<line x1="244" y1="19" x2="244" y2="32" stroke="#BDBDC2" stroke-width="1.2" stroke-dasharray="2 2"/>
<text x="244" y="42" text-anchor="end" font-size="8.5" fill="#86868B">60s 超时线</text>
</g>
<g class="pa-row pa-row-2">
<text x="6" y="59" font-size="10" fill="#424245">② logprobs · lstrip("&gt;* ") 放行</text>
<g transform="translate(6,68)"><g class="pa-chip-l"><rect x="0" y="0" width="30" height="19" rx="4" fill="#FFF6EE" stroke="#BF4800" stroke-width="1.1"/><text x="15" y="13.5" text-anchor="middle" font-family="var(--mono)" font-size="10" font-weight="600" fill="#BF4800">&gt;B</text></g></g>
<rect x="56" y="66" width="44" height="23" rx="6" fill="#F5F5F7" stroke="#BDBDC2" stroke-width="1"/>
<rect class="pa-gate-glow" x="56" y="66" width="44" height="23" rx="6" fill="#E8F2FE" stroke="#0071E3" stroke-width="1.2"/>
<text x="78" y="81" text-anchor="middle" font-size="8" fill="#1D1D1F">lstrip</text>
<text class="pa-check-l" x="144" y="82" font-size="11" font-weight="700" fill="#0071E3">✓</text>
<text x="314" y="80" text-anchor="end" font-size="12" font-weight="600" fill="#0066CC">lp 99.7%–100%</text>
<text x="314" y="93" text-anchor="end" font-size="8.5" fill="#86868B">used_logprobs=True</text>
</g>
<g class="pa-row pa-row-3">
<text x="6" y="108" font-size="10" fill="#424245">③ 结果 · 本地 Step 0→30</text>
<text x="6" y="125" font-size="10.5" font-weight="600" fill="#0066CC">Step 20 综合分 0.6020</text>
<text x="6" y="139" font-size="9.5" fill="#6E6E73">编译率 86.7% · 条件均分 0.694</text>
<g transform="translate(214,140)"><rect class="pa-b pa-b1" x="0" y="-8" width="13" height="8" rx="2" fill="#AEAEB2"/></g>
<g transform="translate(234,140)"><rect class="pa-b pa-b2" x="0" y="-17" width="13" height="17" rx="2" fill="#6EA8E8"/></g>
<g transform="translate(254,140)"><rect class="pa-b pa-b3" x="0" y="-32" width="13" height="32" rx="2" fill="#0071E3"/></g>
<g transform="translate(274,140)"><rect class="pa-b pa-b4" x="0" y="-22" width="13" height="22" rx="2" fill="#6EA8E8"/></g>
<text class="pa-peak" x="260" y="102" text-anchor="middle" font-size="9" font-weight="700" fill="#0066CC">0.6020</text>
<text x="220" y="150" text-anchor="middle" font-size="7.5" fill="#86868B">0</text>
<text x="240" y="150" text-anchor="middle" font-size="7.5" fill="#86868B">10</text>
<text x="260" y="150" text-anchor="middle" font-size="7.5" fill="#86868B">20</text>
<text x="280" y="150" text-anchor="middle" font-size="7.5" fill="#86868B">30</text>
</g>
</svg>
<p class="pa-panel-note"><span class="pa-note-key">修复：</span>本地静态缓存 + D3D11、<code>lstrip</code> 放行、解耦 PPO + 质量门控</p>
</div>
</div>
<p class="pa-caption" aria-live="off"><span class="pa-cap pa-cap-1">阶段 1 · 渲染：内联 1.05 MB JS 走 <code>set_content</code> 要 23.92s，本地 HTTP 静态缓存 + D3D11 只要 1.15s（20×）</span><span class="pa-cap pa-cap-2">阶段 2 · logprobs：<code>&gt;B</code> 被 <code>len(tok)==1</code> 拦下，<code>lp</code> 恒为 0.00；改用 <code>lstrip("&gt;* ")</code> 后命中率 99.7%–100%</span><span class="pa-cap pa-cap-3">阶段 3 · 结果：Colab 条件画质 0.582→0.449；本地解耦 PPO 在 Step 20 拿到 0.6020 / 编译率 86.7%</span></p>
<div class="pa-shift">
<div class="pa-shift-head">
<span>环节</span>
<span class="pa-shift-head--colab">Colab CPU · 早期 30 步</span>
<span class="pa-shift-head--local">本地 RTX 4050 · 解耦 PPO</span>
</div>
<div class="pa-shift-row">
<span class="pa-shift-dim">渲染</span>
<span class="pa-shift-cell"><span class="pa-shift-tag pa-shift-tag--colab">Colab</span>内联 1 MB JS → <code>23.92s</code>，复杂笔触直接超时</span>
<span class="pa-shift-cell"><span class="pa-shift-tag pa-shift-tag--local">本地</span>本地 HTTP 缓存 + D3D11 → <code>1.15s</code>（提速 20×）</span>
</div>
<div class="pa-shift-row">
<span class="pa-shift-dim">奖励信号</span>
<span class="pa-shift-cell"><span class="pa-shift-tag pa-shift-tag--colab">Colab</span><code>&gt;B</code> 被 <code>len(tok)==1</code> 拦截，<code>lp=0.00</code>，只有排序分</span>
<span class="pa-shift-cell"><span class="pa-shift-tag pa-shift-tag--local">本地</span><code>lstrip("&gt;* ")</code> 放行，<code>lp 99.7%–100%</code>，连续期望分接通</span>
</div>
<div class="pa-shift-row">
<span class="pa-shift-dim">训练结果</span>
<span class="pa-shift-cell"><span class="pa-shift-tag pa-shift-tag--colab">Colab</span>编译率 53.3%→60.0%，条件均分 <code>0.582→0.449</code>（模型写短代码交卷）</span>
<span class="pa-shift-cell"><span class="pa-shift-tag pa-shift-tag--local">本地</span>Step 20 综合分 <code>0.6020</code>，编译率 <code>86.7%</code>，条件均分稳在 <code>0.694</code></span>
</div>
</div>
<figcaption>Figure A. 动画对照：早期 Colab CPU 实验与本地 RTX 4050 重构在渲染耗时、Verifier logprobs 与 Held-out 结果三个环节的差异（10 秒循环，依次高亮三行）。数据取自本文正文。</figcaption>
</figure>

<figure>
  <img src="/assets/images/paint_rl_glm5p3/fig1_hero_gallery.webp" alt="VeriPaint-RL 微调后的 GLM 5.3 Flash 生成的 9 幅精选水彩画" width="1440" height="1520" loading="lazy" decoding="async" />
  <figcaption>Figure 1. 本地实验前 30 步产出的 9 幅精选 <code>p5.brush</code> 水彩画。旧评估器曾将它们都评为 1.00，但由于 <code>evaluator_max_tokens=1024</code> 导致大量评估调用截断，这些分数需要复核。珊瑚桃、蓝紫葡萄、炭灰向日葵、蓝紫热气球与天蓝葡萄均出自 Step 30。</figcaption>
</figure>

## Colab 基线里，编译率和画质背离

在 Colab 的 30 步 GRPO 里，编译通过率从 33.3% 升到 60.0%。如果只看这条曲线，很容易以为训练在按计划走。可从 Step 20 到 Step 30，综合分从 `0.2963` 降到 `0.2691`，编译成功的画作均分从 `0.582` 降到 `0.449`，平均代码长度也从 4,358 字符缩到 3,184 字符。失败日志里反复出现这两类报错。

```text
TimeoutError: Page.set_content: Timeout 60000ms exceeded
Uncaught SyntaxError: Failed to execute 'write' on 'Document': missing )
```

Colab 用 CPU 上的 SwiftShader 跑 Chromium。每次渲染都用 `page.set_content()` 内联 1.05 MB 的 `p5.min.js` 和 36 KB 的 `p5.brush.js`。复杂笔触更容易超时，超时就得零分。代码变短、通过率上升、条件画质下降，都符合一种解释：在这个环境里，少画几笔更容易拿到奖励。与此同时，训练日志的 `lp=0.00` 持续了整整 30 步，验证器始终没用上 `top_logprobs`。[Reward Hacking 综述](#ref-rh-survey)

## 渲染从 23.92 秒降到 1.15 秒

本地版 `local_paint_rl` 在 `127.0.0.1` 的随机端口启动 `ThreadingHTTPServer`，用 `immutable` 缓存两个 JS 文件。Chromium 用 `page.goto()` 加载画布，通过 `context.route("**/*", ...)` 拦截外部请求，并用 `pixelDensity(1)` 固定像素密度。Windows 优先用 ANGLE D3D11 跑硬件 WebGL，失败时回退 SwiftShader。

```text
[Render] OK=True | mode=GPU (D3D11 ANGLE) | brush_calls=10 | time=1.15s | err=None
```

同样的画布和 10 次 `brush.*` 调用，在 Colab CPU 上耗时 23.92 秒，在本地耗时 1.15 秒。这是静态资源缓存和硬件渲染一起改动后的耗时。迁移后，浏览器超时很少再出现在训练日志里。

## 一个尖括号让评分退回离散档位

最初的 `top_logprobs=20` 超过了视觉端点的 `--max-logprobs=5` 上限。HTTP 400 被兜底逻辑吞掉，请求随即降级为 `logprobs=False`。我们改成请求 5 个候选，并显式按 `5 → 2 → None` 回退。请求成功了，评分器却仍报 `used_logprobs=False`。

```text
HTTP Request: POST /inference/v1/chat/completions "HTTP/1.1 200 OK"
[Verifier] OK | score_A=0.9473684210526316 | used_logprobs=False | lp_cap=5
```

我们打印了 `choices[0].logprobs.content`。服务端确实返回了候选概率，排在最前面的 token 是 `>B`。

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

GLM-5.3-Flash 的 BPE 分词器把 XML 标签末尾的 `>` 和档位字母合成了一个 token。解析器按字符数检查候选，所有带尖括号的档位都在这里被丢掉。

```python
tok = str(cand.get("token", "")).strip().upper()
if len(tok) == 1 and tok in val_map:   # len('>B') == 2 -> 全军覆没！
    weights[tok] = max(weights.get(tok, -1e9), lp)
```

<figure class="pb-anim tex2jax_ignore" aria-labelledby="pb-anim-title">
<style>
.pb-anim{margin:1.8rem 0 2rem;padding:1.1rem 0 0;border-top:1.5px solid var(--border-2);border-bottom:1px solid var(--border-2);background:transparent;overflow-wrap:normal}
.pb-anim-title{margin:0 0 .7rem;font-family:var(--display);font-size:1.02rem;font-weight:600;line-height:1.38;letter-spacing:-0.02em;color:var(--ink)}
.pb-svg{display:block;width:100%;height:auto;margin:0 0 .45rem;overflow:visible}
.pb-caption{display:grid;margin:0 0 .55rem;font-size:.86rem;line-height:1.6;color:var(--muted-strong)}
.pb-caption>span{grid-area:1/1;opacity:0}
.pb-cap-3{opacity:1}
.pb-cap-1{animation:pb-cap-1 10s linear infinite !important}
.pb-cap-2{animation:pb-cap-2 10s linear infinite !important}
.pb-cap-3{animation:pb-cap-3 10s linear infinite !important}
@keyframes pb-cap-1{0%,31%{opacity:1}34%,100%{opacity:0}}
@keyframes pb-cap-2{0%,34%{opacity:0}37%,64%{opacity:1}67%,100%{opacity:0}}
@keyframes pb-cap-3{0%,67%{opacity:0}70%,100%{opacity:1}}
.pb-anim figcaption{padding:.65rem 0 .85rem;border-top:1px solid var(--border);font-size:.84rem;line-height:1.6;color:var(--muted-strong)}
.pb-fly{transform:translate(0,0);opacity:0;animation:pb-fly-x 10s linear infinite,pb-fly-o 10s linear infinite !important}
@keyframes pb-fly-x{0%,36%{transform:translate(0,0)}42%,43%{transform:translate(-101px,30px)}44.5%{transform:translate(-96px,30px)}46%{transform:translate(-103px,30px)}47.5%{transform:translate(-99px,30px)}49%,66%{transform:translate(-101px,30px)}69.5%,100%{transform:translate(0,0)}}
@keyframes pb-fly-o{0%,35%{opacity:0}36%,66%{opacity:1}69%,100%{opacity:0}}
.pb-top4{opacity:1;animation:pb-top4 10s linear infinite !important}
@keyframes pb-top4{0%,35%{opacity:1}37%,68%{opacity:0}71%,100%{opacity:1}}
.pb-gate-bug{opacity:0;animation:pb-gate-bug 10s linear infinite !important}
@keyframes pb-gate-bug{0%,40%{opacity:0}43%,65%{opacity:1}68%,100%{opacity:0}}
.pb-gate-fix{opacity:1;animation:pb-gate-fix 10s linear infinite !important}
@keyframes pb-gate-fix{0%,67%{opacity:0}71%,100%{opacity:1}}
.pb-rule-bug{opacity:0;animation:pb-rule-bug 10s linear infinite !important}
@keyframes pb-rule-bug{0%,66%{opacity:1}70%,100%{opacity:0}}
.pb-rule-fix{opacity:1;animation:pb-rule-fix 10s linear infinite !important}
@keyframes pb-rule-fix{0%,66%{opacity:0}70%,100%{opacity:1}}
.pb-card-bad{opacity:0;animation:pb-card-bad 10s linear infinite !important}
@keyframes pb-card-bad{0%,38%{opacity:0}42%,65%{opacity:1}69%,100%{opacity:0}}
.pb-card-good{opacity:1;animation:pb-card-good 10s linear infinite !important}
@keyframes pb-card-good{0%,68%{opacity:0}72%,100%{opacity:1}}
.pb-bar{transform-origin:0 0;transform:scaleX(1);animation:pb-bar 10s linear infinite !important}
@keyframes pb-bar{0%{transform:scaleX(0)}2%{transform:scaleX(0)}14%{transform:scaleX(1)}100%{transform:scaleX(1)}}
.pb-row-b{opacity:1;animation:pb-row-b 10s linear infinite !important}
@keyframes pb-row-b{0%,38%{opacity:1}42%,65%{opacity:.3}70%,100%{opacity:1}}
.pb-bad{opacity:0;animation:pb-bad 10s linear infinite !important}
@keyframes pb-bad{0%,64%{opacity:1}68%,100%{opacity:0}}
.pb-good{opacity:1;animation:pb-good 10s linear infinite !important}
@keyframes pb-good{0%,69%{opacity:0}73%,100%{opacity:1}}
@media print{.pb-anim *{animation:none !important;transition:none !important}}
</style>
<p class="pb-anim-title" id="pb-anim-title">&gt;B 如何吃掉 30 步的 logprobs：一个合并 token 的拦截与放行</p>
<svg class="pb-svg" viewBox="0 0 680 232" role="img" aria-label="BPE 合并 token 动画：模型输出的 token 序列中，闭尖括号与字母 B 合并为单个 token。解析器 len(tok)==1 校验把两个字符的 token 拦下，top-5 概率全部丢弃，logprob 命中率 0.00、used_logprobs 为 False；改用 lstrip 归一后 token 通过校验，命中率变为 99.7% 到 100%，score_A 变为连续期望分 0.934">
<text x="8" y="26" font-size="9.5" fill="#6E6E73">模型输出 tokens</text>
<g transform="translate(8,12)"><rect x="0" y="0" width="60" height="22" rx="5" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/><text x="30" y="15" text-anchor="middle" font-family="var(--mono)" font-size="9.5" fill="#424245">&lt;/think&gt;</text></g>
<g transform="translate(72,12)"><rect x="0" y="0" width="20" height="22" rx="5" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/><text x="10" y="15" text-anchor="middle" font-family="var(--mono)" font-size="9.5" fill="#424245">&lt;</text></g>
<g transform="translate(96,12)"><rect x="0" y="0" width="43" height="22" rx="5" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/><text x="21.5" y="15" text-anchor="middle" font-family="var(--mono)" font-size="9.5" fill="#424245">score</text></g>
<g transform="translate(143,12)"><rect x="0" y="0" width="25" height="22" rx="5" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/><text x="12.5" y="15" text-anchor="middle" font-family="var(--mono)" font-size="9.5" fill="#424245">_A</text></g>
<g class="pb-top4" transform="translate(172,12)"><rect x="0" y="0" width="26" height="22" rx="5" fill="#FFF6EE" stroke="#BF4800" stroke-width="1.2"/><text x="13" y="15" text-anchor="middle" font-family="var(--mono)" font-size="9.5" font-weight="600" fill="#BF4800">&gt;B</text></g>
<g transform="translate(202,12)"><rect x="0" y="0" width="25" height="22" rx="5" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/><text x="12.5" y="15" text-anchor="middle" font-family="var(--mono)" font-size="9.5" fill="#424245">&lt;/</text></g>
<g transform="translate(231,12)"><rect x="0" y="0" width="43" height="22" rx="5" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/><text x="21.5" y="15" text-anchor="middle" font-family="var(--mono)" font-size="9.5" fill="#424245">score</text></g>
<g transform="translate(278,12)"><rect x="0" y="0" width="25" height="22" rx="5" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/><text x="12.5" y="15" text-anchor="middle" font-family="var(--mono)" font-size="9.5" fill="#424245">_A</text></g>
<g transform="translate(307,12)"><rect x="0" y="0" width="20" height="22" rx="5" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/><text x="10" y="15" text-anchor="middle" font-family="var(--mono)" font-size="9.5" fill="#424245">&gt;</text></g>
<g transform="translate(331,12)"><rect x="0" y="0" width="60" height="22" rx="5" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/><text x="30" y="15" text-anchor="middle" font-family="var(--mono)" font-size="9.5" fill="#424245">&lt;|user|&gt;</text></g>
<text x="400" y="26" font-size="9" fill="#86868B">← BPE 把 &gt; 和 B 合并成一个 token</text>
<g transform="translate(36,64)">
<rect x="0" y="0" width="96" height="54" rx="8" fill="#F5F5F7" stroke="#BDBDC2" stroke-width="1"/>
<rect class="pb-gate-bug" x="0" y="0" width="96" height="54" rx="8" fill="#FFF6EE" stroke="#BF4800" stroke-width="1.3"/>
<rect class="pb-gate-fix" x="0" y="0" width="96" height="54" rx="8" fill="#E8F2FE" stroke="#0071E3" stroke-width="1.3"/>
<text x="48" y="15" text-anchor="middle" font-size="9" fill="#6E6E73">解析器校验</text>
<text class="pb-rule-bug" x="48" y="31" text-anchor="middle" font-family="var(--mono)" font-size="10" font-weight="600" fill="#1D1D1F">len(tok)==1</text>
<text class="pb-rule-fix" x="48" y="31" text-anchor="middle" font-family="var(--mono)" font-size="10" font-weight="600" fill="#1D1D1F">lstrip("&gt;* ")</text>
<text x="48" y="46" text-anchor="middle" font-size="8.5" fill="#86868B">tok in val_map</text>
</g>
<line x1="134" y1="91" x2="152" y2="91" stroke="#BDBDC2" stroke-width="1.2"/>
<path d="M150 87 L156 91 L150 95" fill="none" stroke="#BDBDC2" stroke-width="1.2"/>
<g transform="translate(156,64)">
<rect class="pb-card-bad" x="0" y="0" width="244" height="54" rx="8" fill="#FFF6EE" stroke="#FFD5B0" stroke-width="1"/>
<rect class="pb-card-good" x="0" y="0" width="244" height="54" rx="8" fill="#E8F2FE" stroke="#B9D6F8" stroke-width="1"/>
<g class="pb-card-bad">
<text x="44" y="20" font-size="11" font-weight="600" fill="#BF4800">✗ &gt;B 被丢弃</text>
<text x="44" y="36" font-size="9" fill="#424245">weights 为空 → lp = 0.00</text>
<text x="44" y="48" font-size="8.5" fill="#86868B">used_logprobs=False（30 步全程）</text>
</g>
<g class="pb-card-good">
<text x="44" y="20" font-size="11" font-weight="600" fill="#0066CC">✓ &gt;B 解析为 B</text>
<text x="44" y="36" font-size="9" fill="#424245">权重进入期望分 → score_A 0.934</text>
<text x="44" y="48" font-size="8.5" fill="#86868B">used_logprobs=True · lp 99.7%–100%</text>
</g>
</g>
<g transform="translate(172,12)"><g class="pb-fly"><rect x="0" y="0" width="26" height="22" rx="5" fill="#FFF6EE" stroke="#BF4800" stroke-width="1.2"/><text x="13" y="15" text-anchor="middle" font-family="var(--mono)" font-size="9.5" font-weight="600" fill="#BF4800">&gt;B</text></g></g>
<rect x="410" y="44" width="262" height="116" rx="8" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/>
<text x="420" y="60" font-size="9.5" font-weight="600" fill="#424245">choices[0].logprobs · top-5</text>
<g class="pb-row-b">
<text x="420" y="80" font-family="var(--mono)" font-size="9.5" font-weight="600" fill="#BF4800">&gt;B</text>
<g transform="translate(444,72)"><rect class="pb-bar" x="0" y="0" width="184" height="8" rx="4" fill="#BF4800"/></g>
<text x="664" y="80" text-anchor="end" font-size="8.5" font-weight="600" fill="#BF4800">-0.0004</text>
</g>
<text x="420" y="96" font-family="var(--mono)" font-size="9.5" fill="#424245">&gt;A</text>
<g transform="translate(444,88)"><rect class="pb-bar" x="0" y="0" width="2" height="8" rx="1" fill="#BDBDC2"/></g>
<text x="664" y="96" text-anchor="end" font-size="8.5" fill="#6E6E73">-9.25</text>
<text x="420" y="112" font-family="var(--mono)" font-size="9.5" fill="#424245">&gt;C</text>
<g transform="translate(444,104)"><rect class="pb-bar" x="0" y="0" width="2" height="8" rx="1" fill="#BDBDC2"/></g>
<text x="664" y="112" text-anchor="end" font-size="8.5" fill="#6E6E73">-9.38</text>
<text x="420" y="128" font-family="var(--mono)" font-size="9.5" fill="#424245">&gt;</text>
<g transform="translate(444,120)"><rect class="pb-bar" x="0" y="0" width="2" height="8" rx="1" fill="#BDBDC2"/></g>
<text x="664" y="128" text-anchor="end" font-size="8.5" fill="#6E6E73">-9.38</text>
<text x="420" y="144" font-family="var(--mono)" font-size="9.5" fill="#424245">&gt;D</text>
<g transform="translate(444,136)"><rect class="pb-bar" x="0" y="0" width="2" height="8" rx="1" fill="#BDBDC2"/></g>
<text x="664" y="144" text-anchor="end" font-size="8.5" fill="#6E6E73">-10.13</text>
<rect x="8" y="174" width="664" height="40" rx="8" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/>
<text x="22" y="188" font-size="8.5" fill="#6E6E73">logprob 命中率</text>
<text class="pb-bad" x="22" y="205" font-size="12" font-weight="600" fill="#BF4800">0.00</text>
<text class="pb-good" x="22" y="205" font-size="12" font-weight="600" fill="#0066CC">99.7%–100%</text>
<text x="246" y="188" font-size="8.5" fill="#6E6E73">used_logprobs</text>
<text class="pb-bad" x="246" y="205" font-size="12" font-weight="600" fill="#BF4800">False</text>
<text class="pb-good" x="246" y="205" font-size="12" font-weight="600" fill="#0066CC">True</text>
<text x="468" y="188" font-size="8.5" fill="#6E6E73">score_A</text>
<text class="pb-bad" x="468" y="205" font-size="12" font-weight="600" fill="#BF4800">0.947（仅排序）</text>
<text class="pb-good" x="468" y="205" font-size="12" font-weight="600" fill="#0066CC">0.934（连续期望分）</text>
</svg>
<p class="pb-caption" aria-live="off"><span class="pb-cap pb-cap-1">阶段 1 · 分词：GLM-5.3-Flash 的 BPE 把 XML 的 <code>&gt;</code> 和字母 <code>B</code> 合并成了单个 token <code>&gt;B</code></span><span class="pb-cap pb-cap-2">阶段 2 · 校验：<code>len(tok) == 1</code> 不认两个字符的 <code>&gt;B</code>，top-5 概率全被丢弃，30 步里 <code>lp</code> 恒为 0.00</span><span class="pb-cap pb-cap-3">阶段 3 · 修复：<code>lstrip("&gt;* ")</code> 把 <code>&gt;B</code> 归一为 <code>B</code>，连续期望分接通，命中率稳定在 99.7%–100%</span></p>
<figcaption>Figure B. 动画：<code>&gt;B</code> 合并 token 如何让 Verifier 的 top-5 概率全部失效，以及一行 <code>lstrip</code> 修复如何把 logprob 命中率从 0% 拉回 99.7%–100%。日志数值取自本节 smoke test 输出。</figcaption>
</figure>

先用 `raw_tok.lstrip(">* ").strip()` 去掉前缀，再校验档位。重跑 smoke test，评分器用上了候选 token 的概率。

```text
[Verifier] OK | score_A=0.9344678722882162 | used_logprobs=True | lp_cap=5
```

随后 30 步训练的 `env/all/scorer/logprob_frac` 保持在 99.7%–100%。训练此时用的是各档位概率加权的连续期望分，日志能直接看出有多少样本走了这条路径。

## 编译和画质分开算

早期奖励把编译、代码长度和画质合成一个分数，再统一做组内中心化。编译失败的样本把组均值拉低时，一张能编译但画得很差的图也可能拿到正优势。若组里只有一张图编译成功，这个问题更明显，因为没有同组画作可比较。

图中的两组示例说明了这个问题：低质量的成功样本也得到了正优势，训练会鼓励它继续输出。

<figure>
  <img src="/assets/images/paint_rl_glm5p3/fig5_decoupled_advantage.webp" alt="朴素 GRPO Advantage 与解耦加质量门控 Advantage 的对比" width="1440" height="528" loading="lazy" decoding="async" />
  <figcaption>Figure 2. 两种 Advantage 计算方式的直观对比。Case A（两败一平庸一优秀）中，朴素 GRPO 误把平庸画作（q=0.40）推为 +0.13，解耦后回到 −0.01；Case B（三败一低分独苗）中，质量门控把 q=0.20 的退化独苗从 +0.21 压至 −0.11，切断了“只要能跑起来就能涨分”的捷径。</figcaption>
</figure>

于是我们把优势拆成编译和画质两部分。画质只在编译成功的样本之间中心化，单个成功样本则用 A–T 评分器的绝对分和基准分比较。

$$a_i^{\text{comp}} = w_c \cdot \Big((c_i - \bar{c}) + \lambda_l (l_i - \bar{l})\Big)$$

$$a_i^{\text{qual}} = \begin{cases} w_q \cdot (q_i - \bar{q}_{\text{compiled}}), & c_i = 1 \text{ 且 } \lvert \mathcal{C} \rvert \ge 2 \\ w_q \cdot \alpha_{\text{solo}} \cdot (q_i - 0.5), & c_i = 1 \text{ 且 } \lvert \mathcal{C} \rvert = 1 \\ 0, & c_i = 0 \end{cases}$$

其中 $w_c = 0.25$、$w_q = 0.75$、$\lambda_l = 0.30$、$\alpha_{\text{solo}} = 0.50$。

画质低于 `0.35` 时，质量门控会阻止低质量图仅凭成功编译得到正优势。

训练同时改为 PPO，裁剪阈值为 `0.8 / 1.2`，学习率从 `2.5e-5` 衰减到 `1.0e-5`，并做 3 步 warmup。正式 RL 前，用通过编译且评分不低于 `0.55` 的样本做 RFT 预热。这些改动一起上线，本轮实验只能评价整套方案的效果。

留出集交给第三方 `deepseek-v4p1-flash` 评估，同时记录总体分数和编译成功样本的条件均分。

## Step 20 的峰值仍待复核

修复渲染和 logprobs，再拆开优势计算后，Step 20 的综合分达到 `0.6020`，编译率为 `86.7%`。下面保留旧评估器的检查点读数。

| Step | Checkpoint | Held-out 综合分 ↑ | 编译通过率 ↑ | 条件均分 ↑ | 样本数 |
| ---: | --- | ---: | ---: | ---: | ---: |
| 0 | `step-0000` (Base) | `0.4516` | `64.0%` | `0.7056` | 75 |
| 0 | `rft-warmup` | `0.4365` | `64.0%` | `0.6821` | 75 |
| 10 | `step-0010` | `0.5057` | `74.7%` | `0.6772` | 75 |
| **20** | **`step-0020`** | **`0.6020`** | **`86.7%`** | **`0.6946`** | 75 |
| 30 | `step-0030` | `0.5370` | `77.3%` | `0.6944` | 75 |

<figure>
  <img src="/assets/images/paint_rl_glm5p3/fig3_colab_vs_local_heldout.webp" alt="Colab CPU 与本地 RTX 4050 在前 30 步上的三项核心指标对比" width="1440" height="461" loading="lazy" decoding="async" />
  <figcaption>Figure 3. Colab CPU（<code>lp=0%</code>，<code>60s</code> 超时）与本地 RTX 4050（<code>lp=100%</code>，解耦 PPO）在前 30 步上的并排对比。（注：两者使用不同独立评审与渲染环境，重点看各自趋势：Colab 阶段在 Step 20→30 出现明显的条件质量滑坡 <code>0.582 → 0.449</code>，而本地解耦方案的条件画质始终稳在 <code>0.694</code> 左右。）</figcaption>
</figure>

训练集编译率到过 `90%–93%`，截断率通常在 `0%–3%`。留出集 Step 30 的综合分则回落到 `0.5370`，编译率降到 `77.3%`，因此峰值没有延续。

下面是同一批留出提示词的精选画作。选图能展示变化，旧评估器给出的分数还需要复核。

<figure>
  <img src="/assets/images/paint_rl_glm5p3/fig2_before_after.webp" alt="Held-out 提示词在 Base (Step 0) 与 Step 30 上的画作并排对比" width="1440" height="647" loading="lazy" decoding="async" />
  <figcaption>Figure 4. 5 个 Held-out 提示词在 Step 0（上行）与 Step 30（下行）上的最好画作横向对比。<strong>第一列（Golden Sunflower）</strong>最直观地暴露了旧评测预算的盲区：Step 0 只画了一根光秃秃的绿竖线，却因推理链截断被旧 <code>max_tokens=1024</code> 误标为 <code>1.00*</code>；而 Step 30 画出了饱满的金黄向日葵。<strong>第三列（Crimson Rose）</strong>从散落的红圆点与方框变成了分层柔和的水彩红玫瑰。</figcaption>
</figure>

旧评估器的 `evaluator_max_tokens=1024` 太低，导致 `failed_frac=61%–71%`。缺少 `<score>` 的调用会回退到 `0.5` 或被排除。Base 画面只剩一条绿线，却显示 `1.00`，正是这个问题。健康区间 PNG 已保存在本地，计划将上限调到 `4096` 后离线重评，修正结果目前尚未得到。

## Step 30 后，续训为什么坍缩

我们原想继续推到 80 步。Step 30 之后，长序列先触发训练超时，恢复训练又丢失了 AdamW 状态。后半程的曲线记录了这次失败。

<figure class="pt-anim tex2jax_ignore" aria-labelledby="pt-anim-title">
<style>
.pt-anim{margin:1.8rem 0 2rem;padding:1.1rem 0 0;border-top:1.5px solid var(--border-2);border-bottom:1px solid var(--border-2);background:transparent;overflow-wrap:normal}
.pt-anim-title{margin:0 0 .7rem;font-family:var(--display);font-size:1.02rem;font-weight:600;line-height:1.38;letter-spacing:-0.02em;color:var(--ink)}
.pt-svg{display:block;width:100%;height:auto;margin:0 0 .45rem;overflow:visible}
.pt-caption{display:grid;margin:0 0 .55rem;font-size:.86rem;line-height:1.6;color:var(--muted-strong)}
.pt-caption>span{grid-area:1/1;opacity:0}
.pt-cap-3{opacity:1}
.pt-cap-1{animation:pt-cap-1 10s linear infinite !important}
.pt-cap-2{animation:pt-cap-2 10s linear infinite !important}
.pt-cap-3{animation:pt-cap-3 10s linear infinite !important}
@keyframes pt-cap-1{0%,43%{opacity:1}46%,100%{opacity:0}}
@keyframes pt-cap-2{0%,45%{opacity:0}48%,59%{opacity:1}62%,100%{opacity:0}}
@keyframes pt-cap-3{0%,61%{opacity:0}64%,100%{opacity:1}}
.pt-anim figcaption{padding:.65rem 0 .85rem;border-top:1px solid var(--border);font-size:.84rem;line-height:1.6;color:var(--muted-strong)}
.pt-clip-rect{width:600px;animation:pt-clip 10s linear infinite !important}
@keyframes pt-clip{0%{width:0px}88%{width:600px}100%{width:600px}}
.pt-playhead{transform:translateX(600px);animation:pt-play 10s linear infinite !important}
@keyframes pt-play{0%{transform:translateX(0)}88%{transform:translateX(600px)}100%{transform:translateX(600px)}}
.pt-out-normal{opacity:0;animation:pt-out-normal 10s linear infinite !important}
@keyframes pt-out-normal{0%,68%{opacity:1}72%,100%{opacity:0}}
.pt-out-repeat{opacity:1;animation:pt-out-repeat 10s linear infinite !important}
@keyframes pt-out-repeat{0%,69%{opacity:0}73%,100%{opacity:1}}
.pt-alert{opacity:1;animation:pt-alert 10s linear infinite !important}
@keyframes pt-alert{0%,69%{opacity:0}73%,100%{opacity:1}}
@media print{.pt-anim *{animation:none !important;transition:none !important}}
</style>
<p class="pt-anim-title" id="pt-anim-title">65 步训练动力学：健康上升、冷 AdamW 分界与重复复读坍缩</p>
<svg class="pt-svg" viewBox="0 0 680 254" role="img" aria-label="65 步训练动力学时间轴动画：Step 0 到 30 编译率稳定在 70% 到 93%，截断率低于 10%；Step 31 冷 AdamW 续训后，截断率升至 87%，编译率跌至 0% 到 3%，代码长度从 9480 字符骤降至 404 字符，模型输出变成重复坐标循环直到填满 8192 token">
<defs>
<clipPath id="pt-clip"><rect class="pt-clip-rect" x="56" y="0" width="600" height="254"/></clipPath>
</defs>
<line x1="56" y1="12" x2="70" y2="12" stroke="#0071E3" stroke-width="2.2" stroke-linecap="round"/>
<text x="75" y="16" font-size="9.5" fill="#424245">编译率</text>
<line x1="128" y1="12" x2="142" y2="12" stroke="#BF4800" stroke-width="2.2" stroke-linecap="round"/>
<text x="147" y="16" font-size="9.5" fill="#424245">截断率</text>
<line x1="200" y1="12" x2="214" y2="12" stroke="#6E6E73" stroke-width="2" stroke-linecap="round"/>
<text x="219" y="16" font-size="9.5" fill="#424245">代码长度（下）</text>
<line x1="56" y1="35" x2="656" y2="35" stroke="#D2D2D7" stroke-width="1" stroke-dasharray="2 3"/>
<line x1="56" y1="81.5" x2="656" y2="81.5" stroke="#D2D2D7" stroke-width="1" stroke-dasharray="2 3"/>
<line x1="56" y1="128" x2="656" y2="128" stroke="#BDBDC2" stroke-width="1"/>
<text x="50" y="38" text-anchor="end" font-size="8" fill="#86868B">100</text>
<text x="50" y="84.5" text-anchor="end" font-size="8" fill="#86868B">50</text>
<text x="50" y="131" text-anchor="end" font-size="8" fill="#86868B">0</text>
<text x="56" y="142" text-anchor="middle" font-size="8.5" fill="#86868B">0</text>
<text x="148.3" y="142" text-anchor="middle" font-size="8.5" fill="#86868B">10</text>
<text x="240.6" y="142" text-anchor="middle" font-size="8.5" fill="#86868B">20</text>
<text x="332.9" y="142" text-anchor="middle" font-size="8.5" fill="#86868B">30</text>
<text x="425.2" y="142" text-anchor="middle" font-size="8.5" fill="#86868B">40</text>
<text x="517.5" y="142" text-anchor="middle" font-size="8.5" fill="#86868B">50</text>
<text x="609.8" y="142" text-anchor="middle" font-size="8.5" fill="#86868B">60</text>
<text x="656" y="142" text-anchor="middle" font-size="8.5" fill="#86868B">65</text>
<line x1="56" y1="162.4" x2="656" y2="162.4" stroke="#BDBDC2" stroke-width="1" stroke-dasharray="2 2.5"/>
<text x="60" y="159" font-size="8" fill="#86868B">max_code_chars = 8,000</text>
<line x1="56" y1="196" x2="656" y2="196" stroke="#D2D2D7" stroke-width="1"/>
<g clip-path="url(#pt-clip)">
<rect x="342" y="30" width="314" height="170" fill="#FFF6EE" opacity="0.7"/>
<line x1="332.9" y1="28" x2="332.9" y2="200" stroke="#BF4800" stroke-width="1.2" stroke-dasharray="3 2.5"/>
<text x="338" y="16" font-size="9.5" font-weight="600" fill="#BF4800">冷 AdamW 续训（m=0, v=0，无 warmup）</text>
<path d="M56.0,69.4 L65.2,62.9 L74.5,66.6 L83.7,55.5 L92.9,51.7 L102.2,59.2 L111.4,48.0 L120.6,44.3 L129.8,53.6 L139.1,49.9 L148.3,58.2 L157.5,54.5 L166.8,46.2 L176.0,42.4 L185.2,49.9 L194.5,47.1 L203.7,52.7 L212.9,44.3 L222.2,48.0 L231.4,41.5 L240.6,46.2 L249.8,43.4 L259.1,49.0 L268.3,41.5 L277.5,46.2 L286.8,57.3 L296.0,59.2 L305.2,51.7 L314.5,55.5 L323.7,48.0 L332.9,49.9 L342.2,47.1 L351.4,72.2 L360.6,57.3 L369.8,70.3 L379.1,75.0 L388.3,66.6 L397.5,79.6 L406.8,72.2 L416.0,83.4 L425.2,76.8 L434.5,87.1 L443.7,92.7 L452.9,81.5 L462.2,85.2 L471.4,88.0 L480.6,96.4 L489.8,107.5 L499.1,83.4 L508.3,111.3 L517.5,100.1 L526.8,116.8 L536.0,109.4 L545.2,122.4 L554.5,115.0 L563.7,123.3 L572.9,118.7 L582.2,126.1 L591.4,120.6 L600.6,125.2 L609.8,123.3 L619.1,126.1 L628.3,128.0 L637.5,125.2 L646.8,126.1 L656.0,125.2" fill="none" stroke="#0071E3" stroke-width="2.2" stroke-linejoin="round" stroke-linecap="round"/>
<path d="M56.0,128.0 L102.2,127.1 L148.3,126.1 L194.5,124.3 L240.6,125.2 L286.8,122.4 L314.5,119.6 L332.9,123.3 L342.2,125.2 L351.4,122.4 L360.6,124.3 L369.8,120.6 L379.1,123.3 L388.3,116.8 L397.5,122.4 L406.8,115.0 L416.0,120.6 L425.2,118.7 L434.5,113.1 L443.7,120.6 L452.9,115.0 L462.2,111.3 L471.4,106.6 L480.6,102.0 L489.8,95.4 L499.1,100.1 L508.3,88.9 L517.5,92.7 L526.8,79.6 L536.0,85.2 L545.2,74.1 L554.5,81.5 L563.7,68.5 L572.9,61.0 L582.2,48.0 L591.4,57.3 L600.6,53.6 L609.8,66.6 L619.1,59.2 L628.3,53.6 L637.5,49.9 L646.8,55.5 L656.0,58.2" fill="none" stroke="#BF4800" stroke-width="2.2" stroke-linejoin="round" stroke-linecap="round"/>
<path d="M56.0,177.1 L65.2,177.9 L74.5,177.6 L102.2,176.7 L129.8,177.5 L148.3,175.4 L166.8,173.5 L185.2,176.3 L203.7,174.2 L222.2,175.4 L240.6,171.2 L259.1,169.5 L277.5,170.4 L296.0,167.9 L314.5,168.7 L332.9,162.8 L342.2,156.2 L351.4,164.9 L369.8,166.6 L388.3,164.1 L406.8,168.3 L425.2,167.4 L443.7,164.1 L462.2,165.3 L480.6,169.1 L489.8,172.5 L499.1,176.7 L508.3,175.0 L517.5,180.0 L526.8,178.4 L536.0,183.4 L545.2,185.1 L554.5,182.6 L563.7,187.6 L572.9,188.4 L582.2,191.0 L591.4,189.7 L600.6,192.2 L609.8,191.4 L619.1,193.1 L628.3,193.9 L637.5,193.5 L646.8,194.3 L656.0,194.3" fill="none" stroke="#6E6E73" stroke-width="1.8" stroke-linejoin="round" stroke-linecap="round"/>
<text x="346" y="151" font-size="9" fill="#424245">9,480 字符 · 100k token 超时</text>
<text x="650" y="186" text-anchor="end" font-size="9" font-weight="600" fill="#BF4800">404 字符</text>
</g>
<g transform="translate(56,0)"><g class="pt-playhead"><line x1="0" y1="30" x2="0" y2="200" stroke="#1D1D1F" stroke-width="1.2" opacity="0.6"/><circle cx="0" cy="30" r="3" fill="#1D1D1F"/></g></g>
<rect x="56" y="206" width="600" height="42" rx="6" fill="#F5F5F7" stroke="#D2D2D7" stroke-width="1"/>
<rect x="56" y="206" width="4" height="42" rx="2" fill="#AEAEB2"/>
<rect class="pt-alert" x="56" y="206" width="600" height="42" rx="6" fill="#FFF6EE" stroke="#FFD5B0" stroke-width="1"/>
<rect class="pt-alert" x="56" y="206" width="4" height="42" rx="2" fill="#BF4800"/>
<g class="pt-out-normal">
<text x="72" y="224" font-family="var(--mono)" font-size="10" fill="#424245">brush.wash(0.20, 0.35); brush.blend(0.6); brush.stroke(...);  // 正常水彩代码</text>
<text x="72" y="240" font-size="9" fill="#6E6E73">Step 1–31 · 平均代码长度 4,491 → 9,480 字符，长度本身尚未失控</text>
</g>
<g class="pt-out-repeat">
<text x="72" y="224" font-family="var(--mono)" font-size="10" font-weight="600" fill="#BF4800">[73.8,-11.3], [73.8,-11.3], [73.8,-11.3], [73.7,-11.3], [73.6,-11.3], ...</text>
<text x="72" y="240" font-size="9" fill="#6E6E73">Step 55 · 已复读 21,263 字符，直到填满 max_tokens=8192；Step 62 全军覆没（0 编译、0 次 Verifier 调用）</text>
</g>
</svg>
<p class="pt-caption" aria-live="off"><span class="pt-cap pt-cap-1">阶段 1 · Step 0–30 健康区间：编译率稳居 70%–93%，截断率低于 10%，Held-out 在 Step 20 冲到 0.6020</span><span class="pt-cap pt-cap-2">阶段 2 · Step 31 冷 AdamW 续训（m=0, v=0，无 warmup）：代码长度已涨到 9,480 字符，100k token 一次压垮 forward_backward</span><span class="pt-cap pt-cap-3">阶段 3 · Step 31–65 重复复读坍缩：截断率飙到 87%，编译率跌到 0%–3%，代码长度从 9,480 字符骤降至 404 字符</span></p>
<figcaption>Figure C. 动画：65 步训练动力学示意（曲线按文中关键节点绘制，非逐 step 原始序列；完整逐 step 数据见 Figure 5）。Step 30 后冷 AdamW 续训引发重复复读坍缩：截断率升至 87%，编译率跌至 0%–3%，平均代码长度从 9,480 字符骤降至 404 字符。</figcaption>
</figure>

<figure>
  <img src="/assets/images/paint_rl_glm5p3/fig4_full_65step_anatomy.webp" alt="VeriPaint-RL 从 Step 1 到 Step 65 的完整动力学解剖：前 30 步健康上升，Step 31 冷 AdamW 续训后陷入重复复读坍缩" width="1440" height="891" loading="lazy" decoding="async" />
  <figcaption>Figure 5. 完整 65 步训练动力学解剖（红色虚线为 Step 30 后切换至冷 AdamW 续训的分界线）。左侧健康区间内编译率稳居 70%–93%、截断率低于 10%、Verifier logprob 命中率几乎全程 100%；右侧续训后，截断率升至 87%，编译率坍缩到 0%–3%，平均代码长度从 9,480 字符骤降至 404 字符。</figcaption>
</figure>

### 长代码超时

Step 31 左右，平均代码长度从 `4,491` 字符涨到 `9,480`，`length_ok` 降至 `23.3%`。长序列一次提交超过 `100k tokens` 后触发超时，原因是 loss 按 token 求和，长序列获得了过大的梯度权重。

Step 32 把 30 条、合计超过 `100k tokens` 的样本一次提交，触发超时。我们改用 `fb_micro_batch_size=6` 分片，启用 `grad_accumulation_normalization="num_loss_tokens"`，并对超长代码加平滑惩罚。

### 检查点要保存优化器状态

托管训练会话和专属 Trainer 使用不同的 checkpoint API。续训时需走 session checkpoint 接口，并将 DCP 优化器状态与模型权重一并保存。只恢复 LoRA 权重会让 AdamW 从零状态启动。
### 冷启动复读

新会话只恢复了 LoRA 权重，没有恢复 AdamW 的一阶、二阶矩，却直接以 `2.1e-5` 学习率续跑。

Step 31–45，编译率从 `87%` 掉到 `43%`，截断率从 `3%` 升到 `23%`。Step 46–65，截断率最高达到 `87%`，编译率跌到 `0%–3%`。Step 62 的 30 条样本全部失败，没有一次 Verifier 调用。

打开 Step 55 的一条原始输出（长度 `21,263` 字符），就能看到坍缩是什么样子：

```text
...[73.8,-11.3], [73.8,-11.3], [73.8,-11.3], [73.7,-11.3], [73.6,-11.3],
[73.5,-11.3], [73.4,-11.3], [73.4,-11.3], [73.5,-11.3], [73.7,-11.3],
[73.9,-11.3], [74.1,-11.3], [74.3,-11.3], [74.5,-11.3], [74.7,-11.3]...
```

模型被困在坐标循环里，直到填满 `max_tokens=8192`，单步耗时从 `363s` 涨到 `1,376s`。我们给冷优化器续训加 5 步 warmup（`3e-6 → min(lr, 1e-5)`），并在连续 3 步截断率达到 `0.45` 或编译率低于 `0.15` 时早停。



### 会话回收

托管会话运行约 8–9 小时后被平台回收，返回 503 和 404。离线重评又遇到 HTTP 412 配额暂停，因此还没有修正后的评分。健康区间的权重、代码、指标和 PNG 已保存在本地。

## 结论和下一步

这次实验支持一个有限结论：把渲染环境和 Verifier 接通，再把编译与画质分开计分，训练到 Step 20 时得到了更高的编译率和综合分。但综合分受评估器截断影响，Step 20 不能当作已确认的画质提升。Step 30 之后的冷启动续训明确失败。

| 问题 | 改动 |
| --- | --- |
| 渲染慢且超时 | 本地静态缓存和 D3D11，23.92 秒降到 1.15 秒 |
| logprobs 解析失效 | 请求 5 个候选并去掉 `>* ` 前缀，命中率回到 99.7%–100% |
| 编译和画质互相污染 | 拆开优势计算，只在成功渲染样本内比较画质，并加低质量门控 |
| 长序列超时与续训复读 | 按 token 数归一化、分片提交，同时保存优化器状态并使用 warmup 和早停 |
| 评分请求截断 | 保存 PNG，待用更高 token 上限离线重评 |

最值得保留的工程结论是三条：静态缓存和 D3D11 让渲染从 `23.92s` 降到 `1.15s`，`lstrip(">* ")` 让 logprob 命中率回到 `99.7%–100%`，保存优化器状态比只保存权重更重要。

下一步先用已存 PNG 做 `max_tokens=4096` 的干净重评，再从健康的 `step-0020` 分叉，并连同 AdamW 状态一起恢复。

---

## 参考文章

<ol class="references">
  <li id="ref-rh-survey">Chen, Y. (2026). <a href="/writing/reward_hacking_survey/">迈向真正的学习：Reward Hacking 综述</a>. <em>ykchen824.github.io</em>.</li>
  <li id="ref-fireworks-2026">Fireworks AI. (2026). <a href="https://docs.fireworks.ai/fine-tuning/training-api/free-training">Free Serverless Training</a>. <em>Fireworks AI Docs</em>.</li>
  <li id="ref-kwok-2026a">Kwok, J., Narreddi, S., &amp; Franz, C. (2026). <a href="https://open-verify.com/open-ended-rl/">Scaling Self-Verification and RL for Open-Ended Tasks</a>. <em>OpenVerify Blog</em>.</li>
  <li id="ref-kwok-2026b">Kwok, J., Li, S., Atreya, P., Liu, Y., Jiang, Y., Finn, C., Pavone, M., Stoica, I., &amp; Mirhoseini, A. (2026b). <a href="https://arxiv.org/abs/2607.05391">LLM-as-a-Verifier: A General-Purpose Verification Framework</a>. <em>arXiv:2607.05391</em>.</li>
  <li id="ref-veripaint-rl-2026">OpenVerify AI. (2026). <a href="https://github.com/OpenVerify-AI/Paint-RL">Paint-RL: Scaling Self-Verification and RL for Open-Ended Tasks (Code)</a>. <em>GitHub</em>.</li>
  <li id="ref-zai-2026">Zhipu AI (zai-org). (2026). <a href="https://huggingface.co/zai-org/GLM-5.3-Flash">GLM-5.3-Flash Model Card</a>. <em>Hugging Face</em>.</li>
</ol>
