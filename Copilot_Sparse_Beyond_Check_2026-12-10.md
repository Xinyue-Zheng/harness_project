# Spacing-based closure of beyond items, in the LLM package and the vanilla rule package (instruction for the Copilot)

Applies in the workspace `outage_agentic_analysis`. It changes one
condition of the completion check and the one rule action that serves
it, in copies of the two packages. The source packages stay as they
are, so the stored runs keep their meaning.

## The change

Today a beyond item, one (activity area, direction bin) whose area
starts within 5000 m beyond the boundary F of the bin, closes when it
has 10 sampled locations with no down cell, anywhere in the item, or is
read in full. Ten samples at the rim say nothing about the far end of
the area, and a covered patch there is never found.

New condition. A beyond item closes when it is read in full, or when
every unread location of its part beyond F lies within `R_SCREEN_M`
of a read location that returned a sample. A covered sample does what
it does today: F moves to it and the locations inside the new F become
interior. Nothing else in the check changes: interior, no evidence,
edge and KPI items, F, the bins, the 5000 m entry condition, the
window expansion.

`R_SCREEN_M = 300`, a constant at the top of the new completion
module. A covered patch wider than twice this value is always hit.

## Rules

- Do not edit the source packages. Copy `outage_harness_langgraph_impact`
  to `outage_harness_langgraph_sparse` and `outage_harness_rule_based`
  to `outage_harness_rule_based_sparse`; replace the package name
  inside; remove caches, results and run folders from the copies.
  Every edit below goes into the copies.
- The completion module. If both packages use one completion module,
  copy it once to `completion_v5.py` beside it and point both copies
  at v5. If each package holds its own copy of `completion_v4.py`,
  make `completion_v5.py` in each copy with the same edit and say so
  in the report. `completion_v4.py` is not edited.
- One function decides whether a location is screened, and the check,
  the valid action list, the validator and the rendered text all call
  it. Do not write the distance test twice.
- No `uv`, no Ruff, no ty, no new dependency, no git. Install nothing.
- No point or KPI call. Tests are synthetic under `tmp_path`. The
  author runs the real cases.
- Do not put in a default or a fallback. If a value needed below is
  missing, stop and name it.

## 1. The screening test, in `completion_v5.py`

`screened(v, state) -> bool`: true when some read location with a
sample, in any area and any bin, lies within `R_SCREEN_M` of `v` by
ground distance. A read location that returned no sample screens
nothing.

A beyond item is closed when every location of its part beyond F is
read, or when every unread location of that part is screened.

The lower bound on the remaining cost, for an open beyond item, is the
count that the `sparse_r` selection of part 2 would read now.

## 2. The action `sparse_r`, in both copies

Parameters: area, bin. No count, no radius choice; radius 10 m as for
every rule query. Precondition: the item is an open beyond item.

Selection, deterministic: take the unread, unscreened locations of the
item's part beyond F, ordered by distance from the site, then grid id.
Pick the first; mark every candidate within `R_SCREEN_M` of it as
planned; continue with the next unmarked candidate. The picked set is
what the action reads, and its size is the cost, known before the
query. A picked location that returns no sample leaves its
neighbourhood unscreened; the next `sparse_r` on the same item picks
again among what is still unread and unscreened.

The existing patterns on a beyond item (beyond n, near_edge, far_edge,
sparse n, roadside, all) stay valid for the LLM. `sparse_r` is added
to the valid action list of every open beyond item, with its cost.

The rendered text for the LLM shows, per open beyond item, the count
of unread locations not yet screened and the cost of `sparse_r`,
beside the existing patterns.

## 3. The vanilla rule copy

Inside R1, a beyond item gets `sparse_r`. The setting that chose the
pattern for beyond items (A, B or C) is removed from the copy; if a
run passes it, stop with a message. R1's order, interior reads, R2,
R3, R4, the rejection handling: unchanged.

## 4. Tests, synthetic, under `tmp_path`

1. One beyond item, a strip 2000 m long and 300 m wide beyond F, no
   read yet: `sparse_r` picks a set such that every location of the
   strip is within `R_SCREEN_M` of a picked location, and the count is
   at most one per `R_SCREEN_M` of length plus one.
2. Every picked location returns a clean sample: the item is closed.
3. One picked location returns a covered sample: F moves to it, the
   item stays open, and an interior item for the locations inside the
   new F appears.
4. One picked location returns no sample: its neighbourhood is not
   screened, and the next `sparse_r` picks a location within
   `R_SCREEN_M` of it.
5. A rule run on the synthetic case of the package ends `complete`,
   every beyond item in its final State is closed by screening or by a
   full read, and no round sent a 20-location beyond read.
6. The LLM copy's validator accepts `sparse_r` on an open beyond item
   and rejects it on an interior item with a message that names the
   valid actions.

## 5. Report back

The list of files changed in each copy, as file and line; where
`screened` is called from; whether v5 exists once or twice; the value
of `R_SCREEN_M`; and anything that could not be done as written.
State it, and do not work around it.

Then the commands, ready to copy, that run one LLM case and one rule
case with the new packages, with the author's paths filled in. Do not
run them.

## The author's message

```
Apply Copilot_Sparse_Beyond_Check_2026-12-10.md.

LLM package:  outage_harness_langgraph_impact
rule package: outage_harness_rule_based
R_SCREEN_M:   300
Case for the commands: <case folder>, <LLM run folder of that case>
```
