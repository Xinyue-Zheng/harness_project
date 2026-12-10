# Reply to the Copilot: extend the reference to ring 2 where ring 1 has coverage at its edge

The author sends this block as an addition to part 4 of
`Copilot_Overnight_Reference_Run_2026-12-13.md`.

```
Add an edge rule to the batch driver, after the classes of ring 1
are written for a case.

1. Store ring 1 first. ring_1.json, reference.json and grid_map.json
   are written and the status row says scorable before the rule
   runs. Nothing of ring 1 is rewritten by the extension.

2. The rule. EDGE_BAND_M = 1000, a constant at the top of the module.
   A covered location (class covered_backup or covered_no_backup)
   whose distance from the site is at least the ring 1 boundary
   minus EDGE_BAND_M touches the edge. Group the touching locations
   by the harness's 30 degree direction bins. If no location
   touches, the case is complete at ring 1.

3. The extension, per touching bin, not the whole ring. For the
   touching bins, extend the window to the ring 2 boundary, fetch
   the OSM tiles the enlarged window needs through the same tile
   cache (the four inner tiles are reused), build the areas, and
   read every ring 2 activity location that lies in a touching bin,
   nearest the site first, with the same pool, cache and ledger.
   Write ring_2.json with the bins read listed in it and
   ring_2_partial: true; the status row gains ring2_bins,
   ring2_locations, ring2_read, ring2_errors. The KPI and classes
   steps run again for the new cells and locations only, and
   reference.json gains the ring 2 locations with their classes;
   ring 1 entries are unchanged.

4. Repeat once more from ring 2 to ring 3 under the same rule, per
   bin, then stop. Ring 3 is the last.

5. Scoring. A run's locations in an extended bin of ring 2 are
   scored; locations in ring 2 bins that were not extended are
   outside the reference and enter no share, as now. The reference
   line above the results table states the bins extended.

Tests, synthetic: a case with one covered location at 14.5 km in bin
3 and none elsewhere extends bin 3 only, reads no ring 2 location
outside bin 3, and leaves ring_1.json byte-identical; a case with no
covered location beyond 14 km writes no ring_2.json; the OSM fetch
for the extension reuses the four inner tiles.
```

## Note for the author

Per bin and not per ring, because ring 2 holds several times the
locations of ring 1 and the coverage that touched the edge continues
in the direction it touched, not all around. The rule is the same
"F at the window edge" condition the completion check uses, applied
to the reference, so the reference and the runs expand on the same
evidence.
