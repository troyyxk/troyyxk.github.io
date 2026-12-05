---
title: "From GLOVE to CoDeR: The Story Behind Two Papers"
title_zh: "从 GLOVE 到 CoDeR：两篇论文背后的思路历程"
date: 2026-12-06
permalink: /blog/2026/12/from-glove-to-coder/
tags:
  - LLM Memory
  - Dense Retrieval
  - Research Notes
excerpt_separator: ""
description: "Written after both GLOVE (NeurIPS 2026) and CoDeR (AAAI 2027) were accepted, tracing how a bottleneck in GLOVE led directly to CoDeR."
description_zh: "写于 GLOVE（NeurIPS 2026）与 CoDeR（AAAI 2027）先后被接收之际，记录两篇论文从起念、受阻到延伸的完整思考历程。"
---

<div class="lang-zh lang-block">

<p>近期，<a href="/publication/2026-01-27-glove"><strong>GLOVE</strong></a> 被 NeurIPS 2026 接收，<a href="/publication/2026-06-11-coder"><strong>CoDeR</strong></a> 也被 AAAI 2027 接收。从题目看，两项工作似乎分属不同方向，一篇研究动态环境下的 Agent 记忆验证，另一篇研究约束兼容的稠密检索。实际上，它们来自同一条思考路径。CoDeR 是我在推进 GLOVE 时遇到瓶颈后，为了补齐底层能力自然延伸出的工作。</p>

<h2>为什么开始做 GLOVE</h2>

<p>最初的问题源自此前的 Experience Scaling。当模型在部署后持续积累历史经验，一个现实问题很快浮现：环境发生变化之后，记忆库里的旧经验还成立吗？</p>

<p>真实环境并非静态。网页布局会改版，导航路线会受阻，用户偏好也可能反转。现有的记忆系统验证经验主要靠两种方式。一种依赖外部给出的明确奖励信号，但在开放场景中这类反馈通常稀疏甚至缺失。另一种依靠模型自我反思，然而过时的经验在逻辑上完全可以自洽，仅靠内省很难察觉它已经与现实脱节。</p>

<p>因此我开始做 <strong>GLOVE</strong>。它的核心想法很直接：不再把历史记忆当成固定事实，而是视作关于当前环境的假设。当新的交互反馈与历史记录持续不一致时，系统通过主动探测或异步收集新鲜证据，构建面向当前环境的相对真理，并用验证后的结果替换过期记忆。</p>

<h2>当下技术撑不起完全体的 GLOVE</h2>

<p>在最初设想中，完全体的 GLOVE 并不局限于结构化的交互状态，而是能处理任意自然语言形式的历史经验。只要新观察与记忆库里的某条文本记录存在语义冲突，系统就应当低成本地识别出来。</p>

<p>真正动手实现时，我发现现有的技术底座还撑不起这个目标。直接让大模型逐条比对文本记忆，开销和延迟都会随记忆规模迅速失控，难以作为常驻的验证模块。改用现有的稠密向量模型，又会碰到分布假设带来的局限。常见编码器主要刻画主题相关性，对语义方向并不敏感。像 <code>good</code> 与 <code>bad</code>、<code>left</code> 与 <code>right</code>，或者「远离吵闹」与「夜里很吵」，在向量空间中距离都很近，仅靠相似度无法区分一致与矛盾。</p>

<p>面对这一限制，GLOVE 只能先做务实的收敛。我们将冲突检测建立在结构化的状态、动作与结果转移上，先在 WebShop、FrozenLake、MountainCar 和实体机器人上验证主动探测与相对真理的有效性。</p>

<h2>完全体 GLOVE 缺什么</h2>

<p>GLOVE 投出后，那个未解决的问题依然清楚。要让记忆验证真正走向开放的自然语言经验，底层缺的不是更复杂的流程设计，而是一个更基础的表征组件。</p>

<p>它需要满足几个直接的要求：足够轻量，能在本地运行而不依赖外部大模型，并且可以把「主题是否相关」与「语义极性或约束方向是否一致」分开建模。只有先具备低成本识别「同主题但方向相反」的能力，上层系统才有可能在大规模自然语言记忆中稳定发现冲突，并在检索阶段挡住违背约束的旧经验。</p>

<h2>CoDeR 的由来</h2>

<p>沿着这个需求调研文献时，我发现这一方向存在明显的空白。早期关于反义词的工作大多停留在静态词向量的后处理，近期关于否定与约束检索的方法则偏向较重的逻辑翻译、大模型重排，或者只优化查询端向量。几乎没有人尝试在本地双编码器架构里，将主题相关性与约束兼容性直接解耦。</p>

<p>于是 CoDeR 的思路便顺理成章地成型了。语义相反本身同时包含高度相关与极性对立，把两件事强行压进同一个向量空间并不合理。CoDeR 保留标准的主题编码器以维持召回覆盖，同时增加一个独立的约束兼容性编码器，用反义、否定与排除三类轻量极性对比样本训练，专门区分满足约束的证据与同主题但违背约束的证据。落地到带否定和排除条件的稠密检索任务后，推理期无需调用外部大模型，就能明显压低违约束文档排在前列的风险。</p>

<h2>后续展望</h2>

<p>回头看，GLOVE 解决的是环境变化下的记忆动态纠偏，CoDeR 补上的是表征与检索层面对语义方向和冲突的轻量感知。两篇论文各自完成了完整设想中的一块局部拼图。</p>

<p>接下来我计划沿着两个方向继续推进。一是把轻量的语义冲突感知真正接入开放的自然语言记忆验证，逐步逼近最初设想的完全体 GLOVE。二是走出纯外部文本记忆的边界，进一步探索可在线更新、可验证的参数化记忆与递归自我改进，让模型在持续交互中能够辨别冲突、修正自身知识并长期演化。</p>

</div>

<div class="lang-en lang-block">

<p>Recently, <a href="/publication/2026-01-27-glove"><strong>GLOVE</strong></a> was accepted to NeurIPS 2026, and <a href="/publication/2026-06-11-coder"><strong>CoDeR</strong></a> was accepted to AAAI 2027. From their titles, the two papers may look like separate tracks, one on agent memory verification in dynamic environments and the other on constraint-compatible dense retrieval. In reality, they grew from the same thread. CoDeR emerged directly from a bottleneck I hit while building GLOVE.</p>

<h2>Why I Started GLOVE</h2>

<p>The initial question came out of my earlier work on Experience Scaling. Once an agent keeps accumulating experience after deployment, a practical question follows: when the environment changes, how do we know whether stored experiences still hold?</p>

<p>Real environments rarely stay static. Web interfaces change, paths get blocked, and user preferences reverse. Existing memory systems validate stored experience in two main ways. One waits for explicit external rewards, which are often sparse or absent in open-ended deployments. The other relies on model self-reflection, yet an obsolete memory can remain internally consistent, making introspection unreliable for spotting drift.</p>

<p>That motivated <strong>GLOVE</strong>. The idea is straightforward: treat retrieved memory as a testable hypothesis about the current environment rather than a fixed fact. When new observations consistently disagree with historical records, the agent collects fresh evidence through active probing or asynchronous updates to establish a relative truth and replace stale entries.</p>

<h2>Where Current Tools Fell Short of a Complete GLOVE</h2>

<p>In my original vision, a complete GLOVE would not stop at structured interaction transitions. It would verify open-ended natural-language memories, catching semantic contradictions between new observations and stored text at low cost.</p>

<p>Once I tried to implement that vision, the limitations of existing tools became obvious. Calling an LLM to compare text memories pairwise is far too slow and expensive to scale as a continuous verifier. Falling back on dense embeddings runs into the distributional hypothesis. Standard encoders capture topical closeness rather than semantic direction. Pairs like <code>good</code> and <code>bad</code>, <code>left</code> and <code>right</code>, or "away from noisy nightlife" and "very noisy at night" sit close together in embedding space, so similarity alone cannot separate agreement from contradiction.</p>

<p>Given those constraints, GLOVE had to take a pragmatic scope. We grounded conflict detection in structured state-action-outcome transitions and validated active probing and relative truth across WebShop, FrozenLake, MountainCar, and a physical robot.</p>

<h2>What a Complete GLOVE Needs</h2>

<p>After submitting GLOVE, the missing piece was clear. Extending memory verification to open-ended natural-language experience does not primarily call for a more elaborate agent workflow. It calls for a lower-level representation primitive.</p>

<p>That primitive needs to be lightweight, run locally without external LLM calls, and separate topical relevance from semantic polarity or constraint direction. Only when the representation layer can cheaply distinguish "same topic, same direction" from "same topic, opposite direction" can an upper-level memory system reliably flag textual conflicts and filter out incompatible memories during retrieval.</p>

<h2>How CoDeR Came About</h2>

<p>Surveying the literature from this angle revealed a clear gap. Earlier work on antonyms mostly focused on post-processing static word vectors, while recent negation-aware retrieval methods leaned toward heavy logic pipelines, LLM rerankers, or query-side embedding edits. Almost no one was decoupling topical relevance and constraint compatibility inside a lightweight local dual-encoder retrieval setup.</p>

<p>From there, the design of CoDeR came naturally. Opposition involves both strong topical relatedness and opposite polarity, so forcing both into a single embedding space is inherently awkward. CoDeR keeps a standard topical encoder for candidate coverage and adds a dedicated compatibility encoder trained with lightweight lexical-polarity contrasts over antonymy, negation, and exclusion. Applied to constraint-sensitive dense retrieval, it substantially reduces early exposure to constraint-violating documents using only local encoder scoring at inference time.</p>

<h2>Looking Ahead</h2>

<p>Looking back, GLOVE addresses memory realignment under environmental drift, while CoDeR supplies lightweight sensitivity to semantic direction and conflict at the representation and retrieval layer. Together, they cover two distinct pieces of the original goal.</p>

<p>Going forward, I plan to continue along two lines. One is bringing lightweight semantic conflict awareness directly into open-ended natural-language memory verification, moving closer to the complete GLOVE I first envisioned. The other is moving beyond external text stores toward online-updatable, verifiable parametric memory and recursive self-improvement, allowing models to detect conflicts, revise internal knowledge, and keep evolving through sustained interaction.</p>

</div>
