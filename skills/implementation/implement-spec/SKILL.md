---
name: implement-spec
description: Execute a spec and its dependency-ordered tickets under pablo-mode, integrating and verifying the complete result.
disable-model-invocation: true
---

# Implement a spec

Pablo-mode owns the implementation phase. Use this procedure when a spec has tickets. Read the specific report, spec, and tickets identified by the user or project configuration; do not assume a particular tracker or plugin.

1. Validate the task graph. Each ticket needs an identifiable status, acceptance criteria, and resolvable blockers. Detect missing references and cycles before starting. Clarify contradictions and material missing decisions with the user.
2. Establish the target branch and delivery policy from the user's request and project conventions. Inspect the working tree and preserve existing changes. Create a branch or worktree only when appropriate and supported; never reset an existing worktree to make it fit the plan.
3. Select a ready ticket whose blockers are implemented, integrated, and verified. Implement and verify its acceptance criteria. Record the evidence and status in the configured tracker, and update the status of newly unblocked tickets. A ticket can unblock subsequent work while its issue remains open pending merge; close or mark it complete only under the tracker's and project's completion policy.
4. Run independent ready tickets in parallel only when their changes can be isolated and the environment supports it. If using workers, provide the spec, ticket, relevant decisions, starting revision, and required checks. Integrate each result and verify it on the target integration state before unblocking dependent work.
5. If a ticket is blocked, record the reason. Continue other independent work when safe. If a material product decision or authorization is needed, ask the user rather than guessing.
6. When all required tickets are implemented, verify the integrated result against the complete spec and review it against project standards. Fix confirmed issues and rerun the affected checks.
7. When the complete spec is verified and no material blockers remain, follow [submit-finished-branch](../submit-finished-branch/SKILL.md) without waiting for a separate finish confirmation. A PR can reference the spec and tickets, but opening or marking it ready does not mean the work has landed. Close issues only when separately authorized and the completion policy is met.
8. Clean up only worktrees and temporary resources created for this task, after checking that they contain no unintegrated work. Report the resulting branch or PR, tracker state, verification evidence, and outstanding blockers.
