# AGENTS.md — MVP Workspace Entry Point

<IMPORTANT>
AGENTS.md is a compact map, not the full manual. For non-trivial work, use
OpenSpec under `openspec/changes/` as the active execution surface.
</IMPORTANT>

<IMPORTANT>
Keep documentation lanes separate:
- `docs/design-docs/` is design intent and proposal input.
- `openspec/` is current specs plus active change proposals/tasks.
- `docs/architecture/` is current implemented architecture only.
</IMPORTANT>

<IMPORTANT>
There are no ExecPlans in this workspace. Do not create `docs/work-log/active-plans/`
or standalone execution plans. Use `openspec/changes/<change-id>/tasks.md`
for implementation sequencing and verification evidence.
</IMPORTANT>

## Start Here

- `docs/index.md` — top-level documentation map.
- `docs/design-docs/index.md` — BRD, PRD, TRD, ADR, consensus, and assets.
- `docs/design-docs/AGENTS.md` — gates before OpenSpec implementation.
- `openspec/AGENTS.md` — OpenSpec workflow and formatting rules.
- `openspec/project.md` — project conventions for specs and implementation.
- `docs/architecture/index.md` — implemented architecture map, populated after code exists.

## Repo-Local Skills

- `market-research` — validate an MVP idea before BRD/PRD; writes durable research notes to `docs/design-docs/consensus/`.

## Required Flow For New MVP Work

1. Orient:
   - Read this file.
   - Read `docs/index.md`.
   - Read `docs/design-docs/index.md`.
   - Read `openspec/project.md`.
2. Design:
   - Market research / consensus note when the idea needs validation.
   - BRD for business problem and scope.
   - PRD for user-visible behavior.
   - TRD for technical implementation shape when needed.
   - ADR for material architecture decisions.
3. Specify:
   - Create an OpenSpec change under `openspec/changes/<change-id>/`.
   - Add `proposal.md`, `tasks.md`, optional `design.md`, and delta specs.
   - Validate with `openspec validate <change-id> --strict` when the CLI is available.
4. Implement:
   - Only after human approval.
   - Read proposal, design, tasks, and delta specs.
   - Complete tasks sequentially.
   - Record verification evidence in `tasks.md`.
5. Close:
   - Archive the change into `openspec/specs/`.
   - Update `docs/architecture/` from implementation evidence.

## Scope Control

- Do not add features outside the approved OpenSpec change.
- Do not implement future OpenSpec changes early.
- Do not add auth, payments, database, deployment, analytics, or external AI APIs unless the accepted design/spec explicitly requires it.
- Do not change stack or install major dependencies without a TRD/ADR and OpenSpec design.
- Do not refactor unrelated code.

## Clarifying Questions

Ask only if the answer changes one of these:

- target user or business scope;
- product behavior;
- data model;
- architecture;
- dependency choice;
- security/privacy posture;
- verification strategy.

Otherwise make the smallest reasonable assumption and record it in the active OpenSpec change.

## Verification

Before claiming completion, run checks that prove behavior:

- relevant tests or build commands;
- browser/manual flow for UI;
- OpenSpec scenario review;
- diff review for accidental scope.

Record exact evidence in `openspec/changes/<change-id>/tasks.md`.
