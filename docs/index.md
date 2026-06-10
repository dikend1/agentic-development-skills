# Docs

This directory separates design intent from implemented truth.

## Lanes

| Lane | Folder | Authority |
| --- | --- | --- |
| Design intent | `docs/design-docs/` | What should be built and why |
| Implemented architecture | `docs/architecture/` | What is actually implemented |
| Spec-driven changes | `openspec/` | Current specs and approved changes |

## Read Order For Agents

1. `AGENTS.md`
2. `docs/design-docs/AGENTS.md`
3. `docs/design-docs/index.md`
4. `openspec/AGENTS.md`
5. `openspec/project.md`
6. Active change under `openspec/changes/<change-id>/`

## Contract

- Design docs do not become implemented truth automatically.
- OpenSpec changes own implementation sequencing.
- Architecture docs are updated only after implementation evidence exists.
- Human approval is required before an agent changes a `status:` to `accepted`.
