# Reference for the selected cases: batch run, ring 1 first, OSM that does not stop the night (instruction for the Copilot)

Applies in the workspace `outage_agentic_analysis`, to
`outage_harness_evolution/reference.py` and helpers beside it. It
changes how the existing reference script is driven and how it
survives failures. The grid, the rings, the area rules, the point
record and the classes stay exactly as `Copilot_Reference_Full_Scan_2026-11-10.md`
defines them.

## Rules

- Reuse `reference.py`. Add to it; do not write a second scan. The
  harness packages are read-only, as before.
- No `uv`, no Ruff, no ty, no new dependency, no git. Install nothing.
  Where this file names an optional library, use it only if it is
  already importable; otherwise say so and leave that path unused.
- A failure in one case, one tile or one point never stops the batch.
  It is recorded and the batch continues. A re-run does only what is
  missing.
- Tests are synthetic under `tmp_path` with fake Overpass and point
  functions. No real call in tests.
- No default, no fallback that hides a failure. Every skipped or
  failed item is in a ledger with its error text.

## 1. Batch driver

New command:

```
python -m outage_harness_evolution.reference --cases <cases csv> --out <results root>
    [--rings 1] [--count-only] [--retry-failed] [--osm-extract <pbf>]
```

`<cases csv>` has one row per selected case: ticket id, class label
(from the screening), and anything the single-case command already
takes. Default `--rings 1`: ring 1 is what the scoring needs; rings 2
and 3 only when asked.

Order: round-robin over the class labels, so every class gets its
first case before any class gets a second. Record the order in
`<results root>/batch_order.csv`.

Per case the driver runs the existing steps (window, OSM, areas,
read, KPI, classes) in order, each step skipped if its outputs
exist. A step that fails writes a line to
`<results root>/batch_failures.csv` (ticket, step, error text, time)
and the driver moves to the next case. `--retry-failed` runs only the
tickets in that file, from the failed step, and removes the line on
success.

`--count-only` on the batch runs steps 1 to 3 for every case and
writes one `plan.md` for the batch: locations per case and per ring,
the measured rate from the throughput sample of the first case, and
the projected hours for the whole batch per ring. The author reads it
before the read starts.

## 2. Status table

`<results root>/reference_status.csv`, one row per case, rewritten
after every step: ticket, class, osm tiles ok / failed, areas,
ring 1 locations, read, error points, KPI cells read / failed,
classes written, scorable (yes when `reference.json`, `grid_map.json`
and `ring_1.json` exist). This is the file the author checks in the
morning.

## 3. OSM that survives

The window for OSM is the window of the rings requested, not 100 km.
With `--rings 1` that is the 30 km square, four tiles of `TILE_KM`.
Then, in this order:

1. Tile cache across cases. A tile is keyed by its bounding box
   rounded to 0.01 degree and stored under
   `<results root>/osm_tiles/<key>.json`. A tile fetched for one case
   is reused by any other case whose window contains it. Nothing is
   requested twice.
2. Retries with backoff. Three attempts per tile with waits of 30, 90
   and 300 seconds, each attempt on the next endpoint of
   `OVERPASS_ENDPOINTS`, a list at the top of the module with at
   least two public Overpass servers. The query carries
   `[timeout:180]`.
3. Split on failure. A tile that fails all three attempts is split
   into four quarter tiles, each fetched with the same rule. Quarter
   tiles that succeed are merged; a quarter that fails is recorded in
   `osm_failures.csv` (case, bbox, attempts, error text) and the case
   continues with the tiles it has, marked `osm_incomplete: true` in
   its `window.json` and in the status table. An incomplete map is
   usable for ring 1 if every failed quarter lies outside ring 1;
   otherwise the case is not scorable until `--retry-failed` fills
   it, and the status table says so.
4. Local extract. If `--osm-extract <pbf>` is given and `pyrosm` or
   `osmium` is importable, build the same object set (places, land
   use, water, major roads) from the extract clipped to the window,
   write it in the same `osm_merged.json` form, and make no Overpass
   request at all. If neither library is importable, stop at startup
   with the message naming them. Do not install them.

Report which endpoints are in the list and whether an extract reader
was available.

## 4. Point read that survives

The read is already a cached loop with workers. Add:

- An error ledger `point_failures.csv` per case (key, attempts, error
  text) instead of only a count, and `--retry-failed` re-reads those
  keys.
- The ring file is written when every key of the ring has a record,
  as now; a key that is still an error after the retry stays `error`
  in the ring file, and the count is in the status table.
- `POINT_WORKERS` from the author's message. If the error rate over
  the last 200 calls is above 20 percent, halve the workers for the
  next 200 and say so in `calls.json`; if it is below 2 percent for
  400 calls, restore. This is the only adaptive rule.

## 5. KPI for the reference

The KPI steps read the outage window for the cells the samples name.
Point them at the screening cache if the author gives
`--kpi-cache <screening out>/kpi_cache`: a (cell, window) that is
there is not queried again. New results are written there in the
same form. One cache for screening and reference.

## 6. Tests, synthetic, under tmp_path

1. Two cases with overlapping windows: the shared tiles are fetched
   once.
2. A tile fails three times then its four quarters succeed: the
   merged map equals the map of a tile that succeeded directly.
3. One quarter never succeeds, outside ring 1: the case is marked
   `osm_incomplete` and scorable; the same quarter inside ring 1:
   not scorable, and `--retry-failed` with a function that now
   succeeds makes it scorable.
4. The point function raises for one key: the key is in
   `point_failures.csv`, the ring file is written with `error` for
   it, and `--retry-failed` fixes it.
5. A case whose OSM step fails entirely: the batch continues with the
   next case, the failure is in `batch_failures.csv`.
6. Four cases in two classes: `batch_order.csv` alternates classes.
7. A second run with the same `--out` makes no Overpass and no point
   call.

## 7. Report back

Files changed, as file and line; the endpoint list; whether an
extract reader is importable; the test results; and the `plan.md` of
a `--count-only` run on the first two cases of the author's list.
Then stop; the author starts the read.

## The author's message

```
Apply Copilot_Reference_Batch_Robust_2026-12-13.md.

cases csv:       <path, ticket id and class per row>
results root:    <path>
rings:           1
POINT_WORKERS:   <number>
kpi cache:       <screening output folder>/kpi_cache
osm extract:     <path to .osm.pbf, or none>
```
