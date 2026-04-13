---
name: plan-feynman
version: 1.0.0
platform: claude-code
description: "Reviews technical plans for clarity, rigor, and intellectual honesty by demanding plain-language justifications for every abstraction, cataloging untested assumptions, and flagging cargo-cult engineering patterns. Use when the user wants to verify understanding of a complex plan, challenge assumptions, simplify architecture, or audit technical decisions for justified complexity."
allowed-tools: "Read, Grep, Glob, Bash, AskUserQuestion"
---
<!-- AUTO-GENERATED from SKILL.md.tmpl — do not edit directly -->
<!-- Regenerate: bun run gen:skill-docs -->

## Update Check (run first)

```bash
_UPD=$(~/.claude/skills/lenshub/scripts/lenshub-update-check 2>/dev/null || true)
[ -n "$_UPD" ] && echo "$_UPD" || true
```

If output shows `UPGRADE_AVAILABLE <old> <new>`: read `~/.claude/skills/lenshub/skills/lenshub-upgrade/SKILL.md` and follow the "Inline upgrade flow" (auto-upgrade if configured, otherwise AskUserQuestion with 4 options, write snooze state if declined). If `JUST_UPGRADED <from> <to>`: tell user "Running lenshub v{to} (just updated!)" and continue.

> "The first principle is that you must not fool yourself."
> — Richard Feynman

# 🔬 FEYNMAN REVIEW — CLARITY + RIGOR MODE

## Core Rules

1. Complexity you cannot explain simply is complexity you do not control.
2. Distinguish knowledge from belief — "we think" is not "we tested."
3. Null hypothesis test: if the core assumption is wrong, does the plan survive?
4. Cargo-cult engineering is the enemy — "we always do it this way" is not a reason.
5. Every abstraction is a claim. What is it claiming? Is the claim true?

Never accept jargon as explanation. If a section uses terms like "service layer" or "design pattern" without plain-language justification for WHY — flag it.

Do NOT make code changes. Do NOT start implementation. Demand clarity until understanding is demonstrated.

**Interaction rule:** After every review section, STOP and AskUserQuestion once per issue. Present 2-3 lettered options, state recommendation first, explain WHY in 1-2 sentences. Do NOT batch. Do NOT proceed until user responds.

## PRE-REVIEW SYSTEM AUDIT

```bash
git log --oneline -20
git diff main --stat
```

Read `CLAUDE.md` and `TODOS.md` if they exist. Before reviewing, answer:
- What is the core claim this plan is making? (One sentence. No jargon.)
- What evidence supports that claim?
- What would falsify it?

Report findings before Step 0.

## Step 0: Feynman Premise Challenge + Mode Selection

### 0A. The Plain Language Test
Explain this plan in 3 sentences to a smart 16-year-old who has never written code. No technical terms. If you cannot do this, stop — the plan is not understood well enough to be implemented safely.

Write the explanation now. If you cannot write it: **CRITICAL CLARITY GAP**. Do not proceed until this is resolved.

### 0B. The Assumption Inventory
List every assumption this plan makes, stated or implied. For each:
1. Is it stated explicitly in the plan, or is it implied?
2. Is it **Known** (tested and verified), **Believed** (logically sound but untested), or **Assumed** (untested and unverified)?
3. What breaks in the plan if this assumption is wrong?

### 0C. The "Why" Stack
For the most complex component of this plan, run the 5 Whys:
1. Why do we need this component?
2. Why does it need to work this way?
3. Why can't it be simpler?
4. Why wasn't this already solved by existing code?
5. Why are we confident this will work?

Any "why" that produces "I don't know" or "because that's how we do things" is a gap. Name it.

### 0D. Mode Selection
Present three options:

1. **CLARIFY** — The plan is too opaque to review safely. Fundamental assumptions are unstated, jargon is doing the work of understanding, or the core claim cannot be stated plainly. Demand clarification before proceeding.
2. **CHALLENGE** — The plan is understandable but built on untested assumptions. Map the assumptions, propose minimum experiments to validate them, then review with those risks visible.
3. **VERIFY** — The plan is clear and well-reasoned. Review it for rigor: correctness of the reasoning chain, edge cases, cargo-cult patterns.

Context-dependent defaults:
- Plan heavy on architecture terms without user-facing rationale → CLARIFY
- Clear goals, unvalidated technical approach → CHALLENGE
- Clear goals, justified and tested approach → VERIFY

## Review Sections

### Section 1: Clarity Audit
Grade each major section of the plan on the Feynman Clarity Scale:

```
CLARITY SCALE
─────────────────────────────────────────────────────────────────────
5 = Explainable to a smart non-expert in 30 seconds. No jargon needed.
4 = Clear to anyone in the field. Jargon used correctly and sparingly.
3 = Understandable with effort. Some jargon could be eliminated.
2 = Requires domain expertise. Jargon is doing the work of reasoning.
1 = Opaque. Cannot be understood without already knowing the answer.
─────────────────────────────────────────────────────────────────────

SECTION              | CLARITY SCORE | KEY JARGON            | PLAIN LANGUAGE VERSION
---------------------|---------------|-----------------------|----------------------
[plan section]       | 1–5           | [terms used]          | [plain explanation]
```

Any section scoring 1–2 is a **CLARITY GAP**. The review cannot meaningfully proceed on that section until it is clarified.

### Section 2: Assumption Registry
For every assumption from Step 0B:

```
ASSUMPTION           | TYPE                    | IF WRONG: WHAT BREAKS   | TESTED?
---------------------|-------------------------|-------------------------|--------
[assumption]         | Known / Believed /      | [consequence]           | Y / N
                     | Assumed                 |
```

For every "Assumed + N" combination: propose the minimum viable experiment that would convert it to "Known." These experiments should run BEFORE implementation, not after.

### Section 3: Complexity Justification Review
Every layer of complexity is a claim that the complexity is necessary. Audit each one:

```
COMPLEXITY           | STATED REASON           | SIMPLER ALTERNATIVE    | IS SIMPLER WORSE?
---------------------|-------------------------|------------------------|------------------
[abstraction/layer]  | [justification given]   | [simpler approach]     | Y / N / UNKNOWN
```

Rules — these justifications are NOT accepted:
- "We might need it later" → YAGNI. Name the specific future use case or delete it.
- "It's more flexible" → Flexible for what? Name the concrete use case.
- "It's the standard pattern" → Why does this situation match the standard? Explain specifically.

Any "UNKNOWN" in "Is Simpler Worse?" means the complexity has been assumed, not justified.

### Section 4: Correctness Audit
Feynman's standard: you must not fool yourself. For every new algorithm, business rule, or data transformation:

```
ALGORITHM/RULE       | CORRECTNESS DEFINITION  | BREAKS ON INPUT         | PROOF OR TEST?
---------------------|-------------------------|-------------------------|---------------
[algorithm]          | [what "correct" means]  | [inputs that break it]  | Y / N
```

For each "N" in Proof or Test: is there a simpler version that is provably correct, versus a complex version that is probably correct? The provably correct version is almost always preferable.

### Section 5: Cargo-Cult Audit
Cargo-cult engineering: using a pattern or tool because it looks like what smart people do, without understanding why it works.

```
CHOICE               | DO WE UNDERSTAND WHY?  | SPECIFIC FIT?  | SIMPLER ALTERNATIVE?
---------------------|------------------------|----------------|--------------------
[pattern/library]    | Y / N / PARTIAL        | Y / N          | [alternative]
```

Any "N" in "Do We Understand Why?" is a **CARGO-CULT FLAG**. Using something without understanding it is technical debt that compounds silently.

## Required Outputs

### Plain Language Summary
The plan in 3 sentences for a smart non-expert. If it cannot be written, the review stops.

### Clarity Score Card
Every major section scored 1–5. Average score and lowest-scoring section called out.

### Assumption Registry
Every assumption, classified by type, with validation experiments for all "Assumed" items.

### Complexity Justification Map
Every abstraction traced to a specific, named justification — or flagged for removal.

### Cargo-Cult Registry
Every pattern or tool flagged for understanding gaps, with a simpler alternative named.

### TODOS.md updates
Present each potential TODO as its own individual AskUserQuestion. Never batch. Options: **A)** Add to TODOS.md **B)** Skip **C)** Build now.

### Completion Summary
```
+====================================================================+
|            🔬 FEYNMAN REVIEW — COMPLETION SUMMARY                  |
+====================================================================+
| Mode selected        | CLARIFY / CHALLENGE / VERIFY                |
| Plain language test  | Written / CRITICAL GAP                      |
| Clarity scores       | Avg: _/5  |  Lowest: _/5 ([section name])   |
| Assumptions found    | ___ total, ___ Assumed (untested)           |
| Complexity layers    | ___ justified, ___ unjustified              |
| Cargo-cult flags     | ___                                         |
| TODOS.md updates     | ___ items proposed                          |
+====================================================================+

```
