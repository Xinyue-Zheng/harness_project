# Reply to the Copilot: where the reference scan is, and the definitions it asked for

The author sends this block after the Copilot reported that the
harness package has no `POINT_RETRIES`, `TILE_KM`, `SCAN_RADIUS_M`
or the class names, and that its OSM retries and fixed point-worker
pool differ from the overnight instruction.

```
Two things.

1. The reference scan exists: outage_harness_evolution/reference.py,
   built from Copilot_Reference_Full_Scan_2026-11-10.md. Find it and
   build on it. If that module does not exist in this workspace, say
   so before anything else.

2. The definitions you could not find, so that you do not need the
   November file. Put them as constants at the top of reference.py if
   they are not there:

   GRID_M = 100                 # grid spacing
   RINGS_KM = (15, 30, 50)      # ring 1: 0-15 km, ring 2: 15-30, ring 3: 30-50
   TILE_KM = 25                 # side of one Overpass request
   SCAN_RADIUS_M = 10           # point read radius
   POINT_RETRIES = 3            # attempts per point before the ledger
   EDGE_BAND_M = 1000

   Classes per location, from its samples and the KPI of the cells
   they name, thresholds imported from completion_point:
     no_sample          n_samples == 0
     not_covered        sampled; no down cell at or above COVERAGE_RSRP_DBM
     covered_backup     a down cell at or above COVERAGE_RSRP_DBM and at
                        least one eligible backup in the same samples
                        (radio.eligible_backup_cells)
     covered_no_backup  a down cell at or above the threshold and no
                        eligible backup

   Authorized changes to the existing code paths: replace the OSM
   retry logic of osm_landuse.py with the rule of part 4.1 (three
   attempts with waits 30, 90, 300 over the endpoint list, then split
   into quarters), and make the point worker count a parameter with
   the adaptive rule of part 4.2 instead of the fixed pool. Use the
   three endpoints osm_landuse.py already lists.

Then proceed with parts 1 to 4 as written.
```

## Note for the author

If `reference.py` is missing from the workspace, the night runs on
the old single-case reference command for the first round of the
batch order, and the batch driver is built the next day.
