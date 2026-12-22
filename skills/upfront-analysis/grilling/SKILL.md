---
name: grilling
description: Interview the user about a project or feature, then produce a technical report, spec, and dependency-aware tickets.
---

# Grilling

The user starts upfront analysis with `grill-me` or `grill-with-docs`. Interview them to resolve product and technical decisions before producing the handoff. Do not start implementation or invoke pablo-mode; the user starts that phase separately.

## Interview

1. Establish the goal, actors, scope, constraints, and existing context. Explore the repository and available records for facts rather than asking the user to retrieve them. For a new project, distinguish the intended design from existing behavior.
2. Map decisions as a tree. Ask the current frontier: decisions whose prerequisites are settled. Recommend an answer for each question and wait for the user's response before asking dependent questions. Use the host's question mechanism when available.
3. Stress-test important scenarios, failure cases, security and privacy implications, verification, and operational constraints where relevant. Keep questioning proportional to the work. Label assumptions and uncertainties; do not make a product decision on the user's behalf.
4. Confirm the shared understanding when the material decisions are resolved. If a necessary decision remains open, record it as a blocker rather than presenting the work as ready.

When started through `grill-with-docs`, apply the accompanying domain-modeling instructions throughout the interview. `how` and `why` are optional, user-invoked explanations and may be used before or during this phase.

## Produce the handoff

Identify the destination for each artifact from the user's instructions or the target project's configuration. The report is a project document. The spec and tickets can be project files or tracker issues; use the configured tracker. If none is specified, use local files: `docs/ai-workflow/<feature-slug>/technical-report.md`, `spec.md`, and `tickets/`. Record the chosen locations and tracker in the report and spec. Avoid duplicate artifacts on retries by checking for existing records first.

1. Write a technical report covering the goal and context, current state or greenfield assumptions, proposed design and interfaces, key decisions and alternatives with tradeoffs, dependencies and risks, verification and rollout considerations, and unresolved questions. Distinguish evidence from assumptions. Link supporting sources when available.
2. Read and follow [to-spec](../to-spec/SKILL.md), using the interview and report. The spec is authoritative for required behavior; the report explains the technical reasoning. Link them in both directions where the destination allows.
3. Unless the user explicitly says tickets are not required, read and follow [to-tickets](../to-tickets/SKILL.md). Create tickets from the spec and report, with acceptance criteria and explicit blockers. If tickets are waived, record that decision in the spec.
4. Check that the artifacts agree, all required behavior is represented, dependencies resolve, and open decisions are visible. Do not mark blocked work ready. Report the artifact locations, unresolved blockers, and whether tickets were waived. Stop and wait for the user to invoke pablo-mode when ready.
