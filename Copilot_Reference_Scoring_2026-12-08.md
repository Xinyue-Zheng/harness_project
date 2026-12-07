# Scoring every run against the full-read reference (instruction for the Copilot)

Apply in the workspace `outage_agentic_analysis`. This instruction
finishes the table of `Copilot_Results_Table_2026-11-16.md`, which was
put aside for the quick table, and runs it on the LLM run, the rule run
and the handoff runs of each case, so that every number the author
reports is a share of the ground truth and not a count of what a run
found. Read that instruction in full; its definitions apply unchanged
and are not repeated here. Read `Copilot_Reference_Full_Scan_2026-11-10.md`
for the files of a reference folder.

## Rules

- New code goes only into `outage_harness_impact/table.py` and the
  package's tests. Edit no other file: not `quick_table.py`,
  `curve.py`, `handoff.py`, `discovery.py`, any rule package, the LLM
  harness package or `outage_harness_evolution/reference.py`.
- Reuse what exists: the reference reader of `outage_harness_evolution`
  (the scorer `score-reference` and the reader of `reference.json` and
  `grid_map.json`), the run loader, the exposure, the class and the
  severity of `impact.py` and `curve.py`. Find them and call them. Do
  not write a second classification and do not retype a threshold.
- Read stored files only. Make no point call and no KPI call. Write
  only under `--out`. Write nothing into a run folder or a reference
  folder.
- Do not run `uv sync`. Add no dependency. Do not use git.
- `TABLE_VERSION` is the string at the top of `table.py`, bumped by
  hand, written to every output.
- If a part cannot be done as written, stop and report. Do not work
  around it and do not put in a default.
- Gate: `uv run ruff format`, `uv run ruff check --fix`,
  `uv run ty check`. If uv, Ruff or ty is not in the environment, skip
  the gate, install nothing, and run the tests the way the existing
  tests run.

## 0. The state of each reference, before any code

For every reference folder of the author's message, report from the
stored files, without computing anything new:

| item | from |
| --- | --- |
| rings complete | which of `ring_1.json`, `ring_2.json`, `ring_3.json` exist |
| classes written | whether `reference.json` exists and holds a class for every point of the complete rings |
| points per class | the per-ring class counts of `reference.json`: `no_sample`, `not_covered`, `covered_backup`, `covered_no_backup`, and the `error` count |
| KPI not read | the number of cells in `kpi_failed.json`, if the file exists |
| grid map | whether `grid_map.json` exists and the window it was built for |

A case is scorable when `reference.json` and `grid_map.json` exist and
ring 1 is complete. If a case is not scorable, write the command of
`Copilot_Reference_Full_Scan_2026-11-10.md` that resumes the reference
for that case, with the author's paths, and leave the case out of
parts 2 and 3. Do not run that command: it makes point calls, and the
author decides.

If `score-reference` of `outage_harness_evolution` exists, say which
of its functions `table.py` calls. If it does not exist, say so and
use the readers of `reference.json` and `grid_map.json` directly.

## 1. Finish `table.py`

Finish `table.py` as `Copilot_Results_Table_2026-11-16.md` specifies:
the same command line, the same sets `R`, `Q`, `Q_in`, the same nine
columns, the same reference line, the same two output files and the
same line under the table. Two limits for now:

- The Copilot baseline loader of its part 0 is needed only when a case
  lists a Copilot run. No case of the author's message does. Do not
  write it now.
- The reference reader of its part 0: call the existing one.

Report what of `table.py` existed before you started, as functions,
and what you added or changed, as file and line.

### 1.1 Scope of the reference

The reference reads every location of every activity area in the
window and nothing outside them. The run queries locations of its own
areas, which are built by the same rules inside 30 km. Three
consequences, and the table must state them in one line each:

1. A run location that is not in `R` is outside the reference. It
   counts as queried and enters no share. The line under the table
   gives the count, as the earlier instruction says.
2. When only ring 1 is complete, the denominators are the 30 km
   window, and the table says "reference: ring 1 only". When rings 2
   and 3 are complete, the denominators are the 100 km window, and the
   reference line adds the covered locations outside 30 km per ring.
   A run cannot reach them; the recall then shows the price of the
   30 km window, which is a finding, not an error of the run.
3. The run's class and the reference's class at the same location come
   from the same samples at the same radius and epoch, so they must
   agree. The line under the table gives the count of locations in
   `Q_in` whose class differs. If that count is not zero, list the
   first ten with both classes in the report. A nonzero count marks a
   rule mismatch between the two computations, not a run error.

### 1.2 Recall at equal cost

Add one output, `results_curve.md`, with the option
`--checkpoint <locations>`, default 100. For every checkpoint `c` from
`c` to the largest locations queried of any run, and one last row
`end of run`, one row per checkpoint with three columns per run:
`coverage_recall`, `no_backup_recall` and `reportable_impact`, each
computed as in the table but over the locations charged in the rounds
that finished with cumulative locations at most `c`, with the KPI the
run held at that round. A run that ended before `c` keeps its final
values. No interpolation. Use the step list of `curve.py` for the
rounds and the locations charged in each.

| checkpoint | LLM recall | rule recall | k_03 recall | LLM no-backup | rule no-backup | k_03 no-backup | LLM reportable | rule reportable | k_03 reportable |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 300 | 4.1 | 31.2 | 4.1 | 2.0 | 20.0 | 2.0 | 0.0 | 0.0 | 0.0 |
| 600 | 35.0 | 52.6 | 42.3 | 18.0 | 40.0 | 25.0 | 1.2 | 0.0 | 1.2 |
| end of run | 64.7 at 1,140 | 55.9 at 900 | 66.1 at 980 | | | | | | |

The numbers are examples of the shape only. Shares are percent with
one decimal.

### 1.3 Handoff rows

The author's message lists the handoff folder of a case. Every
`k_<kk>/` folder in it is a run of the rule package continued from the
LLM run's Step `k`; add each as a row labelled `k_<kk>`, in order,
after the rows the author labels. Under the table, one line: the best
`k` by `coverage_recall`, ties broken by the fewest locations queried,
and whether its `coverage_recall` is at or above both the LLM row and
the rule row at a cost at or below the LLM row. State the definition on
the line.

## 2. Tests, synthetic, under `tmp_path`

The five tests of `Copilot_Results_Table_2026-11-16.md` part 4, without
test 5 (the Copilot run), plus:

6. `results_curve.md`: a run with three rounds that charge 100, 200
   and 100 locations, of which 10, 20 and 5 are covered in a reference
   of 100 covered locations: recall at checkpoints 100, 200, 300, 400
   is 10.0, 10.0, 30.0, 35.0; a run that ended at 300 keeps 30.0 at
   400.
7. Two handoff folders `k_00` and `k_02` on a synthetic LLM run: both
   appear as rows after the labelled rows, and the best-`k` line names
   the one with the higher recall.

## 3. Run and report

Run the command for every scorable case and print `results_table.md`
and `results_curve.md` of each. Then report:

- the table of part 0 per case, and the resume command for every case
  that is not scorable;
- what existed in `table.py` and what changed, as file and line; the
  functions of `outage_harness_evolution`, `impact.py` and `curve.py`
  that it calls; `TABLE_VERSION`;
- the test results;
- the class-mismatch count per run, and the first ten mismatches if
  any;
- anything that could not be done as written. State it, and do not
  work around it.

## The author's message

```
Read Copilot_Reference_Scoring_2026-12-08.md in full, then apply it.
Report part 0 first and continue in the same session. Finish table.py,
run the tests, run every scorable case, print results_table.md and
results_curve.md of each, and report as part 3 asks. Make no point
call and no KPI call.

Case 1
  reference: <reference folder of this case, the one that holds reference.json>
  output:    <output folder for this case>
  runs:
    llm  = <run folder of the LLM harness on case 1>
    rule = <run folder of the rule package on case 1>
  handoff: <the handoff folder of case 1, the one that holds k_00/, k_01/, ...>

Case 2
  reference: <reference folder of this case>
  output:    <output folder for this case>
  runs:
    llm  = <run folder of the LLM harness on case 2>
    rule = <run folder of the rule package on case 2>
  handoff: <the handoff folder of case 2>
```

## The measurement, for the author's slide

Cost: locations queried, and seconds. Quality, each a share of the
full-read reference of the case:

- coverage recall: covered locations the run found over covered
  locations in the reference;
- no-backup recall: the same for the class covered with no backup;
- reportable impact: exposure times reference severity over the found
  locations whose severity the run can state, over the same sum for
  the whole reference.

Reported at the end of the run in `results_table.md`, and at equal cost
in `results_curve.md`. The quick table's counts stay as the view
without a reference. The area-level matching of
`Evaluation_From_Stored_Data_2026-10-25.md` is a separate, later
analysis and is not part of this instruction.
