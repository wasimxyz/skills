# Skills

Agent skills for Claude and other coding agents. Each folder under `skills/` is one skill, with a `SKILL.md` file and any reference files it reads.

| Skill | What it does |
| --- | --- |
| [human-readable-writing](skills/human-readable-writing/SKILL.md) | Keeps replies, docs, PR bodies, and commit messages in plain English: lead with the answer, use ordinary words, and avoid jargon and filler. |
| [writing-agent-instructions](skills/writing-agent-instructions/SKILL.md) | Guides writing, reviewing, and trimming the text an agent reads: system prompts, AGENTS.md and CLAUDE.md files, skills, tool descriptions, and tool results. |

## Install

To use a skill in Claude Code, copy or link its folder into `~/.claude/skills/`:

```bash
ln -s "$PWD/skills/human-readable-writing" ~/.claude/skills/human-readable-writing
```

To use a skill in Claude on the web or the desktop app, zip its folder and upload it under Settings > Capabilities > Skills.
