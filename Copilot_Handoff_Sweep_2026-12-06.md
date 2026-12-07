# Handoff sweep and discovery analysis on stored runs (instruction for the Copilot)

Apply in the workspace `outage_agentic_analysis`. This is a small task
with a deadline. It adds two files to `outage_harness_impact`,
`handoff.py` and `discovery.py`, and gives the author the commands to
run on stored cases. Nothing in it makes a point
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
  Edit no other file, including the rule package. Do not edit `quick_table.py`, `curve.py`, any
  rule package or the LLM harness package.
- Reuse what exists. Starting the loop from a stored Step is in the
  harness packages (the checkpoint module: it reads a Step, copies
  rounds 1..k into a new run directory and continues the loop from the
  loop guards); the rule package may or may not have it, see part 0.
  The metrics row of a run is in `quick_table.py`. The step
  list and the charged-location rows with class, exposure, severity
  and state are the functions `curve.py` uses. Find them and call them.
  Do not write a second copy of what exists and do not write a second metrics
  program.
- `discovery.py` reads stored files only. `handoff.py` reads the LLM
  run from stored files; the rule rounds it starts are live rule runs
  and make point calls and KPI calls through the existing client and
  cache, as every rule run does. Write only under `--out`. If a folder
  named below exists, stop; do not overwrite.
- A run of another package may be in progress. Do not edit any file a
  run reads per round.
- Do not run `uv sync`. Add no dependency. Do not use git.
- `HANDOFF_VERSION` is a string at the top of `handoff.py`, bumped by
  hand at every change. Write it into every table the two files
  produce.
- If a part below cannot be done as written, stop and report. Do not
  work around it and do not put in a default.

## 0. Check first, then continue in the same session

Read the rule package the author names and fill this table in your
report. Then continue; do not wait for an answer unless a row says stop.

| Check | What to find | If not |
| --- | --- | --- |
| Start from a stored State | the function in the rule package that starts the loop from a stored Step instead of from initialization, as the harness checkpoint module does: it reads the Step, takes its State after, counters and query cache, copies rounds 1..k into a new run directory and continues from the loop guards | write that function in `handoff.py`, following the harness checkpoint module, and call the rule loop with the stored State, counters and query cache; the rule itself does not change |
| Expansion from every found coverage location | the rule's candidates come from every location that shows the outage cell, not from the site of the down cell alone | report it and continue; the handoff table will then show no gain, and the report must say why |

If the start from a stored Step refuses it because the registry version differs
between the two packages, and only that version differs, skip that one
check in `handoff.py` and say so in the report. Keep the data version
check.

## 1. `discovery.py`: where and when each policy finds what the other misses

```
python -m outage_harness_impact.discovery --out <folder> [--checkpoint 100] case=<name>:<LLM run folder>:<rule run folder> [case=... ...]
```

Each `case=` names one case with its LLM run and its rule run on that
case. Use the `curve.py` functions to get, for each run, the step list
and the charged locations with their class and the step that charged
them. A location's distance is the distance in metres from the nearest
site of a down cell of the case; a case may have several down cells.
"Covered" below means one of the two covered classes.

Write `<out>/<name>/discovery.md` per case, and print it:

1. One line per run with the down cell IDs and the outage interval, as
   stored, and one line: "The rule queries KPI after coverage closes;
   no-backup found and reportable impact are zero for a rule run that
   did not reach KPI."
2. One per-round table per run, LLM first, one row per round:

   | round | action | areas | locations this round | cumulative locations | new covered this round | cumulative covered | farthest distance m |
   | --- | --- | --- | --- | --- | --- | --- | --- |
   | 1 | coverage.query sparse | F1, F3, V1 | 180 | 180 | 11 | 11 | 9,400 |
   | 2 | coverage.query inside | S1 | 310 | 490 | 142 | 153 | 2,100 |
   | 3 | kpi.query | 4 cells | 0 | 490 | 0 | 153 | |

   `action` is the action name and pattern as the step record stores
   them. A round that charges no location has empty distance.
3. The counts:

   | set | locations | covered | covered, no backup |
   | --- | --- | --- | --- |
   | both | 600 | 239 | 14 |
   | LLM only | 540 | 55 | 9 |
   | rule only | 300 | 15 | 1 |

4. The cost-checkpoint table. Every `--checkpoint` locations from the
   checkpoint up to the larger end cost of the two runs, and one last
   row `end of run`. At checkpoint `c`, a run's value is its cumulative
   covered after the last round that finished with cumulative
   locations at most `c`. A run that ended before `c` keeps its final
   value. No interpolation.

   | checkpoint (locations) | LLM covered | rule covered | LLM − rule |
   | --- | --- | --- | --- |
   | 300 | 17 | 142 | −125 |
   | 600 | 159 | 239 | −80 |
   | 900 | 256 | 254 | 2 |
   | 1,200 | 294 | 254 | 40 |
   | end of run | 294 at 1,140 | 254 at 900 | |

5. Discovery rows, two tables: locations the LLM charged, the rule did
   not, and that are covered; then the same for the rule. Columns:
   location id, class, the round that charged it, distance m, area id.
6. Two histograms over the two tables of item 5, `round  count`, one
   for the LLM-only rows by LLM round and one for the rule-only rows
   by rule round. Attribution: a row counts under the earliest round of
   the same run that charged a covered location in the same area, so
   that a follow-up query of an area counts under the round that found
   the area. State this rule above the histogram.

Write `<out>/discovery_all.md` and print it: the two histograms of
item 6 for every case side by side, one column per case and direction,
and a last column with the row total:

| round | LLM-only, case 1 | LLM-only, case 2 | rule-only, case 1 | rule-only, case 2 | total LLM-only | total rule-only |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 11 | 0 | 0 | 0 | 11 | 0 |
| 2 | 44 | 3 | 0 | 0 | 47 | 0 |
| 3 | 0 | 0 | 12 | 18 | 0 | 30 |

The numbers in the tables above are examples of the shape only.

No test for this file; it reads stored files only.

## 2. `handoff.py`: the sweep

```
python -m outage_harness_impact.handoff --rule-package <package name> --out <folder> --llm-run <LLM run folder> [--every <locations>] [--k <list, for example 0,2,4>]
```

Which `k` to run. A handoff happens at a round boundary, but a round
that charges no location (a KPI query, an impact estimate, a rejected
decision, the finish) leaves the coverage State as the round before
it, so it is not a separate handoff point. Without `--k`, the set of
`k` is: 0, then for every checkpoint `c` at `--every` locations
(default 200) up to the LLM run's total, the first round at which the
cumulative locations charged reach `c`, and the last round `N`;
duplicates dropped. With `--k`, exactly the rounds listed. Write the
chosen `k` and the cumulative locations at each into
`handoff_table.md`.

For each `k`:

1. Start the rule package from the LLM run's Step `k`, with the
   stored State after round `k` as the State to continue from,
   unchanged, with the function of part 0. For `k = 0`, start the rule package from initialization
   on the same case, limits and configuration as the LLM run, read
   from its run record. The run folder is `<out>/k_<kk>/` with two
   digits.
2. The limits are those of the LLM run record. The counters at Step
   `k` carry over, so the locations the LLM spent count against the
   budget of the combined run.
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

`seconds` of a combined run is the LLM seconds up to Step `k` plus the
rule seconds after it, as the harness checkpoint module records them.

## 3. Tests, synthetic

One test file, two tests, on the synthetic fixture and scripted run
that the existing harness tests use. Make no point call and no KPI
call. Write only under `tmp_path`.

1. `k = 0` gives the same charged locations and the same end reason as
   a fresh run of the rule package on the fixture.
2. `k = N` on a scripted run that ends `complete` adds no charged
   location, and `rule_rounds` is 0 or 1 (the completion check alone).

Gate: `uv run ruff format`, `uv run ruff check --fix`, `uv run ty check`.
If uv, Ruff or ty is not in the environment, skip the gate, install
nothing, and run the tests the way the existing tests run.

## 4. Do not run a real case

The author runs the real cases with the commands of part 5. Run only
the tests.

## 5. The commands per case, for the author

For each case the author lists, write the two per-case command lines
filled in, and the one discovery command for all cases. None depends
on another.

```
python -m outage_harness_impact.quick_table --out <case folder>/oracle llm=<LLM run> rule=<rule run>
python -m outage_harness_impact.handoff     --rule-package <package> --out <case folder>/handoff --llm-run <LLM run>
```

and one command for all cases together:

```
python -m outage_harness_impact.discovery --out <results folder>/discovery case=<name 1>:<LLM run 1>:<rule run 1> case=<name 2>:<LLM run 2>:<rule run 2> ...
```

Use the Python of the project environment, as the earlier runs did.
The handoff command makes one rule run per chosen `k`, about one per
200 locations of the LLM run plus two. `--every` or `--k` changes that;
a second pass with `--k` on the rounds around the best `k` refines it.

## 6. Report back

- The filled table of part 0.
- The two new files and the test file, as paths; the functions of the
  harness, the rule package, `curve.py` and `quick_table.py` that they
  call; the value of `HANDOFF_VERSION`.
- The test results.
- The two command lines of each case and the one discovery command,
  with the author's folders filled in.
- Anything that could not be done as written. State it, and do not
  work around it.

## The author's message

```
Read Copilot_Handoff_Sweep_2026-12-06.md in full, then apply it. Fill
the check table of part 0 and continue in the same session. Write
discovery.py, handoff.py and the test file in outage_harness_impact,
run the tests, and report as part 6 asks. Do not run a real case; give
me the command lines of part 5.

Rule package: <the vanilla rule package, for example outage_harness_rule_based_impact>
Results folder: <folder for the discovery output of all cases>

Case 1
  name:        <short case name>
  case folder: <output folder for this case>
  LLM run:     <run folder of the LLM harness on case 1>
  rule run:    <run folder of the rule package on case 1>

Case 2
  name:        <short case name>
  case folder: <output folder for this case>
  LLM run:     <run folder of the LLM harness on case 2>
  rule run:    <run folder of the rule package on case 2>
```

## Reading the results, for the author

- `oracle/quick_table.md` per case is the oracle table: which policy
  wins on cost and which on quality.
- `discovery/<case>/discovery.md`, item 4: the cost at which the LLM's
  curve crosses the rule's, per case. `discovery_all.md`: if the
  LLM-only counts sit in the first few rounds, the LLM's advantage is
  early exploration.
- `handoff/handoff_table.md`: if the best `k` is small and its row has
  covered found near `LLM alone` at locations queried near
  `rule alone`, a fixed handoff after `k` rounds is a router that beats
  both policies on that case. If no `k` beats both, the phased design
  does not hold on that case.
