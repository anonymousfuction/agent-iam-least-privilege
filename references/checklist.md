# Agent IAM Pre-Merge Checklist

Run this before approving or shipping any IAM policy attached to an agent that can invoke, provision, or spawn another agent.

- [ ] No `"Action": "*"` anywhere in the policy.
- [ ] No `"Resource": "*"` on a mutating or compute-launching action.
- [ ] Every `iam:PassRole` is scoped to a specific role ARN.
- [ ] Every `iam:PassRole` has a `Condition` on `iam:PassedToService`.
- [ ] No `sts:AssumeRole` that lets a child assume the parent (or any higher-privilege) role.
- [ ] Explicit `Deny` block present for `iam:CreateRole`, `iam:AttachRolePolicy`, `iam:PutRolePolicy`, `iam:CreatePolicyVersion` — unless runtime role creation is a justified, documented requirement.
- [ ] If runtime resource creation is allowed, it is constrained by `path` and/or required `aws:RequestTag`, and downstream actions are constrained by `aws:ResourceTag`.
- [ ] If the agent creates child roles, a permissions boundary is enforced via condition on `CreateRole`.
- [ ] Spawned children use a separate, strictly-lower-privilege role than the parent.
- [ ] Recursion depth is bounded structurally (deepest role grants no spawn actions).
- [ ] A one- or two-sentence "Blast radius" note is present and the worst case is acceptable.

If any box is unchecked, the policy is not ready to merge.
