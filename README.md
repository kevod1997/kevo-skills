# kevo-skills

`kevo-skills` is the source hub for reusable agent skills published from this GitHub repository. Each top-level folder is an individual skill package, while the repo itself is the public source surface used by `skills.sh`.

The skills in this hub are meant to be installed into a project when that best matches their purpose. `context-guidelines` is the current example: it is designed to shape repository instruction files that belong with the target project.

## Current Skills

| Skill | Purpose | Status |
| --- | --- | --- |
| `context-guidelines` | Guidance for writing, auditing, and synchronizing concise repository instruction files such as `AGENTS.md` and `CLAUDE.md` | Active |

## Install From skills.sh

Install the current skill directly from this hub repo:

```bash
npx skills add https://github.com/kevod1997/kevo-skills --skill context-guidelines
```

This repo is intentionally structured so future skills can be installed the same way, by changing only the `--skill` value.

For `context-guidelines`, the intended mode is project scope. It is not meant to be treated as a personal global preference package.

## Package Convention

Every skill lives in its own top-level folder. The folder itself is the reusable skill package, and the repository is the canonical public source for installation and discovery.

```text
skill-name/
|-- SKILL.md
|-- README.md
|-- agents/
|   `-- openai.yaml
|-- references/   # optional
|-- scripts/      # optional
`-- assets/       # optional
```

Keep optional directories only when the skill actually needs them. Avoid wrapper folders such as `skills/`; this hub stays flat so each skill remains easy to inspect, extract, and install from the same repo.

## Working With A Skill

1. Keep `SKILL.md` as the agent-facing source of truth.
2. Keep `README.md` human-facing and publication-ready.
3. Add `agents/openai.yaml` when UI metadata is useful.
4. Keep each skill self-contained enough to copy out of this repo without extra repo context.

## Publishing Notes

This repo is the source hub, not a monolithic product site and not a per-skill standalone repo by default. Skills should stay easy to extract, version, and publish on their own, while the default public install path remains this hub.

Public docs should describe the right scope for each skill. For `context-guidelines`, that means installation into the target project rather than a global user-level install.

`skills.sh.json` is not needed yet. It only customizes how the repo page is grouped on `skills.sh`, which becomes useful once the hub contains several public skills.
