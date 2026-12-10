# Ticket screening from KPI only (instruction for the Copilot)

Applies in the workspace `outage_agentic_analysis`. A new package,
`outage_screening`, that reads three CSV files and the KPI store,
and writes one table with one row per ticket. It makes no point
coverage call and no OSM call. It does not import from or modify the
harness packages except for one thing: the KPI query function.

## Rules

- Reuse the KPI query function that the harness executor calls for
  the two KPI actions (the LTE and the NR RRC and PRB query). Import
  it; do not write a second KPI client. Report its name and module.
- The only window ever queried is the ticket window plus
  `EXTEND_DAYS` on each side (and one further extension, see step 1).
  No baseline weeks, no history. The harness's eight-week history
  query is not used here; call the function with the screening
  window only. If the function cannot take an arbitrary window, stop
  and say what it takes.
- Everything else is new and lives in `outage_screening/`.
- A failed ticket does not stop the run. Its failure goes to the
  ledger and the run continues with the next ticket.
- No `uv`, no Ruff, no ty, no new dependency, no git. Install nothing.
- Tests are synthetic with a fake KPI function; they make no query.
- Do not put in a default or a fallback. If a column, a constant or a
  value is missing, stop and name it.

## Inputs

Three CSV files, paths from the author's message:

- tickets: one row per ticket with a ticket id, the site id, the
  outage start and end. Report the exact column names you found and
  which you used. If the site id of a ticket is not in the site
  table, the ticket's row gets outcome `site unknown`.
- sites: one row per site: site id, latitude, longitude, environment
  class. If the environment column is absent, stop and say so.
- cells: one row per cell: cell id, site id, technology (LTE or NR).

Load each once. Build the site index once: a KD-tree over projected
coordinates if scipy is present, else a 0.1 degree bucket
dictionary. Report which.

## Constants, at the top of `screening.py`

```
RADIUS_URBAN_M = 8000
RADIUS_OTHER_M = 30000
MAX_NEARBY_SITES = 60
EXTEND_DAYS = 1
PRB_OVERLOAD = <from the author's message>
RRC_UPTAKE_FACTOR = 1.5          # RRC above 1.5 × the local reference of the same hour
```

## Step 1: the ticket site

For every cell of the ticket's site, query RRC and PRB per hour from
start minus `EXTEND_DAYS` to end plus `EXTEND_DAYS`. That is the whole
query.

- down hour: RRC is 0 or the row is missing, and at least one nearby
  cell (step 2) has an RRC row in that hour. If no nearby cell has a
  row either, the hour is a gap.
- corrected window: the union of the down hours over the site's
  cells. If it touches an edge of the queried window, extend the
  query by `EXTEND_DAYS` once more on that side and recompute. Record
  `extended: true`.
- outcome: `full` (every cell down in every hour of the corrected
  window and the corrected window is not empty), `partial` (some
  cells or some hours), `not down` (no down hour), `gap` (every hour
  of the ticket window is a gap).

## Step 2: nearby sites

Sites within `RADIUS_URBAN_M` if the ticket site's environment is
urban, else `RADIUS_OTHER_M`, nearest `MAX_NEARBY_SITES` at most,
excluding the ticket site. All their cells. Query the same windows as
step 1. Per nearby cell, compute:

- down hours, by the rule of step 1
- overloaded hours: PRB above `PRB_OVERLOAD`
- uptake hours: RRC above `RRC_UPTAKE_FACTOR` times the local
  reference, which is the mean RRC of the same hour of the day on the
  day before and the day after the corrected window, taken from the
  same query. If both reference hours are missing, the hour has no
  uptake value and is not counted.

Only hours inside the corrected window count for the ticket's row.

## Jobs, cache, ledger

One job per ticket. Inside a job, every (cell, window) query result
is written to `<out>/kpi_cache/<cell>__<window>.json` on success,
written to a temporary name first and renamed. A query whose cache
file exists is not made again. A query is tried three times with
waits of 10, 30 and 90 seconds; after the third failure the job
stops, writes a line to `<out>/failures.csv` (ticket, step, cell,
error text, time) and the run continues with the next ticket.

The command lists the tickets, skips the ones that already have a row
in `screening.csv`, and runs the rest. A second flag, `--retry-failed`,
runs only the tickets in `failures.csv` and removes their lines when
they succeed. Nothing is written outside `<out>`.

## Output: `<out>/screening.csv`, one row per ticket

| column | value |
| --- | --- |
| ticket | ticket id |
| site | site id |
| environment | from the site table |
| outcome | full, partial, not down, gap, site unknown |
| window_start, window_end | the ticket window |
| corrected_start, corrected_end | the corrected window, empty if not down |
| extended | true if the window was extended |
| site_cells | number of cells of the site |
| site_cells_down | cells with at least one down hour |
| gap_hours | hours of the ticket window that are gaps |
| nearby_sites, nearby_cells | sizes of the step 2 set |
| nearby_down_cells | nearby cells with a down hour inside the corrected window |
| nearby_down_sites | their sites, count |
| overloaded_cells | nearby cells with an overloaded hour inside the corrected window |
| overloaded_hours | sum of those hours |
| uptake_cells | nearby cells with an uptake hour inside the corrected window |
| queries, query_seconds | counts for the ticket |

A second file `<out>/nearby.csv` holds one row per (ticket, nearby
cell) with distance, down hours, overloaded hours, uptake hours, so
the per-cell evidence is kept.

The classes are filters on `screening.csv` and are not computed here.

## Tests, synthetic, under tmp_path, with a fake KPI function

1. Site with two cells, RRC 0 for both across the whole window,
   nearby cells with rows: `full`, corrected window equals the
   ticket window.
2. One cell down for half the window: `partial`.
3. RRC present and positive throughout: `not down`.
4. Ticket cells and all nearby cells have no rows in the window:
   `gap`, `gap_hours` equals the window length.
5. Down hours reach the start edge: the query is extended once and
   `extended` is true.
6. A nearby cell with PRB above the threshold in two hours inside
   the corrected window and one outside: `overloaded_cells` is 1 and
   `overloaded_hours` is 2.
7. The fake KPI function raises on one cell three times: the ticket
   is in `failures.csv`, the next ticket has its row, and
   `--retry-failed` with a function that now succeeds fills the row
   and empties the ledger.
8. A second run with the same `--out` makes no query for tickets
   that already have a row.

## Command

```
python -m outage_screening --tickets <tickets csv> --sites <sites csv>
  --cells <cells csv> --out <output folder>
python -m outage_screening ... --retry-failed
```

## Report back

Files written, the KPI function imported and from where, the ticket
CSV columns used, the index method, the test results, and the first
ten rows of `screening.csv` from a run on the first ten tickets, with
the counts of outcomes. Then stop; the author runs the full set.

## The author's message

```
Apply Copilot_Ticket_Screening_2026-12-13.md.

tickets csv:   <path>
sites csv:     <path>
cells csv:     <path>
PRB_OVERLOAD:  <value>
output folder: <path>
```
