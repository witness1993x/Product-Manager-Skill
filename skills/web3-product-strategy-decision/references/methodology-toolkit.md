# On-Demand Methodology Toolkit

These methods are **not part of the main flow**. They activate on trigger signals.

When a trigger is detected, AI appends:
`💡 Trigger detected: [signal] — invoke [method name] to deepen analysis`

Methods can be combined: OST produces solutions → PoL Probe validates → Epic Hypothesis sets success criteria.

---

## M1: Opportunity Solution Tree (OST)

**Source:** Teresa Torres — Continuous Discovery Habits
**Skill layer:** Strategy (Phase 3, before convergence)

**Trigger signals:**
- Phase 3 has multiple competing solution directions
- Decision jumps from "we should do it" straight to "how to build it" without comparing solutions
- Team disagrees on *what* to build, not whether to build

**Invoke:** "Run OST analysis" / "展开OST分析"

**Output format:**
```
Outcome: [quantifiable business/user goal]
  └── Opportunity 1: [unmet need / pain point]
        └── Solution A: [specific approach]
              └── Experiment: [minimum viable test + success criteria]
        └── Solution B: [specific approach]
              └── Experiment: [minimum viable test + success criteria]
  └── Opportunity 2: [unmet need / pain point]
        └── Solution C: [specific approach]
              └── Experiment: [minimum viable test + success criteria]
```

**Value:** Prevents jumping from "do it" to "how to build it" without comparing solutions.
Forces solution-level comparison with validation experiments attached.

---

## M2: PoL Probe (Proof of Leanness)

**Source:** Dean Peters — Product Manager Skills
**Skill layer:** Strategy (Phase 3 pre-mortem mitigation / before Gate 0)

**Trigger signals:**
- Pre-Mortem contains high-risk assumptions that haven't been tested
- Multiple competing technical paths are unresolved (blocking Gate 0)
- Team is about to commit development resources to an unvalidated assumption

**Invoke:** "Design a probe for [assumption X]" / "给[假设X]设计一个Probe"

**Probe types:**

| Type | Use When | Cost |
|------|----------|------|
| Feasibility | Technical viability unknown (SDK integration, on-chain mechanism, DroidRun/MCP) | Low–Mid |
| Task-Focused | Can users actually complete the key task? | Low |
| Narrative | Does the concept land with investors / community / target users? | Very low |
| Synthetic Data | Is the data model / business logic correct? | Low |
| Vibe-Coded | Fast UI interaction hypothesis validation (HTML prototype) | Very low |

**Output format:**
```
Assumption:        [specific assumption being tested]
Risk level:        [High / Mid / Low]
Probe type:        [from table above]
Experiment design: [minimum credible test — what you build/do]
Success criteria:  [specific measurable signal that validates the assumption]
Resources:         [time estimate + headcount]
Decision unlocked: [what becomes decidable when this probe succeeds]
```

---

## M3: Epic Hypothesis

**Source:** Adapted from Lean UX (Jeff Gothelf)
**Skill layer:** Engineering (Gate 1 — IA confirmation)

**Trigger signals:**
- Iteration plan contains multiple epics but success is defined as "feature shipped" not "outcome achieved"
- Stakeholder asks "how do we know if this worked?"
- Epic has been in the backlog across multiple planning cycles without a clear success bar

**Invoke:** "Generate hypothesis for [Epic X]" / "为[Epic X]生成Hypothesis"

**Output format:**
```
We believe [doing what] for [target user]
will result in [expected outcome].
We will know this is true when [measurable validation signal].
Falsified if: [falsification condition].
```

**Value:** Epics become experiments with verifiable outcomes, not just feature checklists.
Links directly to the tracking metrics table in the upstream strategy memo.

---

## M4: User Story Splitting (8 Patterns)

**Source:** Richard Lawrence
**Skill layer:** Engineering (Gate 2 — user story decomposition)

**Trigger signals:**
- Single US spans multiple scenarios, roles, or data types
- US is repeatedly deprioritized or carries over across sprints
- US scope feels unshippable in one cycle
- US estimate is significantly larger than team's typical story size

**Invoke:** "Split [User Story X]" / "拆分[User Story X]"

**8 patterns:**

| Pattern | When to Use | Web3 Example |
|---------|-------------|--------------|
| Workflow steps | US contains a full end-to-end process | Connect wallet → sign → confirm → receipt: 4 stories |
| Business rule variants | Multiple rule branches in one story | Standard user vs KYC-verified user |
| Data variants | Different data types take different paths | ERC20 vs NFT vs native token handling |
| Operation type | CRUD operations can ship independently | Read task list first, Create task later |
| Interface / platform | Multi-platform in one story | Mobile agent execution first, Desktop later |
| Performance tier | Basic function before optimization | Functional first, gas optimization later |
| Exploratory spike | Requirements unclear, research needed | "Spike: evaluate DroidRun SDK feasibility" as standalone |
| User role | Different roles have genuinely different needs | Agent perspective vs Human worker perspective |

**Output:** Each sub-story in format: `As [user], I want [action], so that [value]`
Note the splitting pattern used and the rationale.
