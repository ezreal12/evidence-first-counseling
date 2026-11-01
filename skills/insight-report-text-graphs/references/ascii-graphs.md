# ASCII graph rules

## Width

Use 40 columns. It fits an 80-column terminal with a label and a percentage.

```powershell
$width = 40
$bar = [Math]::Round(($pct / 100) * $width)
$bar = [Math]::Max(0, [Math]::Min($width, $bar))
$pad = $width - $bar
$line = ('#' * $bar) + (' ' * $pad)
```

## Format

```
label       | #########################  NN.N%  (n/N)
```

- label: left-aligned, short
- `|`: separator
- bar: `#` repeated, space padded to 40
- percentage: one decimal
- count: `(n/N)`

## Edge cases

| Case | Render |
|---|---|
| 0% | 40 spaces, `0.0%  (0/N)` |
| 100% | 40 `#`, `100.0%  (N/N)` |
| n < 5 | add a note: "small sample" |
| rounding drift | adjust the largest bar by one column so the total still reads correctly |
| missing category | add an explicit `미확인` row; never drop it |

## Multiple graphs

- One denominator per graph.
- Put `n` in the heading.
- Put the source under the graph.
- If two graphs share labels, keep the same label order.

## Terminal safety

- No Unicode block characters.
- No emoji.
- No ANSI color.
- No tabs inside the code block.
- Keep the whole graph inside one fenced block.

## Verification

1. Count the bars: the number of rows equals the number of categories.
2. Sum the counts: equals `n`.
3. Recompute two percentages by hand.
4. Confirm each graph has a source line.
