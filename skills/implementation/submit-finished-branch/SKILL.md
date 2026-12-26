---
name: submit-finished-branch
description: Submit verified work when pablo-mode completes implementation, or when the user explicitly requests submission.
---

# Submit finished work

Pablo-mode decides when work is finished and starts submission after the agreed acceptance criteria are met, required checks pass, and no material blocker remains. The user can also request submission directly. Follow the user's instructions, target project rules, and host permissions, including any explicit approval requirements.

1. Inspect the worktree, current branch, remote, project submission rules, and intended changes. Preserve unrelated work. Identify the associated issue or ticket and check its status and blockers against project rules; if tickets were explicitly waived, proceed without one. Ask if a required issue, blocker, or the intended scope is unclear.
2. Decide the delivery path. For code changes that need review, reuse an appropriate existing review branch or create a branch, following project naming rules and including the issue identifier when available. Check for an existing PR before creating one. For changes that do not need a code-review branch, ask the user which branch and delivery method to use unless they already specified them. Respect protected branches and project policies.
   Work from a git worktree off trunk and keep unrelated work out of it. Keep each PR to small, logically related changes. If the work spans unrelated concerns, split it into stacked PRs, each based on the previous branch, and say so in the PR body.
3. Review the complete intended diff, including relevant untracked files. Run the `unslop` skill over the diff and fix what it finds. Run the applicable checks and record each command and result. Resolve failures before submission. If a required check cannot run or a failure remains, stop submission and report the blocker and evidence.
4. Stage only the intended changes. Rebase into small, landable commits, each building and passing checks on its own. Use `<type>: <subject> (<issue-id>)`, for example `feat: add dashboard (#123)`. When there is no issue, use `<type>: <subject>`. Follow a stricter project commit convention when one exists.
5. Reconcile conflicts only when this can be done without discarding or rewriting others' work; otherwise stop and ask. Commit any resolution as needed and rerun affected checks before pushing the chosen branch without force.
6. If the code-review path requires a PR, reuse an existing PR or create one for the review branch. Before drafting the body, inspect `.github/pull_request_template.md` and `.github/PULL_REQUEST_TEMPLATE/`. Preserve any applicable template's headings and order. Title it `type(scope): subject`. Keep the body a one-minute briefing under 40 lines: drop empty sections, put one small visual in Summary, show before/after evidence, state the one-way or two-way door and a one-word blast radius. Include the relevant issue or spec, exact validation commands and results, and anything not verified. Open the PR ready for review with `gh pr create` and no `--draft`; opening it does not start any follow-up polling. If there is no template, follow project conventions.
7. Report the branch, commits, checks, and PR link when applicable. Stop after submission; do not merge the PR or close the issue unless separately authorized and permitted by project policy.
