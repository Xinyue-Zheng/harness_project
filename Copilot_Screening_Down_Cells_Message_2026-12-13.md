# Reply to the Copilot: the down-cell list, derived from the cache without a query

The author sends this block after the screening run. The ticket row
has the count of down cells but not their ids, and the ids are the
input of every later step.

```
Add the down-cell list to the screening output, computed from
kpi_cache only. No KPI query. A (cell, window) that is not in the
cache is reported as missing, not fetched.

1. New file <out>/site_cells.csv, one row per (ticket, cell of the
   ticket site): ticket, cell, technology, down_hours (count),
   first_down, last_down (timestamps), down_hour_list
   (semicolon-separated hour timestamps), gap_hours.

2. New column in screening.csv: down_cells, the semicolon-separated
   ids of the site's cells with at least one down hour inside the
   corrected window, in the order of the cell table. Empty for
   not down, gap and site unknown.

3. A command that builds both from the existing <out> without any
   query: python -m outage_screening --out <out> --rebuild-cells.
   It rewrites screening.csv with the new column and leaves every
   other column unchanged, and it reports the tickets for which a
   cache entry is missing.

4. From now on the main command writes both files in the same run.

Test: a synthetic out folder with a cache for two tickets, one full
and one partial, gives the right lists; a ticket with one cache
entry missing is named in the report and its row is otherwise
unchanged.

Run --rebuild-cells on the screening output and report the count of
tickets with a non-empty down_cells and the count with missing cache
entries.

out: <screening output folder>
```

## Note for the author

The down_cells column with the corrected window is the case
definition for the reference and for the runs: the harness receives
those cells, not the ticket's full cell list, and that window, not
the ticket's.
