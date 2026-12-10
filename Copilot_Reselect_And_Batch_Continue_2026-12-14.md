# Fix the screening table, select again, and keep the batch moving (instruction for the Copilot)

Applies in the workspace `outage_agentic_analysis`, packages
`outage_screening` and `outage_harness_evolution`. One instruction
that replaces `Copilot_Screening_Fixes_And_Reselect_2026-12-14.md`
and `Copilot_Cell_Centres_Message_2026-12-14.md`, which need not be
read. `Copilot_Overnight_Reference_Run_2026-12-13.md` stays the
specification of the batch driver except where this file changes it.

Parts 1 to 3 read `kpi_cache`, `screening.csv`, the site table, the
cell table and the source metadata CSV. They make no KPI, point or
OSM query. Part 4 changes the driver. Do the parts in order, then
report and stop.

## Part 1: coordinates and centres

1.1 The cell table carries each cell's own latitude and longitude
from its source row in the metadata CSV, not the site's. If the cell
table on disk lacks them, rebuild it from the source CSV once and
say so.

1.2 Centres of a ticket: take the coordinates of its `down_cells`
(part 2 recomputes `down_cells` first; run 1.2 after part 2). Group
them with single linkage at `CENTRE_GROUP_M = 200`. Each group's
centroid is a centre. Write `n_centres` and `centres` ("lat,lon;
lat,lon") to `screening.csv`. One centre is the ordinary case;
several centres are one case with several centres, never rejected
and never a separate stratum.

1.3 Keep `site_spread_m` (largest distance between the site's cell
coordinates) as a reported column only. No rule reads it.

1.4 Nearby-site search uses the union of the radii around every
centre; a nearby cell's distance is to the nearest centre. Recompute
the nearby set for tickets whose centres changed; the KPI rows for
new nearby cells are not in the cache, so those cells get the nearby
columns from the cache where present and are counted as
`nearby_cells_uncached` otherwise. Do not query them.

## Part 2: the down rule

2.1 `RRC_MIN_REFERENCE = 5`. The local reference of a cell-hour is
the mean RRC of the same hour of the day on the day before and the
day after the corrected window, from the cache.

2.2 Nearby cells. A nearby cell is down in an hour when RRC is 0 or
missing AND its local reference is above `RRC_MIN_REFERENCE`. A
nearby cell is down when it is down in every hour of the corrected
window. A nearby site is down when at least half of its cells are
down. Recompute `nearby_down_cells` and `nearby_down_sites`; keep
the old values as `nearby_down_cells_v1`, `nearby_down_sites_v1`.

2.3 The ticket site's cells. A cell with RRC 0 or missing in the
window whose reference hours are also at or below
`RRC_MIN_REFERENCE` is "no traffic", not down. Recompute `outcome`,
`corrected_start`, `corrected_end` and `down_cells`; keep
`outcome_v1`, `corrected_start_v1`, `corrected_end_v1`. Write
`site_cells.csv` (ticket, cell, technology, down_hours, first_down,
last_down, down_hour_list, gap_hours, no_traffic).

2.4 `site unknown`: report the count and, for five examples, the
ticket's site id next to the closest id in the site table by string
distance. Report only; do not change the join.

## Part 3: selection

`--select --per-class 4 --seed 1`, without `--lock`. Eligible:
outcome `full` or `partial`. Class, first match: cluster if
`nearby_down_sites > 0`; congested if `overloaded_cells > 0`;
absorbed if `uptake_cells > 0`; hole otherwise. Environment: urban,
else rural (suburban is rural). Strata: class by environment,
cluster as one stratum. Order within a stratum: full before partial,
`gap_hours` ascending, corrected window length ascending, seeded
random. Outputs as before in `selection/`: `cases.csv` (with
`n_centres` and `centres`), `rejected.csv`, `class_counts.md`,
`selection.json`, `batch_order.csv`.

## Part 4: the batch keeps moving

4.1 A case that fails at any step is ledgered and the driver starts
the next case at once (as implemented; confirm it, and confirm that
the OSM retry waits of one case do not block the start of the next
case's steps that need no OSM, which is none, so the waits are
bounded: cap the total OSM wait per case at `OSM_MAX_WAIT_S = 900`;
beyond it the tile is ledgered and the case moves on).

4.2 Empty strata never block. `batch_order.csv` is built from the
strata that have cases; an empty stratum is skipped in every round.
The driver does not wait for a stratum to get a case.

4.3 Late arrivals are appended. The driver re-reads `cases.csv`
between cases. A case that was not in the file when the run started
is appended to the order at the end of the current round in its
class position. A case removed from the file is not started if it
has not started; one already started finishes. Record every change
in `batch_order.csv` with a timestamp.

4.4 The window of a case is centred on the centroid of its centres,
half-size 15 km plus the largest distance from that centroid to a
centre, one grid; a location's ring is by its distance to the
nearest centre; the edge rule applies per centre and bin;
`window.json` records the centres. Remove the "site ambiguous" skip
and any coordinate check on the site row.

## Tests, synthetic, under tmp_path

1. Two down cells 100 m apart give one centre; two 3 km apart give
   two centres and one case with `n_centres = 2`.
2. A nearby cell with RRC 0 in the window and reference 0 is not
   down; with reference 20 and RRC 0 in every window hour it is
   down; with RRC 0 in half the hours it is not down.
3. A site with 4 cells of which 1 is down is not a down site; with
   2 of 4 it is.
4. A ticket cell with RRC 0 in window and reference is `no_traffic`
   and not in `down_cells`.
5. A stratum with no cases is absent from `batch_order.csv` and the
   driver runs the others.
6. A case appended to `cases.csv` while the driver runs is picked
   up before the next round.
7. A case whose OSM waits exceed `OSM_MAX_WAIT_S` is ledgered and the
   next case starts within one tile wait.
8. The window of a two-centre case contains the 15 km disc of each
   centre.

## Report back, then stop

`class_counts.md` before and after; tickets whose outcome changed
under 2.3; the distribution of `n_centres` and the largest
inter-centre distance where it is above 1; the site-unknown
examples; the new class of the four cases of the stopped run; the
grouped Overpass error texts of `osm_failures.csv` with counts; and
`batch_order.csv`. The author then starts the batch with the
overnight command.

## The author's message

```
Apply Copilot_Reselect_And_Batch_Continue_2026-12-14.md.

screening out:   <path>
source metadata: <path to the original metadata CSV>
sites csv:       <path>
cells csv:       <path>
results root:    <path of the stopped run>
```
