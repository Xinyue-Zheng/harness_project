# Case selection from the screening table (instruction for the Copilot)

Applies in the workspace `outage_agentic_analysis`, package
`outage_screening`. Adds one command that reads `screening.csv` and
writes the case set for the reference batch. No query of any kind.
Run `--rebuild-cells` first so `down_cells` is filled.

## Command

```
python -m outage_screening --out <screening out> --select --per-class 4 --seed 1
```

## 1. Class of a row

Only rows with outcome `full` or `partial` are eligible. The class is
the first rule that matches, in this order:

| class | rule |
| --- | --- |
| cluster | nearby_down_sites > 0 |
| congested | overloaded_cells > 0 |
| absorbed | uptake_cells > 0 |
| hole | otherwise |

Environment from the site table: `urban`, else `rural` (suburban
counts as rural). The stratum is class by environment, except that
cluster is one stratum across environments. Seven strata.

## 2. Order within a stratum

Sort by, in this order: outcome `full` before `partial`; gap_hours
ascending; corrected window length ascending; then a random key from
`--seed`. Take the first `--per-class`. If a stratum has fewer
eligible rows, take all and say so.

## 3. Outputs, in `<screening out>/selection/`

- `cases.csv`: one row per selected case: ticket, site, class,
  environment, outcome, down_cells, corrected_start, corrected_end,
  rank in stratum. This file is the `cases csv` of
  `Copilot_Reference_Batch_Robust_2026-12-13.md`, so its columns must
  satisfy what that command reads (ticket id and class, plus the
  case definition: down cells and window).
- `rejected.csv`: every eligible row not selected, with its stratum
  and rank, and every ineligible row with the reason (not down, gap,
  site unknown).
- `class_counts.md`: a table, strata by rows: eligible, selected,
  full, partial, median corrected window hours.
- `selection.json`: the rules above, the seed, the per-class value,
  the date, and the `screening.csv` row count, so the set can be
  reproduced.

## 4. Tests, synthetic, under tmp_path

1. Rows that match several rules take the first in the order (a row
   with a nearby down site and overloaded cells is cluster).
2. A stratum with six eligible rows and per-class 4 selects the four
   with the sort order above; a different seed changes only ties.
3. A stratum with two eligible rows selects both and the report says
   it is short.
4. Running twice with the same seed gives identical files.

## Report back

The files, `class_counts.md` in full, and the strata that are short
or empty.

## The author's message

```
Apply Copilot_Case_Selection_2026-12-13.md.

screening out: <path>
per class:     4
seed:          1
```
