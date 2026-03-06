# Using These Skills

## Loading Strategy

These skills are designed **modular** — the main `SKILL.md` files are lean entry points.
Detail lives in `references/` and loads only when needed for the current task.

This keeps context efficient: you're not loading 900 lines of phase detail every time
you want a quick Gut Check decision.

---

## Recommended Loading Pattern

### For a full strategy decision
```
1. Load SKILL.md → understand modes, pick Full/Express/Gut Check
2. Load references/phase-breakdown.md → run the relevant phases
3. Load references/memo-template.md → fill in the output memo
4. If triggers detected → load references/methodology-toolkit.md for M1–M4
```

### For a PRD / prototype task
```
1. Load SKILL.md → confirm you have a strategy memo input, check grounding protocol
2. Load references/gate-breakdown.md → run Gate 0 and 1
3. Load references/prd-template.md → fill in requirements at Gate 2
4. If US splitting or epic hypothesis needed → load methodology-toolkit.md
```

### Quick invocations (single SKILL.md is enough)
- "Run a Gut Check on [decision]" → strategy SKILL.md only
- "What's the delta for [feature]?" → engineering SKILL.md only
- "Give me a checkpoint snapshot for WF-3" → engineering SKILL.md only

---

## With Claude Code (CLI)

Place the repo in your project and reference by path:

```bash
# Strategy decision
claude "Read skills/web3-product-strategy-decision/SKILL.md and 
        skills/web3-product-strategy-decision/references/phase-breakdown.md.
        Run Express mode evaluation: should we add [feature X] to [product]?"

# Engineering workflow
claude "Read skills/web3-product-engineering-workflow/SKILL.md and
        skills/web3-product-engineering-workflow/references/gate-breakdown.md.
        Run Gate 0 audit for [feature] — existing screenshots in /docs/screenshots/"
```

---

## With Claude.ai

**Option A — ZIP upload (recommended)**
1. Zip the repo (or just the `skills/` folder)
2. Upload in a new conversation
3. *"Read the web3-product-strategy-decision SKILL.md and run an Express evaluation on [X]"*

**Option B — Paste SKILL.md content**
1. Open the SKILL.md file you need
2. Paste content at start of conversation
3. Reference files by name when you need them: *"Now load the phase-breakdown reference"*

---

## Combining Both Skills in One Session

The two skills are designed to hand off:

```
"Using web3-product-strategy-decision, run Express evaluation on [X].
 When we have a confirmed memo, switch to web3-product-engineering-workflow
 and start Gate 0 for the recommended plan."
```

Claude will save the strategy memo output and use it as the Gate 0 input automatically.

---

## Invoking the Methodology Toolkit

The toolkit methods (M1–M4) activate automatically on trigger signals — Claude will append
a `💡` hint when it detects one. You can also invoke directly:

| Invoke phrase | Method |
|---------------|--------|
| "Run OST analysis" | M1: Opportunity Solution Tree |
| "Design a probe for [assumption]" | M2: PoL Probe |
| "Generate hypothesis for [Epic X]" | M3: Epic Hypothesis |
| "Split [User Story X]" | M4: Story Splitting |
