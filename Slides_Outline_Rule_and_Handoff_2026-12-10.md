# Slide outline: the vanilla rule and the handoff test

For the meeting after the oracle and fixed-round handoff runs. Eight
slides. Slides 2 to 4 explain the vanilla rule, because the rule is
now one of the two policies the router chooses between, not only a
baseline. Every number on a slide comes from a stored run or from the
handoff table; where the outline says "read from the run", take it from
`run.json` or from the `decision.json` of the rounds, do not retype it
from memory.

## Slide 1. The question

One sentence: the LLM finds places the rule does not, and the rule
finishes cheaper; can one run use both and beat each alone?

One picture: the loop with the policy seat.

```
 observation -> State -> completion check -> open items, valid actions
                                                   |
                                    +--------------+--------------+
                                    |  policy seat: rule or LLM   |
                                    +--------------+--------------+
                                                   |
                           validator -> execute -> State -> step record
```

Say: both policies sit in the same seat, go through the same
validator, the same limits and the same completion check. Only the
choice of the next action differs. That is what makes a handoff
possible: the State after any round is a valid start for either.

## Slide 2. What the rule sees: the completion check

The rule does not look at the map. It looks at the open items that
the check produces, one per (activity area, direction bin). Twelve
bins of 30 degrees per down site; the boundary F of a bin is the
farthest covered location in it.

```
   one direction bin of one site (30 degrees)

   site o-----x-----x-----x-----F- - - s - - s - - s - - - - - -> distance
              covered locations |      sampled, none covered
        INSIDE the boundary     |     BEYOND the boundary
        every activity location |     an area that starts within 5000 m
        must be read            |     needs 10 sampled locations with no
                                |     down cell, or a full read
```

| open item | open while |
|---|---|
| interior | an activity location inside F is unread |
| beyond | an area starts within 5000 m beyond F and has fewer than 10 clean samples and is not read in full |
| no evidence | the bin has no probe sample and its nearest area within 2000 m is unread |
| edge | F lies at the edge of the window |
| KPI | a down sector or a backup cell seen so far has no KPI baseline |

Say: the check decides which areas must be read and when the run may
stop. The policy decides only the order, the pattern and the count.
This is the same for the rule and for the LLM.

## Slide 3. The vanilla rule: four rules, first one that holds

```
          +-----------------------------------------------+
          | R1  an open coverage item exists?             |--yes--> query the nearest
          |     (interior, beyond, no evidence)           |         open item
          +-----------------------+-----------------------+
                                  | no
          +-----------------------v-----------------------+
          | R2  a bin is open at the edge?                |--yes--> expand that bin
          +-----------------------+-----------------------+         by 2000 m
                                  | no
          +-----------------------v-----------------------+
          | R3  a required cell has no KPI baseline?      |--yes--> one KPI query per
          +-----------------------+-----------------------+         technology, weeks
                                  | no                               1 to 8 before
          +-----------------------v-----------------------+
          | R4  finish                                    |
          +-----------------------------------------------+
```

Inside R1, nearest first: the open item whose area is closest to the
down site, ties by area id. The kind of the item fixes the pattern
and the count:

| item | pattern | count |
|---|---|---|
| interior | every unread location inside F | all |
| beyond | the locations nearest the boundary | 20, fixed |
| no evidence | the nearest area of the bin | as the valid action list gives it |

Radius 10 m always. Several items of the same round may go into one
action.

Read from the run and put on the slide: the pattern setting for items
beyond the boundary (A, B or C in `run.json`), and the rule order as
the `decision.json` records it (`rule N` per round). If KPI comes
before an edge expansion in the code, draw the boxes in that order.

Say: the rule is deterministic, reads no budget, no sample rate and no
cost, and never changes a count. It queries only areas that the check
names. These are design choices, not omissions: every adaptive
behaviour it lacks is a behaviour the LLM, or a later rule, can add,
and the comparison measures that behaviour alone.

## Slide 4. One rule run, round by round

Take the rule run of the city case and draw its rounds as one row
each, from the step records:

| round | rule | action | locations this round | cumulative | covered this round | cumulative covered |
|---|---|---|---|---|---|---|
| 1 | R1 | interior, area nearest the site | | | | |
| 2 | R1 | interior, next area | | | | |
| ... | | | | | | |
| n-2 | R2 | expand bin 7 by 2000 m | 0 | | 0 | |
| n-1 | R3 | KPI, LTE, weeks 1 to 8 | 0 | | 0 | |
| n | R4 | finish | 0 | | 0 | |

Beside it, the rule's issue map of that run.

Say what the rows show: the rule walks outward from the site, closes
each bin where ten clean samples say coverage stops, and queries KPI
once at the end. What it cannot do: reach an area the check never
names. A covered island beyond ten clean samples stays unseen, and the
run ends "complete".

Known weakness to state before the mentor does: the fixed count 20
assumes about half the locations return a sample. Where one in five
does, the rule asks the same item again and again.

## Slide 5. What the LLM does differently

Same seat, same check, same validator. Differences the records show:
it may query an area no open item names, choose any pattern (sparse,
far edge, roadside), choose 4 m or 10 m, and choose when to fetch
KPI.

From the discovery output, per case: the count table (areas found by
both, by the LLM only, by the rule only) and the histogram of the
LLM's discoveries by round, first-seed attribution. Point at the early
rounds: the LLM's sparse far probes in rounds 1 to 3 are where the
islands come from.

Say: this is a step-level mechanism, not a case-level one. The case
feature "rural, several down cells" is a proxy for "more islands to
find"; the router should see the step.

## Slide 6. The handoff

```
  LLM rounds 1 .. k            rule rounds k+1 .. end
  o---o---o---o---o---|---o---o---o---o---o---o---o
                      ^
              State after round k:
              counts, query cache, open items
```

Definition in one sentence: the LLM runs rounds 1 to k, the rule
continues from the stored State and finishes.

Two ways to pick k, both on the slide:

- oracle k: the smallest k such that every area the LLM found and the
  rule did not has already been hit by the LLM in rounds 1..k; chosen
  after reading the LLM run, so it is the upper bound of one switch;
- fixed k: 5, 10, 15, ... up to the round count; fixed before any run
  is read; shows what a switch gives without that knowledge and how
  much the result moves with k.

Say: the rule rounds after the switch are live runs, not stitched
records. The LLM's reads are kept; only the policy changes.

## Slide 7. Results, one table per case

Rows: rule alone, LLM alone, oracle handoff (k = ...), handoff at
k = 5, 10, 15, .... Columns from `handoff_table.md`: LLM rounds, rule
rounds, locations queried, covered found, seconds, and the two
reference columns: queried points with coverage from the outage cells
as a share of the reference's, and coverage-hole points detected as a
share of the reference's.

Under each table one line in words:

- city case: the handoff found more covered locations than either
  alone, in less time than the LLM alone;
- rural case: the handoff found the same covered locations as the LLM
  alone with fewer locations queried and less time.

Fill the numbers from the table; do not round them differently from
the table. Beside each table, two issue maps: rule alone and the
oracle handoff.

Say: in both cases the handoff is not below the better of the two
in what it finds, and below the LLM in cost. That is the router's
objective: equal or better recall at lower cost. The fixed-k rows show
whether this depends on knowing k.

## Slide 8. What this is and what it is not

- Two cases, deterministic runs: a proof of concept, not an evaluation.
- The oracle k uses the LLM run it is measured on; the fixed rows do
  not, and they are the ones a reviewer should look at.
- The switch is one-directional and happens once. The router will
  decide per round, in both directions.
- Next: a switch condition the program can evaluate online, from the
  State alone, and a check of it on the stored rounds: no area
  without evidence, patience after the last discovery, agreement
  between the two policies. Then the per-round labels for the router.

## Things to keep off the slides

- Technology names as contributions (LangGraph, checkpoint, graph).
- The greedy rule and the active-search baseline; they are not part of
  the design presented here.
- Any claim that the rule or the LLM is "complete" in a case; say what
  the reference shows instead.
