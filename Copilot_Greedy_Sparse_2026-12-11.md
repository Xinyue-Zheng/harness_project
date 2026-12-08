# Greedy rule against the spacing check (instruction for the Copilot)

Applies in the workspace `outage_agentic_analysis`, after
`Copilot_Sparse_Beyond_Check_2026-12-10.md` and
`Copilot_Rim_Item_Message_2026-12-10.md` have been applied. It makes
a copy of the greedy rule package that runs against `completion_v5.py`
and scores its candidates by the progress that check measures. The
source greedy package and the v4 check are not edited.

## Why

The greedy rule takes, each round, the action with the largest
expected progress toward completion per location read. Progress is
defined by the completion check. The check changed: a beyond item
closes by spacing, and a covered location opens a rim item. So the
gain must change with it. Everything else in the greedy package is
reused.

## Rules

- Copy `outage_harness_greedy` to `outage_harness_greedy_sparse`;
  replace the package name inside; remove caches, results and run
  folders. Every edit goes into the copy.
- The copy uses `completion_v5.py`, the same module the rule copy
  `outage_harness_rule_based_sparse` uses, imported from where it is.
  Do not make a third copy of the check.
- Reuse the copy's own estimate of the sample rate, its reading of the
  limits, its two settings `expected_cost` and `budget_aware`, and its
  record of predicted values per chosen candidate. Change only what
  parts 1 to 3 name.
- No `uv`, no Ruff, no ty, no new dependency, no git. Install nothing.
- No point or KPI call. Tests are synthetic under `tmp_path`.
- No default and no fallback. If a value needed below is missing,
  stop and name it.

## 1. Progress

A location is settled when it is read, or when it lies beyond F, is
not a grid neighbour of a covered location, and is within
`R_SCREEN_M` of a read location that returned a sample. This is the
condition `completion_v5.py` applies; call its function, do not
restate it. The gain of an action is the expected number of locations
it settles. The cost is the locations it reads. The score is gain
over cost.

## 2. The candidates and their gain

For every open coverage item, these candidates and no others:

| item | candidate | gain |
|---|---|---|
| interior | read all inside F, n locations | n |
| rim | read the unread neighbours, n locations | n |
| beyond | `sparse_r`, m picks over the U unsettled locations of the part beyond F | m + p_samp × (U − m) |
| beyond | `all`, the U locations | U |

- m and the pick set come from the `sparse_r` selection of the rule
  copy; call it, do not reselect.
- p_samp is the copy's existing sample-rate estimate,
  (1 + sampled) / (2 + read) by kind, with its existing scope rule.
- The count-based patterns (beyond n, near_edge, far_edge, sparse n,
  roadside) are not candidates of the greedy rule. Remove them from
  its candidate list; they stay valid for the LLM.

With `expected_cost`, take the candidate with the highest score; ties
by distance from the site, then area id. The old rule "ask for the
smallest valid count and ask again" is gone with the cap on the gain;
one `sparse_r` reads its whole pick set in one round.

## 3. The budget-aware setting

The lower bound on the remaining cost is: unread interior locations,
plus unread rim neighbours, plus the sum of m over open beyond items.
It comes from `completion_v5.py`; call it.

While the lower bound is within the locations left, select as in
part 2 among the candidates that keep the other open items
affordable. When it is not, select the candidate with the highest
expected covered locations per location read, with the copy's
existing p_cov estimate. For a rim read, p_cov of a neighbour of a
covered location is estimated from the rim reads of this run so far:
(1 + covered among rim reads) / (2 + rim reads). Say in the report
where this estimate lives.

## 4. Tests, synthetic, under `tmp_path`

1. One beyond item, U = 120, m = 5, p_samp = 0.5: the `sparse_r`
   score is 12.5 and the `all` score is 1.
2. The same state with one interior item of 40 and one rim item of 3:
   `sparse_r` is chosen; after it returns all clean, the rim item is
   chosen before the interior item only when their scores tie by
   distance, and the report says which rule broke the tie.
3. A pick returns no sample: the next round's `sparse_r` on the same
   item has m = 1 and gain 1 + p_samp × (the unsettled neighbours).
4. `budget_aware` with 5 locations left and a lower bound of 60:
   the chosen candidate is the one with the highest p_cov per
   location, and it is a rim read when a rim item exists.
5. The synthetic rule run of the package ends `complete` under
   `expected_cost` and under `budget_aware`, and no round reads a
   count-based pattern.

## 5. Report back

The files and lines changed in the copy; which functions of
`completion_v5.py` and of the rule copy it calls; where p_samp and the
rim p_cov are computed; anything that could not be done as written.
State it, and do not work around it.

Then four commands, ready to copy and not run: the greedy copy on the
case below with `expected_cost` and with `budget_aware`, each at the
full location limit of the case's rule run and at half of it, read
from that run's `run.json`.

## The author's message

```
Apply Copilot_Greedy_Sparse_2026-12-11.md.

greedy package: outage_harness_greedy
rule copy:      outage_harness_rule_based_sparse
Case for the commands: <case folder>, <rule run folder of that case>
```
