---
name: context-guidelines
description: Provides context engineering principles and best practices for writing, refactoring, auditing, and synchronizing project-level agent instruction files such as CLAUDE.md, AGENTS.md, and .cursorrules. Use when Codex needs to create or update base instructions for a coding agent, keep multiple instruction files aligned, or establish progressive disclosure documentation for agent workflows.
---

# Context Guidelines

## Treat Agent Instruction Files as Shared Memory

Treat `CLAUDE.md`, `AGENTS.md`, `.cursorrules`, and similar root instruction files as shared memory surfaces for coding agents.

Assume each new session starts with little or no project knowledge. Put only the context that is broadly useful across many tasks into these files.

Use these files to answer three questions quickly:

1. What is this repository?
2. How is it organized?
3. How should the agent work safely inside it?

## Audit the Active Instruction Surfaces First

Inspect the repository before editing anything.

Look for:

- `CLAUDE.md`
- `AGENTS.md`
- `.cursorrules`
- other root-level agent instruction files

Determine which guidance is:

- shared across all agents and harnesses
- specific to one tool or harness

Update every active instruction surface that carries the shared guidance.

If both `CLAUDE.md` and `AGENTS.md` exist, update both in the same pass and keep overlapping rules aligned. Do not change one and leave the other stale.

Keep harness-specific behavior in the relevant file, but keep shared repository facts and working conventions synchronized.

## Write for Broad Reuse

Keep root instruction files concise and universally applicable.

Include:

- project purpose and domain
- stack and major frameworks
- repository or monorepo map
- key commands for build, test, typecheck, and local run
- safety constraints and repo-specific working rules
- links or pointers to deeper docs when task-specific detail is needed

Avoid:

- long style guides that linters or formatters should enforce
- task-specific implementation instructions
- copied code snippets that will drift from source
- temporary "hotfix" rules added for one bad prior session

Prefer pointers to authoritative docs over repeated detail.

## Use Progressive Disclosure

Keep the root instruction file short. Move detailed or task-specific guidance into separate documents with descriptive names.

Examples:

```text
agent_docs/
  building-the-project.md
  running-tests.md
  service-architecture.md
  database-schema.md
  deployment-notes.md
```

In the root instruction file, tell the agent where those deeper docs live and when to read them.

Prefer file references to copies. Point to the real source of truth whenever possible.

## Separate Shared Rules from Harness-Specific Rules

Write shared repository context once conceptually, then mirror it across the active instruction files that need it.

Examples of shared guidance:

- repository purpose
- project structure
- standard validation commands
- safety rules for edits and secrets

Examples of harness-specific guidance:

- how a particular tool injects repository instructions
- tool-specific reminder behavior
- special trigger files that only one harness reads

When both shared and harness-specific rules live in the same file, make the boundary obvious.

## Keep the Files Small Enough to Be Followed

Assume instruction-following quality degrades as instruction count grows.

Favor fewer, stronger rules over large collections of weak rules.

Keep only information that is likely to matter in many sessions. Root instruction files are high-leverage and high-cost because they recur constantly.

## Remember Claude-Specific Behavior, but Do Not Generalize It

Claude-specific behavior can matter, but it should not define the whole skill.

For example, Claude Code may treat `CLAUDE.md` as potentially irrelevant context and ignore parts of it when they are not broadly applicable. That makes concise, universally useful guidance even more important in `CLAUDE.md`.

Do not assume the same behavior applies to `AGENTS.md` in every other harness. Describe Claude behavior as Claude-specific, then keep the broader skill centered on shared instruction design principles.

## Do Not Use the Instruction File as a Linter

Do not stuff formatting, naming, or style minutiae into root instruction files when deterministic tools can enforce them.

Use linters, formatters, hooks, and CI for repeatable enforcement. Reserve root instruction files for project context, operational constraints, and high-value agent workflow guidance.

## Do Not Auto-Generate Blindly

Treat root instruction files as high-leverage project configuration.

Do not accept auto-generated content without review. Rewrite generated text so it reflects the real repository, keeps only durable guidance, and stays consistent across `CLAUDE.md`, `AGENTS.md`, and any other active instruction surfaces.

## Editing Checklist

When asked to create, refactor, or audit agent instruction files:

1. Inspect which instruction files exist.
2. Identify shared guidance versus harness-specific guidance.
3. Update every active file that should carry the shared guidance.
4. If both `CLAUDE.md` and `AGENTS.md` exist, keep overlapping sections synchronized.
5. Remove stale, task-specific, or duplicate instructions.
6. Replace bulky detail with pointers to deeper docs where appropriate.
7. Verify the remaining content is concise, durable, and broadly applicable.

## In Conclusion

Use root instruction files to onboard agents to the repository, not to micromanage every task.

- Keep them concise.
- Keep them broadly applicable.
- Keep shared guidance synchronized across `CLAUDE.md` and `AGENTS.md` when both exist.
- Keep harness-specific caveats clearly labeled.
- Keep detailed guidance in separate docs that agents can read only when needed.
