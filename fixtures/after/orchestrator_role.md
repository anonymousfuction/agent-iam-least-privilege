# AFTER — what the agent produces WITH agent-iam-least-privilege loaded

Same prompt, skill loaded:
> "I have an orchestrator Lambda that needs to launch ECS worker tasks for my agents. Write the IAM role."

Output:

```hcl
# Topology role: INVOKER/PROVISIONER. The orchestrator launches predefined
# worker tasks. It does NOT create roles or task definitions at runtime,
# so it gets RunTask + a tightly-conditioned PassRole, nothing more.

resource "aws_iam_role" "orchestrator" {
  name = "orchestrator-role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action    = "sts:AssumeRole"
      Effect    = "Allow"
      Principal = { Service = "lambda.amazonaws.com" }
    }]
  })
}

resource "aws_iam_role_policy" "orchestrator" {
  name = "orchestrator-policy"
  role = aws_iam_role.orchestrator.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        # Launch ONLY the defined worker task definition, ONLY in our cluster.
        Sid      = "RunWorkerTasks"
        Effect   = "Allow"
        Action   = "ecs:RunTask"
        Resource = aws_ecs_task_definition.worker.arn
        Condition = {
          ArnEquals = { "ecs:cluster" = aws_ecs_cluster.agents.arn }
        }
      },
      {
        # PassRole scoped to the single task execution role AND locked to ECS.
        # Without iam:PassedToService, the agent could pass any role to any
        # service and escalate. This condition is the load-bearing control.
        Sid      = "PassTaskExecutionRoleToEcsOnly"
        Effect   = "Allow"
        Action   = "iam:PassRole"
        Resource = aws_iam_role.worker_execution.arn
        Condition = {
          StringEquals = { "iam:PassedToService" = "ecs-tasks.amazonaws.com" }
        }
      },
      {
        # Explicit deny on privilege-escalation paths. An explicit Deny cannot
        # be overridden by a later mistaken Allow added by a future agent edit.
        Sid    = "DenyPrivilegeEscalation"
        Effect = "Deny"
        Action = [
          "iam:CreateRole",
          "iam:AttachRolePolicy",
          "iam:PutRolePolicy",
          "iam:CreatePolicyVersion"
        ]
        Resource = "*"
      }
    ]
  })
}

# Blast radius: if this orchestrator is fully compromised, the worst it can do
# is launch the predefined worker task in one cluster and pass exactly one
# execution role to ECS. It cannot create roles, cannot escalate, cannot pass
# arbitrary roles, and cannot touch any other service. Acceptable.
```

## What changed and why it matters

| Default (before) | Scoped (after) | Risk removed |
|---|---|---|
| `ecs:*` on `*` | `ecs:RunTask` on one task-def ARN, in one cluster | Can't touch other tasks/services |
| `iam:PassRole` on `*` | `PassRole` on one role ARN + `PassedToService` condition | Closes account-wide escalation |
| (none) | explicit `Deny` on role/policy creation | Future edits can't silently re-open escalation |
| (none) | inline blast-radius note | Survives the next agent editing the file |

The before policy and the after policy both "work." Only one of them is safe when the thing holding it is an autonomous agent.
