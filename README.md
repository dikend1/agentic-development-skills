# MVP Workspace

This repository is a working MVP workspace for spec-driven development with coding agents.

It follows the same lane separation used in mature agent-first repositories:

- `AGENTS.md` is the compact entry point for agents.
- `docs/design-docs/` contains business, product, and technical design intent.
- `openspec/` contains current specs and active change proposals.
- `docs/architecture/` contains implemented architecture only, updated after code exists.
- `src/`, `tests/`, and `assets/` contain the actual product implementation and supporting files.

There are no ExecPlans in this workspace. OpenSpec changes are the execution surface.

## Start Order

1. Fill or create a BRD in `docs/design-docs/brd/`.
2. Fill or create one or more PRDs in `docs/design-docs/prd/`.
3. Fill or create a TRD in `docs/design-docs/trd/` if the implementation shape is not obvious.
4. Create an OpenSpec change in `openspec/changes/<change-id>/`.
5. Write delta specs under `openspec/changes/<change-id>/specs/<capability>/spec.md`.
6. Implement only after the change is approved.
7. Archive the change into `openspec/specs/` after implementation and verification.
8. Update `docs/architecture/` from code/runtime evidence.

## Useful Entry Points

- [AGENTS.md](AGENTS.md)
- [docs/index.md](docs/index.md)
- [docs/design-docs/AGENTS.md](docs/design-docs/AGENTS.md)
- [docs/architecture/AGENTS.md](docs/architecture/AGENTS.md)
- [openspec/AGENTS.md](openspec/AGENTS.md)
- [openspec/project.md](openspec/project.md)

## Agent Rule

Do not ask an agent to "build the MVP" from chat context. The agent should read the design docs and OpenSpec change, then execute the approved `tasks.md` sequentially.
# agentic-development-skills
