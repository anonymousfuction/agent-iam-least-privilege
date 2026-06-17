---
name: agent-iam-least-privilege
description: Scope IAM permissions correctly when an agent provisions, invokes, or spawns other agents on AWS. Use this skill whenever you are writing infrastructure for multi-agent systems, orchestrators, agent runtimes, Lambda/ECS/Step Functions that launch sub-agents, or any code where one execution role can create or assume another. Trigger it even when the user only says "give the agent permission to run tasks," "let the orchestrator start workers," or "set up the role for the agent" — the default the model reaches for is almost always over-permissioned and dangerous in an agentic context.
---

# Agent IAM Least-Privilege

When one agent can spawn, invoke, or provision another, IAM is no longer ordinary access control — it is the blast-radius boundary for autonomous, compounding behavior. A sub-agent inherits whatever its execution role allows, and a self-improving or recursive system can chain those permissions in ways no human reviewed. The default an LLM reaches for (`Action: "*"`, `Resource: "*"`, `iam:PassRole` with a wildcard) turns a single prompt-injected or misbehaving agent into account-wide compromise.

This skill makes you produce roles that are tight by construction. The governing question for every policy statement is: **if this exact agent were fully compromised right now, what is the worst it could do?** Scope until that answer is acceptable.

## Core rules

ALWAYS apply these when writing IAM for any agent that can launch or become another agent:

1. **Never emit `"Action": "*"` or `"Resource": "*"` in an agent execution role.** If you are tempted to, you do not yet understand the agent's job well enough to scope it. Enumerate the concrete actions instead. State the assumption inline if you have to guess.

2. **Scope `iam:PassRole` to a specific role ARN and a specific service.** An agent that can pass an arbitrary role can escalate to that role's privileges. Always pair `iam:PassRole` with a `Condition` on `iam:PassedToService`. This is the single most common and most dangerous mistake in agentic infra.

3. **Spawning is not provisioning.** An orchestrator that *invokes* an existing worker (`lambda:InvokeFunction`, `ecs:RunTask` on a defined task definition) needs far less than one that *creates* workers (`iam:CreateRole`, `lambda:CreateFunction`). Default to invoke-only. Grant creation rights only when the architecture genuinely requires runtime agent generation, and when it does, see `references/recursive-spawning.md`.

4. **Bound the recursion.** If agents can spawn agents, the role must make infinite/exponential spawning impossible. Use a distinct, more restricted role for spawned children than for the parent, so depth strictly decreases in privilege. A child must never be able to assume the parent's role.

5. **Deny privilege-escalation paths explicitly.** Add an explicit `Deny` for `iam:CreateRole`, `iam:AttachRolePolicy`, `iam:PutRolePolicy`, and `iam:CreatePolicyVersion` unless creation is a required, justified capability. An explicit `Deny` cannot be overridden by a later mistaken `Allow`.

6. **Constrain by tag or path, not just ARN, when resources are created at runtime.** Runtime-generated resources have no known ARN at policy-write time. Scope to a naming `path` or a required `aws:ResourceTag` so the agent can only touch resources it legitimately owns.

## Workflow

When asked to write or review an agent's IAM:

1. Identify the agent's role in the topology: **invoker**, **provisioner**, or **spawner** (can create roles/functions at runtime). Say which one you've concluded and why.
2. Enumerate the exact actions that role requires for its job. Nothing speculative.
3. Write each statement scoped to specific resources, with conditions for any `PassRole` or assume-role action.
4. Add the explicit escalation `Deny` block.
5. If the agent spawns children, define the child role separately and lower-privileged, and show how depth is bounded.
6. State the compromise question and answer it in a comment: what's the worst this role can do if fully compromised?

## Output format

Produce the policy as Terraform or CloudFormation matching the user's existing stack (check the repo; default to Terraform if unknown). Inline-comment each non-obvious statement with *why* it is scoped that way — the comment is what survives the next agent editing the file. End with a short "Blast radius" note stating, in one or two sentences, the worst-case if the role is compromised.

## Examples

**Example — orchestrator that invokes existing workers (invoker)**
Input: "Give my orchestrator Lambda permission to run the worker agents."
Output: A role granting `lambda:InvokeFunction` on the specific worker function ARNs only, no `PassRole`, with an explicit `Deny` on role/function creation, and a blast-radius note. NOT `lambda:*` on `*`.

**Example — the PassRole trap (provisioner)**
Input: "The agent needs to launch ECS tasks."
Output: `ecs:RunTask` scoped to the specific task-definition ARN, plus `iam:PassRole` scoped to the single task execution role ARN *with* `Condition: { StringEquals: { "iam:PassedToService": "ecs-tasks.amazonaws.com" } }`. Without that condition the agent can pass any role to ECS and escalate.

## Reference files

- `references/recursive-spawning.md` — read this when the agent can create roles or functions at runtime, or when agents spawn agents to a depth > 1. Covers bounded-depth role chains, tag-scoped runtime resources, and the child-role pattern.
- `references/checklist.md` — a fast pre-merge review checklist for any agent IAM policy. Read before approving or shipping a policy.
