# Reply to the Copilot: the rim item in completion v5

The author sends this block in the same Copilot chat after
`Copilot_Sparse_Beyond_Check_2026-12-10.md` has been applied and one
rule run has been compared with a v4 run. It adds one item kind to the
v5 check in the two copies.

```
Add one item kind to completion_v5.py, in both copies if v5 exists
twice. Change nothing else in the check.

Rim item. For every covered location, inside or beyond F, every grid
neighbour (the eight cells around it on the 100 m grid) that is an
activity location must be read. While one is unread, the item
(area, bin) of that covered location has an open rim item, and the
check is not complete. A neighbour that is screened by a clean sample
still counts as unread here: a clean sample never settles the
neighbour of a covered location.

Action. "rim" on an open rim item reads the unread neighbours of its
covered locations; cost known before the query. Add it to the valid
action list of that item. The rule copy's R1 sends rim before interior
and before sparse_r, nearest site first. The LLM copy shows the rim
items in the rendered text with their cost.

Lower bound. The unread neighbours count in the lower bound on the
remaining cost.

Tests, synthetic, under tmp_path:
1. One covered location with three unread activity neighbours: a rim
   item is open with cost 3; after the three are read and are clean,
   it is closed.
2. The three are read and one is covered: a new rim item for that one
   is open, and F has moved to it if it is farther.
3. The synthetic rule run of the package ends complete with no open
   rim item, and every covered location in its final State has all its
   activity neighbours read.

Report the files and lines changed, then give me one command, ready
to copy, that runs the rule copy on the case below. Do not run it.

Case: <case folder>
```

To change the spacing, edit `R_SCREEN_M` at the top of
`completion_v5.py` in the copies and run again; no other file holds
it.
