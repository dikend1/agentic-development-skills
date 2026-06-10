---
description: "Create an OpenSpec change proposal from accepted design docs."
---

# OpenSpec Proposal

Create a new change under `openspec/changes/<change-id>/`.

## Steps

1. Read `openspec/AGENTS.md` and `openspec/project.md`.
2. Read related BRD/PRD/TRD/ADR.
3. Choose a unique verb-led `change-id`.
4. Create:
   - `proposal.md`
   - `tasks.md`
   - `design.md` if technical decisions are needed
   - `specs/<capability>/spec.md`
5. Write spec deltas with requirements and scenarios.
6. Run `openspec validate <change-id> --strict` when CLI is available.
7. Stop for human approval.

Do not implement in this command.
