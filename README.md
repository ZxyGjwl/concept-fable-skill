# Concept Fable / 寓言解惑

## 中文

`concept-fable` 是一个同时适配 Codex 和 Claude Code 的 agent skill，用来把晦涩概念、新兴专业名词、系统设计思想、算法机制或难读的代码逻辑，讲成一个有趣、通俗、娓娓道来的中文寓言故事。

它的核心不是“硬编一个比喻”，而是先调研和还原真实机制，再写一个温柔奇趣、带现代童话感的故事。故事可以更长、更生动，也可以通过角色、关键瞬间、物件或反复出现的规则，在接近结尾时自然揭开真相。故事之后会补充清晰解释，把寓言和原概念一一扣上。

### 适合场景

- 想弄懂一个抽象、晦涩或难以入口的概念。
- 想理解一个新兴技术词、专业名词或产品机制。
- 想把复杂代码逻辑、架构流程、系统设计讲得更容易记住。
- 想把技术、业务或科学原理讲成别人愿意读下去的故事。

### 安装到 Codex

把仓库 clone 到 Codex 的个人 skills 目录：

```bash
git clone git@github.com:ZxyGjwl/concept-fable-skill.git ~/.codex/skills/concept-fable
```

然后新开一个 Codex 线程，或刷新当前会话。可以显式调用：

```text
[$concept-fable] 用寓言故事讲清楚零知识证明
```

### 安装到 Claude Code

Claude Code 会从 `~/.claude/skills/<skill-name>/SKILL.md` 发现个人 skill。

把仓库 clone 到 Claude Code 的个人 skills 目录：

```bash
git clone git@github.com:ZxyGjwl/concept-fable-skill.git ~/.claude/skills/concept-fable
```

然后在 Claude Code 中直接调用：

```text
/concept-fable 用寓言故事讲清楚向量数据库
```

本仓库也内置了 Claude Code 项目级 skill 副本：

```text
.claude/skills/concept-fable/SKILL.md
```

因此当这个仓库本身作为 Claude Code 项目打开时，也可以被 Claude Code 发现。

### 仓库结构

```text
.
├── SKILL.md
├── references/
│   └── storycraft.md
├── agents/
│   └── openai.yaml
└── .claude/
    └── skills/
        └── concept-fable/
            ├── SKILL.md
            └── references/
                └── storycraft.md
```

### 说明

- `SKILL.md` 和 `references/storycraft.md` 是核心 skill 文件。
- `agents/openai.yaml` 是 Codex 的 UI 元数据。
- `.claude/skills/concept-fable/` 是 Claude Code 项目级发现用的镜像副本。

---

## English

`concept-fable` is an agent skill for both Codex and Claude Code. It explains obscure concepts, emerging professional terms, system design ideas, algorithms, and hard-to-read code logic through vivid Chinese fables.

The skill does not simply decorate an explanation with a metaphor. It first researches and reconstructs the real mechanism, then writes a warm, immersive, modern-fairy-tale-style fable. The story can be longer and more atmospheric, and the truth may emerge naturally through a character, a decisive moment, a meaningful object, or a repeated rule near the end. After the story, the skill explains the concept plainly and maps the fable back to the original idea.

### Use Cases

- Understand abstract, obscure, or hard-to-enter concepts.
- Explain emerging technical terms, professional vocabulary, or product mechanisms.
- Turn complex code logic, architecture flows, or system designs into memorable stories.
- Teach technical, business, or scientific ideas in a way people actually want to read.

### Install For Codex

Clone this repository into your personal Codex skills directory:

```bash
git clone git@github.com:ZxyGjwl/concept-fable-skill.git ~/.codex/skills/concept-fable
```

Then start a new Codex thread or refresh your session. You can invoke it explicitly:

```text
[$concept-fable] Explain zero-knowledge proofs through a vivid fable.
```

### Install For Claude Code

Claude Code discovers personal skills from `~/.claude/skills/<skill-name>/SKILL.md`.

Clone this repository into your personal Claude Code skills directory:

```bash
git clone git@github.com:ZxyGjwl/concept-fable-skill.git ~/.claude/skills/concept-fable
```

Then invoke it directly in Claude Code:

```text
/concept-fable Explain vector databases through a vivid fable.
```

This repository also includes a project-level Claude Code copy at:

```text
.claude/skills/concept-fable/SKILL.md
```

That makes the skill discoverable when this repository itself is opened as a Claude Code project.

### Structure

```text
.
├── SKILL.md
├── references/
│   └── storycraft.md
├── agents/
│   └── openai.yaml
└── .claude/
    └── skills/
        └── concept-fable/
            ├── SKILL.md
            └── references/
                └── storycraft.md
```

### Notes

- `SKILL.md` and `references/storycraft.md` are the core skill files.
- `agents/openai.yaml` is Codex UI metadata.
- `.claude/skills/concept-fable/` mirrors the core files for Claude Code project-level discovery.
