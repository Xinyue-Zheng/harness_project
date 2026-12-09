# Screening all tickets, classifying cases, and making the reference affordable

Date: 2026-12-13. A proposal, not an instruction. It answers three
questions: how to find the real cases among all tickets with cheap
queries only, how to classify them into a few classes with a few
cases each, and how to make the reference generation fast enough to
run on those cases. Independent of the completion check version.

## 1. The funnel

Every stage is cheaper than the next, writes one table, and never
repeats a finished query. A ticket that leaves the funnel at a stage
is recorded with the reason and is not touched again.

| stage | input | query | output | cost |
| --- | --- | --- | --- | --- |
| S0 ticket table | all tickets | none; local metadata table | ticket, site, cells, window, environment (urban, suburban, rural) from the metadata | none |
| S1 outage confirmation | S0 | KPI of the ticket's cells, window plus one day each side | down class: full, partial, not down; corrected window | one KPI query per ticket |
| S2 neighbours | S1 confirmed | none; local metadata | neighbour cells within the radius; other down cells in the radius during the window (S1 logic applied to them) | one KPI query per neighbour set |
| S3 neighbour response | S2 | KPI of the neighbours, window and baseline | response class per case | included in S2's query |
| S4 selection | S3 | none | the case set, stratified | none |
| S5 reference | S4 | point coverage, local OSM | reference, ring 1 first | the only expensive stage |

The order matters. Point coverage and OSM are touched only at S5 and
only for the selected cases. Everything before S5 is metadata and KPI.

## 2. The stages in detail

### S0: ticket table from local metadata

Download the cell metadata table once: cell id, site id, site
coordinates, technology, band, environment class if the table has
one, otherwise derive it from site density (sites within 5 km:
urban above a threshold, rural below another, suburban between). One
local file, one date stamp. Every later stage joins on it. No per-case
metadata query.

### S1: was the site really down?

For every cell of the ticket's site, read the KPI in the ticket
window extended by one day on each side. The cell is down in an hour
when its traffic KPI is zero or missing while the same hour of the
baseline weeks has traffic. The baseline is the same as the harness
uses, weeks one to eight before the outage. Then:

- full: every cell of the site down for the whole window
- partial: some cells down, or down for part of the window
- not down: no cell down in the extended window

The corrected window is the union of the down hours. If it touches
the edge of the extended window, extend by one more day and read
again, once. Not-down tickets leave the funnel here, with the KPI
values stored as the reason. This is the filter that removes most
tickets, and it costs one KPI query each.

### S2: neighbours from distance, not from coverage

The neighbour set of a case is every cell of the metadata table
within R of the site: R = 8 km urban, 30 km suburban and rural, as
proposed. Two additions:

- Cap by count as well: if the radius holds more than N cells (say
  60), keep the N nearest. A 30 km radius in a suburban area can hold
  hundreds, and the KPI query grows with the set.
- Apply the S1 test to the neighbours in the corrected window. A
  neighbour that is also down is recorded. The count of other down
  cells is a case attribute: zero (single-site case), same site only,
  or several sites (cluster). Clusters are a class of their own, not
  noise.

This neighbour list is a prior, not the answer. The harness still
determines which neighbours actually serve the area from coverage.
But for screening, distance is enough, and it is free.

### S3: neighbour response from KPI

For every neighbour that is up, compare the corrected window with
the baseline, same hours, same weekdays:

- uptake: traffic KPI above the baseline by more than the baseline's
  own week-to-week spread, in at least two hours of the window
- congestion: PRB utilization above the congestion threshold the KPI
  team uses, in at least one hour of the window, and not above it in
  the baseline
- none: neither

The case's response class is the strongest among its neighbours:
congested if any neighbour is congested, absorbed if any neighbour
shows uptake and none is congested, hole if no neighbour shows
either. The hole class is the one the harness is built to
investigate; the congested class is the one you said you have not
found yet, and this stage is how to find it, because it costs one KPI
query per case.

Store per case: the neighbour list with distance, the per-neighbour
uptake and congestion flags, and the hours of each. This is the KPI
part of the reference, produced before any point query.

### S4: selection and classes

Two axes carry the result and the router training:

| axis | values |
| --- | --- |
| environment | urban, rural (suburban joins rural unless there are enough cases for its own column) |
| response | hole, absorbed, congested |

Six classes. Pick four cases per class: 24 cases. Within a class,
prefer cases with full outage, a window of 2 to 12 hours, no other
down site in the radius, and complete KPI for the neighbours. Keep a
seventh class, cluster (several down sites), with four cases across
environments, because the harness's assumption of one down site is
tested there.

Selection rule, in this order: KPI complete for site and neighbours;
full outage; single site; shortest window; then random. Record the
rule and the rejected candidates, so the set is reproducible and the
mentor can see it is not hand-picked.

### S5: reference only for the selected cases

The reference stays as defined: every activity-area location in ring
1 from the site, read in full; rings 2 and 3 only if time remains.
The KPI part is already done by S3. Section 3 is about making this
stage survive its own failures.

## 3. Making the expensive queries survive

### Local OSM, no network per case

OSM is public. Download the regional extract once (the state or
province .osm.pbf from Geofabrik), store it beside the metadata
table, and build the activity areas and corridors from the local
file with the OSM library the packages already use for parsing. One
download, no per-case OSM call, no OSM failure. If the extract is
large, clip it once per case window with osmium and cache the clip
by site and window size. This removes the failure you see most.

### Every query is a job with a cache key

Point coverage and KPI queries become jobs: key = (cell, window) for
KPI, (location id, radius) for coverage. Each job writes its result
to its own cache entry when it succeeds, and a line to a failure
ledger when it fails, with the error text. A run of the reference is
then: list the jobs, skip the ones in the cache, run the rest, stop.
Re-running the same command after a failure does only the failed
jobs. Nothing is repeated, nothing is lost, and the "incomplete
reference" state becomes a count of failed jobs in the ledger, which
is what you want to see instead of a half-written file.

Retry inside a job: three attempts with waits of 10, 30 and 90
seconds, then the ledger. A query that fails three times is a data
problem, not a transient, and retrying all night hides it.

### Batching and concurrency

Ask the KPI endpoint for all neighbours of a case in one query, not
one per cell. The window is short, so the result is small. For point
coverage, if the endpoint accepts a list of locations, send ring 1 in
batches of the largest size it accepts; if it accepts one location
per call, run a fixed number of workers (start with 4) against the
queue and raise it until the endpoint starts failing, then back off
by one. The seconds metric of the harness runs is unaffected because
the reference is not a harness run.

### Ring order and stopping

Ring 1 complete is scorable. Generate ring 1 for every selected case
before any ring 2. A reference with ring 1 complete on 24 cases is
worth more than ring 3 on four.

## 4. What this gives the router

The selection rule produces a case table with environment, response
class, outage duration, number of neighbours, other down cells, and
KPI completeness. These are case-level features for the per-case
table of the slides and the strata for leave-one-class-out
evaluation. The neighbour list from distance is also a usable prior
for p_cov before the first read, in every policy equally.

With 28 cases, stage 1 of the router plan (branched relabeling) is
defensible; stage 2 (on-policy PPO) wants the funnel run on more
tickets, which costs KPI queries only until S5.

## 5. Order of work

1. Download the metadata table and the OSM extract. One day.
2. S1 on all tickets. One KPI query each; run as jobs with the
   ledger. Report the counts: full, partial, not down.
3. S2 and S3 on the confirmed tickets. Report the class counts.
4. S4: the 28 cases and the rejected candidates.
5. S5: ring 1 for the 28, as jobs, four workers, failures to the
   ledger, re-run until the ledger is empty or every remaining
   failure is the same data error.

Steps 2 and 3 tell you, before any point query, whether the
congested class exists in your tickets at all.
