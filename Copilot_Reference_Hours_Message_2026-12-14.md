# Reply to the Copilot: dead cells, and congestion relative to the neighbouring days

The author sends this block after the second selection filled the
congested strata with everything that was not cluster, and many
tickets became "not down" under the no-traffic rule.

```
Two rule changes, recomputed from kpi_cache only; no query. Then
select again, same settings, no lock.

1. No traffic means no traffic anywhere in the queried window. A
   cell of the ticket site is no_traffic only when its RRC is 0 or
   missing in every hour of the whole queried window (corrected
   window plus EXTEND_DAYS on each side). Otherwise the hour rule of
   the original screening applies: a window hour with RRC 0 or
   missing is down. Remove the same-hour reference from the site
   cells' outcome. Recompute outcome, corrected window, down_cells;
   keep the previous values as _v2.

   For nearby cells keep the whole-window condition (down in every
   hour of the corrected window) and replace the same-hour reference
   by the same dead-cell test: a nearby cell is down when it is 0 or
   missing in every hour of the corrected window and has RRC above
   0 in at least RRC_ACTIVE_HOURS = 6 hours of the rest of the
   queried window. A nearby site is down when at least half of its
   cells are down.

2. Congestion and uptake are relative and local.
   CONGEST_RADIUS_M = 5000. Only nearby cells within this distance
   of a centre are considered for overloaded and uptake hours; the
   full radius stays for the down test.
   An overloaded hour: PRB above PRB_OVERLOAD in the window AND the
   same hour on the day before and the day after both at or below
   PRB_OVERLOAD (missing counts as below). An uptake hour: RRC above
   RRC_UPTAKE_FACTOR times the mean of the same hour on the day
   before and the day after, with that mean above 0.
   Recompute overloaded_cells, overloaded_hours, uptake_cells; keep
   the previous values as _v2. Add overloaded_cells_any: the count
   under the old absolute rule, reported only.

Report class_counts.md after, the number of tickets whose outcome
returned from not down to full or partial, and the distribution of
the maximum PRB per nearby cell inside the window over all tickets
(deciles), so the threshold can be judged against the unit.
```

## Note for the author

If after this the congested strata are still full, the PRB unit is
the question: a threshold of 70 against a store that reports a
fraction of 1 never triggers, and a threshold of 0.7 against percent
always does. The decile table answers it.
