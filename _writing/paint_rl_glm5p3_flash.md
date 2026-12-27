---
title: LLM-as-a-Verifier 驱动的开放式水彩绘画 RL
date: 2026-12-27
math: true
summary: 在本地 RTX 4050 上复现并迭代 Paint-RL（微调 GLM-5.3-Flash 学画 p5.brush 水彩）的实战复盘：D3D11 本地渲染把单画耗时从 23.92s 压到 1.15s，修复 >B 合并 token 让 logprob 命中率从 0% 回到 99.7%–100%，解耦 PPO 把 Held-out 推到 0.6020，并复盘冷 AdamW 复读坍缩。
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

OpenVerify 提出的 Paint-RL（[Kwok et al., 2026a](#ref-kwok-2026a)；[OpenVerify AI, 2026](#ref-paint-rl-2026)）把 LLM-as-a-Verifier（[Kwok et al., 2026b](#ref-kwok-2026b)）接进了强化学习循环：让多模态推理模型 GLM-5.3-Flash（[Zhipu AI, 2026](#ref-zai-2026)）编写 `p5.brush` JavaScript 代码绘制水彩画，渲染之后再由同一个模型充当 20 级（`A`–`T`）细粒度自验证器，两两比稿打分、驱动策略更新。整套实验的云端 LoRA 微调与采样都托管在 Fireworks AI 的免费 Serverless 训练服务（[Fireworks AI, 2026](#ref-fireworks-2026)）上，无需租用云端 GPU。

我们最初在 Colab CPU 上跑通了 30 步 GRPO，编译通过率从 `33.3%` 拉到了 `60.0%`，但日志里留下几个说不太通的疑问：为什么 `lp` 全程是 `0.00`？为什么编译率还在涨、单张画质却在掉？为什么稍微复杂一点的向日葵总卡在超时上？为了把这些疑问弄清楚，我们把渲染与编排搬回了本地的 Windows + 24 核 CPU + RTX 4050。结果不仅把 logprob 命中率拉到了 `99.7%`–`100%`、Held-out 分数推到 `0.6020`（编译率 `86.7%`），还在 Step 31 之后撞上了一次相当典型的复读坍缩（Repetition Collapse）。本文按时间顺序，把这段从排障、起飞到失稳的经过整理一遍。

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
  <img src="/assets/images/paint_rl_glm5p3/fig1_hero_gallery.webp" alt="Paint-RL 微调后的 GLM 5.3 Flash 生成的 9 幅精选水彩画" width="1440" height="1520" loading="lazy" decoding="async" />
  <figcaption>Figure 1. 本地实验前 30 步产出的 9 幅精选 <code>p5.brush</code> 水彩画（均由独立评估器 <code>deepseek-v4p1-flash</code> 评出满分 1.00）。其中珊瑚桃、蓝紫葡萄、炭灰向日葵、蓝紫热气球与天蓝葡萄均出自 Step 30，水彩晕染的层次感与边缘通透度相比早期的 Colab 实验有明显提升。</figcaption>
</figure>

## 两条线索

回到最初那轮 Colab 实验（30 步 GRPO）的日志，有两行数字越看越不对劲。

第一行是评测表。从 Step 20 到 Step 30，编译通过率明明从 `53.3%` 涨到了 `60.0%`，综合分却从 `0.2963` 滑回 `0.2691`。把 `总分 ÷ 编译率` 拆开一看，编译成功画作的条件均分从 `0.582` 一路掉到了 `0.449`，同时生成代码的平均长度从 `4,358` 字符降到 `3,184` 字符。打开失败样本的报错，原因就很清楚了：

```text
TimeoutError: Page.set_content: Timeout 60000ms exceeded
Uncaught SyntaxError: Failed to execute 'write' on 'Document': missing )
```

原来我们为了省事，把 `1.05 MB` 的 `p5.min.js` 和 `36 KB` 的 `p5.brush.js` 直接内联进 HTML 字符串，再调用 `page.set_content()` 塞给纯 CPU 的 SwiftShader Chromium。渲染稍微复杂一点的水彩笔触就要 `23.92s` 起步，稍不留神就会触发超时拿到 `0.00` 分。模型很快摸清了这个环境的“潜规则”：与其费劲画精致的图层，不如把代码写短、安全交卷。这正是开放式环境里最典型的代理指标捷径（[Reward Hacking](/writing/reward_hacking_survey/)，[Chen, 2026](#ref-rh-survey)）。

第二行是训练日志里的 `lp=0.00`：整整 30 步，没有一次成功提取到 `top_logprobs`。当时我们以为是托管视觉接口根本不返回 logprobs，这个疑问一直留到了本地。事实当然并非如此，后文会揭晓。

## 渲染提速

带着这两个疑问，我们放弃了 Colab，把代码重构成一个干净的本地 Python 包（`local_paint_rl`），顺手给渲染引擎做了一次“换心手术”。

具体来说，我们在 `127.0.0.1` 的随机端口起了一个极轻量的 `ThreadingHTTPServer`，把 `p5.min.js` 和 `p5.brush.js` 挂成带 `immutable` 缓存的静态资源；浏览器不再用 `page.set_content()` 硬灌上百万字符的脚本，而是走 `page.goto()`，同时在 `context.route("**/*", ...)` 里拦死所有非本地外部域名，沙盒隔离一点没有放松。此外，harness 里强制注入 `pixelDensity(1)`，防止高分屏放大画布白白拖垮 WebGL；Windows 上默认启用 ANGLE D3D11 硬件 WebGL，失败时自动回退 SwiftShader。

改完跑第一张测试画，终端打印的耗时让我们愣了一下：

```text
[Render] OK=True | mode=GPU (D3D11 ANGLE) | brush_calls=10 | time=1.15s | err=None
```

同样的画布、同样的 10 次 `brush.*` 调用，从 Colab CPU 的 `23.92s` 直接压到了 `1.15s`，快了 20 倍以上。笔者第一次看到这个数字时还以为是缓存命中，连跑了三张才敢相信。从此以后，浏览器超时基本从我们的报错字典里消失了，RL 循环终于可以安心去和模型本身、奖励信号较劲。

## BPE 的把戏

渲染通了以后，我们回头排查第二个老问题：为什么 GLM-5.3-Flash 的自验证始终返回 `used_logprobs=False`？

检查后发现，OpenAI 兼容视觉端点默认的 `--max-logprobs` 上限是 `5`，最初直接请求 `top_logprobs=20` 会触发 HTTP 400，被兜底逻辑静默降级成了 `logprobs=False`。于是我们把请求上限改成 `5`，并加上了 `5 → 2 → None` 的显式阶梯回退。

可重跑 smoke test 时，日志依然让人困惑：

```text
HTTP Request: POST /inference/v1/chat/completions "HTTP/1.1 200 OK"
[Verifier] OK | score_A=0.9473684210526316 | used_logprobs=False | lp_cap=5
```

明明返回了 `HTTP 200`，也没有触发降级，为什么还是 `used_logprobs=False`？我们索性把一次真实请求的 `choices[0].logprobs.content` 整段打印出来，答案就藏在里面：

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

也就是说，GLM-5.3-Flash 的 BPE 分词器把 XML 的闭尖括号 `>` 和后面的字母 `B` 合并成了一个单独的 token：`'>B'`。说实话，我们一开始根本没往分词器上想。而解析器里有一行看起来没问题、实则致命的校验：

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

就这么一个小字符，把 `>A`、`>B`、`>C`、`>D` 全部挡在了门外。注意，这不是模型的错，也不是接口的错，纯粹是我们自己的字符串解析想当然了。把那一行改成 `tok = raw_tok.lstrip(">* ").strip()` 之后，再跑一次 smoke test，这次终于看到了连续期望分：

```text
[Verifier] OK | score_A=0.9344678722882162 | used_logprobs=True | lp_cap=5
```

随后的 30 步正式训练里，`env/all/scorer/logprob_frac` 稳定在 `99.7%`–`100%`。LLM-as-a-Verifier 的灵魂——用 token 概率分布算出的连续期望值——到这里才算真正接通。回头看，这个坑其实挺典型的：只要有一处字符串解析想当然，后面的所有概率就都静默变成了零。

## 解耦手术

在早期的 Colab 实验里，我们用的是最朴素的组内中心化：先算复合奖励 $R_i = 0.05 c_i + 0.05 l_i + 0.90 q_i$（其中 $c_i \in \{0, 1\}$ 为编译门控：代码无报错、调用至少 3 种不同的 `brush.*` 绘图函数且画布非空白；$l_i \in \{0, 1\}$ 表示代码长度落在 `[300, 8000]` 字符区间；$q_i \in [0, 1]$ 为组内两两循环赛得到的自验证画质分），再直接减去组内均值 $R_i - \bar{R}$。这在编译率很高时没有问题，但在早期（编译率只有 30%–60%）会悄悄引入一种 Advantage 污染。我们当时并没有意识到这一点，直到把两组数字拆开来看才恍然大悟。

举个例子。假设一道题采样了 4 次，2 次编译失败（得 0），1 次编译成功但画得一塌糊涂（$q = 0.40$），1 次画得非常漂亮（$q = 0.85$）。按朴素 GRPO 算下来，这组平均分是 $0.35$，于是那张平庸甚至偏丑的 `q=0.40` 画作竟然拿到了 `+0.13` 的正 Advantage；如果一组里只有 1 张画编译成功，哪怕它画得像团乱麻（$q=0.20$），依然会因为“同行都挂了”拿到 `+0.21` 的强正奖励。

<figure>
  <img src="/assets/images/paint_rl_glm5p3/fig5_decoupled_advantage.webp" alt="朴素 GRPO Advantage 与解耦加质量门控 Advantage 的对比" width="1440" height="528" loading="lazy" decoding="async" />
  <figcaption>Figure 2. 两种 Advantage 计算方式的直观对比。Case A（两败一平庸一优秀）中，朴素 GRPO 误把平庸画作（q=0.40）推为 +0.13，解耦后回到 −0.01；Case B（三败一低分独苗）中，质量门控把 q=0.20 的退化独苗从 +0.21 压至 −0.11，切断了“只要能跑起来就能涨分”的捷径。</figcaption>
</figure>

重构本地训练管线时，我们把 Advantage 明确拆成了两笔账。读者可能会问：朴素 GRPO 本来就是组内中心化，何必多此一举？原因其实不复杂：编译与画质是两种性质不同的信号，前者由环境决定，后者只有在能渲染出来的样本之间比较才有意义。具体来说，我们取

$$a_i^{\text{comp}} = w_c \cdot \Big((c_i - \bar{c}) + \lambda_l (l_i - \bar{l})\Big)$$

$$a_i^{\text{qual}} = \begin{cases} w_q \cdot (q_i - \bar{q}_{\text{compiled}}), & c_i = 1 \text{ 且 } \lvert \mathcal{C} \rvert \ge 2 \\ w_q \cdot \alpha_{\text{solo}} \cdot (q_i - 0.5), & c_i = 1 \text{ 且 } \lvert \mathcal{C} \rvert = 1 \\ 0, & c_i = 0 \end{cases}$$

其中 $w_c = 0.25$、$w_q = 0.75$、$\lambda_l = 0.30$、$\alpha_{\text{solo}} = 0.50$。有三个细节在实操里比较关键，我们不妨逐一交代。

首先是画质优势只在编译成功的子集 $\mathcal{C}$ 内中心化，这样“能编译”归编译管，“画得好不好”只在能渲染出来的画之间比较，互不干扰。然后是独苗不再盲填 `0.5`：早期实现里只要 $\lvert \mathcal{C} \rvert = 1$ 就硬编码 `score = 0.5`（第 2、6、7、8、21 步日志里满屏 `sc=0.500`），现在改成调用单图 20 级 A–T logprob 评分器（`score_single`），拿到真实绝对分后再与 `0.5` 作差。最后是质量门控（Quality Gate）：如果某张编译成功的画得分低于 `0.35`，强制把它的编译正优势截断为 `min(0.0, c_adv)`，防止模型在后期同行截断时靠输出退化涂鸦骗分。

算法底座也同步升级了三处。损失函数从无裁剪的 `importance_sampling` 换成了训练后端原生融合的 `ppo`（`clip_low_threshold=0.8`，`clip_high_threshold=1.2`）；学习率改为 `2.5e-5 → 1.0e-5` 的 Cosine 衰减（带 3 步线性 warmup），批次扩大到 `6 prompts × 5 rollouts = 30`；在 RL 正式开始前还加入了一段 RFT 冷启动 SFT 预热（`rft-warmup`）：从 `step-0000` 采样 `16×4`，只保留编译通过且自验证分 $\ge 0.55$ 的代码做 2 epoch 的 `cross_entropy` 预热。

另外，为了让评测不陷入“自己夸自己”，我们把 Held-out Evaluator 切到了同平台可用的第三方模型 `deepseek-v4p1-flash`（每点评测 `25 prompts × 3 rollouts = 75` 幅画），并同时追踪整体分 `score` 与条件画质 `score_if_compiled`。

## 前三十步

修完渲染、打通 `logprobs`、换上解耦 PPO 之后，前 30 步的曲线相当漂亮：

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

在训练集上，编译通过率从 Step 1 的 `63%` 升到 `90%–93%`，截断率几乎全程为 `0%`–`3%`，单步耗时也从 Colab 的 `532s`（且只有 `16` 条样本）压到了 `~360s`（`30` 条样本，单条吞吐提升近 3 倍）。看到这条曲线，我们一度以为剩下的只是调调参数的问题。

Figure 4 的画作对比更直观（里面还藏着一个稍后要交代的评测小 bug）：

<figure>
  <img src="/assets/images/paint_rl_glm5p3/fig2_before_after.webp" alt="Held-out 提示词在 Base (Step 0) 与 Step 30 上的画作并排对比" width="1440" height="647" loading="lazy" decoding="async" />
  <figcaption>Figure 4. 5 个 Held-out 提示词在 Step 0（上行）与 Step 30（下行）上的最好画作横向对比。<strong>第一列（Golden Sunflower）</strong>最直观地暴露了旧评测预算的盲区：Step 0 只画了一根光秃秃的绿竖线，却因推理链截断被旧 <code>max_tokens=1024</code> 误标为 <code>1.00*</code>；而 Step 30 画出了饱满的金黄向日葵。<strong>第三列（Crimson Rose）</strong>从散落的红圆点与方框变成了分层柔和的水彩红玫瑰。</figcaption>
</figure>

看到这里，得坦诚交代一个评测 bug：`deepseek-v4p1-flash` 的思维链很长，当时我们沿用了 `evaluator_max_tokens=1024`，导致 `failed_frac` 高达 `61%–71%`（许多没输出 `<score>` 标签的调用被回退到了 `0.5` 或未计入均值）。第一列上图中，Base 只画了一根绿线却显示 `eval=1.00`，就是小样本加上截断放大的噪声。好在 `step-0000` 到 `step-0030` 全部渲染好的 PNG 都完整保存在本地，后续只需把 `evaluator_max_tokens` 提到 `4096` 离线重打分即可修正，完全不需要重新采样。

## 四堵墙

本来故事到这里可以结束了。不过我们还想继续推到 80 步，看看画质能不能再上一个台阶，结果接连撞上四堵墙，也撞出了整个工程最值钱的几条教训。下面我们逐堵来看。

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
  <img src="/assets/images/paint_rl_glm5p3/fig4_full_65step_anatomy.webp" alt="Paint-RL 从 Step 1 到 Step 65 的完整动力学解剖：前 30 步健康上升，Step 31 冷 AdamW 续训后陷入重复复读坍缩" width="1440" height="891" loading="lazy" decoding="async" />
  <figcaption>Figure 5. 完整 65 步训练动力学解剖（红色虚线为 Step 30 后切换至冷 AdamW 续训的分界线）。左侧健康区间内编译率稳居 70%–93%、截断率低于 10%、Verifier logprob 命中率几乎全程 100%；右侧续训后，截断率升至 87%，编译率坍缩到 0%–3%，平均代码长度从 9,480 字符骤降至 404 字符。</figcaption>
</figure>

### 长代码超时

先看 Figure 5(d) 左侧曲线的最后一点：从 Step 1 到 Step 31，生成代码的平均长度从 `4,491` 字符涨到了 `9,480` 字符，`length_ok` 降到 `23.3%`。问题出在哪里？原因藏在训练 API 的 `optim_step` 默认行为里：

> RL 的损失函数返回的是 raw sum（按 token 求和）而不是均值；如果不显式传入 `grad_accumulation_normalization="num_loss_tokens"`，长序列天然会拿到成倍放大的梯度权重。

到了 Step 32，30 条超长 Datum（合计超过 `100k tokens`）一口气塞进单次 `forward_backward`，直接触发 `httpx.ReadTimeout` / `APITimeoutError`。更尴尬的是，我们原本在 `run_rl_forward_backward` 里写了一个宽泛的 `except Exception`，把超时误判成“不支持 `ppo`”，又在已经进入 poisoned 状态的 Trainer 上重试 `importance_sampling`，瞬间炸出：

```text
RuntimeError: Training request sequence failed; unload this model and reconnect
```

修复很干脆：按 `fb_micro_batch_size=6` 分片提交梯度累积，在 `optim_step` 里显式打开 `grad_accumulation_normalization="num_loss_tokens"`，并对超 `8,000` 字符的编译代码加一条平滑惩罚 `-min(0.25, 0.25 * excess / max_code_chars)`；同时只在 `TypeError`/`ValueError`/HTTP 400/422 这类能力报错时回退，超时错误一律原样抛出，交由外层重连。

### 两套接口

准备从 `step-0030` 续训时，又踩了训练 SDK 的一个接口分叉。直接调用 `service.promote_checkpoint(...)` 会报错：

```text
RuntimeError: Control-plane checkpoint operations require a provisioned trainer.
```

所以下次别再直接调 `promote_checkpoint` 了。翻开 SDK 源码才发现，`service.promote_checkpoint` 是给专属集群（Dedicated Trainer）用的；托管训练会话必须走客户端的另一套三步：先调用 `fc.list_training_session_checkpoints(session_name)` 找到 4 段式资源名 `accounts/<acct>/trainingSessions/<sid>/checkpoints/<run_id>-<suffix>`，再调用 `fc.promote_session_checkpoint(name=..., output_model_id=..., base_model=...)` 把它升格为 PEFT 模型资源，最后在新会话的 Trainer 上调用 `trainer.load_adapter(model_name)`。

另外，为了下次不用再费劲 promote，每保存一次 sampler checkpoint，都应该顺手调用 `trainer.save_state(...)`，把带优化器状态的 DCP checkpoint 一起落盘。

### 冷启动复读

千辛万苦从 `step-0030` 续上 `step 31` 之后，真正的“隐形杀手”才登场。旧会话只存了权重（`sampler_path`）没存优化器状态，新会话里的 AdamW 一阶矩 $m$ 和二阶矩 $v$ 全是零。其实我们当时也知道没存优化器状态，只是没想到后果会这么严重。在没有任何 LR warmup 的情况下，我们直接把 `lr=2.1e-5` 拍在了已经微调了 30 步的 LoRA 权重上。

结果就在 Figure 5(a)(b) 里上演了一场典型的 Repetition Collapse。Step 31–45，编译率从 `87%` 掉到 `43%`，截断率从 `3%` 爬升到 `23%`；Step 46–65，截断率失控飙升至 `87%`，编译率跌到 `0%–3%`，Step 62 甚至出现 30 条全军覆没、Verifier 调用数为 0（对应 Figure 5(c) 里那根孤零零掉到 0 的尖刺）。

打开 Step 55 的一条原始输出（长度 `21,263` 字符），就能看到坍缩是什么样子：

```text
...[73.8,-11.3], [73.8,-11.3], [73.8,-11.3], [73.7,-11.3], [73.6,-11.3],
[73.5,-11.3], [73.4,-11.3], [73.4,-11.3], [73.5,-11.3], [73.7,-11.3],
[73.9,-11.3], [74.1,-11.3], [74.3,-11.3], [74.5,-11.3], [74.7,-11.3]...
```

模型被困在一段无穷无尽的多边形坐标循环里，直到把 `max_tokens=8192` 彻底填满，单步耗时也从 `363s` 暴涨到了 `1,376s`。所以，冷重启 AdamW 这件事真的不能抱侥幸心理！

这次故障的代价很直观，不过也把三条防坍缩护栏写进了代码：只要是 `load_adapter` 这种冷优化器续训，强制加上 5 步温和 warmup（`3e-6 → min(lr, 1e-5)`）；加入早停熔断，连续 3 步 `truncated_frac >= 0.45` 或 `compile_ok <= 0.15` 时立即停机止损，不让坍缩空转烧掉时间与预算；保存 Checkpoint 时必须同步保存 DCP `state_path`，从源头杜绝冷优化器重启。

### 会话回收

最后，在跑了大约 8–9 小时后，托管会话 `ts-4dac8bcc...` 被平台回收，先报 `503 session_heartbeat: trainer route not found`，再报 `404 forward_backward: session or run not found`；随后我们想给健康的 `step-0000`–`step-0030` 本地 PNG 做 `max_tokens=4096` 离线重评时，也碰到了接口配额暂停拦截（`HTTP 412: PRECONDITION_FAILED`）。我们第一时间取消了重评任务。幸运的是，整个健康区间 `step-0000`、`rft-warmup`、`step-0010`、`step-0020`、`step-0030` 的权重、指标、代码和 PNG 早已全部保存在本地硬盘上。到这里，第一轮本地复现算是告一段落。

## 文章小结

把从 Colab 迁到本地 RTX 4050 一路踩过的坑压缩成一张表，就是下面这份工程清单：

| 环节 | 最容易踩的坑 | 实测有效的解法 |
| --- | --- | --- |
| 渲染环境 | 内联 1 MB JS + `set_content()` 触发超时与短代码作弊 | 本地 `127.0.0.1` HTTP 静态缓存 + `route` 拦外网 + GPU D3D11（`23.92s → 1.15s`） |
| 日志与 logprobs | `--max-logprobs=5` 上限 + GLM 合并 BPE token `>B` | 请求 `top_logprobs=5` + 阶梯回退 + `lstrip(">* ")` + 实时盯住 `logprob_frac` |
| Advantage 设计 | 朴素 GRPO 让烂画搭“能编译”便车；独苗盲填 `0.5` | 编译/画质解耦 + 单图 20 级 A–T 兜底 + `qual < 0.35` 质量门控 |
| 长序列稳定性 | raw-sum loss 推长代码 → 100k token `forward_backward` 超时 | `fb_micro_batch_size=6` 分片 + `num_loss_tokens` 归一化 + 超长平滑惩罚 |
| 托管会话续训 | 只存权重冷重启 AdamW → 重复复读坍缩；dedicated promote 报错 | 同步存 DCP `state_path`；冷启动强制 5 步低 LR warmup + 截断率早停熔断 |
| 评测预算 | 推理模型 `max_tokens=1024` 截断导致 `failed_frac > 60%` | `evaluator_max_tokens >= 4096`，同时保存本地 PNG 支持随时离线重评 |

在笔者看来，真正有意思的地方反而不在 `0.6020` 的峰值上，而在于开放式强化学习里每一个看起来微不足道的工程细节——一个被 BPE 合并的 `>` 符号、一段内联的 JS 字符串、一次没有预热的优化器重启——都会被梯度放大，最终直接反映在模型画出来的向日葵和那串死循环的坐标里。

下一步的实验路线也很明确：先用本地已存好的 PNG 跑完 `max_tokens=4096` 的干净重评（无需重新采样），再从健康的 `step-0020` 分叉，带着新装好的解耦门控、微批归一化、冷 AdamW 温和预热与早停熔断，看看它能不能稳稳地画过 80 步。感兴趣的朋友不妨照着上面的清单自己跑一遍，看看结果是否一样。

---

## 参考文章

<ol class="references">
  <li id="ref-rh-survey">Chen, Y. (2026). <a href="/writing/reward_hacking_survey/">迈向真正的学习：Reward Hacking 综述</a>. <em>ykchen824.github.io</em>.</li>
  <li id="ref-fireworks-2026">Fireworks AI. (2026). <a href="https://docs.fireworks.ai/fine-tuning/training-api/free-training">Free Serverless Training &amp; Training API Documentation</a>. <em>Fireworks AI Docs</em>.</li>
  <li id="ref-kwok-2026a">Kwok, J., Narreddi, S., Franz, C., Wu, N., &amp; Guo, S. (2026a). <a href="https://open-verify.com/open-ended-rl/">Scaling Self-Verification and RL for Open-Ended Tasks</a>. <em>OpenVerify Blog</em>.</li>
  <li id="ref-kwok-2026b">Kwok, J., Li, S., Atreya, P., Liu, Y., Jiang, Y., Finn, C., Pavone, M., Stoica, I., &amp; Mirhoseini, A. (2026b). <a href="https://arxiv.org/abs/2607.05391">LLM-as-a-Verifier: A General-Purpose Verification Framework</a>. <em>arXiv:2607.05391</em>.</li>
  <li id="ref-paint-rl-2026">OpenVerify AI. (2026). <a href="https://github.com/OpenVerify-AI/Paint-RL">Paint-RL: Scaling Self-Verification and RL for Open-Ended Tasks (Code)</a>. <em>GitHub</em>.</li>
  <li id="ref-zai-2026">Zhipu AI (zai-org). (2026). <a href="https://huggingface.co/zai-org/GLM-5.3-Flash">GLM-5.3-Flash Model Card</a>. <em>Hugging Face</em>.</li>
</ol>
