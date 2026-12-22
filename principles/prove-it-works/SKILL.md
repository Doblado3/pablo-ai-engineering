---
name: prove-it-works
description: "Apply after completing a task, before declaring done. Verify against the real artifact (run the feature, read the actual value, inspect the diff), not a proxy, self-report, or 'it compiles.'"
disable-model-invocation: true
---

# Prove It Works

Verify every output by checking the real thing directly: run the feature, read the actual value, inspect the diff. Proxies (file mtimes, self-reports, cached output, "it compiles") do not count. When a check fails, suspect the observation method before the system.

Script the check when you can. A deterministic script that reruns the comparison beats a one-time look. Keep its output where the human can see it, and commit it only when the trail must be auditable later.

Always prefer direct verification over indirect signals. For example, run the feature to see its effect rather than trusting a log message, read the actual file contents rather than relying on modification times, and inspect the diff rather than assuming the patch applied correctly.

Use safe test data and respect the target project's verification instructions. Report which checks ran, their results, and what remains unverified. A build or typecheck alone does not demonstrate runtime behavior.