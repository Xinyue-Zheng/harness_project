# Reply to the Copilot: fix the screening table from the cache, then select again

The author sends this block after the first selection put every
eligible ticket in the cluster stratum and the reference batch
stopped on sites with several coordinate pairs.

```
All of this reads kpi_cache, screening.csv, the site table and the
cell table. No KPI, point or OSM query. Package outage_screening.

1. New column site_spread_m in screening.csv: the largest distance
   between the coordinates of the ticket site's cells, from the cell
   table. Also site_centre_lat, site_centre_lon: the centroid of
   those cells. These replace the site row's coordinates everywhere
   downstream.

2. Strict down rule for nearby cells. RRC_MIN_REFERENCE = 5. A
   nearby cell is down in an hour when RRC is 0 or missing AND its
   local reference for that hour of the day (mean of the same hour on
   the day before and the day after the corrected window) is above
   RRC_MIN_REFERENCE. A nearby cell is down when it is down in every
   hour of the corrected window. A nearby site is down when at least
   half of its cells are down. Recompute nearby_down_cells and
   nearby_down_sites; keep the old values as nearby_down_cells_v1
   and nearby_down_sites_v1.

3. The same reference condition for the ticket site's own cells: a
   cell whose RRC is 0 or missing in the window and whose reference
   hours are also at or below RRC_MIN_REFERENCE is "no traffic", not
   down. Recompute outcome, corrected window and down_cells; keep
   outcome_v1, corrected_start_v1, corrected_end_v1.

4. site unknown: report the count, and for five examples the ticket's
   site id next to the closest id in the site table by string
   distance. Do not change the join; report only.

5. Write site_cells.csv as specified before (ticket, cell,
   technology, down_hours, first_down, last_down, down_hour_list,
   gap_hours).

6. Selection, without --lock, per-class 4, seed 1, with one more
   eligibility condition: site_spread_m <= 200. Environment: urban,
   else rural (suburban is rural). Rules and order unchanged: cluster
   if nearby_down_sites > 0, congested if overloaded_cells > 0,
   absorbed if uptake_cells > 0, hole otherwise.

7. Report: class_counts.md before and after; the number of tickets
   whose outcome changed under rule 3; the number rejected by
   site_spread_m; the site-unknown examples; and for the four cases
   of the stopped reference run, their new class.

Then the exact Overpass error text of each row of osm_failures.csv
from the stopped run, grouped by text, with counts.
```

## Note for the author

Rule 2 is what moves tickets out of cluster: a zero where zero is
normal, or one missing hour in one cell, no longer makes a site
down. If cluster is still the majority after it, raise
RRC_MIN_REFERENCE or the half-of-cells share, and say which in the
selection notes.
