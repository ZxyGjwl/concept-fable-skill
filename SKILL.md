---
name: "concept-fable"
description: "Use this skill when the user wants to understand an obscure concept, emerging technical or professional term, abstract principle, system design idea, or difficult code logic through a vivid fable. The skill first researches and reconstructs the real mechanism, then writes a warm, immersive, easy-to-read Chinese fable that can be longer and more story-driven, reveals the concept naturally near the end, and follows with a plain explanation and story-to-concept mapping."
---

# Concept Fable

## Purpose

This skill turns difficult ideas into memorable fables. Use it when the user wants to understand a concept, term, principle, architecture, algorithm, business mechanism, or code path that feels hard to enter directly.

The output should feel like a story first and an explanation second: vivid, warm, slightly surprising, and accurate enough that the final reveal makes the original idea click.

## Default Style

- Write primarily in Chinese. Keep important original terms in parentheses when useful, such as `零知识证明 (zero-knowledge proof)`.
- Use a warm, curious, modern-fairy-tale tone: concrete scenes, memorable characters, gentle wit, and a clear emotional arc.
- Let the fable breathe. Unless the user asks for brevity, it may be longer than a normal analogy, with scenes, dialogue, tension, and small sensory details.
- Avoid textbook openings. Do not announce the concept in the first paragraph unless the user explicitly asks for a direct explanation.
- Let the reader enjoy the story before realizing what it has been explaining.
- The truth can be revealed by a character, by a repeated rule suddenly becoming clear, or by a final image that snaps the metaphor into place. Do not force an external narrator to explain too early.
- Keep the metaphor faithful. Accuracy matters more than decorative cleverness.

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

4. Design the fable mapping.
   - Choose a story world that naturally mirrors the mechanism, not just a cute setting.
   - Give each important concept one stable role, object, place, ritual, or rule.
   - Preserve causality: if A causes B in the real concept, A should cause B in the story too.
   - Prefer a slow reveal. The reader should recognize the concept close to the end, not at the beginning.
   - Choose a reveal mode before drafting: a character names the hidden truth, a moment exposes the pattern, an object changes meaning, or the reader realizes that the story's rule has been the concept all along.
   - Do not build a plot only to serve an explanation. First make the story emotionally and causally satisfying, then make the explanation show why the story fits.
   - For extra guidance, read `references/storycraft.md` when the task needs a stronger story, a clearer mapping, or a rescue pass after a draft feels flat.

5. Write the answer in this structure unless the user requests another format.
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
- The story has enough room to become vivid when the topic deserves it, rather than collapsing into a short analogy.
- The ending can reveal truth from inside the story world, through a character or a moment of recognition.
- The mapping is precise enough that a knowledgeable reader would not object to the core analogy.
- The plain explanation can stand on its own after the story.
- The final takeaway helps the user remember the idea days later.

Avoid these failure modes:

- A decorative story that ignores the actual mechanism.
- A story that reveals the target term immediately and loses the surprise.
- A one-to-one mapping so strained that the explanation has to apologize for it.
- A cute parable followed by vague explanation.
- A plot that exists only as a thin wrapper around a lecture.
- Technical details that are smuggled into the story as unnatural dialogue.
