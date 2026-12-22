---
name: to-tickets
description: Break an agreed spec into verifiable tickets with acceptance criteria and explicit blocking dependencies.
disable-model-invocation: true
---

# To tickets

Use the spec as the source of required behavior and the technical report for decisions and tradeoffs. If invoked with only a conversation or plan, first identify the agreed requirements and surface any material uncertainty. Read relevant project context and existing tracker records.

1. Identify the configured tracker and its status and dependency conventions. If none is specified, use local files. Check for existing tickets before creating or updating records so a retry does not duplicate work.
2. Divide the work into small, verifiable units, preferably end-to-end slices that deliver observable behavior. A necessary enabling change or a wide migration can be a separate unit when a vertical slice is impractical. Sequence migrations so intermediate states are safe and verifiable.
3. For each ticket record:
   - A descriptive title and reference to the parent spec and relevant report.
   - The behavior or enabling outcome to deliver and its scope.
   - Specific, testable acceptance criteria and important constraints.
   - Only genuine blockers, identified by stable ticket references, or `None`.
   - The current status using the configured tracker's conventions.
4. Ensure every required behavior has an owner, every dependency resolves, and the graph is acyclic. A ticket is ready to start only when its required decisions are settled and its blockers are implemented, integrated, and verified. Identify independent work without pretending shared files or state cannot conflict.
5. Publish the tickets to the configured destination. Use native blocking relationships when available; otherwise record blockers in each ticket. Link the tickets from the spec and report their locations. Do not close the parent spec or mark unfinished work complete.

For local tracking, create one file per ticket in the configured directory. If no local layout is specified, use `docs/ai-workflow/<feature-slug>/tickets/` and number files in dependency order. Use `blocked`, `ready`, `implemented`, and `done` as statuses: `implemented` means integrated and verified but awaiting the project's completion policy; `done` means that policy is satisfied. For an issue tracker, create blockers before dependent issues so references resolve, and use its status conventions.
