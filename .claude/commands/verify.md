---
description: "Verify the active OpenSpec change before completion."
---

# Verify

Verification must prove OpenSpec scenarios, not just syntax.

## Steps

1. Read active change specs.
2. Map each scenario to a check:
   - automated test;
   - build/lint command;
   - browser/manual acceptance;
   - code inspection only when behavior cannot be executed yet.
3. Run checks.
4. Record exact evidence in `openspec/changes/<change-id>/tasks.md`.
5. If verification fails, fix and rerun.

Do not claim completion without recorded evidence.
