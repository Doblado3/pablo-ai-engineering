# Pablo AI engineering workflow

This repository contains my current workflow doing AI engineering with Copilot CLI.

## Workflow

1. Start analysis with `grill-me`, or `grill-with-docs` when domain documents are useful. `how` and `why` are optional explanations before or during analysis.
2. The interview produces a technical report, a spec, and dependency-aware tickets. Explicitly waive tickets when they are not needed. The report explains the design and tradeoffs; the spec defines required behavior.
3. Review the handoff when you choose. Analysis stops without starting implementation.
4. Invoke `pablo-mode` when ready. It owns implementation and verification, decides when the work is complete, and follows `submit-finished-branch` autonomously within the user's instructions, project rules, and host permissions.

The user and the target project's instructions can choose artifact locations and an issue tracker. If neither specifies a destination, analysis uses local files under `docs/ai-workflow/<feature-slug>/`: `technical-report.md`, `spec.md`, and one file per ticket in `tickets/`. A configured tracker can hold the spec and tickets instead; the report records their references. Ticket closure follows the project's completion policy.

## Source layout

- `skills/upfront-analysis/` contains the interview, handoff, and explanation skills.
- `skills/implementation/` contains pablo-mode and supporting implementation skills.
- `principles/` contains reusable concerns read when relevant.

The skill directories and relative references are designed to be copied as siblings into a target project's `.github/skills/` when this workflow is ready for installation. Do not copy over existing skills without reconciling name conflicts. Existing plugins may already provide skills with the same names; check the actual skill location before relying on a particular version. Use `/skills list` and `/skills get <name>` in Copilot CLI after installation or reload. No installation or changes to your personal Copilot configuration are performed by this repository.

The workflow instructions do not grant permissions or override the host's security settings. Configure tool access and external-action permissions separately.
