# Gate Breakdown — web3-product-engineering-workflow

Full execution detail for all 4 gates. Load this file when running a specific gate.

---

## Gate 0: Current-State Audit

**Purpose:** Establish ground truth before designing anything. Know what exists and what the true delta is.

**Pre-check:** Is sufficient reference material in context? If not → acquire first (see SKILL.md Reference Grounding Protocol).

**Actions:**
1. Enumerate all affected pages/modules. Flag evidence status per module.
2. Pull Figma design context if MCP available (`get_design_context`, `get_screenshot`).
3. Pull API schemas if accessible (`web_fetch` Swagger/GraphQL docs).
4. Per requirement, run dual validation:
   - **Existence check:** Does the system already satisfy this (fully or partially)?
   - **Necessity check:** What is the true incremental delta?

**Audit Table:**

| Page / Module | Existing Capability | Delta | Change Magnitude | Evidence |
|---------------|--------------------|----|-----------------|----------|
| [page] | [what exists] | [what's missing] | Low / Mid / High / New | [screenshot / doc / MCP] |

Change magnitude guide:
- **Low** — reuse existing component, minor config change
- **Mid** — extend existing component, new props/states
- **High** — significant new logic, new component
- **New** — no existing system touchpoint

**Output:** Audit table with evidence flags
**Checkpoint:** Save Gate 0. Modules with "pending confirmation" → downstream designs are provisional.

---

## Gate 1: Information Architecture

**Purpose:** Lock the structural foundation before writing any requirements.

**Pre-check:** Gate 0 checkpoint confirmed.

**Actions:**
1. Produce IA tree: page hierarchy, navigation structure, entry points, modal/drawer relationships.
2. Annotate new nodes with User Story references.
   > 💡 For each new Epic, consider M3: Epic Hypothesis to define verifiable success criteria.
   > Trigger: Epic's "done" is defined as "feature shipped" not "outcome achieved."
3. Annotate reuse relationships (which existing components are extended vs. replaced).
4. List cross-module dependencies (what breaks if this changes, what depends on this).
5. Attach explicit assumptions to every structural decision.
   Format: `Assumes [X]. If false → [consequence for IA].`

**IA Tree format:**
```
[Product / Feature Area]
  ├── [Page A] (existing — extended)
  │     ├── [Section A1] (existing — reused)
  │     └── [Section A2] (new)
  ├── [Page B] (new)
  │     ├── [Tab B1] (new) ← US-3, US-4
  │     └── [Tab B2] (new) ← US-5
  └── [Modal C] (new) ← US-6
        └── [Step C1]
        └── [Step C2]
```

**Design Decision Table:**
| Decision | Rationale | Assumption | If Assumption False |
|----------|-----------|------------|---------------------|
| [decision] | [why] | [what must be true] | [consequence] |

**Output:** IA tree + Design Decision Table (≤20 lines)
**Gate rule:** IA must be confirmed before Gate 2. IA changes = global document impact — all downstream specs must be retraced.
**Checkpoint:** Save Gate 1.

---

## Gate 2: User Stories & Detailed Requirements

**Purpose:** Specify behavior completely across three layers for every feature.

**Pre-check:** Gate 1 checkpoint confirmed. At least one competitor/benchmark reference available for the feature category. If not → `web_search` before writing specs.

**Actions:**
1. Decompose User Stories:
   | ID | Scenario | Feature | Rationale | Priority |
   |----|---------|---------|-----------|---------|
   | US-1 | [who, doing what, in what context] | [what the system does] | [why this matters] | P0/P1/P2 |

2. Per US, apply scene-shift analysis:
   "What happens in the prior step? Can that step already solve this?"
   If yes → document as PM-initiated finding, don't spec a redundant feature.
   > 💡 If a US spans multiple scenarios/roles/data types or feels unshippable, invoke M4: Story Splitting.
   > Trigger: US contains multiple role paths, rule branches, or is repeatedly deprioritized.

3. Enumerate PM-initiated findings: issues stakeholders haven't raised but that will become problems.

4. Three-layer spec per feature:

```
### [Feature Name]

#### Data & Presentation Layer
- Fields displayed: [field name — data source — display condition]
- Layout logic: [ordering, grouping, conditional visibility]
- Empty state: [what shows when no data]
- Loading state: [skeleton / spinner / progressive]
- Error state: [message + recovery action]

#### Interaction Layer
- Trigger: [user action or system event that initiates this]
- Pre-condition: [what must be true before trigger is valid]
- State transition: [before state → after state]
- Response: [what changes, what animates, what updates, in what order]
- Edge cases:
  - [boundary condition 1]: [handling]
  - [boundary condition 2]: [handling]

#### Business & API Layer
- Business logic: [rules, calculations, constraints, ordering]
- State safety: [what must be validated before state change is committed]
- Required API responses: [fields the API must return for this feature to work correctly]
- Failure handling: [what happens if API fails / returns unexpected data / times out]
- Idempotency: [can this action be safely retried?]
```

5. Produce MEMO section for this workstream.

**MEMO format:**
```
### Confirmed ✅
- [item]: [confirmation detail + date]

### Pending 🟡
- [item]: [what's needed] → [who provides it]

### Blocking 🔴
- [item]: [why it blocks progress] → [resolution path]

### PM-Initiated Findings
- [finding]: [issue + recommended handling]

### Dependencies
- [dependency]: [source workstream or external system]
```

**Output:** Requirements document using PRD template (see `references/prd-template.md`)
**Checkpoint:** Save Gate 2. Proactively surface all 🟡 pending and 🔴 blocking items.

---

## Gate 3: Interactive Prototype

**Purpose:** Build an interactive HTML prototype that validates spec completeness and enables stakeholder alignment.

**Pre-check:** Gate 2 checkpoint confirmed. All field names, event types, and identifiers verified against real system data — nothing fabricated.

**Actions:**
1. **Skeleton first** — page structure + navigation + region placeholders. No data, no logic.
2. **Populate** — real field names, representative data values, component layout.
3. **Interaction states** — tab switching, drawers, modals, form states, loading/error states.
4. **Scene navigation** — each User Story corresponds to a navigable scene in the prototype.
5. Validate: every field in the prototype traces back to a named entity in Gate 2 requirements.

**Prototype quality bar:**
- Tab / modal / drawer switching works
- State simulation visible (empty → loading → populated → error)
- No placeholder text like "lorem ipsum" or "user_id_123"
- All field names match Gate 2 data layer exactly

**Output:** Interactive HTML prototype
**Checkpoint:** Save Gate 3 = spec frozen. Post-freeze changes follow change management protocol.

---

## Change Management

When a confirmed gate output needs to change:

1. **Impact-first:** List all affected surfaces before editing (`doc §X + prototype scene Y + MEMO item Z`)
2. **MEMO-first:** Update MEMO first, then propagate to doc and prototype
3. **Logic chain retrace:** When foundational assumptions change (especially IA), retrace full downstream chain — don't patch locally
4. **Checkpoint update:** Any change to a confirmed gate output → update that gate's checkpoint + all downstream checkpoints
