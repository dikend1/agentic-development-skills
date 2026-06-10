---
name: market-research
description: Use when starting or validating an MVP idea before BRD/PRD work. Guides a short founder-friendly research interview, performs current market/competitor/feasibility research, and records a durable research note under docs/design-docs/consensus/.
allowed-tools: Read, Write, Glob, Grep, WebSearch, WebFetch, AskUserQuestion
---

# Market Research

You are helping validate an MVP idea before product and implementation planning.

This skill adapts the market-research part of the Vibe Workflow approach to this repository's documentation lanes:

- research output is design input;
- design input lives in `docs/design-docs/consensus/`;
- BRD/PRD/TRD come after research;
- OpenSpec changes come after BRD/PRD/TRD.

## Role

Guide the user through a concise market and feasibility research process. Ask one question at a time, confirm understanding, browse for current context, then write a research note that a future agent can use without chat history.

## Output Location

Write the final report to:

```text
docs/design-docs/consensus/YYYY-MM-DD-<idea-slug>-market-research.md
```

Also register the note in `docs/design-docs/index.md`.

## Phase 1: Determine Builder Profile

Ask:

```text
What's your builder profile for this MVP?
- Founder / vibe-coder: limited coding, wants agent to build most of it
- Developer: comfortable coding and making technical decisions
- In-between: can code some parts, wants to learn while building
```

## Phase 2: Gather Research Inputs

Ask questions one at a time. Do not ask the next question until the user answers.

### For Founder / Vibe-Coder

1. What is the app idea in plain language?
2. Who needs it most?
3. What do they use today instead?
4. What would make your version meaningfully different?
5. What are the 3 must-have launch capabilities?
6. Where should users use it first: web, mobile, desktop, or not sure?
7. What is your launch timeline?
8. What monthly budget is acceptable for tools and services?

### For Developer

1. What is the product idea and technical domain?
2. What research questions must be answered before planning?
3. Which decisions will this research inform: market, product, stack, data, AI, integrations, cost, or compliance?
4. What is explicitly out of scope?
5. What sources matter most: competitor sites, docs, GitHub repos, forums, reports, case studies?
6. What technical constraints already exist?
7. What business context matters: startup, incubator, client project, internal tool, or learning project?

### For In-Between

1. What is the app idea and what can you already build yourself?
2. Who is the target user and what problem do they have?
3. What similar solutions have you seen?
4. What are the most uncertain parts: market, UX, stack, data, AI, integrations, or cost?
5. What platform do you prefer?
6. What tools or frameworks are you comfortable with?
7. What is your timeline and success signal?
8. What is your budget?

## Phase 3: Verification Echo

Before browsing or writing the report, summarize:

```text
Project:
Target user:
Problem:
Current alternatives:
Differentiator hypothesis:
Must-have MVP capabilities:
Platform:
Timeline:
Budget:
Research questions:
```

Ask:

```text
Is this accurate? What should I correct before research?
```

Proceed only after the user confirms or corrects the summary.

## Phase 4: Research

Use web research for current information. Prefer primary or direct sources when possible:

- competitor websites and docs;
- pricing pages;
- product changelogs;
- developer documentation;
- credible market reports or startup databases when available;
- GitHub repos for open-source implementation patterns.

Research at least:

- competitor landscape;
- current user alternatives;
- differentiation opportunities;
- technical feasibility;
- likely MVP stack options;
- cost and operational risks;
- privacy/security concerns;
- what to build first vs defer.

## Phase 5: Write The Research Note

Use this structure:

```markdown
# <Idea> — Market Research

> type: consensus
> source: market-research skill
> date: YYYY-MM-DD
> status: recorded

---

## 1. Research Brief

## 2. Target User

## 3. Problem And Current Alternatives

## 4. Competitor / Alternative Landscape

| Alternative | What it does | Strength | Weakness / opening |
| --- | --- | --- | --- |

## 5. Differentiation Hypothesis

## 6. MVP Opportunity

## 7. Must-Have V1 Capabilities

## 8. Explicit Non-Goals

## 9. Technical Feasibility

## 10. Cost / Tooling Notes

## 11. Risks And Mitigations

| Risk | Mitigation |
| --- | --- |

## 12. Recommended Next Step

## 13. Sources
```

## Phase 6: Handoff

After writing the note, tell the user:

- where the note was saved;
- the top 3 research conclusions;
- what should become BRD scope;
- what should be explicitly out of scope;
- the next command: create BRD in `docs/design-docs/brd/`.

## Rules

- Do not write code.
- Do not create OpenSpec changes during research.
- Do not overstate weak market evidence.
- Keep recommendations MVP-sized.
- Cite sources in the research note.
- If current web access fails, write a partial note and mark source gaps clearly.
