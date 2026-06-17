# Recursive and Runtime Spawning

Read this when an agent can create IAM roles or functions at runtime, or when agents spawn agents beyond a single level. This is the highest-risk agentic-infra pattern: privileges can compound across a chain no human reviewed.

## Bounded-depth role chains

The invariant: **privilege must strictly decrease with spawn depth.** A parent agent uses `role-agent-depth0`. Any child it spawns runs as `role-agent-depth1`, which is a separate role with a strict subset of the parent's permissions and, critically, *cannot spawn further* unless depth-2 is explicitly modeled. This makes uncontrolled recursion structurally impossible rather than relying on application-level guards that an agent might rewrite.

- The child role's trust policy allows assumption only by the parent's role ARN, never the reverse.
- Each depth level is a named role with its own policy. Do not parameterize one role to "become" different privilege levels — that collapses the boundary.
- If your architecture needs unbounded depth, that is a design smell. Require a human-set `max_depth` enforced at the role level (e.g., the deepest permitted role grants no spawn actions at all).

## Tag-scoped runtime resources

Runtime-created resources have no ARN at policy-write time, so you cannot scope by ARN. Instead:

- Require the agent to tag everything it creates with a fixed key, e.g. `aws:RequestTag/ManagedBy = "orchestrator-x"`, enforced via a `Condition` on the create action.
- Scope all subsequent read/modify/delete actions with `Condition: { StringEquals: { "aws:ResourceTag/ManagedBy": "orchestrator-x" } }` so the agent can only touch resources it created — not pre-existing infrastructure that happens to share a service.
- Combine with a name `path` prefix (e.g. roles under `/agents/orchestrator-x/`) and scope `iam:*` actions to that path. The agent physically cannot create or modify roles outside its own namespace.

## The child-role creation pattern

If a spawner must create roles for its children at runtime:

1. Grant `iam:CreateRole` only with `Condition` on the `/agents/<orchestrator>/` path.
2. Grant `iam:AttachRolePolicy`/`iam:PutRolePolicy` only for a fixed allowlist of managed-policy ARNs — never customer-managed or inline policies the agent authors itself. An agent that can write its children's inline policies can grant them anything.
3. Explicitly `Deny` `iam:AttachRolePolicy` for the `AdministratorAccess` ARN and any policy granting `iam:*`.
4. The created child role's permissions boundary should be a pre-defined managed policy, set via `iam:PermissionsBoundary` condition on `CreateRole`. This caps the child's max privilege no matter what policy the agent attaches.

The permissions boundary is the load-bearing control here: even a fully compromised spawner cannot mint a child more powerful than the boundary allows.

## Blast-radius reasoning for chains

For a chain, the worst case is the *union* of every role's permissions, because a compromise at the top can walk down. State this explicitly when documenting a spawning architecture: "Worst case if the depth-0 orchestrator is compromised: it can invoke depth-1 workers and create roles only under /agents/orchestrator-x/ bounded by `agent-child-boundary`, which permits only S3 read on bucket Y. It cannot escalate to admin, cannot pass arbitrary roles, and cannot create resources outside its namespace."
