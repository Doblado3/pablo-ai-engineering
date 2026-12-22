---
name: type-system-discipline
description: "Apply when designing types or function signatures. Model valid states, distinguish primitives when useful, parse external data, and derive types from authoritative schemas."
disable-model-invocation: false
---

# Type System Discipline

Make the compiler reject impossible states, mismatched primitives, and unhandled variants.

- **Distinguish semantic primitives when useful.** Give values distinct types when mixing them up is a realistic risk and the type improves the design. Validate at creation where necessary.
- **External data is untyped until parsed.** JSON, RPC payloads, CLI args, config, environment variables, and database rows go through a parse function at the boundary that returns the typed model.
- **Derive types from authoritative schemas.** When a schema file owns a shape, derive the type from it instead of hand-rolling a parallel one.

For TypeScript syntax, see the **typescript-best-practices** skill.