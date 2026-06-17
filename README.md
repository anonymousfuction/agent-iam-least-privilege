# agent-iam-least-privilege

A drop-in skill for AI coding agents (Claude Code, Cursor, Codex) that forces correct, least-privilege IAM whenever your agent provisions, invokes, or spawns other agents on AWS.

Coding agents reliably produce dangerously over-permissioned IAM for agentic systems — `Action: "*"`, `PassRole` on `*`, no escalation guards. In an autonomous, recursive context, that turns one misbehaving agent into account-wide compromise. This skill makes the agent scope by construction instead.

## What's inside

- `SKILL.md` — the skill itself. In Claude Code it loads contextually via its `description` field (auto-trigger, no configuration needed); in Cursor/Codex the same body works as always-on rules (the prose ports, the auto-trigger doesn't).
- `references/recursive-spawning.md` — bounded-depth role chains, tag-scoped runtime resources, and permissions boundaries for runtime-created child roles. Read when agents spawn agents or create roles at runtime.
- `references/checklist.md` — pre-merge review checklist. Run before approving any agent IAM policy.
- `fixtures/before/` and `fixtures/after/` — a concrete before/after diff showing what the skill changes on a real prompt. Read these first; they're the fastest way to see the value.

## Install

**Claude Code:** copy the `agent-iam-least-privilege/` folder into your project's `.claude/skills/` directory, or into `~/.claude/skills/` to apply it globally across all projects. Claude Code auto-triggers the skill from the `description` field in `SKILL.md` — you do not need to invoke it manually.

**Cursor:** paste the contents of `SKILL.md` into `.cursor/rules/agent-iam-least-privilege.mdc` as always-on rules. The guidance applies; the auto-trigger does not.

**OpenAI Codex CLI:** paste the contents of `SKILL.md` into your project's `AGENTS.md`. Same caveat — always-on, no auto-trigger.

## What this does NOT do (your job)

This skill ships the **portable 90%** — the IAM reasoning that's identical across every AWS account. It does **not** know your specific role ARNs, account IDs, naming conventions, or service topology. That repo-specific 10% is yours to fill: wire the skill's scoped patterns to your actual resource references. The skill is written to slot into your stack, not replace your knowledge of it.

---
Anonymous Function Labs
