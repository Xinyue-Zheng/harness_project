# Survey: other network problems that fit the budgeted investigation loop, with public data

Date: 2026-12-11. Written for the project owner. Purpose: find network
problems, outside the cell outage task, that have the same shape as the
outage investigation and that have public data an outsider can download
and replay. The survey covers SIGCOMM, NSDI, MobiCom, MobiSys,
SIGMETRICS, INFOCOM, ICNP, ICDCS, CoNEXT, IMC, HotNets and the main
journals and preprints that these venues cite.

Reading status: a citation marked [verified] had its venue and year
confirmed on a publisher, author or conference-program page on
2026-12-11; [unverified] means the venue or year could not be confirmed
and must be checked before it goes into a paper. Dataset lines name the
host and say whether the data is complete enough to compute a full-read
reference. Problems whose data is operator-only are listed once in
section 6 and not ranked.

## 1. The shape being matched

The outage investigation, as the formulation of 2026-11-17 states it,
has six slots. A problem fits when every slot has a natural filling.

```
 trigger ──► elements with a hidden outcome ──► costly query reveals one outcome
   │                                                      │
   │        program owns: state, feasible actions,        │
   │        validation, completion check (open items)     │
   │                       ▲                              │
   │                       │ policy chooses only          │
   │                       │ the next query               ▼
   │                  LLM / rule / score            state update, step record
   │
   └──► stored, replayable data ──► full-read reference ──► cost to completion, recall
                                                            handoff between policies
```

| Slot | In the outage task | What a candidate must have |
| --- | --- | --- |
| Trigger | one down cell and an outage time | one incident or question with a subject |
| Element and outcome | 100 m grid location; no sample / not covered / covered with backup / covered without backup | a set of units whose state is unknown until read; an explicit "no data" outcome |
| Query and cost | read stored coverage for a pattern of locations; cost in locations, KPI cell-queries, seconds | a read whose price is known before it runs |
| Program-owned control | state, valid action lists, validator, open items per direction bin, caps | the loop, the stop rule and the validation can be written as code that does not depend on the policy |
| Policy seat | LLM, rule, greedy score, router | the only free part is the choice of the next query |
| Replay and reference | stored data; reference by reading everything | public data that can be read in full, so cost and recall are exact and handoffs are possible |

Fit grades used below: **strong** means an adaptive sequential policy
over costly queries with an explicit stop exists or is natural, and the
public data supports a full-read reference; **partial** means the data
or the cost model exists but the published loop is batch, one-shot, or
LLM-owned; **weak** means only the topic is related or the data is
operator-only.

## 2. Summary table

Grouped by what the problem can be for this project: a new task
instance (an open gap where the harness is the contribution), a
baseline anchor (the shape exists with a numeric policy that the LLM
must beat), or a sanity benchmark (the optimal policy is known, so the
harness interface can be tested against an exact answer).

| # | Problem | Element and hidden outcome | Query and cost | Stop condition today | Public data (reference possible) | Fit | Role |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | BGP hijack or route-leak impact investigation | AS or vantage point: routes to victim, routes to hijacker, no route, not observable | read one collector peer's RIB or run one Atlas traceroute; collector reads, Atlas credits, time | none published per incident; detection is batch | RouteViews, RIPE RIS, BGPStream, CAIDA AS relationships, RIPE Atlas (yes, control plane) | partial, open gap | new task instance |
| 2 | Internet edge outage investigation after detection | /24 block or address: up, down, too sparse to decide | one ICMP probe; probes per block per round | per block: Bayesian belief crosses a threshold | USC/ISI ANT outage datasets, raw probes and full-block surveys, by request (yes) | strong for detection; the post-detection layer is manual | baseline anchor and new task instance |
| 3 | Emulated network troubleshooting (NIKA family) | device or interface: faulty, healthy, not yet inspected | one show-command or telemetry tool call; calls, tokens, time | LLM calls submit | github.com/sands-lab/nika, 1,098 tasks, trajectories on Hugging Face (yes, full emulator state) | strong substrate; loop is LLM-owned today | new task instance |
| 4 | Configuration change impact under a verification time budget | (source, destination, failure scenario) class: changed, unchanged, unaffected | one control-plane simulation or SMT solve; solver seconds | NetDice: probability mass of unexplored scenarios below a bound | Batfish example networks, Config2Spec (Internet2 configurations), Topology Zoo (yes, by construction) | partial | new task instance |
| 5 | Microservice root cause with budgeted telemetry reads | service, metric or time window: causal, downstream, normal, no data | one metric, log or trace pull; tool calls, tokens, time | LLM-owned in every published system | OpenRCA, RCAEval, AIOps Challenge 2020, ITBench (yes) | partial | new task instance, outside networking proper |
| 6 | Mobile coverage-claim verification (FCC challenge) | H3 hexagon: covered as claimed, not covered, untested | one drive or speed test; travel and test count | regulatory threshold of tests per hexagon | FCC BDC availability, Ookla Open Data, Vermont drive tests (only along driven roads) | partial, leaning strong | new task instance |
| 7 | Triggered reachability failure isolation | (vantage point, prefix) and path hops: reachable, unreachable, on the failing path | ping, traceroute, reverse traceroute from a chosen vantage point; probes and platform limits | hand-written isolation tree ends at one hop or AS | RIPE Atlas, CAIDA Ark; on-demand probes not archived (partial) | strong loop, partial replay | baseline anchor |
| 8 | Route-query answering under an Atlas budget (Sibyl) | candidate (vantage point, destination) traceroute: matches the query or not | one traceroute; rate limits and credits | query answered or round budget spent | RIPE Atlas, CAIDA Ark (yes) | strong | baseline anchor |
| 9 | Active diagnosis by adaptive probe selection | link or node: failed or working | one end-to-end probe whose result is the OR of its path; probe count | posterior entropy below a threshold | RIPE Atlas anchor mesh as probe matrix; Flock simulators (yes) | strong formally | formal anchor |
| 10 | Active sampling for radio map construction | grid location: received power | one measurement; count or travel distance | none explicit; error curve against budget | RadioMapSeer, Utah POWDER RSS (yes) | strong | sanity benchmark and greedy baselines |
| 11 | mmWave best-beam identification | beam: received power | one beam measurement; training slots | fixed budget or pure-exploration confidence | DeepSense 6G, full 64-beam vector per sample (yes, exact) | strong | sanity benchmark |
| 12 | RF transmitter localization by sequential measurement | candidate measurement location: RSS | move and measure; flight time | estimate confidence or time budget | AFAR challenge on Dryad, POWDER (yes) | strong | sanity benchmark |
| 13 | WAN resilience validation: which failure scenarios break a design | failure scenario: feasible or infeasible | one LP solve; solver time | all scenarios up to f failures classified | Topology Zoo, TeaVaR and ARROW repositories (yes, by construction) | partial | new task instance, computed outcomes |
| 14 | Query-driven telemetry under a budget (Sonata, Stroboscope) | traffic subset: satisfies the query or not | install a counter, refine next window; switch memory and processor load | finest refinement reached | Sonata code; CAIDA passive traces by request (yes) | partial | baseline anchor |
| 15 | Provider outage blast radius (DNS, CDN, CA) | domain: directly dependent, transitively dependent, redundant, not dependent | resolve NS, CNAME and TLS chain; lookups and time | all listed domains classified | Tranco list and fresh measurement; OpenINTEL by agreement (yes) | partial | new task instance, cheap queries |
| 16 | Internet disruption diagnosis workflows from public platforms (ArachNet) | prefix, AS or vantage point: reachable or not | any platform measurement; Atlas credits | LLM-owned | RIPE Atlas, RouteViews, IODA (replayable from archives) | partial | the LLM-owned counterpart of item 2 |
| 17 | Residential outage under weather events (ThunderPing) | residential address: responsive, dropout, reassigned | one ping; pings and vantage points | fixed window around the weather alert | ThunderPing hourly aggregates (per-address raw by request) | partial | closest in spirit, data too coarse |
| 18 | Coverage holes from sparse measurement reports | grid bin: no sample, below threshold, served | none in the papers; batch interpolation | none | Ookla tiles, Vermont drive tests, Lumos5G, POWDER (along roads) | partial | the data semantics match; no loop |
| 19 | RAN KPI root cause per cell | cell, KPI, window: cause class | pull a KPI series; not priced | none | TeleLogs (gated), Colosseum KPM sets without labels | partial | one-shot today |
| 20 | QoE degradation investigation per cell | session or cell by layer: cause | pull one layer's telemetry; not priced | planner decides | Princeton Data Commons release of the IMC 2025 study | partial | QoEReasoner is the nearest LLM design |
| 21 | Channel probing with optimal stopping | channel: quality | probe one channel; time or energy | threshold rule, optimal in closed form | Electrosense PSD traces on Zenodo (yes) | strong, solved | formal anchor only |
| 22 | Misconfiguration detection over configuration partitions (CAP) | configuration partition: misconfigured or not | reveal one partition to the model; prompt size | none | synthetic configurations; real ones not released | partial | small change to a budgeted loop |

## 3. The candidates in detail

### 3.1 BGP hijack or route-leak impact investigation

Papers. Sermpezis, Kotronis, Gigis, Dimitropoulos, Cicalese, King,
Dainotti, "ARTEMIS: neutralizing BGP hijacking within a minute,"
IEEE/ACM Transactions on Networking 2018 [unverified venue]. Holterbach,
Alfroy, Phokeer, Dainotti, Pelsser, "A system to detect forged-origin
BGP hijacks" (DFOH), NSDI 2024 [verified]. Sermpezis et al.,
"Estimating the impact of BGP prefix hijacking," IFIP Networking 2021
[unverified author list]. Alfroy, Holterbach, Krenc, Claffy, Pelsser,
"Measuring Internet routing from the most valuable points" (MVP), IMC
2022 short paper and arXiv 2405.13172 [verified]. Liu, Yang, Chen, Li,
Xu, "The surprising effectiveness of LLMs in BGP security," ICNP 2026
[verified on the accepted list; content unverified].

Problem. For one suspected hijack or leak (a prefix, an origin, a
time), determine which ASes and which vantage points route toward the
attacker, and how large the affected region is.

Mapping to the shape.

| Slot | Filling |
| --- | --- |
| Trigger | one alert: prefix, suspected origin, time |
| Element and outcome | an AS, a collector peer or an Atlas probe; routes to the legitimate origin, routes to the hijacker, no route, not observable from that point |
| Query and cost | read one peer's RIB or update stream for the prefix (free but redundant), or launch one Atlas traceroute (credits, time) |
| Open items | per topological direction from the attacker (customer cone, providers, peers): unread ASes inside the affected boundary, ASes beyond it with fewer than n clean observations, directions with no vantage point |
| Completion | every direction closed or marked "no vantage point" |
| Reference | the full RIB dumps of every RIS and RouteViews peer at that time, read in full |

Public data. RouteViews archive (archive.routeviews.org), RIPE RIS raw
data (data.ris.ripe.net), CAIDA BGPStream, CAIDA AS relationships, RIPE
Atlas public results, DFOH daily inferred cases (dfoh.uclouvain.be),
GRIP event feed (Georgia Tech). The control plane is complete; the data
plane is complete only for probes that existed at the time.

State of the art. ARTEMIS and DFOH detect from all collectors at once.
The 2021 impact paper compares control-plane and data-plane vantage
sets in batch and states that real hijack datasets are scarce. MVP ranks
vantage points once, offline, by dissimilarity. No paper runs a
per-incident adaptive loop with a stop rule.

What the harness adds. The per-incident order of reads, the explicit
open items per direction, and a recall-versus-cost curve against the
full-RIB reference. MVP's static ranking is the greedy baseline; the
outage rule policy (nearest open item first) transfers as "closest AS by
relationship distance first".

Why it ranks first. Real per-query cost, a public and complete
reference, an element set with a genuine "not observable" outcome, an
output that is an analysis for an operator, and no published adaptive
loop. The topic is at home at NSDI and IMC.

### 3.2 Internet edge outage investigation after detection

Papers. Quan, Heidemann, Pradkin, "Trinocular: understanding Internet
reliability through adaptive probing," SIGCOMM 2013 [verified]. Baltra,
Heidemann, "Improving coverage of Internet outage detection in sparse
blocks," PAM 2020 [verified]. Baltra, Song, Heidemann, "Ebb and flow:
implications of ISP address dynamics," PAM 2024 [verified]. Holzbauer,
Strobl, Ullrich, "Tracking Internet disruptions in Ukraine: insights from
three years of active full block scans," IMC 2025 [verified]. Bischof et
al., "Destination unreachable: characterizing Internet outages and
shutdowns," SIGCOMM 2023 [verified]. Baltra, Saluja, Pradkin, Heidemann,
"Understanding partial reachability in the Internet core," NINeS 2026
[unverified].

Problem. Trinocular decides for about 3.4 million /24 blocks whether
each is up or down in each 11-minute round, with a per-block probe cap.
It keeps a Bayesian belief per block, sends one probe, and sends more
(up to 15) only while the belief has not crossed a threshold. Blocks
with too few responsive addresses are reported as "cannot decide", a
third outcome that matches the outage task's distinction between
unqueried, missing data and no coverage.

Mapping to the shape. The per-block decision fills every slot and is
already solved by a numeric rule. The open part is the investigation
after a detection: which neighbouring blocks, prefixes or ASes to
re-probe, whether to widen by geography or by routing, and whether the
event is an outage, maintenance or renumbering. The ANT group does this
by hand and publishes the result as event reports.

Public data. USC/ISI ANT Internet Outage Datasets
(ant.isi.edu/datasets/outage): `outagesdownup` (per-block inferences),
`outages` (per observer), `outageraw` (every probe each observer sent),
quarterly since October 2014, by a free request form. Full-block
surveys S29 to S44 (2009 to 2011) and the Hurricane Sandy survey probe
every address of each block every 11 minutes, which is a full-read
reference. The Ukraine full-block scans (every address every 2 hours
since March 2022) are a second full read; availability is unverified.

What the harness adds. A program-owned investigation over block
statistics with the same open-item structure (inside the boundary, beyond
it, no evidence, edge of the window), scored by cost in probes and
recall against the full-block scans. The Trinocular belief rule is the
baseline for the per-block step; the outage rule policy transfers to
the cross-block step.

Why it ranks second. The shape is exact and the data is complete, but
access is by request and the per-block policy is a strong numeric
baseline, so the contribution must be shown at the cross-block layer.

### 3.3 Emulated network troubleshooting with a program-owned harness

Papers. Wang, Cornacchia, Scazzariello, Caiazzi, Rossi, Centofanti,
Sacco, Galante, Canini, "A network arena for benchmarking AI agents on
network troubleshooting" (NIKA), arXiv 2512.16381, December 2025
[unverified venue]. Tseng et al., "FaulT-Bench: benchmarking network
troubleshooting LLM agents under unreliable user tickets," AINTEC 2026
[verified by ACM DOI; not one of the surveyed venues]. Tseng et al.,
"SADE: symptom-aware diagnostic escalation," arXiv 2605.04530, 2026
[unverified]. Zhou, Ruan, Wang, Fouladi, Yan, Hsieh, Liu, "NetArena:
dynamic benchmarks for AI agents in network automation," arXiv
2506.03231 [unverified]. Riddell et al., "Stalled, biased, and
confused: uncovering reasoning failures in LLMs for cloud-based root
cause analysis," FORGE 2026 distinguished paper [verified].

Problem. Given a ticket on an emulated network (Clos data center,
campus, enterprise WAN, ISP backbone, SDN, Kubernetes, vendor images),
find the faulty device or interface and the root cause by running
show-commands, pings, traceroutes, packet captures and telemetry queries
over MCP tools.

Mapping to the shape. Element: a device or interface, unknown until
inspected. Query: one tool call, with a cost in calls, tokens and
seconds. Reference: the emulator's complete state after fault injection
can be dumped, so "read everything" is exact. Today the agent is a free
ReAct loop: the LLM chooses the tool, reads raw output, and stops by
calling submit. No budget, no program-owned completion check. The
reported localization accuracy of the best model is 68.7 percent and
falls with topology size; the FORGE 2026 study names stalled progress,
arbitrary evidence selection and failure to update beliefs as the
recurring failures.

Public data. github.com/sands-lab/nika (MIT licence), 75 fault types,
1,098 tasks, 900 and more agent trajectories on Hugging Face; NetArena at
github.com/Froot-NetSys/NetArena. Replayable, synthetic.

What the harness adds. The program-owned version of the loop: state
over devices, valid action lists per open item (unread neighbours of a
symptomatic device, interfaces without counters, paths without a trace),
a completion check, caps and typed end reasons, and cost to completion
against the full dump. FaulT-Bench's "no fault present" tickets map to
the no-evidence open item. The opposing position, that less harness is
better, is published ("Free to look, free to reason," arXiv 2610.35767),
so the comparison has a reviewer-ready framing.

Why it ranks third. Public, replayable and already a leaderboard, but
the data is emulated and the failure set is injected, which is a weaker
claim than measured data.

### 3.4 Configuration change impact under a verification time budget

Papers. Fogel et al., Batfish, NSDI 2015 [verified by bibliography].
Beckett, Gupta, Mahajan, Walker, Minesweeper, SIGCOMM 2017 [verified].
Ye, Yu, Zhai, Liu et al., Hoyan, SIGCOMM 2020 [verified]; Yuan et al.,
"New evolution of Hoyan," SIGCOMM 2025 [verified]. Steffen, Gehr,
Tsankov, Vanbever, Vechev, "Probabilistic verification of network
configurations" (NetDice), SIGCOMM 2020 [verified]. Zhang,
Gember-Jacobson, Zuo, Huang, Liu, Li, "Differential network analysis"
(DNA), NSDI 2022 [verified]. Tang et al., Lightyear, SIGCOMM 2023
[verified]. Jiang, Gember-Jacobson, Feamster, CAP, SIGMETRICS 2026
[verified on the accepted list].

Problem. Before a change is pushed, find which (source, destination,
failure scenario) classes change behaviour when checking every class is
too slow for the change window.

Mapping to the shape. Element: an equivalence class of (source,
destination, scenario). Outcome: property holds, changes, unaffected.
Query: one simulation or SMT solve for that class, priced in seconds.
Stop: NetDice already explores failure scenarios in probability order
and stops when the unexplored mass is below a bound, which is an
explicit completion check. Reference: DNA computes the complete
behavioural difference, which is a full read by construction.

Public data. Batfish example networks (github.com/batfish/batfish,
`networks/`), Config2Spec scenarios with real Internet2 configurations
(github.com/nsg-ethz/config2spec), Topology Zoo.

What the harness adds. Choosing which class to simulate next from the
change diff and from classes already found affected, under a time
budget, with recall of affected pairs against the DNA full diff. NetDice
is the sequential baseline.

Caveat. The outcomes are computed, not measured, so a reviewer can ask
why the hidden outcome is hidden at all. The answer is solver time, and
it must be shown on the public networks.

### 3.5 Microservice root cause with budgeted telemetry reads

Papers. Xu et al., "OpenRCA: can large language models locate the root
cause of software failures?" ICLR 2025 [verified]. Wang et al., RCAgent,
CIKM 2024 [verified]. Chen et al., RCACopilot, EuroSys 2024 [verified].
Roy et al., "Exploring LLM-based agents for root cause analysis," FSE
2024 industry [verified]. Bi, Zhang, Li, Wang, Ma, "Free to look, free
to reason," arXiv 2610.35767 [preprint]. Luo et al., "Rethinking tool
design for agentic RCA," arXiv 2610.05009 [preprint]. Lu et al., "Beyond
fault localization: a trajectory-level study," arXiv 2608.21310
[preprint]. Hamadanian et al., "A holistic view of AI-driven network
incident management," HotNets 2023 [verified].

Who owns what in the published systems.

| System | Query choice | Reads raw data | Stop |
| --- | --- | --- | --- |
| RCAgent | LLM (ReAct) | LLM | LLM |
| RCACopilot | fixed handler per alert type | handler | none; one classification |
| OpenRCA RCA-agent | LLM writes code over the telemetry files | LLM through code | LLM |
| "Rethinking tool design" | LLM over 24 tools in three levels | program renders results | LLM |
| HotNets 2023 proposal | LLM proposes tests | open | operator |
| Outage harness | policy, from a valid action list | program | program |

Public data. OpenRCA (github.com/microsoft/OpenRCA; 335 failures, 68 GB
of logs, metrics and traces from the AIOps challenge systems), RCAEval
(735 cases over three microservice systems, Zenodo and Hugging Face),
AIOps Challenge 2020 (github.com/NetManAIOps), ITBench (IBM, live
Kubernetes scenarios). Every benchmark stores the whole telemetry window,
so a full read is a deterministic computation.

Fit. Data, cost and a sequential loop all exist; the missing parts are
program-owned state, a feasible action set with validation, and a
completion check. The evaluation target differs: top-1 root cause, not
the set of affected elements. The trajectory study reports that failed
runs drift and repeat shallow queries, which is evidence for a
program-owned stop. This is the most crowded comparison space and the
best public telemetry, but it is distributed systems rather than
networking, and the contribution would be the harness split itself.

### 3.6 Mobile coverage-claim verification

Papers. Mangla, Showalter, Adarsh, Jones, Vigil-Hayes, Belding, Zegura,
"A tale of three datasets," Communications of the ACM 65(3), 2022
[verified]. Nabi, Wen, Ritter, Hasan, "Red is sus: automated
identification of low-quality service availability claims in the US
national broadband map," IMC 2024 [venue inferred from the DOI prefix].
FCC Broadband Data Collection mobile challenge rules (FCC 20-94, DA
22-528).

Problem. Given a provider's claimed coverage and sparse crowdsourced
points, decide where to drive and test so that a challenge or a rebuttal
reaches the evidence threshold at minimum cost.

Mapping to the shape. Element: an H3 hexagon. Outcome: covered as
claimed, not covered, untested. Query: one test at that hexagon, priced
in travel and tests. Stop: the regulation fixes the minimum tests per
hexagon and the fraction that must fail, which is an explicit completion
rule. Reference: complete only along driven roads.

Public data. FCC National Broadband Map bulk availability data
(coverage polygons and hexagons), Ookla Open Data mobile tiles (AWS open
data registry), Vermont Department of Public Service drive tests per
carrier 2018 to 2022 (geodata.vermont.gov), FCC Measuring Broadband
America mobile records. The raw challenge tests themselves are not
bulk-published.

Fit. Partial, leaning strong: the cost model and the completion rule
exist by regulation, the data is public, and no paper formulates the
sequential where-to-test choice. It is coverage-related, which the
project owner said is not required, but it is the one coverage problem
where the data is public.

### 3.7 Baseline anchors: shapes that already exist with a numeric policy

These problems have the loop, the cost and the stop, and a hand-written
or learned policy that an LLM policy would have to beat. They are the
right related work for the formulation and the right place for an
oracle comparison, not open gaps.

- **Triggered reachability failure isolation.** Katz-Bassett et al.,
  Hubble, NSDI 2008; Reverse Traceroute, NSDI 2010; LIFEGUARD, SIGCOMM
  2012; Javed et al., PoiRoot, SIGCOMM 2013; Vermeulen et al.,
  Internet-scale reverse traceroute, IMC 2022 [all verified]. One trigger,
  a hand-written isolation tree with an explicit stop (one hop and
  direction, or one AS), output for an operator. Hubble monitored 89
  percent of edge address space while issuing 5.5 percent of the probes
  of blanket probing. The on-demand probes are not archived, so replay
  must be rebuilt from RIPE Atlas and CAIDA Ark.
- **Route-query answering under an Atlas budget.** Cunha et al., Sibyl,
  NSDI 2016 [verified]. Explicit rate limits and credits, a per-round
  selection, and an oracle comparison already defined (76 to 81 percent
  of the oracle). RIPE Atlas and Ark are public. The LLM has little to
  add over the learned selector; the problem is a clean baseline.
- **Active diagnosis by adaptive probe selection.** Brodie, Rish, Ma,
  Odintsova, IJCAI 2003; Rish et al., IEEE Transactions on Neural
  Networks 2005; Zheng, Rish, Beygelzimer, UAI 2005 [unverified];
  Natu, Sethi, DSOM 2007 and Telecommunication Systems 2008 [verified];
  Duffield, IEEE Transactions on Information Theory 2006; Dhamdhere et
  al., NetDiagnoser, CoNEXT 2007; Ma et al., IMC 2014 [verified]. The
  formal ancestor: sequential test selection by information gain, stop
  on posterior entropy, 60 to 75 percent fewer probes than a planned
  set. No incident data; the RIPE Atlas anchor mesh is a complete public
  probe matrix on which the formulation can be replayed. The entropy
  greedy is the natural score baseline for the policy seat.
- **Query-driven telemetry under a budget.** Gupta et al., Sonata,
  SIGCOMM 2018; Tilmans et al., Stroboscope, NSDI 2018 [verified].
  Coarse-to-fine refinement over prefixes and windows with an explicit
  switch-memory budget; evaluation replays full packet traces. The
  refinement path is planned from traces, not chosen per incident.
- **Channel probing with optimal stopping.** Chang, Liu, MobiCom 2007
  and ToN 2009 [verified]. Probe at a cost, stop by threshold; optimal
  in closed form. Reference only.

### 3.8 Sanity benchmarks: exact oracles with public data

These problems have the shape, public data that stores every hidden
outcome, and a policy that is already known to be good. They cannot be
paper targets for the LLM policy, but they can test the harness: the
feasible set, the budget, the stop rule and the handoff mechanism all
have an exact answer to compare against.

- **Active sampling for radio map construction.** Shrestha, Romero,
  Chepuri, IEEE Transactions on Wireless Communications 2023; Polyzos et
  al., same journal 2024 [verified]. Uncertainty-driven acquisition with
  a travel cost; error against measurement count. RadioMapSeer (700 city
  maps, 80 transmitters each, full simulated pathloss maps) and the Utah
  POWDER RSS dataset are complete references. The acquisition functions
  are ready-made greedy baselines; the harness would add a decision-tied
  completion check instead of an error curve.
- **mmWave best-beam identification.** Hashemi, Sabharwal, Koksal,
  Shroff, INFOCOM 2018 [verified from the arXiv note]; Va et al., IEEE
  Access 2019 [verified]. DeepSense 6G stores the full 64-beam receive
  power vector per sample, so cost to identify the best beam and regret
  are exact. Bandit pure exploration is the known-good policy.
- **RF transmitter localization by sequential measurement.** AFAR
  challenge data on Dryad (15 real and 15 digital-twin UAV flights with
  ground-truth transmitter position; scored at 3 and 10 minutes), POWDER
  RSS on Zenodo. The scoring rule is already a time-budgeted
  investigation with a spatial feasible set.

### 3.9 Partial fits worth one sentence each

- **WAN resilience validation.** Chang, Rao, Tawarmalani, NSDI 2017;
  Lancet, POMACS 2019 and SIGMETRICS 2020; TeaVaR, SIGCOMM 2019; ARROW,
  SIGCOMM 2021 [all verified]. Scenario space explored by per-scenario LP
  checks; public topologies and the TeaVaR and ARROW repositories give a
  reference by construction; the gain over Lancet's partitioning is not
  obvious.
- **Provider outage blast radius.** Kashaf, Sekar, Agarwal, IMC 2020
  [verified]. One-shot resolution of the top 100K domains; the per-domain
  query is cheap and uniform, so the only budget is time to a stable
  estimate.
- **Internet disruption diagnosis workflows.** Ramanathan, Kang, Han,
  Abdu Jyothi, ArachNet, HotNets 2025 [verified]; Airavat, arXiv
  2602.20924. Same trigger and output as item 2, public platforms, but
  the LLM owns the workflow and there is no budget or completion test.
- **Residential outage under weather.** Schulman, Spring, IMC 2011;
  Padmanabhan et al., SIGCOMM 2019 [verified]. Closest in spirit (one
  trigger, a geographic area, per-address outcomes, output for a human),
  but the public release is hourly aggregates, so no per-element
  reference without requesting the raw pings.
- **Coverage holes from sparse reports.** Braham et al., IEEE
  Transactions on Vehicular Technology 2017 [verified]. The four-way
  outcome matches the outage data semantics; the loop is one-shot
  kriging; public substitutes for operator reports are Ookla tiles,
  Vermont drive tests, Lumos5G and POWDER.
- **RAN KPI root cause and QoE diagnosis.** TeleLogs (arXiv 2507.21974,
  gated dataset), TN-AutoRCA (arXiv 2507.18190), QoEReasoner (arXiv
  2606.01925), Yi et al., IMC 2025 [verified] with a Princeton Data
  Commons release. The KPI-by-cell-and-window interface is the outage
  task's KPI query; the benchmarks are one-shot with the whole log
  visible; QoEReasoner has the program-renders-text split but no budget
  or completion check.

## 4. What the venue inventory shows

Forty-two LLM or agent papers were found at the surveyed venues from
2023 to 2026 (accepted lists of SIGCOMM 2024 to 2026, NSDI 2024 to 2026,
HotNets 2023 to 2025, MobiCom 2024 to 2026, MobiSys 2025 to 2026,
SIGMETRICS 2025 to 2026, ICNP 2024 to 2026, IMC 2025; CoNEXT 2025,
INFOCOM 2026, ICDCS 2024 to 2025 and HotMobile 2024 were not confirmed).
By role: 14 configuration or code generators, 13 diagnosis or RCA
agents, 6 models adapted to networking data, 4 planners or controllers,
5 benchmarks or position papers. Which shape slots they fill:

| Slot | Papers that have it | Papers that lack it |
| --- | --- | --- |
| Incident trigger with a subject | BiAn (SIGCOMM 2025), XiHe and AIDA (SIGCOMM 2026), Hamadanian (HotNets 2023), NIKA, FaulT-Bench, NetArena, ArachNet (HotNets 2025) | configuration generators, NetLLM (SIGCOMM 2024), Borges (IMC 2025) |
| Hidden per-element outcome revealed only by a query | NIKA, FaulT-Bench, NetArena, CAP (SIGMETRICS 2026), ArachNet | BiAn, AIDA (all logs given up front) |
| Explicit query cost or budget | none as a design element; BiAn reports dollar cost; Mondal (HotNets 2023) bounds verifier trials | all others |
| Program-owned state, feasible actions, validation | Confucius (SIGCOMM 2025), MeshAgent (SIGMETRICS 2026), Mondal 2023 and Clarify (HotNets 2025), BiAn's staged pipeline | the benchmark agents (free ReAct) |
| Program-owned completion check | BiAn only (entropy early stop after stage one) | every other paper: the LLM or a step cap stops |
| Replayable public data with a computable reference | NIKA, FaulT-Bench, NetArena, NetConfArena (ICNP 2026), NetConfEval (CoNEXT 2024), CAP in part | BiAn, XiHe, AIDA, Confucius, NetAssistant (operator-only) |
| Output is an analysis for a human | BiAn, XiHe, AIDA, Hamadanian, ArachNet, NIKA | generators, NetLLM |

No paper at these venues combines a program-owned budget, a
program-owned completion check and a public replayable reference. The
closest design is BiAn (Alibaba, SIGCOMM 2025): program-owned candidate
selection (a fixed top-6 from monitoring), scoring, and an entropy early
stop, with a fine-tuned mid-size text model; it has no per-query cost
and no sequential loop, and its data is internal. The closest public
substrates are the emulator benchmarks. The position against which this
project's design argues is published twice: "Free to look, free to
reason" (less harness is better) and "Stalled, biased, and confused"
(unconstrained agents stall and pick evidence arbitrarily). The outage
setting answers the disagreement with a measurement, cost to completion
against a full read, which neither paper has.

## 5. Recommendation

Ranked by fit, public data, and whether the policy seat is an open gap
rather than a solved numeric problem:

| Rank | Problem | Why | Main risk |
| --- | --- | --- | --- |
| 1 | BGP hijack or route-leak impact investigation (3.1) | real per-query cost, complete public control-plane archive, genuine "not observable" outcome, no adaptive per-incident loop published, MVP as greedy baseline, home venues NSDI and IMC | data-plane half only partly replayable; the affected set must be defined from RIB data, not from a label |
| 2 | Internet edge outage investigation after detection (3.2) | exact shape, raw probes and full-block scans, the post-detection layer is manual today | data by request; the per-block Bayesian rule is a strong baseline, so the gain must be shown at the cross-block layer |
| 3 | Emulated troubleshooting on NIKA (3.3) | public, replayable, existing leaderboard, current agents unbudgeted with LLM-owned stop, both sides of the harness argument already in print | emulated data and injected faults |
| 4 | Configuration change impact under a time budget (3.4) | reference by construction, public configurations, NetDice as the sequential baseline | computed rather than measured outcomes |
| 5 | Microservice RCA with budgeted reads (3.5) | best public telemetry, most comparison systems | not networking proper; target is one root cause, not an affected set |
| 6 | Mobile coverage-claim verification (3.6) | public data, regulatory stop rule, unformulated | coverage-related; reference only along driven roads |

Before any of these, run the harness on one sanity benchmark (3.8),
DeepSense 6G beam identification or RadioMapSeer sampling, where the
optimal policy and the oracle are exact. That test checks the feasible
set, the budget, the stop rule and the handoff mechanism with no
domain argument, and it costs one data download.

What transfers from the outage harness to the top three, slot by slot:

| Outage concept | BGP impact | Edge outage after detection | NIKA troubleshooting |
| --- | --- | --- | --- |
| down cell, outage time | prefix, origin, time of the alert | the first block that went down, round | ticket and the named symptom |
| grid location | AS, collector peer, Atlas probe | /24 block, address | device, interface |
| no sample / not covered / covered | not observable / routes to victim / routes to hijacker | too sparse / up / down | not inspected / healthy / faulty |
| direction bin | AS-relationship direction (customers, providers, peers) | geography, prefix, origin AS | hops from the symptomatic device |
| boundary F_b | farthest AS seen routing to the hijacker | farthest affected block in a direction | farthest faulty device from the symptom |
| beyond item, 10 clean samples | n clean vantage points beyond the boundary | n up blocks beyond the boundary | n healthy neighbours beyond the boundary |
| KPI baseline | prior RIB state for the same peers | prior-week block state | counters before the fault |
| cost in locations | collector reads, Atlas credits | probes | tool calls |
| reference | full RIB dumps of every peer | full-block scan | full emulator state dump |

## 6. Problems set aside for operator-only data

These have the shape or part of it but no public data, so they are
positioning references, not task candidates: sleeping-cell detection and
cell outage compensation (ISWCS 2009, VTC 2011, DRCN 2015, IEEE
Transactions on Vehicular Technology 2016); energy-saving cell switch-off
with a backup check (Martínez-Durive et al., INFOCOM 2025 [verified]);
data center probing plans (Pingmesh, SIGCOMM 2015; NetBouncer, NSDI
2019; deTector, ATC 2017; 007, NSDI 2018; Everflow, SIGCOMM 2015);
dependency-graph localization (Sherlock, SIGCOMM 2007; Gestalt, ATC
2014); gray failure (HotOS 2017, Panorama OSDI 2018, Deepview NSDI 2018,
the Abstention Protocol OSDI 2026); incident triage (Scouts, SIGCOMM
2020); production LLM systems (BiAn, SIGCOMM 2025; XiHe and AIDA,
SIGCOMM 2026; NetAssistant, NSDI 2024; Confucius, SIGCOMM 2025); optical
failure diagnosis (IMC 2016, IMC 2022); enterprise Wi-Fi diagnosis
(MobiCom 2004, NSDI 2007, SIGCOMM 2007, MobiCom 2013); retroactive trace
retrieval (Hindsight, NSDI 2023). Topology discovery (Doubletree,
SIGMETRICS 2005; Yarrp, IMC 2016; Diamond-Miner, NSDI 2020) and path
change tracking (DTrack, SIGCOMM 2011) have public Ark data but no
incident and no completion, so they are set aside on shape.

## 7. Items to verify before citing

ARTEMIS ToN 2018 venue; the author list of the IFIP Networking 2021
hijack-impact paper; Zheng, Rish, Beygelzimer UAI 2005; NIKA's venue
(one result tied it to ICNP 2026, but it is not on the accepted list);
Nabi et al. IMC 2024 (venue inferred from the DOI prefix); Hashemi et
al. INFOCOM 2018 in the proceedings; Metis (TMA 2022); availability of
the Ukraine full-block scans and of the RIPE Atlas probe connection
logs; the exact ANT data use conditions; Rela SIGCOMM 2024; Campion NSDI
2021; the Baltra et al. NINeS 2026 paper. Venues not confirmed in the
inventory: CoNEXT 2025, INFOCOM 2026, ICDCS 2024 and 2025, HotMobile
2024, NSDI 2026 fall.
