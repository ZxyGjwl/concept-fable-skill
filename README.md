# Concept Fable / 寓言解惑

`concept-fable` is a bilingual-friendly agent skill for explaining difficult concepts, emerging professional terms, system design ideas, and hard-to-read code logic through vivid Chinese fables.

The skill researches the real mechanism first, then writes a warm, immersive, story-driven fable whose truth emerges naturally near the end. After the story, it explains the concept plainly and maps the story back to the original idea.

## Use Cases

- Understand obscure concepts or abstract principles.
- Explain emerging technical or professional terms.
- Turn difficult code logic into a memorable story.
- Teach architecture, algorithms, systems, or product mechanisms in a way people actually want to read.

## Install For Codex

Clone this repository as a personal Codex skill:

```bash
git clone <repo-url> ~/.codex/skills/concept-fable
```

Then start a new Codex thread or refresh your session. You can invoke it explicitly:

```text
[$concept-fable] 用寓言故事讲清楚零知识证明
```

## Install For Claude Code

Claude Code discovers personal skills from `~/.claude/skills/<skill-name>/SKILL.md`.

Clone this repository as a personal Claude Code skill:

```bash
git clone <repo-url> ~/.claude/skills/concept-fable
```

Then invoke it directly in Claude Code:

```text
/concept-fable 用寓言故事讲清楚向量数据库
```

This repository also includes a project-level Claude Code copy at:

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

## Notes

- `SKILL.md` and `references/storycraft.md` are the core skill files.
- `agents/openai.yaml` is Codex UI metadata.
- `.claude/skills/concept-fable/` mirrors the core files for Claude Code project-level discovery.
