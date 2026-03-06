# PRD Template — web3-product-engineering-workflow

```markdown
# WF-[X]: [Module] — [Feature Name]
> Priority: [P0/P1/P2] | Effort: [S/M/L/XL] | Affected Pages: [list] | Updated: [YYYY-MM-DD]

---

## 1. Background
[Why this feature. What decision or signal triggered it.
Link to strategy memo if applicable: `[memo title](path/to/memo)`]

---

## 2. Current-State Audit & Delta Analysis

| Page / Module | Existing Capability | Delta | Change Magnitude | Evidence |
|---------------|--------------------|----|-----------------|----------|
| [page] | [what exists today] | [what's missing] | Low/Mid/High/New | [source] |

**Key delta summary:** [one paragraph — what's the real scope of work]

---

## 3. Dependency Graph & Delivery Strategy

**Depends on:**
- [external system / API / contract address]
- [internal module / existing component]

**Depended on by:**
- [what breaks or is incomplete without this]

**Delivery sequencing:** [why this order — what must ship first]

---

## 4. User Story Decomposition

| ID | Scenario | Feature | Rationale | Priority |
|----|---------|---------|-----------|---------|
| US-1 | As [user], in [context/state] | I want [action] | So that [value] | P0 |
| US-2 | | | | P0 |
| US-3 | | | | P1 |

**PM-initiated findings:**
- [Finding 1]: [issue + recommended handling]

---

## 5. Information Architecture

```
[IA tree]
  ├── [Page A] (existing — extended)
  │     └── [Section] (new) ← US-1, US-2
  └── [Page B] (new) ← US-3
```

**Design Decisions:**
| Decision | Rationale | Assumption | If Assumption False |
|----------|-----------|------------|---------------------|
| [decision] | [why] | [what must be true] | [consequence] |

---

## 6. Detailed Requirements

### [Feature 1 Name] — US-1, US-2

#### Data & Presentation Layer
- **Fields:** [field name — source — display condition]
- **Layout logic:** [ordering, grouping, conditional visibility]
- **Empty state:** [what shows]
- **Loading state:** [skeleton / spinner]
- **Error state:** [message + recovery]

#### Interaction Layer
- **Trigger:** [user action or system event]
- **Pre-condition:** [what must be true]
- **State transition:** [before → after]
- **Response:** [what changes, in what order]
- **Edge cases:**
  - [condition]: [handling]

#### Business & API Layer
- **Business logic:** [rules, calculations, constraints]
- **State safety:** [validation before commit]
- **Required API responses:** [fields needed]
- **Failure handling:** [timeout / error / retry behavior]

---

### [Feature 2 Name] — US-3

#### Data & Presentation Layer
...

#### Interaction Layer
...

#### Business & API Layer
...

---

## 7. Iteration Plan

### Phase 1 — MVP
**Scope:** [US-1, US-2 — what ships]
**Success criteria:** [measurable outcome, not just "feature shipped"]
**Timeline:** [estimate]
**Epic Hypothesis:**
```
We believe [doing what] for [user]
will result in [outcome].
We will know this is true when [signal].
Falsified if: [condition].
```

### Phase 2
**Scope:** [US-3 — what follows]
**Condition to proceed:** [what must be true from Phase 1]
**Timeline:** [estimate]

### Future Directions (explicitly deferred)
- [item]: [why deferred + condition to revisit]

---

## 8. MEMO & Confirmation Log

### Confirmed ✅
- [item]: [detail + date]

### Pending 🟡
- [item]: [what's needed] → [owner]

### Blocking 🔴
- [item]: [why blocks] → [resolution path]

### PM-Initiated Findings
- [finding]: [recommendation]

### Dependencies
- [dependency]: [source]

---

## 9. Checkpoint

```
## CHECKPOINT: WF-[X] @ Gate [N] — [Date]

Status:
- Gate 0 (Audit):        ✅ / 🔄 / ⬜
- Gate 1 (IA):           ✅ / 🔄 / ⬜
- Gate 2 (Requirements): ✅ / 🔄 / ⬜
- Gate 3 (Prototype):    ✅ / 🔄 / ⬜

Confirmed Decisions:   [list]
Active Assumptions:    [list with status]
Pending 🟡:           [list]
Blocking 🔴:          [list]
Deliverables:         [filenames]
Next Action:          [specific next step]
```
```
