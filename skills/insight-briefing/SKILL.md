---
name: insight-briefing
description: Use when an insight document has been saved and the user needs a 3-5 minute briefing, or when the user asks for a briefing only. Projects the saved document; it does not re-analyze.
---

# Insight Briefing

## Dependency gate

Requires obra/superpowers. Load `verification-before-completion` before claiming the briefing is done. If it is unavailable, stop.

## Core principle

**A briefing is a projection of the saved document, not a second analysis.**

Every sentence must trace to a section of the document. A new claim in the briefing is a defect.

## Input

The absolute path to the saved insight document.
If the path is missing, stop and ask for it. Do not brief from memory.

## Format

Target: 3-5 minutes of speech, about 450-750 words.

1. **One-line conclusion** — the document's conclusion, unchanged.
2. **Three findings** — each with the document section it comes from.
3. **What it means** — one short paragraph.
4. **One next action** — the document's next action.
5. **One limitation** — the document's most important limit.

## Rules

1. No new claim, number, or recommendation.
2. Quote the document's verdict exactly when a verdict exists.
3. Name the section for each finding, for example `(문서 §3)`.
4. Keep counter-evidence visible; do not brief only the favorable half.
5. No comfort, no praise, no probability about an individual outcome.
6. If the document says "not verifiable", the briefing says "not verifiable".
7. Write `<...>-briefing.md` next to the document only when the user asks for a file or the output contract requires it.
8. Numbers in a claim must appear in the document. A source path or document id in the header is metadata, not a claim, and is excluded from the number check.

## Verification

- [ ] The input document was read this run.
- [ ] Every number in a claim appears in the document (source paths and ids are metadata).
- [ ] Every finding names a document section.
- [ ] The next action is the document's next action.
- [ ] The limitation is the document's limitation.
- [ ] No claim exists only in the briefing.

If a check fails, cut the claim or return to the document.

## Common mistakes

| Mistake | Fix |
|---|---|
| Adding a recommendation the document did not make | remove it or add it to the document first |
| Softening "미달" to "아직 성장 중" | say "미달" and give the condition that changes it |
| Briefing from the memory entry | read the insight document, not the memory |
| Repeating every graph | keep three findings; the document holds the detail |
| Hiding the counter-evidence | include the strongest counter-point in the limitation |
