# Everything left before the overnight reference run (instruction for the Copilot)

Applies in the workspace `outage_agentic_analysis`. One instruction
for the whole remaining chain: fix the screening output, select the
cases, and run the reference batch. It is self-contained except for two files that must be in the
workspace: `Copilot_Reference_Full_Scan_2026-11-10.md` (grid, rings,
area rules, point record, classes, and the constants `TILE_KM`,
`SCAN_RADIUS_M`, `POINT_RETRIES`) and
`Copilot_Ticket_Screening_2026-12-13.md` (the screening package, its
cache layout and `EXTEND_DAYS`). It supersedes, where they differ,
`Copilot_Screening_Down_Cells_Message_2026-12-13.md`,
`Copilot_Case_Selection_2026-12-13.md`,
`Copilot_Reference_Batch_Robust_2026-12-13.md` and
`Copilot_Reference_Edge_Extension_Message_2026-12-13.md`, which need
not be read. Do the parts in order. Stop at the
end of part 4 and report; the author starts part 5.

## Rules

- No `uv`, no Ruff, no ty, no new dependency, no git. Install nothing.
- Reuse: the KPI function the harness executor calls, the point
  function `point_coverage.fetch_area_points`, the Overpass call the
  harness makes at initialization, `outage_harness_evolution/reference.py`.
  Add to these; write no second client and no second scan.
- A failure of one ticket, one case, one tile or one point never stops
  a run. It goes to a ledger with its error text and the run continues.
  A re-run does only what is missing.
- Nothing is written outside the folders named in the author's message.
- No default and no fallback. A missing value stops the step and names
  the value.
- Tests are synthetic under `tmp_path` with fake query functions.

## Part 1: the screening output

1.1 Check `<screening out>/kpi_cache/`. It must hold one JSON per
(cell, window) for every query the screening made. Report the count.
If the folder is missing or partial, add the cache to
`outage_screening` as specified in the screening instruction (file
per key, written to a temporary name then renamed, skipped if
present) and report which tickets have no cached rows. Do not
re-query them.

1.2 `--rebuild-cells`: from the cache only, write
`<screening out>/site_cells.csv` (ticket, cell, technology,
down_hours, first_down, last_down, down_hour_list, gap_hours) and
add `down_cells` to `screening.csv`: the ids of the ticket site's
cells with at least one down hour inside the corrected window, in
the order of the cell table, empty for not down, gap and site
unknown. Every other column unchanged. Report the number of tickets
with a non-empty `down_cells` and the number with a missing cache
entry.

## Part 2: selection

2.1 `--select --per-class 4 --seed 1 --lock` on `screening.csv`.

Eligible: outcome `full` or `partial`. Class, first rule that
matches: cluster if nearby_down_sites > 0; congested if
overloaded_cells > 0; absorbed if uptake_cells > 0; hole otherwise.
Environment: urban, else rural. Strata: class by environment, with
cluster as one stratum. Within a stratum: full before partial,
gap_hours ascending, corrected window length ascending, then a
random key from the seed. First four per stratum.

Lock: a case already in `<screening out>/selection/cases.csv` keeps
its stratum and rank; the command only fills short strata.

2.2 Batch order, written to `selection/batch_order.csv`: rounds over
the four classes in the order hole, absorbed, congested, cluster;
within a class the environments alternate, urban first; a stratum
with no case is skipped in that round. Round one is therefore hole
urban, absorbed urban, congested urban, cluster; round two hole
rural, absorbed rural, congested rural, cluster; and so on until
every selected case has a position.

2.3 Outputs in `<screening out>/selection/`: `cases.csv` (ticket,
site, class, environment, outcome, down_cells, corrected_start,
corrected_end, rank, locked, batch_position), `rejected.csv` with
reasons, `class_counts.md`, `selection.json` with the rules, seed
and row count.

## Part 3: the reference batch driver

Command:

```
python -m outage_harness_evolution.reference --cases <screening out>/selection/cases.csv
    --out <results root> --rings 1 --kpi-cache <screening out>/kpi_cache
    [--count-only] [--retry-failed] [--osm-extract <pbf>]
```

3.1 Case definition. For each row of `cases.csv` the case is: the
site from the site table, the down cells from `down_cells`, the
window `corrected_start` to `corrected_end`. Not the ticket's cell
list and not the ticket's window. If `down_cells` is empty the case
is skipped with a ledger line.

3.2 Order: `batch_position` from `cases.csv`.

3.3 Per case, the existing steps in order, each skipped if its
outputs exist: window and grid (30 km square, 100 m grid, ring 1
boundary at 15 km); OSM; areas; point read of ring 1; KPI; classes.
A failed step writes (ticket, step, error, time) to
`<results root>/batch_failures.csv` and the driver goes to the next
case. `--retry-failed` runs only those, from the failed step, and
removes the line on success.

3.4 `--count-only`: steps 1 to 3 for every case, a throughput sample
of 200 point calls on the first case, and one `<results root>/plan.md`
with ring 1 locations per case, the measured rate, and projected
hours per case and for the batch.

3.5 `<results root>/reference_status.csv`, rewritten after every
step: ticket, class, environment, batch_position, osm_tiles_ok,
osm_tiles_failed, osm_incomplete, areas, ring1_locations,
ring1_read, ring1_errors, kpi_cells, kpi_from_cache, kpi_queried,
kpi_failed, classes_written, scorable.

## Part 4: the three queries

4.1 OSM. Window: the ring 1 window, four tiles of `TILE_KM`. Tile
cache at `<results root>/osm_tiles/<bbox rounded to 0.01 deg>.json`,
shared by every case. Per tile: three attempts with waits 30, 90,
300 seconds, each attempt on the next entry of `OVERPASS_ENDPOINTS`
(a list at the top of the module with at least two public servers),
query with `[timeout:180]`. After three failures split the tile into
four quarters and apply the same rule to each. A quarter that still
fails goes to `<results root>/osm_failures.csv` (case, bbox,
attempts, error); the case continues with `osm_incomplete: true`
and is scorable only if every failed quarter is outside ring 1.
With `--osm-extract` and an importable `pyrosm` or `osmium`, build
the same object set from the extract and make no Overpass request;
if neither is importable, say so at startup and use Overpass.

4.2 Point read. Every ring 1 activity location, nearest the site
first, `SCAN_RADIUS_M`, through the existing pool and cache.
Failures after `POINT_RETRIES` go to `<case>/point_failures.csv`
(key, attempts, error); the ring file is written when every key has
a record, with `error` for the failed ones; `--retry-failed`
re-reads them. Workers from the author's message; halve them when
the error rate over the last 200 calls is above 20 percent, restore
when below 2 percent over 400, and log both in `calls.json`.

4.3 KPI. For every cell named in any sample of ring 1, read RRC and
PRB over the corrected window plus `EXTEND_DAYS` on each side,
through the harness KPI function, with the screening cache as the
store: a (cell, window) present there is not queried; a new result
is written there. The eight-week history is not read. Report, per
case, how many cells came from the cache and how many were queried.

4.4 Classes as defined in the full-scan instruction, written to
`reference.json` and `grid_map.json`; `scorable` becomes yes.

## Part 4.5: extension beyond ring 1 where coverage touches the edge

After the classes of ring 1 are written for a case:

1. Ring 1 is stored first. `ring_1.json`, `reference.json` and
   `grid_map.json` are written and the status row says scorable
   before this rule runs. Nothing of ring 1 is rewritten by the
   extension.
2. `EDGE_BAND_M = 1000`, a constant at the top of the module. A
   covered location (class `covered_backup` or `covered_no_backup`)
   whose distance from the site is at least the ring 1 boundary
   minus `EDGE_BAND_M` touches the edge. Group touching locations by
   the harness's 30 degree direction bins. No touching location: the
   case is complete at ring 1.
3. Per touching bin, not the whole ring: extend the window to the
   ring 2 boundary, fetch the OSM tiles the enlarged window needs
   through the same tile cache (the inner four are reused), build the
   areas, read every ring 2 activity location inside a touching bin,
   nearest the site first, with the same pool, cache and ledger.
   Write `ring_2.json` with the bins read listed and
   `ring_2_partial: true`; the status row gains `ring2_bins`,
   `ring2_locations`, `ring2_read`, `ring2_errors`. KPI and classes
   run for the new cells and locations only; `reference.json` gains
   the ring 2 locations; ring 1 entries are unchanged.
4. Repeat once from ring 2 to ring 3 under the same rule, per bin,
   then stop.
5. Scoring: a run's locations in an extended bin are scored;
   locations in bins not extended are outside the reference and enter
   no share. The reference line above the results table states the
   bins extended.

Tests for this part: a case with one covered location at 14.5 km in
bin 3 and none elsewhere extends bin 3 only, reads no ring 2 location
outside bin 3 and leaves `ring_1.json` byte-identical; a case with no
covered location beyond 14 km writes no `ring_2.json`; the extension
reuses the four inner tiles.

## Tests, synthetic, under tmp_path

1. `--rebuild-cells` on a fake cache with one full and one partial
   ticket gives the right `down_cells`; a missing entry is named and
   the row is otherwise unchanged.
2. `--select --lock` keeps an earlier case in rank when a better row
   appears, and fills only the short stratum.
3. `batch_order.csv` for two cases in each of hole urban, hole rural
   and cluster is: hole urban, cluster, hole rural, cluster, hole
   urban, hole rural.
4. Two cases with overlapping windows fetch a shared tile once.
5. A tile fails three times, its quarters succeed: the merged map
   equals a direct success.
6. A quarter never succeeds outside ring 1: scorable with
   `osm_incomplete`; inside ring 1: not scorable until
   `--retry-failed` with a succeeding function.
7. One point key raises: ledger line, ring file with `error`,
   `--retry-failed` repairs it.
8. A case whose OSM fails entirely: the batch continues, the failure
   is ledgered, the status row says not scorable.
9. KPI for a cell in the cache makes no query; for a cell not in the
   cache makes one and writes it to the cache.
10. A second run with the same `--out` makes no Overpass, point or
    KPI call.

## Report back, then stop

Part 1: cache count, tickets with `down_cells`, tickets with missing
cache. Part 2: `class_counts.md` in full, short or empty strata,
`batch_order.csv`. Part 3 and 4: files changed as file and line, the
endpoint list, whether an extract reader is importable, test
results, and `plan.md` from `--count-only` on the first round of the
batch order. The author then runs:

```
python -m outage_harness_evolution.reference --cases <screening out>/selection/cases.csv
    --out <results root> --rings 1 --kpi-cache <screening out>/kpi_cache
```

and in the morning reads `reference_status.csv` and runs the same
command with `--retry-failed`.

## The author's message

```
Apply Copilot_Overnight_Reference_Run_2026-12-13.md.

screening out:  <path>
sites csv:      <path>
cells csv:      <path>
results root:   <path>
POINT_WORKERS:  <number>
osm extract:    <path to .osm.pbf, or none>
```
