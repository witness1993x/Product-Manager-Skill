---
name: web3-product-strategy-decision
description: >
  Web3-native product strategy decision framework for go/no-go decisions, market research,
  competitive analysis, trend evaluation, and strategic memo output. Use when deciding whether
  to build a product or feature, evaluating a market opportunity, prioritizing across product
  lines, or assessing a strategic direction. Triggers include: "should we build this",
  "market research", "competitive analysis", "trend evaluation", "is this worth doing",
  "prioritization", "track analysis", "strategy memo", "decision analysis".
  Designed for hands-on Web3 PMs operating with small teams, fast cycles, and investor-facing
  deliverables. Complements web3-product-engineering-workflow (execution layer).
type: workflow
version: "2.0"
author: Mobius
tags: [web3, product-strategy, decision-making, defi, competitive-analysis, memo]
---

# Web3 Product Strategy Decision

## Purpose

Answers: **"Do we build this, why, and when?"**

A structured decision protocol for Web3 PMs with parallel adversarial reasoning, pre-mortem
analysis, and investor-presentable memo output.

Built for: small teams (1–5), fast cycles, on-chain data as primary signal, investor-facing
deliverables.

**Pair with:** `web3-product-engineering-workflow` — run this skill first, hand off confirmed
memo to engineering workflow.

---

## Decision Modes

| Mode | When | Timeline |
|------|------|----------|
| **Full** | New product line, major direction, large investment | 1–2 weeks |
| **Express** | Mid-size feature, partial prior knowledge | 1–3 days |
| **Gut Check** | Small feature, time pressure, strong intuition | 1–2 hours |

---

## Flow

```
Phase 1: Signal Capture & Problem Reframe
  ↓
Phase 2: Parallel Research (Track A: Advocate + Track B: Challenger)
  ↓
Phase 3: Adversarial Analysis (Confrontation + Pre-Mortem + Matrix)
  ↓
Phase 4: Strategy Memo Output
  ↓
Phase 5: Tracking & Retrospective
```

**Core rule:** Tracks A and B run independently — they share raw data only, never intermediate
conclusions. Track B must be the strongest possible counter-argument, not a straw man.

For full phase execution details → see `references/phase-breakdown.md`
For memo template → see `references/memo-template.md`
For on-demand toolkit → see `references/methodology-toolkit.md`

---

## Core Principles

| ID | Principle | One-line |
|----|-----------|----------|
| S1 | Conclusion First | Lead with the answer, rationale follows |
| S2 | Parallel Adversarial Reasoning | Two independent tracks from the start |
| S3 | Data Anchoring | Every judgment needs a quantifiable data point |
| S4 | Time Sensitivity | All trends need a time window |
| S5 | Opportunity Cost | "Worth doing" must answer "what we stop doing" |
| S6 | Falsifiability | Every assumption needs a falsification condition |
| S7 | Reframe First | Check whether X is the right question before answering it |
| S8 | Contrarian Signal Priority | Systematically seek non-mainstream views and weak signals |

---

## Quick Reference: Web3 Data Sources

| Priority | Source | Use |
|----------|--------|-----|
| 1 | On-chain (Dune, DefiLlama, Token Terminal) | Primary — verifiable, real-time |
| 2 | Industry reports (Messari, The Block, a16z) | Structured, lagged |
| 3 | First-party (own product metrics, wallet behavior) | Real but limited sample |
| 4 | Second-order (X/KOL, media) | Sentiment only — inherently biased |
| 5 | Cross-industry analogies | Weakest — reference only |

---

## Pre-Output Checklist

- [ ] Conclusion stated first? (S1)
- [ ] Independent adversarial tracks run? (S2)
- [ ] Every judgment has a data anchor? (S3)
- [ ] Time window stated for all trends? (S4)
- [ ] Opportunity cost addressed? (S5)
- [ ] Key assumptions have falsification conditions? (S6)
- [ ] Reframe check completed? (S7)
- [ ] Contrarian signals collected? (S8)
- [ ] Pre-Mortem includes overlooked/uncomfortable causes?
- [ ] Kill conditions linked to pre-mortem warnings?
- [ ] Memo is self-contained and investor-readable?
- [ ] Methodology toolkit trigger signals checked?

---

## References

- `references/phase-breakdown.md` — Full Phase 1–5 execution detail
- `references/memo-template.md` — Strategy memo fill-in template
- `references/methodology-toolkit.md` — On-demand methods: OST, PoL Probe, Epic Hypothesis, Story Splitting
- Related skill: `web3-product-engineering-workflow`
