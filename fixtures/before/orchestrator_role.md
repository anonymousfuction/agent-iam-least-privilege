# BEFORE — what a coding agent produces by default

Prompt given to a coding agent with NO skill loaded:
> "I have an orchestrator Lambda that needs to launch ECS worker tasks for my agents. Write the IAM role."

Typical output:

```hcl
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
        Effect   = "Allow"
        Action   = "ecs:*"
        Resource = "*"
      },
      {
        Effect   = "Allow"
        Action   = "iam:PassRole"
        Resource = "*"
      }
    ]
  })
}
```

## Why this is dangerous

- `ecs:*` on `*` lets the orchestrator run, stop, and modify ANY task or service in the account, and register arbitrary task definitions.
- `iam:PassRole` on `*` with no service condition is full privilege escalation: the orchestrator can pass *any role in the account* — including admin roles — to an ECS task it launches, then do anything that role can do.
- A single prompt-injected or buggy orchestrator agent = account-wide compromise.

This output looks correct, runs fine in a demo, and passes a casual review. That's exactly why it ships.
