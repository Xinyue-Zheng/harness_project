# Handoff sweep and discovery analysis on stored runs (instruction for the Copilot)

This is a small task with a deadline. It adds two files to
`outage_harness_impact`, `handoff.py` and `discovery.py`, and gives the
author the commands to run on stored cases. Nothing in it makes a point
call or a KPI call beyond what a rule run already makes.

The question it answers: when the LLM harness runs the first `k` rounds
of a case and the rule package continues from the State after round
`k`, what are the cost and the quality of the combined run, for every
`k` from 0 to the last round of the LLM run. `k = 0` is the rule alone;
`k = N` is the LLM run with the rule finishing it. Both policies and
the data are deterministic, so every `k` is one exact run, and the
first `k` rounds are already stored.

## Rules

- Create only `outage_harness_impact/handoff.py`,
  `outage_harness_impact/discovery.py` and one test file for them.
  Edit no other file. Do not edit `quick_table.py`, `curve.py`, any
  rule package or the LLM harness package.
- Reuse what exists. The resume from a stored Step is in the harness
  packages (the checkpoint module: it reads a Step, copies rounds 1..k
  into a new run directory and continues the loop from the loop
  guards). The metrics row of a run is in `quick_table.py`. The step
  list and the charged-location rows with class, exposure, severity
  and state are the functions `curve.py` uses. Find them and call them.
  Do not write a second resume and do not write a second metrics
  program.
- Read stored files only. Write only under `--out`. If a folder named
  below exists, stop; do not overwrite.
- A run of another package may be in progress. Do not edit any file a
  run reads per round.
- Do not run `uv sync`. Add no dependency. Do not use git.
- `HANDOFF_VERSION` is a string at the top of `handoff.py`, bumped by
  hand at every change. Write it into every table the two files
  produce.
- If a part below cannot be done as written, stop and report. Do not
  work around it and do not put in a default.

## 0. Check first, then continue in the same session

Read the rule package the author names and the LLM harness package,
and fill this table in your report. Then continue; do not wait for an
answer unless a row says stop.

| Check | What to find | If not |
| --- | --- | --- |
| Resume exists in the rule package | the function that resumes a run from a stored Step with a State file, as the harness checkpoint module does | stop and report which package has it and which does not |
| The rule reads the State only | the rule's open items, boundary and candidates are computed from the State, so a State written by the LLM run is enough | stop and report what else the rule reads |
| Expansion from every found coverage location | the rule's candidates come from every location that shows the outage cell, not from the site of the down cell alone | report it; continue; the table of part 2 will then show it |
| Version checks | the registry version and the data version the resume compares between the stored Step and the rule package | if only the registry version differs because the two packages have different action tables, skip that one check in `handoff.py`, say so in the report, and keep the data version check |
| Stored State per round | where the LLM run stores the State after round `k` (a states folder, or inside the Step file) | stop and report |

## 1. `discovery.py`: where and when the LLM finds what the rule misses

```
python -m outage_harness_impact.discovery --out <folder> llm=<LLM run folder> rule=<rule run folder>
```

Both runs are on the same case. Use the `curve.py` functions to get,
for each run, the charged locations with their class and the step that
charged them.

Write `<out>/discovery.md` and print it:

1. One line per run with the down cell IDs and the outage interval, as
   stored.
2. The counts: locations charged by both, by the LLM only, by the rule
   only; among each set, how many are in one of the two covered
   classes and how many are covered with no backup.
3. One row per location that the LLM charged, the rule did not, and
   that is in a covered class: location id, class, the LLM round that
   charged it, the distance in metres from the site of the down cell
   (the State holds the grid coordinates and the site), and the area
   id.
4. A histogram of the LLM round index over the rows of item 3: one line
   per round, `round  count`.
5. The same histogram for the locations the rule charged, the LLM did
   not, and that are in a covered class.

No test for this file; it reads stored files only.

## 2. `handoff.py`: the sweep

```
python -m outage_harness_impact.handoff --rule-package <package name> --out <folder> --llm-run <LLM run folder> [--k <list, for example 0,2,4>]
```

Without `--k`, every `k` from 0 to the last round `N` of the LLM run.

For each `k`:

1. Resume the rule package from the LLM run at Step `k`, with the
   stored State after round `k` as the State to continue from,
   unchanged. For `k = 0`, start the rule package from initialization
   on the same case, limits and configuration as the LLM run, read
   from its run record. The run folder is `<out>/k_<kk>/` with two
   digits.
2. The limits are those of the LLM run record. The counters at Step
   `k` carry over, so the locations the LLM spent count against the
   budget of the combined run. This is what the resume does already.
3. After the run ends, compute its metrics row with the `quick_table`
   function, not the command.

Then write `<out>/handoff_table.md` and print it:

1. The case line as in part 1, and the rule package name, its score
   setting if it has one, and `HANDOFF_VERSION`.
2. One row per `k`, in order, with the eight columns of
   `quick_table.py`: locations queried, covered found, hit rate,
   no-backup found, located impact, reportable impact, seconds, end
   reason. Add one first column `k` and one last column `rule_rounds`,
   the number of rounds the rule ran after the handoff. Mark the row
   `k = 0` as `rule alone` and the row `k = N` as `LLM then rule`.
3. One extra row `LLM alone`: the metrics row of the LLM run as stored,
   without any rule rounds.
4. One line: the best `k`, defined as the highest covered found, ties
   broken by the fewest locations queried. State the definition on the
   line.

`seconds` of a combined run is what the resume records: the LLM
seconds up to Step `k` plus the rule seconds after it.

## 3. Tests, synthetic

One test file, two tests, on the synthetic fixture and scripted run
that the existing harness tests use. Make no point call and no KPI
call. Write only under `tmp_path`.

1. `k = 0` gives the same charged locations and the same end reason as
   a fresh run of the rule package on the fixture.
2. `k = N` on a scripted run that ends `complete` adds no charged
   location, and `rule_rounds` is 0 or 1 (the completion check alone).

Gate: `uv run ruff format`, `uv run ruff check --fix`, `uv run ty check`.

## 4. Do not run a real case

The author runs the real cases with the commands of part 5. Run only
the tests.

## 5. The commands per case, for the author

For each case the author lists, write the three command lines filled
in, in this order. The second and third do not depend on the first.

```
python -m outage_harness_impact.quick_table --out <case folder>/oracle llm=<LLM run> rule=<rule run>
python -m outage_harness_impact.discovery   --out <case folder>/discovery llm=<LLM run> rule=<rule run>
python -m outage_harness_impact.handoff     --rule-package <package> --out <case folder>/handoff --llm-run <LLM run>
```

Use the Python of the project environment, as the earlier runs did.
The third command makes rule runs, so it takes about `N` times the
seconds of one rule run; `--k` limits it when the time is short.

## 6. Report back

- The filled table of part 0.
- The two new files and the test file, as paths; the functions of the
  harness, the rule package, `curve.py` and `quick_table.py` that they
  call; the value of `HANDOFF_VERSION`.
- The test results.
- The three command lines of each case, with the author's folders
  filled in.
- Anything that could not be done as written. State it, and do not
  work around it.

## The author's message

```
Read Copilot_Handoff_Sweep_2026-12-06.md in full, then apply it. Fill
the check table of part 0 and continue in the same session. Write
discovery.py, handoff.py and the test file in outage_harness_impact,
run the tests, and report as part 6 asks. Do not run a real case; give
me the three command lines per case.

Rule package: <outage_harness_greedy or outage_harness_rule_based_impact>

Case 1
  case folder: <output folder for this case>
  LLM run:     <run folder of the LLM harness on case 1>
  rule run:    <run folder of the rule package on case 1>

Case 2
  case folder: <output folder for this case>
  LLM run:     <run folder of the LLM harness on case 2>
  rule run:    <run folder of the rule package on case 2>
```

## Reading the results, for the author

- `oracle/quick_table.md` per case is the oracle table: which policy
  wins on cost and which on quality.
- `discovery/discovery.md`, item 4: if the counts sit in the first few
  rounds, the LLM's advantage is early exploration.
- `handoff/handoff_table.md`: if the best `k` is small and its row has
  covered found near `LLM alone` at locations queried near
  `rule alone`, a fixed handoff after `k` rounds is a router that beats
  both policies on that case. If no `k` beats both, the phased design
  does not hold on that case.
