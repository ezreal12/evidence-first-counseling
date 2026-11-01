---
name: career-evidence-audit
description: Use when someone asks whether their past work measures up to a market, or wants an evidence-based career verdict about job level, salary, or promotion, and encouragement is not acceptable. Freezes criteria, grades evidence, computes a verdict, and writes counter-evidence.
---

# Career Evidence Audit

## Dependency gate

Requires obra/superpowers. Load `using-superpowers` first. If superpowers is unavailable, stop and say so. Do not substitute another methodology.

## Core principle

**Measure what can be shown, not what can be inferred.**
A low grade means the evidence is not visible, not that the person is not capable. Say both, and never merge them.

## When to use

- "Did I do well compared to the market?"
- "Will I get a job, and at what level?"
- "Can I get a raise or promotion on this trajectory?"
- Any request where the user rejects encouragement and asks for a verdict.

## When not to use

- The user wants a plan, not a verdict. Use `brainstorming` instead.
- There is no evidence corpus and no way to gather one. Say the audit cannot run.
If no evidence corpus exists, stop at Gate 2 and do not compute a verdict. `미확인` rows are not counted. Output `판정: 검증 불가` and the reason.
- The question is purely legal or medical.

## Workflow

### Gate 0 — Dependency

Load the six superpowers skills listed in the entry skill. If any is missing, stop.

### Gate 1 — Re-read the original question

Open the user's own words, not a summary. Quote them with `path:line`.
If no user question exists (for example, the run only finalizes an existing audit), quote the user's request and state that no original question exists. Do not invent one.
Split the question into answerable and unanswerable parts:
If the question exists only in a session record or a memory entry, quote it as `session prompt (no file path)` and record the source id. Never invent a path.

| Type | Example | Handle |
|---|---|---|
| Answerable | trend adoption, effort volume, market demand | grade with evidence |
| Not answerable | personal pass rate, salary, promotion | say "not verifiable" and why |

### Gate 1.5 — Separate memory from evidence

Read `EFC_HOME` memory only to recover the question, prior decisions, and open items.
A claim that exists only in memory is `미확인`. Memory never supplies a grade, a count, or a quote for a ledger row.
Do not use the host repository's own skill documents as career evidence.

### Gate 2 — Freeze criteria before searching

Write these down and do not change them later:

1. **Target capabilities** — if the user's design doc already fixes a set, use it and record why; otherwise take the top 3 by qualification-section count, not by preference.
2. **Tiers** — 1급 publicly verifiable; 2급 private but anonymizable; 3급 verbal only; 미확인 = 3급.
3. **Pass rule** — e.g. 2 of 3 capabilities at 1급 or 2급.
4. **Evidence eligibility** — only material that existed before the audit started; planning and research documents are not performance evidence; every row needs `path:line`.
5. **Falsification condition** — what result would force "not yet".

### Gate 3 — Triage the corpus

Follow `references/corpus-triage.md`. Establish the trust order, stale files, duplicate copies, and what cannot be reproduced.

### Gate 4 — Build the evidence ledger

Every row has: ID, capability, tier, full repository-relative `path:line`, verbatim quote, anonymizability.
Shorthand such as `chat:118` or `USER.md:50` is not a full path; a row with shorthand is 3급.

| Rule | Consequence if broken |
|---|---|
| Planning/research documents are not performance evidence | verdict is inflated |
| No path = 3급 | an unsourced claim becomes evidence |
| 2급 requires confirmed anonymizability | "conditional 2급" is not a tier and must not be counted |
| Adjacent artifacts (tests, deployment tools) go in a separate table | test counts become "evaluation evidence" |
| Every capability gets counter-evidence | the audit becomes a sales pitch |

### Gate 5 — Adversarial review

Dispatch an independent reviewer with the ledger. It must check:
- truncated quotes (favorable half only)
- paraphrases presented as quotes
- counter-evidence duplicated from the positive row
- absolute claims ("없다", "0건") contradicted by the same document
- grades that violate the frozen rules

If the reviewer cannot be dispatched (the tool returns no response), run the same checks yourself against the ledger and mark the verdict provisional. Never report that an independent review happened when it did not.

Fix loop: one fix dispatch per round, then a scoped re-review. Do not fix findings in the controller session.

### Gate 6 — Verdict and persuasion

Follow `references/verdict-arithmetic.md`.
Then write the persuasion:

1. One-sentence verdict, consistent with the table.
2. What was confirmed, with evidence IDs.
3. What was not confirmed, with counter-evidence IDs.
4. The condition under which the verdict would change.
5. No comfort, no praise, no probability bands for individual outcomes.

## Hard rules

- Never output a probability ("70-80%") for an individual's hiring, salary, or promotion. Either a graded verdict or "not verifiable".
- Never call a conditional tier a tier.
- Never grade a plan as an accomplishment.
- Never let market demand stand in for personal evidence.
- Never let a missing path become a weaker-but-still-counted row. It is 3급.
- Never grade a memory entry.
- Never count a memory-only claim.
- Never quote a memory entry as a ledger row.

## Rationalization table

| Thought | Reality |
|---|---|
| "The project plan says the harness was built" | A plan is not a record. 3급 at best. |
| "Market demand is up, so the verdict is positive" | Demand is about the market, not about this person's proof. |
| "The user is anxious, so soften the verdict" | Softening is the failure this skill exists to prevent. |
| "It is almost 2급" | Almost is 3급. |
| "The quote is long, I will summarize it" | A paraphrase presented as a quote is a fabrication. |
| "One reviewer pass is enough" | Reviews find truncation and duplicate counter-evidence. Run the loop. |
| "The journal says the user led X" | Memory is context. Without a path it is `미확인`. |

## Red flags

- You are writing encouragement before the ledger exists.
- You are citing a `projects/` or `P1~P6` document as performance.
- You are writing "약 70%" about a person.
- You are counting a test suite as evaluation evidence.
- You are counting a conditional row.
- You are grading a journal entry.
- You are quoting memory as evidence.

## Quick reference

| Stage | Output | Check |
|---|---|---|
| Freeze | criteria block with tiers, pass rule, falsification | written before any search |
| Ledger | E/C rows with `path:line` | every row opens |
| Review | findings list | independent reviewer |
| Verdict | count + pass/fail + date | arithmetic re-checked |
| Persuasion | claims + counter-evidence | every sentence cited |

## Common mistakes

1. Reading the answer first and then looking for supporting rows.
2. Mixing "capability held" tables with "evidence grade" tables.
3. Using the strongest single row to grade the whole capability.
4. Omitting the counter-evidence because the verdict is already negative.
5. Treating the corpus's own summary sentence as data when its table disagrees.

## References

- `references/corpus-triage.md`
- `references/citation-integrity.md`
- `references/verdict-arithmetic.md`
