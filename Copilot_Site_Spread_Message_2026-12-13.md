# Reply to the Copilot: a site id with several coordinate pairs

The author sends this block after `--count-only` stopped because
site ids in the site table have six distinct coordinate pairs.

```
Report, for site 0 and site 2, the largest distance between any two
of the six coordinate pairs, and for the whole site table: how many
site ids have more than one pair, and the distribution of that
largest distance (count under 50 m, 50 to 200 m, 200 m to 2 km, over
2 km). No query; the table only.

Then apply this rule and continue:

SITE_SPREAD_M = 200. The centre of a case is the centroid of the
coordinates of its down cells, taken from the cell rows, not from
the site row. If the largest distance between those coordinates is
at most SITE_SPREAD_M, use the centroid and record the spread in the
case's window.json. If it is larger, the ticket is marked
"site ambiguous" in reference_status.csv with the spread, skipped,
and ledgered; it is not read.

Apply the same rule in outage_screening for the nearby-site search:
a site's position is the centroid of its cells when its spread is at
most SITE_SPREAD_M; otherwise each distinct coordinate pair is a
separate site for the distance search, with the same site id, and
the count of such sites is in the report.
```

## Note for the author

The down cells are the case, so their coordinates are the centre.
A site row with several positions is either per-sector antenna
coordinates tens of metres apart, which the centroid absorbs, or a
site id reused for distinct physical sites kilometres apart, which
must not be merged. The spread distribution in the report tells
which of the two the table has.
