# Context Guidelines

`context-guidelines` is a reusable skill for creating, refactoring, and auditing repository-level agent instruction files such as `AGENTS.md`, `CLAUDE.md`, and `.cursorrules`.

## What It Solves

Repository instruction files often drift into a mix of durable context, temporary task notes, duplicated rules, and harness-specific behavior. This skill keeps those files concise and reusable by treating them as shared memory surfaces for coding agents.

## When To Use It

Use this skill when you need to:

- create the first root instruction file for a repository
- refactor an oversized or stale `AGENTS.md` or `CLAUDE.md`
- synchronize shared guidance across multiple instruction surfaces
- move detailed guidance out of the root file into progressive-disclosure docs
- separate shared repository rules from harness-specific behavior

## Package Contents

- `SKILL.md`: agent-facing workflow and editing checklist
- `README.md`: human-facing overview and publication context
- `agents/openai.yaml`: UI metadata for Codex-compatible skill surfaces

## Install From The Hub

Primary install path:

```bash
npx skills add https://github.com/kevod1997/kevo-skills --skill context-guidelines
```

`context-guidelines` lives inside the `kevo-skills` source hub, but it is still installable as an individual skill through `skills.sh`.

## Manual Consume Option

If you want to install it manually, copy the `context-guidelines/` folder into a skills directory such as `$CODEX_HOME/skills`. The folder is intentionally self-contained so it can still be extracted without an extra wrapper directory.

## Maintenance

Keep the skill aligned with the actual instruction surfaces it is used to shape. When shared repository guidance changes in a target project, update every active instruction file that should carry that guidance in the same pass.

## Background

The skill follows the same general direction as HumanLayer's ["Writing a good CLAUDE.md"](https://www.humanlayer.dev/blog/writing-a-good-claude-md): concise root instructions, progressive disclosure, and explicit separation between shared context and harness-specific rules. The article is background, not the source of truth for this skill.
