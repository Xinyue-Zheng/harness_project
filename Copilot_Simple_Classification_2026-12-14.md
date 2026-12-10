# One down definition, four classes (instruction for the Copilot)

Applies in the workspace `outage_agentic_analysis`, package
`outage_screening`. Everything here reads `screening.csv`,
`nearby.csv`, `kpi_cache` and the cell table. No query.

The screening run may be in progress. Do not stop it, do not restart
it, and do not write to `screening.csv`, `nearby.csv`, `kpi_cache`
or `failures.csv`. Everything this instruction produces goes into
`<screening out>/selection/`. Tickets not yet screened are absent
from the outputs; running the command again later picks them up.

## The down definition, the same for every cell

A cell is down for the corrected duration when:

- inside the corrected duration its RRC is missing or 0 in every
  hour, and
- before the corrected duration, inside the queried window, RRC
  exists and is above 0 in at least one hour, and
- after the corrected duration, inside the queried window, RRC
  exists and is above 0 in at least one hour.

The corrected duration of a ticket is what the screening already
computed: the union of the hours in which the ticket site's cells
have RRC missing or 0, extended once at the edge. It is not
recomputed.

This one definition applies to the ticket site's cells and to every
nearby cell. There is no other down rule. Compute it from the cached
KPI rows and write the result to `selection/classified.csv` (ticket,
down_cells, down_sites, congested, class, environment, centres,
corrected_start, corrected_end); do not add columns to
`screening.csv`.

## Sites

A site is a distinct location: group cells by their own
coordinates from the cell table, cells within 200 m of each other
(single linkage) form one site; each group's centroid is its
centre. The ticket's own site is one site whatever its spread. A site is down when at least one of its cells
is down.

`down_sites` of a ticket: the number of distinct nearby locations
with a down cell, not counting the ticket's own site.

## Congestion

`congested`: at least one nearby cell within `CONGEST_RADIUS_M`
(from the author's message) of a centre has PRB above
`PRB_OVERLOAD` in at least one hour of the corrected duration.

## Four classes, first match in this order

| class | rule |
| --- | --- |
| 1 congested | congested |
| 2 many sites down | down_sites >= 10 |
| 3 few sites down | 1 <= down_sites < 10 |
| 4 single site | down_sites = 0 |

Eligible: tickets with at least one down cell at the ticket site.
Everything else is `not down` and rejected.

## Selection

`--classify` writes `selection/classified.csv` and
`class_counts.md`. `--select --per-class <n> --seed 1` reads
`classified.csv`. Within a class, order by
corrected duration ascending, then seeded random, alternating urban
and rural when both exist. Outputs in `selection/`: `cases.csv`
(ticket, class, environment, down_cells, centres, corrected_start,
corrected_end, rank), `rejected.csv`, `class_counts.md`,
`batch_order.csv` in rounds over the four classes.

## Report

`class_counts.md`; the number of eligible tickets; the distribution
of `down_sites`; and the number of tickets that are congested.

## The author's message

```
Apply Copilot_Simple_Classification_2026-12-14.md.

screening out:    <path>
PRB_OVERLOAD:     <value>
CONGEST_RADIUS_M: <value>
per class:        <n>
```
