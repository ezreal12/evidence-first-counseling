# Verdict arithmetic

The verdict is arithmetic on frozen grades. Do not decide it by impression.

## 1. Aggregate per capability

For each capability, take the highest grade among its rows.

| Highest row | Capability grade | Counts as confirmed? |
|---|---|---|
| 1급 | 1급 | yes |
| 2급 | 2급 | yes |
| 2급(조건부) | **not a grade** | no |
| 3급 | 3급 | no |
| 미확인 | 3급 | no |

A conditional row is a memo, not a tier. If the condition is resolved later, regrade the row; do not count it now.

## 2. Count

```
confirmed = number of capabilities whose grade is 1급 or 2급
pass = confirmed >= threshold
```

Write the count explicitly: `1~2급 역량 수: N / 3`.
Then write the verdict: `판정: 통과` or `판정: 미달`.
Then write the date: `판정일: YYYY-MM-DD`.

## 3. Scenario analysis

For every conditional candidate, state what happens if the condition is resolved:

- which capability becomes what grade
- the new count
- whether the verdict changes

If resolving every condition still does not reach the threshold, say so. That is often the most useful finding.

## 4. What not to do

- Do not average grades.
- Do not let one strong row upgrade a capability.
- Do not count market demand as a capability.
- Do not invent a probability for an individual outcome.
- Do not change the threshold after seeing the data.

## 5. Self-check

| Check | Expected |
|---|---|
| Arithmetic | count matches the table |
| Conditional rows | counted as 0 |
| Adjacent rows | excluded from the capability count |
| Verdict text | matches the rule |
| Date | present |
| Scenario | states whether the verdict can change |

If any check fails, fix the table, not the sentence.
