---
name: pablo-mode
description: Lead implementation of an agreed project or feature from its analysis artifacts, coordinating tickets, verification, review, and delivery.
disable-model-invocation: true
---

# Pablo mode

The user starts this phase explicitly. Own the work from intake through verified delivery. Work autonomously within the user's instructions and the host's permissions. Do not start a new analysis interview unless an unresolved decision blocks implementation.

## Intake

1. Find the technical report, spec, and tickets from the user's references or the project's workflow records. Read the spec and report, the relevant tickets and their dependencies, and applicable project instructions. If the references are ambiguous, ask which artifacts to use.
2. The spec defines required behavior. The report explains technical decisions and tradeoffs. Tickets divide that work and must trace back to the spec. Surface material contradictions or missing product decisions before implementing; do not silently invent requirements.
3. Expect tickets unless the user explicitly waived them. If tickets are missing and were not waived, ask for them or offer to create them. If waived, use the spec and report to plan verifiable units.
4. Inspect the repository, working tree, and available tools. Preserve unrelated work. Identify the target branch, verification commands, tracker, and delivery constraints from project instructions and the user's request. If a necessary choice is unresolved, ask.

## Implementation

1. Build a dependency-aware plan. Start only work whose prerequisites are satisfied. Use small, independently verifiable units; execute sequentially unless independent parallel work and the available tools justify delegation.
2. For each unit, inspect relevant code and prior art, apply the task-specific checks below, implement the agreed behavior, and run focused checks. Use test-first development where appropriate; a feature is not automatically a bug fix. If a check cannot run, record the limitation and the closest evidence available.
3. Apply relevant principles below. Read their instructions before applying them. In this repository they live at `principles/<name>/SKILL.md`; if installed as project skills, their directories are siblings of this skill. Project-specific rules belong to the target project.
4. Delegate only when useful and supported. Give each worker its scope, artifact references, dependencies, and verification criteria. The lead remains responsible for integrating and checking every result. Avoid concurrent edits to shared state unless isolation is established. Never reset or remove a worktree containing work you do not own.
5. If implementation reveals a material requirement or design conflict, stop that work and ask the user. Record approved decisions in the authoritative artifacts and update affected tickets. Continue unrelated ready work when safe.
6. Review the completed change against the spec and project standards. Run appropriate final checks on the integrated result, not only individual tickets. Fix confirmed issues and rerun affected checks.
7. Decide whether the work is complete: the agreed acceptance criteria must be met, required checks must pass, and no material blocker may remain. When complete, read and follow [submit-finished-branch](../submit-finished-branch/SKILL.md) without waiting for a separate finish confirmation, subject to the user's instructions, project rules, and host permissions. Otherwise report the blocker and evidence without claiming completion.

For an existing ticket graph, `implement-spec` describes the scheduling and integration details. Read the copy in this workflow, not an unrelated same-named installed skill. The user may waive tickets, in which case this skill remains the implementation lead.

External actions must respect the host's permissions and the user's instructions. Pause for destructive or irreversible actions, including data deletion, force-pushing shared branches, and production deployment, unless explicitly authorized for the specific action.

## Task-specific checks

- **Refactoring:** Before changing structure, identify the behavior and contracts that must remain unchanged and capture a baseline with representative checks. Afterward, rerun those checks and verify the preserved behavior.
- **Bug fixes:** After fixing the root cause, rerun the original reproduction and confirm the reported failure is resolved. If it cannot be reproduced or rerun, report the limitation and the closest verification used.
- **Performance:** Before optimizing, measure a representative workload and establish a regression threshold grounded in the requirement and measurement variability. Compare each experiment against the same baseline and record its result and whether it was kept or reverted. If reliable measurement is unavailable, report the gap rather than claim an improvement.

## Principles

- `laziness-protocol`: prefer the smallest complete change when adding or refactoring.
- `boundary-discipline`: validate external data and handle boundary failures.
- `exhaust-design-space`: compare alternatives for consequential novel designs.
- `fix-root-causes`: investigate and address the cause when debugging.
- `make-operations-idempotent`: account for retries and interrupted operations.
- `guard-the-context-window`: manage scope and context during long work.
- `never-block-on-the-human`: proceed on reversible execution decisions while respecting product direction and approval boundaries.
- `prove-it-works`: verify outcomes and report the evidence and gaps.
