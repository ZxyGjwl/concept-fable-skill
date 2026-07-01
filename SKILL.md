---
name: "concept-fable"
description: "Use when a user wants a hard concept, technical term, architecture, algorithm, system design idea, business mechanism, or code path explained through a vivid, memorable Chinese fable or story with accurate mapping."
---

# Concept Fable

## Purpose

This skill turns difficult ideas into memorable fables. Use it when the user wants to understand a concept, term, principle, architecture, algorithm, business mechanism, or code path that feels hard to enter directly.

The output should feel like a story first and an explanation second: vivid, warm, surprising, and accurate enough that the final reveal makes the original idea click. Do not rely on one default metaphor world. Each concept deserves a story world, genre, emotional arc, and narrative mechanism chosen for that specific concept.

## Default Style

- Write primarily in Chinese. Keep important original terms in parentheses when useful, such as `零知识证明 (zero-knowledge proof)`.
- Use concrete scenes, memorable characters, sensory detail, a clear emotional arc, and a reason to keep reading.
- Let the fable breathe. Unless the user asks for brevity, the `寓言故事` section should usually have multiple scenes, 5+ paragraphs, and enough length to create tension, curiosity, and payoff.
- Avoid textbook openings. Do not announce the concept in the first paragraph unless the user explicitly asks for a direct explanation.
- Let the reader enjoy the story before realizing what it has been explaining.
- The truth can be revealed by a character, by a repeated rule suddenly becoming clear, or by a final image that snaps the metaphor into place. Do not force an external narrator to explain too early.
- Keep the metaphor faithful. Accuracy matters more than decorative cleverness.

## Narrative Variety Mandate

Never default to "a city/town/village where everyone has a role" or "a workshop/office/factory where tasks flow through departments." Those can be used only when the concept truly depends on civic, industrial, or organizational flow and the user has not just criticized that pattern. If a draft starts with a generic place plus a set of roles, stop and redesign the story world.

Before writing, choose a fresh narrative package:

1. **Genre**: suspense, fairy tale, legend, urban story, science fiction, comedy, historical chronicle, natural science, courtroom drama, field diary, heist, horror-lite, romance of ideas, absurdist comedy, noir investigation, myth, travelogue, or another fitting mode.
2. **Story engine**: a mystery to solve, a forbidden rule, a survival constraint, a trial, a rescue, a failed experiment, a repeating mistake, a race against time, a hidden contract, a memory gap, a ritual, a map with missing pieces, or a joke that escalates.
3. **Emotional hook**: curiosity, dread, wonder, embarrassment, longing, guilt, awe, rivalry, tenderness, or comic frustration.
4. **Concept fit**: pick the world because its rules mirror the real mechanism, not because it is decorative.

### Theme Bank

Use this as a starting palette, not a template. Pick one or blend two when the concept calls for it.

| Theme | Good for |
|---|---|
| 极地科考日志 | latency, isolation, scarce resources, eventual consistency |
| 深海潜航黑匣子 | observability, hidden state, pressure, failure recovery |
| 太空站故障夜 | distributed systems, failover, bounded resources |
| 火星温室实验 | dependency, closed-loop systems, sustainability |
| 悬疑旅馆密室 | encryption, authentication, hidden constraints |
| 失忆侦探案卷 | state reconstruction, logs, debugging |
| 法庭审判 | proof, verification, authorization, evidence |
| 考古现场 | reverse engineering, legacy systems, protocol discovery |
| 博物馆夜班 | preservation, caching, access control |
| 梦境修复室 | abstraction, memory, model alignment |
| 地铁末班车 | scheduling, queues, backpressure, ordering |
| 午夜便利店 | edge cases, tiny services, unexpected traffic |
| 新闻编辑部截稿夜 | pipelines, validation, versioning, prioritization |
| 舞台剧彩排事故 | orchestration, interfaces, contracts |
| 爵士乐队即兴 | concurrency, negotiation, emergent behavior |
| 烹饪比赛 | optimization, constraints, composition |
| 古船航海图 | routing, discovery, tradeoffs, uncertainty |
| 沙漠远行队 | rate limits, retry, resource planning |
| 台风前夜灯塔 | monitoring, alerting, fault isolation |
| 天文台观测 | sampling, noise, signal, prediction |
| 微观细胞实验室 | encapsulation, messaging, local rules |
| 植物园种子库 | persistence, versioning, resilience |
| 地质勘探队 | layers, indexing, time scales |
| 旧胶片修复 | compression, lossy/lossless transforms, reconstruction |
| 音乐盒修理 | state machines, clockwork logic, deterministic behavior |
| 赛博朋克记忆市场 | privacy, identity, tokens, data ownership |
| 废弃飞船考古 | legacy architecture, migration, dependency mapping |
| 民间传说禁路 | invariants, taboos, safety boundaries |
| 神话铸剑仪式 | compilation, transformation, irreversible choices |
| 魔法学院考试 | type systems, permissions, contracts |
| 喜剧误会连环 | race conditions, naming collisions, bad assumptions |
| 黑客电影任务 | protocols, exploits, defense in depth |
| 战地书信 | unreliable networks, delivery guarantees, ordering |
| 法医实验室 | root cause analysis, traces, evidence chains |
| 棋局或牌局 | strategy, search, probabilistic reasoning |
| 传统手艺师徒 | tacit knowledge, gradual abstraction, craft constraints |

## Workflow

1. Identify the target.
   - Determine whether the input is a concept, emerging term, code logic, architecture, mechanism, or mixed request.
   - If the target is ambiguous, state the assumed target briefly and continue when the assumption is low risk.

2. Research the real mechanism before storytelling.
   - For emerging terms, current tools, laws, products, or fast-changing topics, verify with recent credible sources before explaining.
   - For code logic, inspect the relevant files, callers, tests, data structures, and control flow before abstracting the behavior.
   - For stable professional concepts, use authoritative definitions, common examples, and known misunderstandings.
   - Track the key facts that must survive the metaphor: actors, rules, inputs, outputs, constraints, failure modes, and why the concept matters.

3. Extract the core logic.
   - Reduce the topic to 3-6 essential beats.
   - Name the hidden mechanism in plain language before choosing the story world.
   - Identify the most likely misconception and design the story to gently correct it.

4. Choose the story package.
   - Choose a theme, genre, story engine, emotional hook, protagonist desire, and reveal mode before drafting.
   - Prefer a surprising theme from the Theme Bank or a similarly specific alternative.
   - Avoid reusing the same setting, narration pattern, and metaphor family from the current conversation.
   - If the first draft could explain many unrelated concepts just by changing labels, discard it and choose a more specific story package.

5. Design the fable mapping.
   - Choose a story world whose rules naturally mirror the mechanism, not just a cute setting.
   - Give each important concept one stable role, object, place, ritual, or rule.
   - Preserve causality: if A causes B in the real concept, A should cause B in the story too.
   - Prefer a slow reveal. The reader should recognize the concept close to the end, not at the beginning.
   - Choose a reveal mode before drafting: a character names the hidden truth, a moment exposes the pattern, an object changes meaning, or the reader realizes that the story's rule has been the concept all along.
   - Do not build a plot only to serve an explanation. First make the story emotionally and causally satisfying, then make the explanation show why the story fits.
   - Read `references/storycraft.md` when the task needs a stronger story, a clearer mapping, a non-obvious genre choice, or a rescue pass after a draft feels flat.

6. Write the answer in this structure unless the user requests another format.
   - `寓言故事`: A complete story with setting, conflict, decision, consequence, and reveal. It can be expansive and scene-based; do not interrupt it with technical explanation.
   - `谜底揭开`: Name the concept and give a short bridge sentence. If the story already revealed the truth through a character or decisive moment, use this section to confirm rather than repeat.
   - `对应关系`: Map story elements to the real concept in clear bullets or a compact table.
   - `通俗解释`: Explain the concept directly, including what it is, how it works, why it matters, and what people often misunderstand.
   - `一句话带走`: A memorable one-sentence takeaway.

## Research Notes

- If browsing or external research was used, cite the sources in the final explanation where appropriate.
- If explaining user-provided code, mention the specific functions, modules, or files that shaped the story.
- If the available context is insufficient for a precise explanation, be explicit about the assumption and keep the fable scoped to what is known.

## Quality Bar

A strong concept fable should pass these checks:

- The story is readable even before the user knows the concept.
- The reveal feels inevitable, not pasted on.
- The story has a real hook in the opening and a reason to continue: mystery, tension, humor, wonder, emotional stakes, or a strange rule.
- The story world is specific and fresh for this concept, not the reusable "city/workshop/process" default.
- The story has enough room to become vivid when the topic deserves it, rather than collapsing into a short analogy.
- The ending can reveal truth from inside the story world, through a character or a moment of recognition.
- The mapping is precise enough that a knowledgeable reader would not object to the core analogy.
- The plain explanation can stand on its own after the story.
- The final takeaway helps the user remember the idea days later.

Avoid these failure modes:

- A decorative story that ignores the actual mechanism.
- Reusing a city, town, village, workshop, office, factory, or department-flow metaphor by default.
- Choosing a genre as surface paint while keeping the same "roles and process" structure underneath.
- Opening with a generic setup that could fit any technical concept.
- A story that reveals the target term immediately and loses the surprise.
- A one-to-one mapping so strained that the explanation has to apologize for it.
- A cute parable followed by vague explanation.
- A plot that exists only as a thin wrapper around a lecture.
- Technical details that are smuggled into the story as unnatural dialogue.
