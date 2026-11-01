# Citation integrity

A citation is valid only when the quoted words exist at the cited line and the quoted span is complete enough to keep the meaning.

## Levels of verification

| Level | What it proves | Use |
|---|---|---|
| L1 substring | the quoted fragment exists somewhere on the line | necessary, not sufficient |
| L2 full row | every column of the source row is accounted for | required for evidence rows |
| L3 semantic | no omitted clause reverses the meaning | required for counter-evidence |

Never report L1 as "quote verified". Say "fragment present".

## Failure patterns

1. **Favorable truncation.** The quote stops before the same line turns negative (e.g. "fork" but not "contribution unconfirmed").
2. **Counter truncation.** A counter-evidence quote drops the positive half or the resolution clause.
3. **Silent list truncation.** A company or item list is cut without an ellipsis.
4. **Paraphrase in quotes.** Words are reordered or replaced but presented as verbatim.
5. **Line drift.** The cited line number comes from a tool that counts differently. Use the `read` tool's numbering.
6. **Duplicate counter-evidence.** The counter row quotes the same fragment as the positive row, inflating the counter count.

## Check each row

```powershell
# open the cited line in canonical numbering
# read the file with offset = line - 2, limit 5
```

Then answer:
- Does the quoted fragment appear on that exact line?
- Does the row's meaning survive if the whole line is read?
- Is any omitted clause material?
- Is this row a duplicate of another row?

## Absolute claims

Before writing "없다", "0건", "전부", check whether the same document contains a claim that contradicts it.
If a path-less claim exists, write "0건(1·2급 증거 기준)" and record the 3급 claim separately.

## Commands

```powershell
# forbidden locations
Select-String -Path <doc> -Pattern 'archive/verification_history|projects/|P1_|P2_|P3_|P4_|P5_|P6_'

# all path:line citations
[regex]::Matches($text, '`([^`]+\.(md|json|py|html|jsonl))(?::\d+(?:-\d+)?)?`')
```

Report: total citations, unique files, missing files, off-by-N, fails.

## Rule

A row that fails L2 or L3 is fixed or downgraded to 3급. It is never kept as "close enough".
