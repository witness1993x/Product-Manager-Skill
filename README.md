# Web3 PM Skills

```
╔═══════════════════════════════════════════════════════════╗
║                                                           ║
║   Web3 PM Skills — Battle-tested frameworks               ║
║   for product managers who ship on-chain                  ║
║                                                           ║
║   2 workflow skills · 7 reference files                   ║
║   Claude Code · Claude.ai · Cowork · Codex                ║
║                                                           ║
║   v2.0 · March 2026 · CC BY-NC-SA 4.0                    ║
╚═══════════════════════════════════════════════════════════╝
```

**Two workflow skills for Web3 PMs who execute hands-on.**

Built for the reality of Web3 product work: small teams, fast cycles, on-chain data as
primary signal, and deliverables that need to hold up in investor conversations.

Not a framework museum. Every method in here has been applied on live Web3 products.

---

## Skills

### [`web3-product-strategy-decision`](skills/web3-product-strategy-decision/SKILL.md)
**Type:** Workflow · **Layer:** Decision

> *"Do we build this, why, and when?"*

Parallel adversarial reasoning (Advocate vs. Challenger tracks), pre-mortem analysis,
scenario planning, and a structured strategy memo. Three modes — Full / Express / Gut Check —
calibrated to decision size and time available.

**Use when:** Go/no-go on a new product, feature investment decision, competitive response,
market opportunity assessment, or producing a decision memo for investors or stakeholders.

---

### [`web3-product-engineering-workflow`](skills/web3-product-engineering-workflow/SKILL.md)
**Type:** Workflow · **Layer:** Execution

> *"How do we specify and prototype this?"*

Gate-based execution (Audit → IA → Requirements → Prototype) with three-layer requirement
specs, checkpoint-based context management for parallel workstreams, and a strict
ground-before-generate rule.

**Use when:** Writing a PRD, designing a feature, building a vibe-coded prototype,
decomposing user stories, or planning an iteration.

---

## How They Connect

```
web3-product-strategy-decision
  ↓ Output: Confirmed Strategy Memo
  ↓
web3-product-engineering-workflow
  Gate 0: Current-State Audit
  Gate 1: Information Architecture
  Gate 2: User Stories & Requirements (three-layer spec)
  Gate 3: Interactive Prototype
  ↓
Ship → Track → Retrospective → back to strategy skill
```

Run strategy skill first. When the memo is confirmed → hand off to engineering workflow.

---

## On-Demand Methodology Toolkit

Four methods that don't run by default. They activate when trigger signals are detected.

| Method | Layer | Trigger |
|--------|-------|---------|
| **M1: Opportunity Solution Tree** | Strategy | Multiple solution directions competing; jump from "do it" to "how to build" |
| **M2: PoL Probe** | Strategy | High-risk unresolved assumptions; competing technical paths before Gate 0 |
| **M3: Epic Hypothesis** | Engineering | Epic lacks verifiable success criteria |
| **M4: User Story Splitting** | Engineering | US spans multiple roles/scenarios; repeatedly deprioritized |

Full toolkit: [`skills/web3-product-strategy-decision/references/methodology-toolkit.md`](skills/web3-product-strategy-decision/references/methodology-toolkit.md)

---

## Repository Structure

```
web3-pm-skills/
├── README.md
├── docs/
│   └── using-these-skills.md
├── skills/
│   ├── web3-product-strategy-decision/
│   │   ├── SKILL.md                    ← main entry point
│   │   └── references/
│   │       ├── phase-breakdown.md      ← Phase 1–5 execution detail
│   │       ├── memo-template.md        ← strategy memo fill-in template
│   │       └── methodology-toolkit.md  ← M1 OST / M2 PoL Probe / M3 / M4
│   └── web3-product-engineering-workflow/
│       ├── SKILL.md                    ← main entry point
│       └── references/
│           ├── gate-breakdown.md       ← Gate 0–3 execution detail
│           └── prd-template.md         ← PRD fill-in template
```

---

## Usage

### With Claude.ai or Claude Desktop

1. Upload the skill ZIP or share the SKILL.md file in conversation
2. Invoke: *"Using web3-product-strategy-decision, run an Express evaluation on [decision]"*

### With Claude Code

```bash
claude "Using web3-product-strategy-decision in Express mode, evaluate whether to build [X]"
```

### Loading reference files on demand

The main SKILL.md files are intentionally lean. When running a specific phase or gate,
ask Claude to load the relevant reference file:

*"Load `references/phase-breakdown.md` and run Phase 2 research for [decision]"*

---

## Design Principles

**Web3-native** — On-chain data (Dune, DefiLlama, Token Terminal) is the primary signal.
Wallet retention, TVL, protocol risk, and token incentive structures are first-class inputs.

**Execution-first** — Built for PMs who write the PRD, build the prototype, and ship.
Lighter on stakeholder alignment ceremony, heavier on grounded specification.

**AI-native** — Designed for Claude (web, Code), Figma MCP, and vibe-coded HTML prototypes.
Agentic tool use (`web_fetch`, `web_search`, Figma MCP) is embedded in the gate flow.

**Modular** — Main SKILL.md files are lean entry points. Detail lives in `references/` and
loads on demand. Avoids burning context on content that isn't needed for the current task.

---

## License

CC BY-NC-SA 4.0 — non-commercial use with share-alike.

---

*Built by Mobius — Web3 PM, 6+ years in DeFi infrastructure and AI-native product workflows.*
