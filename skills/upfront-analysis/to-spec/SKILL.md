---
name: to-spec
description: Synthesize agreed requirements and technical decisions into an implementation-ready spec.
disable-model-invocation: true
---

# To spec

Synthesize the existing conversation, technical report, and relevant project context. When called from grilling, the interview has already happened. When invoked separately, ask about missing material decisions rather than inventing answers.

1. Read the report and relevant code, project instructions, glossary, and ADRs when they exist. For a new project, identify assumptions instead of claiming an existing implementation.
2. Identify the spec destination from the user's instructions or project configuration. If neither specifies one, use `docs/ai-workflow/<feature-slug>/spec.md`. Update the existing spec when appropriate instead of creating duplicates.
3. Write the spec using the sections below. Describe observable requirements and acceptance criteria precisely enough to verify. Use user stories only where they clarify behavior; do not inflate their number. Record technical constraints and decisions without prescribing incidental file paths.
4. Link the technical report and note unresolved decisions. Do not mark the spec ready for implementation if a material requirement or decision is unresolved. Preserve the target tracker's actual status and label conventions rather than assuming a particular plugin or label.

## Spec

- **Problem and goal:** who needs what and why.
- **Scope and non-goals:** included behavior and explicit exclusions.
- **Requirements and acceptance criteria:** observable behavior, important edge cases, errors, and applicable security, privacy, and operational requirements.
- **Technical decisions and constraints:** agreed interfaces, data, dependencies, migrations, and compatibility requirements, with a link to the report for rationale.
- **Verification:** how to demonstrate the requirements, including applicable test seams and existing test conventions.
- **Open decisions and blockers:** owner or next action where known. State when none remain.
- **Tickets:** references to associated tickets, or the user's explicit waiver.
