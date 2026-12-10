# Reply to the Copilot: the ticket site's outcome is the original definition; revert it

The author sends this block after tickets flipped to "not down"
under a no-traffic condition that the consolidated instruction had
added to the ticket site's own cells. That condition was a mistake:
the ticket vouches for the site, and a zero there is confirmation.

```
Revert the ticket site's outcome to the original screening
definition. outcome, corrected_start, corrected_end and down_cells
are the _v1 values: a site cell is down in an hour when RRC is 0 or
missing, with the gap guard; corrected window is the union of down
hours; full, partial, not down, gap as first defined. Remove every
no_traffic and reference condition from the site cells. Drop the
no_traffic column from site_cells.csv.

Keep the nearby-cell rule and the relative, local congestion and
uptake rule of the previous message unchanged. Select again, same
settings, no lock. Report class_counts.md and confirm that the
outcome counts equal the original screening's counts.
```

## The down definition, for the record

- A cell of the ticket site is down in an hour when its RRC is 0 or
  missing in that hour; if no nearby cell has a row in that hour
  either, the hour is a gap, not down.
- The corrected window is the union of the down hours of the site's
  cells, extended once if it touches the queried window's edge.
- full: every cell down in every hour of the corrected window;
  partial: some cells or some hours; not down: no down hour; gap:
  every hour a gap.
- down_cells: the site's cells with at least one down hour inside
  the corrected window.

Nearby cells are different because no ticket vouches for them: a
nearby cell is down only when it is 0 or missing in every hour of
the corrected window and active elsewhere in the queried window; a
nearby site is down when at least half of its cells are.
