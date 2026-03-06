# Phase Breakdown — web3-product-strategy-decision

Full execution detail for all 5 phases. Load this file when running a specific phase.

---

## Phase 1 — Signal Capture & Problem Reframe

### Reframe Check
```
Original question:  [direct from signal]
Up one level:       What is the real underlying need?
Lateral:            What completely different approaches could meet the same need?
Down one level:     What is the minimum verifiable unit if we do this?
Invert:             Under what conditions does this question not need to be answered?
Reframed question:  [replace original if reframe produces a sharper question]
```

### Decision Structure
```
Decision question:  Should we [specific action]?
Context:            [trigger signal] + [current state] + [resource constraints]
Dimensions:         Market / Product / Resource / Time / Ecosystem
Initial hypothesis: [decision-maker's starting judgment + confidence: High/Mid/Low]
Falsification:      If [X] happens, this hypothesis fails
```

### Track Assignment
- **Track A (Advocate):** Build the strongest possible case FOR doing this
- **Track B (Challenger):** Build the strongest possible case AGAINST (or for doing something else)
- **Track C (Reframer, optional):** Challenge whether the question itself is wrong

---

## Phase 2 — Parallel Research

Tracks A and B run independently. Share raw data only — not interpretations or intermediate conclusions.

### Market Data Template
```
Segment definition:  [specific segment + boundaries]
TAM:                 [figure + source + date]
SAM:                 [figure + filter conditions]
SOM:                 [figure + acquisition path assumption]
Growth rate:         [historical + projected + source]
Key user behavior:   [on-chain metrics / wallet data / protocol usage]
```

### Competitor Fact Card (one per direct competitor — facts only, no judgment)
```
Product:             [name]
Live since:          [date]
Core features:       [list]
Funding:             [amount + round + date]
Key metrics:         [TVL / users / volume / etc.]
Recent moves:        [last 90 days public actions]
```

Each data point must include: source, date, confidence (High/Mid/Low + reason).

### Track A — Advocate Research
```
Market opportunity:  [growth drivers + demand validation + success analogies]
Competitive edge:    [unique assets + timing rationale + moat path]
Synergy:             [how this reinforces existing product lines]
Advocate conclusion: [strongest case FOR — full argument]
```

### Track B — Challenger Research
```
Market risk:         [growth inhibitors + false demand signals + failure analogies]
Competitive weakness:[structural disadvantages + incumbent defense + new entrants]
Opportunity cost:    [Alternative A / Alternative B + resource value if redirected]
Challenger conclusion: [strongest case AGAINST — full argument]
```

### Non-Consensus Collection (cross-track)
```
Contrarian views:    [source + content + why worth noting]
Adjacent signals:    [what's happening in neighboring industries that could transmit]
Weak signals:        [early indicators not yet widely noticed]
Known unknowns:      [explicitly list what we don't know]
```

---

## Phase 3 — Adversarial Analysis

### Confrontation Table
| Dispute Point | Track A Position | Track B Position | Data Comparison | Ruling |
|---------------|-----------------|-----------------|-----------------|--------|
| [Point 1] | [A's argument] | [B's argument] | A cites [X] vs B cites [Y] | [which + why] |

Rules: Every point needs data support. If data conflicts, flag quality difference. Unresolvable points → mark "uncertain" and include in risk register.

### Pre-Mortem
```
Setup: It is 18 months from now. This has failed.

Most likely causes (visible risks):
  1. [cause]: [why most likely]
  2. [cause]:
  3. [cause]:

Overlooked causes (risks nobody wants to admit):
  4. [cause]: [why it might be fatal despite being ignored]
  5. [cause]:

Early warning signal per cause:
  - Cause 1 → if [Y] at month [X], failure is likely

Mitigation per cause:
  - Cause 1 → [strategy] (cost: [estimate])

Unhedgeable causes:
  - [if any] → decision-maker must explicitly accept these
```

### Opportunity Assessment Matrix
| Dimension | Weight | Option A | Option B | Option C |
|-----------|--------|----------|----------|----------|
| Market size (TAM/SAM) | ?% | ?/5 | ?/5 | ?/5 |
| Growth trajectory | ?% | | | |
| Competitive intensity (lower = better) | ?% | | | |
| Synergy with existing products | ?% | | | |
| Resource requirement (lower = better) | ?% | | | |
| Time window | ?% | | | |
| Technical feasibility | ?% | | | |
| Risk resilience | ?% | | | |
| **Weighted total** | 100% | ? | ? | ? |

Weights set by decision-maker. AI proposes but does not override.
Each score requires: one-line rationale + data anchor.

### Creative Divergence (run before convergence)
```
10x thinking:    If the goal is 10x better outcome (not just a feature), what would we do?
Inversion:       If a competitor had all our resources, what would they do?
Minimal:         If we had 1/5 the resources and had to do this, how?
Cross-industry:  What pattern from [another industry] could apply here?
User flip:       If we were the user, what's our first reaction to this product?
Second-order:    If this succeeds, what chain reactions follow (positive + negative)?
```

---

## Phase 4 — Strategy Memo Output

→ See `references/memo-template.md` for the fill-in template.

---

## Phase 5 — Tracking & Retrospective

### Review Checklist (run at each review cycle)
1. Are tracking metrics on target? [on track / off track + deviation]
2. Do initial assumptions still hold? [yes/no + new evidence]
3. Have any pre-mortem warning signals appeared?
4. Has competitive landscape changed?
5. Are kill/pivot conditions triggered?
6. Have new contrarian signals emerged?
7. Which track — Advocate or Challenger — has been validated more by reality?

### Retrospective Template
```
Original decision:      [date + conclusion]
Actual result:          [description]

Pre-Mortem accuracy:
  - Predicted causes that materialized:
  - Predicted causes that didn't:
  - Unknown unknowns that appeared:

Track validation:
  - Advocate arguments confirmed / refuted:
  - Challenger arguments confirmed / refuted:

Bias analysis:
  - Biggest judgment error:
  - Was it insufficient info or misinterpretation?
  - What would we decide differently with current knowledge?

Framework improvement:
  - Most valuable phase:
  - Phase that felt like going through motions:
  - Improvement for next similar decision:
```
