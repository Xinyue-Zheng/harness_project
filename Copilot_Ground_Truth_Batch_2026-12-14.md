# Ground truth for the selected cases (instruction for the Copilot)

Applies in the workspace `outage_agentic_analysis`, module
`outage_harness_evolution/reference.py` and helpers beside it. The
module already scans one case: window, OpenStreetMap, activity
areas, point reads by ring, KPI, classes. This instruction makes it
run a batch of cases from a file, survive failures, and stop at the
right ring. It is complete on its own.

## Rules

- Build on the existing scan. Write no second scan and no second
  client. The point function, the Overpass call and the KPI function
  the harness uses are the ones to call.
- No `uv`, no Ruff, no ty, no new dependency, no git. Install nothing.
- A failure of one case, one tile or one point never stops the
  batch. It is written to a ledger with its error text and the batch
  continues. A re-run does only what is missing.
- Nothing is written outside `<results root>` and the KPI cache
  folder named in the author's message.
- No default and no fallback. A missing value stops the step and
  names it.
- Tests are synthetic under `tmp_path` with fake query functions.
- The screening run may still be in progress. Do not stop it and do
  not write to its tables.

## Input: the cases file

`<screening out>/selection/cases.csv`, one row per case: ticket,
class, environment, `down_cells` (semicolon-separated cell ids),
`centres` ("lat,lon;lat,lon"), `corrected_start`, `corrected_end`.
The ticket's own cell list and the ticket's own window are not used.

One reference per centre. A ticket with one centre is one reference.
A ticket with several centres is several references, one per
centre, in folders `<results root>/<ticket>_c<k>/`, each with the
down cells located at that centre, its own window and its own
grid. They are independent cases for every step below; the status
table has one row per reference.

## Constants, at the top of the module

```
GRID_M = 100              # location spacing
RING_1_KM = 15            # ring 1: within 15 km of the centre
RING_2_KM = 30            # ring 2: 15 to 30 km
RING_3_KM = 50            # ring 3: 30 to 50 km
TILE_KM = 25              # side of one Overpass request
OVERPASS_ENDPOINTS = [...]  # the public servers the harness's OSM module lists, at least two
OVERPASS_TIMEOUT_S = 180
OSM_WAITS_S = (30, 90, 300)
OSM_MAX_WAIT_S = 900      # total OSM waiting per case
SCAN_RADIUS_M = 10        # point read radius
POINT_RETRIES = 3
POINT_WORKERS = <from the author's message>
EXTEND_DAYS = 1           # KPI window: corrected window plus this on each side
EDGE_BAND_M = 1000
```

Thresholds for the classes (`COVERAGE_RSRP_DBM`, `SERVICE_RSRP_DBM`,
`LOAD_LIMIT_PERCENT`, `SIGNAL_MARGIN_DB`) are imported from the
harness's completion module, one definition.

## Command

```
python -m outage_harness_evolution.reference --cases <cases csv> --out <results root>
    --kpi-cache <kpi cache folder> [--count-only] [--retry-failed]
```

## Per case, six steps, each skipped on re-run if its outputs exist

1. Window and grid. Centre: the centre of this reference. Half-size
   `RING_1_KM`. One grid of `GRID_M`. Ring of a location: by its
   distance to the centre. Write `window.json` (centre, half-size,
   grid origin, rows, columns) and `grid_map.json`.
2. OpenStreetMap. Tiles of `TILE_KM` covering the window. Each tile
   is keyed by its bounding box rounded to 0.01 degree and cached at
   `<results root>/osm_tiles/<key>.json`; a cached tile is not
   requested. Per tile: three attempts with the waits of
   `OSM_WAITS_S`, each attempt on the next endpoint, query with
   `[timeout:OVERPASS_TIMEOUT_S]`. After three failures, split the
   tile into four quarters and apply the same rule to each. When
   the case's total OSM waiting reaches `OSM_MAX_WAIT_S`, stop
   requesting for this case. Every tile or quarter that failed goes
   to `<results root>/osm_failures.csv` (ticket, bbox, attempts,
   error text). Merge what succeeded by object id into
   `osm_merged.json`; write `osm_incomplete: true` into
   `window.json` if anything failed.
3. Activity areas. From the merged objects: places as discs
   (city 3000 m, town 2000 m, village 1000 m, hamlet 500 m, or the
   place polygon if present), land-use polygons of kind residential,
   industrial, commercial, retail, and corridors along motorway,
   trunk, primary and secondary roads (half-width 200, 150, 150,
   100 m; kept only with at least 50 locations). Water is not
   subtracted. Every grid location inside an area is an activity
   location with its ring. Write `areas.json` and `area_counts.md`. If
   `osm_incomplete` and a failed tile intersects ring 1, write the
   areas anyway and mark the case `not scorable` until a retry
   succeeds.
4. Point reads, ring 1. Every ring 1 activity location, nearest the
   centre first, one point call with `SCAN_RADIUS_M`, through a pool
   of `POINT_WORKERS` and the point cache. A location that fails
   `POINT_RETRIES` times goes to `<case>/point_failures.csv` (key,
   attempts, error text). If the error rate over the last 200 calls
   is above 20 percent, halve the workers and log it in
   `calls.json`; if below 2 percent over 400 calls, restore. When
   every ring 1 location has a record, write `ring_1.json` (per
   location: key, areas, sample count, the cells heard with RSRP, or
   `no_sample`, or `error`).
5. KPI. Every cell id named in any sample of ring 1 (and the down
   cells). Window: corrected window plus `EXTEND_DAYS` each side,
   the same window the screening used. Cache key (cell, window) in
   the KPI cache folder: a key present is not queried; a new result
   is written there. The eight-week history is not read. A cell
   that fails goes to `<case>/kpi_failures.csv`; the step completes
   with the cells it has and records the count.
6. Classes. Per ring 1 location: `no_sample` when the sample count
   is 0; `not_covered` when sampled and no down cell at or above
   `COVERAGE_RSRP_DBM`; `covered_backup` when a down cell is at or
   above the threshold and at least one other cell in the same
   samples is an eligible backup by the harness's backup rule
   (signal and load from the KPI); `covered_no_backup` otherwise.
   Write `reference.json`. The case is `scorable` when
   `ring_1.json`, `reference.json` and `grid_map.json` exist and
   `osm_incomplete` does not intersect ring 1.

## Extension beyond ring 1

After step 6: a covered location (`covered_backup` or
`covered_no_backup`) at a distance of at least `RING_1_KM` minus
`EDGE_BAND_M` from the centre touches the edge. Group touching
locations by 30 degree direction bins around the centre. For each
touching bin: extend the window to `RING_2_KM`, fetch the extra
tiles through the tile cache, build the areas, read every ring 2
activity location inside that bin, run steps 5 and 6 for the new
cells and locations, and append them to `reference.json`. Write
`ring_2.json` with the bins read listed. Repeat once from ring 2 to
ring 3, then stop. Ring 1 files are never rewritten.

## The batch

- Order: `batch_order.csv` from the cases file, rounds over the
  classes; a class with no case is skipped in every round and never
  waited for.
- Between cases the driver re-reads the cases file; a case added
  since the start is appended at the end of the current round. A
  case removed is not started; one already started finishes.
- A failed step writes (ticket, step, error text, time) to
  `<results root>/batch_failures.csv` and the next case starts at
  once. `--retry-failed` runs only those tickets from the failed
  step and removes the line on success.
- `--count-only`: steps 1 to 3 for every case, a throughput sample
  of 200 point calls on the first case, and `plan.md` with ring 1
  locations per case, the measured rate, and projected hours per
  case and for the batch. Then stop.
- `<results root>/reference_status.csv`, rewritten after every
  step: ticket, centre index, class, environment, position, osm_tiles_ok,
  osm_tiles_failed, osm_incomplete, areas, ring1_locations,
  ring1_read, ring1_errors, kpi_cells, kpi_from_cache, kpi_queried,
  kpi_failed, ring2_bins, scorable.

## Tests, synthetic, under tmp_path

1. Two cases with overlapping windows fetch a shared tile once.
2. A tile fails three times, its quarters succeed: the merged map
   equals a direct success.
3. A quarter that never succeeds outside ring 1: scorable with
   `osm_incomplete`; inside ring 1: not scorable, and
   `--retry-failed` with a succeeding function makes it scorable.
4. One point key raises: ledger line, `ring_1.json` with `error`
   for it, `--retry-failed` repairs it.
5. A case whose OSM waiting reaches `OSM_MAX_WAIT_S` is ledgered and
   the next case starts.
6. A class with no case is absent from `batch_order.csv`; a case
   appended to the cases file during the run is picked up before
   the next round.
7. A KPI cell in the cache makes no query; one not in the cache
   makes one and is written to the cache.
8. A two-centre ticket produces two reference folders, each centred
   on its own centre with its own grid, each holding only the down
   cells at that centre.
9. One covered location at 14.5 km in bin 3 extends bin 3 only and
   leaves `ring_1.json` byte-identical; no covered location beyond
   14 km writes no `ring_2.json`.
10. A second run with the same `--out` makes no Overpass, point or
    KPI call.

## Report back, then stop

Files changed as file and line; the endpoint list; the test results;
and `plan.md` from `--count-only` on the first round of the batch
order. The author then runs the command without `--count-only`, and
in the morning reads `reference_status.csv` and runs it again with
`--retry-failed`.

## The author's message

```
Apply Copilot_Ground_Truth_Batch_2026-12-14.md.

cases csv:        <screening out>/selection/cases.csv
results root:     <path>
kpi cache folder: <screening out>/kpi_cache
POINT_WORKERS:    4
```
