# skills

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-plugin-d97757)](#as-a-claude-code-plugin)
[![Agent Skills](https://img.shields.io/badge/Agent_Skills-cross--agent-2ea44f)](https://agentskills.io)
[![Install](https://img.shields.io/badge/install-npx_skills-2088ff)](#with-npx-skills-any-agent)

My collection of cross-agent [Agent Skills](https://agentskills.io). Each skill
is a self-contained folder of instructions that any compatible agent (Claude
Code, Cursor, Codex, OpenCode, …) loads on demand. Install them with
`npx skills` or as a Claude Code plugin marketplace.

## Skills

| Skill | What it does | Docs |
|---|---|---|
| `refine-prompt` | Interview-style prompt refiner — picks a prompt-engineering framework for your task, asks only the missing details, assembles a structured prompt, confirms it, then runs it. | [README](skills/refine-prompt/README.md) |

## Install

### With `npx skills` (any agent)

```bash
# List what's in this repo
npx skills add ph3on1x/skills --list

# Install one skill
npx skills add ph3on1x/skills --skill refine-prompt

# Target a specific agent (e.g. Claude Code), or install everything
npx skills add ph3on1x/skills --skill refine-prompt -a claude-code
npx skills add ph3on1x/skills --all
```

### As a Claude Code plugin

```text
/plugin marketplace add ph3on1x/skills
/plugin install refine-prompt@ph3on1x-skills
```

### Manually

Clone the repo and copy a skill folder into your skills directory:

```bash
git clone https://github.com/ph3on1x/skills
cp -r skills/skills/refine-prompt ~/.claude/skills/refine-prompt
```

## Security

Skills are executable instructions. Review a skill's `SKILL.md` before
installing it — only run skills from sources you trust.

## Adding a skill

1. Create `skills/<name>/SKILL.md` with YAML frontmatter — a kebab-case `name`
   (matching the folder) and a `description` written in the third person that
   includes the literal phrases a user would say to trigger it.
2. Put long-form detail in `skills/<name>/references/` and link to it from
   `SKILL.md` (progressive disclosure — keep the body under ~500 lines).
3. Add a per-skill `README.md` and a matching entry to
   `.claude-plugin/marketplace.json`.

## License

[MIT](LICENSE) © 2026
