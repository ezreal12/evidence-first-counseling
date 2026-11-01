---
name: insight-report-text-graphs
description: Use when writing an insight report, readout, or summary that must show percentages as plain-text graphs readable in both a terminal and Markdown, with every number traceable to a source and a denominator.
---

# Insight Report with Text Graphs

## Dependency gate

Requires obra/superpowers. Load `verification-before-completion` before claiming the report is done. If superpowers is unavailable, stop and say so.

## Core principle

**A graph is a claim. Every bar needs a denominator and a source.**

A percentage without `(n/N)` and a `path:line` is decoration, not evidence.

## Output role

This skill writes final deliverable 1: the insight document file.
It does not write the briefing. After saving, load `insight-briefing`.
The memory entry is not a deliverable and cannot supply evidence.

## When to use

- The user asks for an insight report, readout, or summary with percentages.
- The output will be read in a terminal and in Markdown.
- The numbers come from more than one file or more than one denominator.

## When not to use

- A single number with no comparison.
- A visual dashboard or chart image.
- The user explicitly wants Unicode or graphical bars.

## Rules

1. **ASCII only.** Bars use `#`. No Unicode blocks, no emoji, no color codes.
2. **Fixed width.** 40 columns per bar so rows align in any monospace font.
3. **Format.** `label | bar  NN.N%  (n/N)`.
4. **One denominator per graph.** Label `n` in the heading. Never mix populations in one graph.
5. **Every graph has a source.** `path:line` or an exact file path. No source, no graph.
6. **Counts must sum.** If the counts do not sum to `n`, stop and fix the data before writing.
7. **One decimal.** Round to one decimal place. Do not add false precision.
8. **Table beats summary.** When a source's summary sentence conflicts with its table, use the table and footnote the conflict.
9. **Separate capability from evidence.** "Capability held" and "evidence grade" are different denominators; never combine them.
10. **Re-read the original question.** Quote it with `path:line` before writing. If the question exists only in the conversation, label it `session prompt (no file path)`; never invent a path.
11. **End with limits.** Sample size, cutoff date, and what the data cannot answer.
12. **One-sentence conclusion.** Make it consistent with the graphs.
13. **Memory is context, not evidence.** A graph sourced only from a memory entry is not allowed.

## Template

```
### <graph title> (n=<N>)

```
label A     | #########################  NN.N%  (n/N)
label B     | ############               NN.N%  (n/N)
label C     | ###                        NN.N%  (n/N)
```

Source: `path/to/file:line`
```

Bar width algorithm and edge cases: `references/ascii-graphs.md`.
Output path: `<EFC_HOME>/outputs/YYYY/MM/...-insight.md` unless the user names a path.
After saving, load `insight-briefing` for deliverable 2.

## Structure of the report

1. Original question, quoted with `path:line`.
2. One-sentence conclusion.
3. Verdict block (`1~2급 역량 수`, `판정`, `판정일`) or `판정: 검증 불가` with the reason.
4. Graphs, each with a heading, `n`, and source.
5. Reading notes: what each graph does and does not mean.
6. Limits: sample, cutoff, missing data.
7. What was not confirmed.
8. One next action.
9. One-sentence conclusion repeated only if the report is long.

## Verification before "done"

- [ ] Every graph uses `#` only.
- [ ] Each bar field is exactly 40 columns after the separator.
- [ ] Every graph has `n` and a source.
- [ ] Counts sum to `n`.
- [ ] No two populations share a graph.
- [ ] Capability and evidence denominators are separate.
- [ ] Percentages match the counts when recomputed.
- [ ] The original question is quoted verbatim.
- [ ] Limits are stated.
- [ ] The verdict block is present, or `판정: 검증 불가` is explained.
- [ ] No graph uses a memory entry as its source.
- [ ] The briefing handoff was completed.

If a check fails, fix the graph or delete it.

## Common mistakes

| Mistake | Fix |
|---|---|
| Unicode bars (`█`) | use `#` |
| "64% are above 65" with no denominator | add `(38/59)` |
| A graph mixing 59 JDs and 11 skills | split into two graphs |
| Reusing the source's summary instead of its table | recount the table, add a footnote |
| A conclusion stronger than the graphs | soften to what the graphs show |
| No source | delete the graph or find the source |
| Using a memory entry as a source | find the underlying file or drop the graph |
