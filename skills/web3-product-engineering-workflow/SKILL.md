---
name: web3-product-engineering-workflow
description: >
  Web3-native product engineering execution protocol for end-to-end product specification,
  prototyping, and iteration planning. Use when authoring PRDs, designing features, creating
  interactive prototypes, scoping requirements, or planning iterations. Triggers include:
  "write a PRD", "design this feature", "prototype this page", "scope this requirement",
  "what's the delta", "create requirements doc", "plan this iteration", "user story breakdown".
  Requires a confirmed strategy memo from web3-product-strategy-decision as input.
  Do NOT use for pure coding tasks, visual design (colors/spacing), or marketing copy.
type: workflow
version: "2.0"
author: Mobius
tags: [web3, prd, prototyping, user-stories, requirements, defi, gate-based]
---

# Web3 Product Engineering Workflow

## Purpose

Turns a confirmed strategy memo into a shippable PRD, interactive prototype, and iteration plan.

Answers: **"How do we specify and prototype this?"**

Built for: PM-as-executor, AI-native tooling (Claude + Figma MCP + vibe coding), multi-workstream
parallel delivery, investor-and-developer-readable specs.

**Pair with:** `web3-product-strategy-decision` — run that skill first to get a confirmed memo,
then enter Gate 0 here.

---

## Gate Flow

```
Gate 0: Current-State Audit      ← ground truth before designing anything
  ↓
Gate 1: Information Architecture ← structure confirmed before detail
  ↓
Gate 2: User Stories & Requirements ← three-layer spec per feature
  ↓
Gate 3: Interactive Prototype    ← spec frozen, prototype interactive
```

Each gate ends with a **Checkpoint** — a structured snapshot for resuming, forking,
or handing off the workstream without context loss.

For full gate execution detail → see `references/gate-breakdown.md`
For PRD template → see `references/prd-template.md`
For on-demand toolkit (Epic Hypothesis, Story Splitting) → see `../web3-product-strategy-decision/references/methodology-toolkit.md`

---

## Core Principles

| ID | Principle | One-line |
|----|-----------|----------|
| P1 | Reality Before Design | Ground in confirmed current-state evidence — mark unknowns as pending, never speculate |
| P2 | Delta Thinking | "How far is existing system from this?" — extend before building new |
| P3 | Explicit Assumptions | Every decision: `Assumes Y. If Y is false, then Z.` |
| P4 | Progressive Granularity | Confirm each gate before advancing — Gate 2 never starts without Gate 1 confirmed |
| P5 | Proactive Challenge | Dual validation (exists? necessary?) + scene-shift analysis on every requirement |
| P6 | Never Generate From Thin Air | Every deliverable grounded in reference material — screenshots, competitor implementations, API schemas |
| P7 | Checkpoint & Branch | Multi-workstream = multi-tree; save checkpoint at every gate boundary |

---

## Three-Layer Requirement Spec

Every feature in Gate 2 is specified across three layers:

| Layer | Covers |
|-------|--------|
| **Data & Presentation** | Fields, layout logic, data sources, display conditions, ordering, empty/error states |
| **Interaction** | State transitions, triggers, response details, edge cases, animation/feedback |
| **Business & API** | Business logic, state safety, required API responses, constraints, failure handling |

UI-level details (color values, spacing, font sizes) are **out of scope**.

---

## Checkpoint Format

```markdown
## CHECKPOINT: [WF-ID] @ Gate [N] — [Date]

Status:
- Gate 0 (Audit):        ✅ / 🔄 / ⬜
- Gate 1 (IA):           ✅ / 🔄 / ⬜
- Gate 2 (Requirements): ✅ / 🔄 / ⬜
- Gate 3 (Prototype):    ✅ / 🔄 / ⬜

Confirmed Decisions:   [decision + Gate where confirmed]
Active Assumptions:    [assumption + status: confirmed / pending / invalidated]
Pending 🟡:           [item → who provides it]
Blocking 🔴:          [item → resolution path]
Deliverables:         [doc / prototype filename or location]
Next Action:          [specific next step to resume this workstream]
```

---

## Reference Grounding Protocol

Before generating any deliverable, verify sufficient reference material is in context.

| Deliverable | Minimum Required |
|-------------|-----------------|
| Current-state audit | Screenshots of all affected pages OR Figma design context OR live product walkthrough |
| IA tree | Confirmed page hierarchy + navigation from existing system |
| Requirements doc | Audit + at least one competitor reference for the feature category + relevant API schemas |
| Prototype | Confirmed field names, event types, identifiers from real system — never fabricated |

**Acquisition priority:**
1. Already in context (user-uploaded screenshots, docs, prior artifacts)
2. Agentic retrieval: Figma MCP `get_design_context`/`get_screenshot`; `web_fetch` for API docs/Swagger; `web_search` for competitor patterns
3. Explicit request: "To ground this output, I need [X]. Can you provide it?"

Never skip grounding and proceed to generation. Ungrounded output requires full rework.

---

## Pre-Output Checklist

- [ ] Sufficient reference material in context?
- [ ] Dual validation applied (existence + necessity)?
- [ ] Scene-shift analysis applied per User Story?
- [ ] IA confirmed before expanding to Gate 2 detail?
- [ ] Explicit assumptions on every design decision?
- [ ] Real data used — nothing fabricated (field names, events, identifiers)?
- [ ] Delta table includes change magnitude?
- [ ] Cross-module dependencies listed?
- [ ] Competitor/benchmark referenced for feature category?
- [ ] Pending MEMO items proactively surfaced?
- [ ] Doc / prototype / MEMO consistent?
- [ ] Impact surface enumerated before any change?
- [ ] Agentic tools used where available?
- [ ] PM-initiated findings surfaced?
- [ ] Checkpoint saved at gate boundary?
- [ ] Methodology toolkit triggers checked? (M3 Epic Hypothesis / M4 Story Splitting)

---

## References

- `references/gate-breakdown.md` — Full Gate 0–3 execution detail
- `references/prd-template.md` — PRD fill-in template
- `../web3-product-strategy-decision/references/methodology-toolkit.md` — On-demand toolkit (M3, M4)
- Related skill: `web3-product-strategy-decision`
