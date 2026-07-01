# Concept Fable / 寓言解惑

把难懂概念讲成一篇真的想读下去的中文故事。

`concept-fable` 是一个兼容 Codex 和 Claude Code 的 agent skill。它适合解释抽象概念、新兴技术词、系统设计、算法机制、业务规则、架构取舍，甚至一段绕来绕去的代码逻辑。

它不是把概念硬套进“某座城市里有一群分工明确的人”。最新版会先抓住真实机制，再挑一个更贴合的故事世界：极地科考日志、深海黑匣子、太空站故障夜、悬疑旅馆密室、失忆侦探案卷、午夜便利店、旧胶片修复、赛博朋克记忆市场、神话铸剑仪式……故事读起来有悬念、有画面，最后再把谜底和概念一一扣上。

## 它会怎么讲

- 先弄清真实机制：关键角色、输入输出、约束、失败模式和常见误解。
- 再选择故事包：题材、类型、冲突、情绪钩子和揭晓方式。
- 避开万能模板：默认不使用城市、工坊、办公室、流水线式比喻。
- 最后给出结构化解释：`寓言故事`、`谜底揭开`、`对应关系`、`通俗解释`、`一句话带走`。

## 适合场景

- “这个概念我看定义能看懂，但记不住。”
- “这个系统机制太抽象，想要一个能讲给别人听的版本。”
- “这段代码或架构流程很绕，希望先建立直觉。”
- “我不想要干巴巴的教科书解释，想要一个有趣但不失真的故事。”

## 安装到 Codex

把仓库 clone 到 Codex 的个人 skills 目录：

```bash
git clone git@github.com:ZxyGjwl/concept-fable-skill.git ~/.codex/skills/concept-fable
```

然后新开一个 Codex 线程，或刷新当前会话。可以显式调用：

```text
[$concept-fable] 用寓言故事讲清楚零知识证明
```

## 安装到 Claude Code

Claude Code 会从 `~/.claude/skills/<skill-name>/SKILL.md` 发现个人 skill。

把仓库 clone 到 Claude Code 的个人 skills 目录：

```bash
git clone git@github.com:ZxyGjwl/concept-fable-skill.git ~/.claude/skills/concept-fable
```

然后在 Claude Code 中直接调用：

```text
/concept-fable 用寓言故事讲清楚向量数据库
```

本仓库也内置 Claude Code 项目级 skill 镜像：

```text
.claude/skills/concept-fable/SKILL.md
```

因此当这个仓库本身作为 Claude Code 项目打开时，也可以被 Claude Code 发现。

## 仓库结构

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

## 兼容性说明

- `SKILL.md` 和 `references/storycraft.md` 是核心 skill 文件。
- `agents/openai.yaml` 是 Codex 的 UI 元数据。
- `.claude/skills/concept-fable/` 是 Claude Code 项目级发现用的镜像副本。
- 根目录 skill 与 Claude Code 镜像保持同步，避免不同入口读到不同版本。

---

## English

`concept-fable` is an agent skill for Codex and Claude Code that turns difficult ideas into vivid Chinese fables.

It is useful for abstract concepts, emerging technical terms, system design ideas, algorithms, business mechanisms, architecture tradeoffs, and hard-to-read code paths. Instead of forcing every topic into the same city, workshop, or office metaphor, the latest version chooses a story world that matches the real mechanism: polar expedition logs, deep-sea black boxes, space-station emergencies, sealed hotel mysteries, forgotten detective files, midnight convenience stores, restored film reels, cyberpunk memory markets, mythic forging rituals, and more.

The result is story first, explanation second: a readable fable with tension and payoff, followed by a clear reveal, story-to-concept mapping, plain explanation, and one-line takeaway.

## What It Does

- Researches or reconstructs the real mechanism before storytelling.
- Chooses a fitting narrative package: genre, engine, emotional hook, theme, and reveal mode.
- Avoids generic city/workshop/process metaphors by default.
- Answers with `寓言故事`, `谜底揭开`, `对应关系`, `通俗解释`, and `一句话带走`.

## Use Cases

- You understand a definition, but cannot remember the idea.
- You need a shareable explanation for a complex system or mechanism.
- You want intuition before reading dense code or architecture details.
- You want an explanation that is fun without becoming inaccurate.

## Install For Codex

Clone this repository into your personal Codex skills directory:

```bash
git clone git@github.com:ZxyGjwl/concept-fable-skill.git ~/.codex/skills/concept-fable
```

Then start a new Codex thread or refresh your session. You can invoke it explicitly:

```text
[$concept-fable] Explain zero-knowledge proofs through a vivid fable.
```

## Install For Claude Code

Claude Code discovers personal skills from `~/.claude/skills/<skill-name>/SKILL.md`.

Clone this repository into your personal Claude Code skills directory:

```bash
git clone git@github.com:ZxyGjwl/concept-fable-skill.git ~/.claude/skills/concept-fable
```

Then invoke it directly in Claude Code:

```text
/concept-fable Explain vector databases through a vivid fable.
```

This repository also includes a project-level Claude Code mirror at:

```text
.claude/skills/concept-fable/SKILL.md
```

That makes the skill discoverable when this repository itself is opened as a Claude Code project.

## Structure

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

## Compatibility Notes

- `SKILL.md` and `references/storycraft.md` are the core skill files.
- `agents/openai.yaml` is Codex UI metadata.
- `.claude/skills/concept-fable/` mirrors the core files for Claude Code project-level discovery.
- The root skill and Claude Code mirror stay synchronized so both entry points expose the same behavior.
