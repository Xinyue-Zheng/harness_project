# Reply to the Copilot: centres come from the down cells, and several centres are a case, not a block

The author sends this block to replace rule 1 and the spread
condition of `Copilot_Screening_Fixes_And_Reselect_2026-12-14.md`
and the site-spread rule of the reference driver.

```
Replace the site-spread rule everywhere with this.

1. Cell coordinates. In the one-time split of the metadata table, the
   cell table carries each cell's own latitude and longitude from
   the source row, not the site's. If the cell table on disk lacks
   them, rebuild it from the source CSV once and say so.

2. Centres of a ticket. Take the coordinates of the ticket's
   down_cells. Group them: two cells are in the same group when they
   are within CENTRE_GROUP_M = 200 of each other (single linkage).
   Each group's centroid is a centre. Write to screening.csv:
   n_centres, and centres as "lat,lon;lat,lon". One centre is the
   ordinary case. Several centres are not rejected and not a
   separate stratum; the ticket is handled as one case with several
   centres, and n_centres is a column of cases.csv.

3. Nearby-site search in the screening: from every centre, union of
   the radii. Distances of nearby cells are the distance to the
   nearest centre.

4. Reference driver: the window is centred on the centroid of the
   centres and its half-size is 15 km plus the largest distance from
   that centroid to a centre, so that ring 1 of every centre is
   inside; one grid. The ring of a location is by its distance to the
   nearest centre. The OSM tiles cover the window as before through
   the tile cache. The edge rule of part 4.5 applies per centre and
   bin. window.json records the centres.

5. The harness receives all down_cells of the case, as it does now;
   nothing in the policies or the completion check changes.

6. Remove the "site ambiguous" skip and the site_spread_m
   eligibility condition. Keep site_spread_m as a reported column
   only.

Report: the distribution of n_centres over the eligible tickets, and
the largest distance between centres where n_centres > 1.
```

## Note for the author

A ticket with two centres a few hundred metres apart is one site with
two antenna positions. A ticket with two centres kilometres apart is
two physical sites under one id, and its down cells say so. Both are
cases; the reference just has to cover ring 1 of each centre, and
the harness already treats each site's F separately.
