# Output contract

Every run of this skill set ends with two deliverables. A memory entry is not one of them.

## Deliverable 1 — insight document

A Markdown file. Required sections, in this order:

1. **Original question** — quoted verbatim. Use `path:line`; if it exists only in a session, label it `session prompt (no file path)`.
2. **One-sentence conclusion** — consistent with the verdict.
3. **Verdict block** — `1~2급 역량 수: N / M`, `판정: 통과|미달`, `판정일: YYYY-MM-DD`. If no audit ran, write `판정: 검증 불가` and say why.
4. **Evidence table** — ID, capability, tier, full repository-relative `path:line`, verbatim quote. Memory rows are not allowed.
Every citation is a full `path:line`. A bare `:NNN` is allowed only after the full path in the same sentence; otherwise resolve it to the full path.
5. **Text graphs** — ASCII `#` only; each graph has `n`, a source, and one population.
6. **What was not confirmed** — counter-evidence and gaps.
7. **Limits** — sample, cutoff, what the data cannot answer.
8. **Next action** — one concrete action.

If the run finalizes an existing audit and the audit contains no verbatim original question, quote the user's request, label it `session prompt (no file path)`, and state that the audit has no verbatim question. Do not invent one.
When the run is a finalization, use `user-discussion` mode and record the audit path; do not scan sessions.

Default path: `<EFC_HOME>/outputs/YYYY/MM/YYYY-MM-DD-<slug>-insight.md`.
If the user names a project path, use it and record the absolute path in the memory entry.

## Deliverable 2 — insight briefing

A 3-5 minute read, delivered in chat. Write `<...>-briefing.md` next to the document only when the user asks for a file.

Required sections:

1. **One-line conclusion**
2. **Three findings** — each with the document section it comes from
3. **What it means** — one short paragraph
4. **One next action**
5. **One limitation**

The briefing may not introduce a claim, number, or recommendation that is absent from the document.

## Memory entry

The memory entry is the reference record that makes the run reproducible. It is written to `EFC_HOME` and linked from `index.jsonl`. It is never presented as the result, never called "the report", and never handed to the user as a deliverable.

## Verification gate

Before saying the run is complete:

- [ ] The insight document exists at an absolute path.
- [ ] Every cited `path:line` resolves.
- [ ] Every graph has `n` and a source.
- [ ] The verdict block is arithmetically consistent.
- [ ] The briefing contains no claim absent from the document.
- [ ] The memory entry and index line exist.
- [ ] No file was written inside the project.

If any check fails, fix it or report the run as incomplete. Do not substitute encouragement for a missing deliverable.
