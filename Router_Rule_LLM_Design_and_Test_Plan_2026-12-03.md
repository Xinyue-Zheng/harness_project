# A router between the rule policy and the LLM policy: framing, design options, and a test plan for next week

Date: 2026-12-03. Written for the project owner, for the meeting of the week of 2026-12-08.

Status: proposal. Nothing in this file is implemented. The related work in section 7 was collected on 2026-12-03 from abstracts and full texts; items marked "verify" were not read in full.

## 1. The observation and the question

The rule policy (nearest-first, and the greedy scores) completes the easy cases at a cost the LLM policy does not beat, and costs no model time. On some harder cases the LLM policy does better. The advisor's proposal: do not choose one policy for all cases; put a router in front of both, and tune the router offline from logged runs.

In the literature this is a known problem with a name: **per-instance algorithm selection** (Rice 1976). A portfolio of algorithms, a selector that maps instance features to one algorithm, and a selector trained from logged performance of every algorithm on every instance (SATzilla, Xu et al. 2008). With two algorithms and a cost per wrong choice, the selector is a cost-sensitive binary classifier (SATzilla2012), which is the same object as **learning to defer** with a deferral cost (Mozannar and Sontag 2020). The LLM-routing papers of 2024 (Hybrid LLM, RouteLLM, RouterBench) are the same idea with {small model, large model} as the portfolio. The outage router is {rule, LLM} as the portfolio, with a hand-designed greedy policy as the cheap arm, which no routing paper found uses.

Two consequences follow from that framing and should shape the week:

1. **A router can only pay when the two policies are complementary.** The first number to produce is the gap between the single best policy and the per-case best policy on the logged cases. If the gap is small, the honest result is "no router can help here", and the survey literature treats that as a legitimate finding (Kerschke et al. 2019). If it is large, the gap is the headroom every later router is measured against.
2. **The router's own cost counts.** A case-level router that reads only initialization facts costs nothing. A router that needs the first k rule queries, or an LLM call, spends budget that must be charged (van der Blom and Vermetten 2026; Hybrid LLM's latency table).

## 2. Three places a router can sit

```
                     ┌──────────────┐
   initialization ──►│  A: case     │── rule ─────────────────────────► run with the rule
      s_0            │  router      │── LLM  ─────────────────────────► run with the LLM
                     └──────────────┘
                                          ┌──────────────┐
   initialization ── rule for k rounds ──►│  B: cascade  │── stay ──► rule continues
      s_0 ... s_k                         │  router      │── hand over ► LLM from s_k
                                          └──────────────┘
                     every round t:  ┌──────────────┐
                     s_t ───────────►│  C: step     │── rule chooses a_t   (default)
                                     │  router      │── LLM chooses a_t    (trigger fires)
                                     └──────────────┘
```

| Variant | Decides on | Features it can use | Training points | LLM cost saved on easy cases | How it is evaluated offline |
|---|---|---|---|---|---|
| A, case router | the whole run, at s_0 | initialization facts only: down sectors and sites, activity areas and their locations inside the window, ring-probe sample rate, lower bound on remaining cost against the budget, road corridors, land-use mix | one per case (few) | all of it | replay of the two logged runs per case; no new calls |
| B, cascade | once, after k rule rounds | everything in A, plus what the first k rounds showed: sample rate observed, boundary moved or not, open items grew, first rejection | one per case | all but k rounds | the logged rule run gives rounds 1..k; the LLM branch from s_k needs re-execution |
| C, step router | every round | the rule's own candidate scores (margin between the best two), open-item growth since last round, lower bound versus remaining budget, the rule's action rejected, no new covered location in the last m rounds, disagreement among k LLM samples | many per case (rounds) | most of it: the LLM runs only on triggered rounds | re-execution from each triggered state; the stored data source makes this exact and cheap |

Variant C is the closest to published designs: LLM-Assist (Sharan et al. 2024) runs a rule planner by default and calls the LLM planner only when the rule planner's own scores fall below a threshold; STEER (Lee et al. 2025) routes single reasoning steps on the small model's confidence with no trained router. Variant A is the SATzilla design. Variant B is "cascade routing" (Dekoninck et al. 2024), where the features of the router are themselves paid.

Recommendation: do A and C, skip B. A is nearly free to evaluate and answers the advisor's question directly. C has enough decision points to learn from a handful of cases, and it is where the LLM's value, if any, is most likely to show: on the rounds where the rule has no good option. B adds a parameter k with no extra insight.

## 3. What "offline tuning" means here

The environment is a deterministic query engine over stored data. Any policy can be re-run from any recorded state of any case, and only the LLM calls cost anything. Offline tuning therefore has an exact form that the LLM-routing literature does not have (the Replay Gap paper, Gonuguntla 2026, reports that log-stitching replay of model switches mispredicts outcomes in coding agents; re-execution avoids that):

1. **Case router (A).** From the logged rule run and the logged LLM run of every case, compute the cost of each and the per-case best. Fit a one-parameter rule (a threshold on one initialization feature) on all cases but one; apply it to the held-out case; sum the costs. Report the closed gap, SBS recomputed per fold, and the same procedure with shuffled labels as a control (Petelin and Cenikj 2025 show that leave-instance-out can be gamed by uninformative features).
2. **Step router (C).** For every round of every logged run, compute the trigger features from `state_before`. For the rounds where a trigger fires, re-execute the LLM policy from that state (one branch per candidate trigger threshold) and record the cost to completion from there against the rule's cost from the same state. Fit the trigger threshold to maximize the summed gain minus the LLM seconds charged. Leave one case out as above.

Both fit inside the outer loop of the harness-evolution proposal (the efficiency track): logged runs in, a tuned router parameter out, previous version kept as a copy.

## 4. The cost measure the router optimizes

The formulation of 2026-11-17 already defines it: `u_loc * locations + u_kpi * cells + u_time * seconds`, subject to the three limits, with completion required. Two things must be fixed before any router number is computed:

- A run that does not complete needs a penalty, as PAR10 penalizes timeouts in algorithm selection. Otherwise a policy that stops early looks cheap. Report two settings (penalty factor 2 and 10, or the budget itself as the cost of an incomplete run), because the choice can change which policy is the single best.
- `u_time` decides how much the LLM's seconds weigh. Report the router with `u_time = 0` (locations only) and with the project's unit cost, because the easy-case saving of a router is mostly time.

The second objective of the formulation, reportable impact under a limit, stays as a secondary column.

## 5. The test plan for next week, in order

Each step produces one artifact for the meeting. Steps 1 to 3 need no model call and use the runs that exist. Steps 4 and 5 need LLM calls on the internal endpoint.

| Step | What | Needs | Artifact | What it shows |
|---|---|---|---|---|
| 1 | **Oracle table.** For every case with a logged rule run and a logged LLM run: cost of each under the measure of section 4, two penalty settings; SBS, VBS, gap; the random-mix line (any fixed fraction of cases sent to the LLM gives a point on the segment between the two policies; a router must beat the segment, RouterBench's "Zero" baseline) | the result tables already produced by `quick_table.py` and `table.py`, plus seconds and end reason | one table, one scatter: rule cost against LLM cost per case, diagonal marked | whether a router can help at all, and by how much at most |
| 2 | **Feature table at s_0.** For every case: the initialization features of section 2 computed from `state_00` (or the geography and probe files). Mark which policy won. Try each feature as a one-threshold router, leave-one-case-out, with the shuffled-label control | stored `state_00` files; a short script | one table: feature, threshold, closed gap, control gap | whether easy and hard cases are separable before any query |
| 3 | **Divergence analysis.** For every round of each logged LLM run, run the rule policy on `state_before` (a function call, no model) and compare its action with the LLM's. Mark divergent rounds. For each divergent round, record the open-item count before and after, the lower bound against the remaining budget, the rule's score margin, and the covered locations found in the next rounds | the rule package's selection function and the stored `steps/step_NN/state_before.json` | one table per case: divergent rounds with their features; one summary: at which kinds of rounds the LLM's choice led to more covered-found | the trigger candidates for the step router, with evidence instead of intuition |
| 4 | **Step router prototype.** Rule by default; the LLM decides the round when a trigger from step 3 fires; everything else unchanged. Run on the same cases | a copied package (per the project's rule for variants), LLM calls on triggered rounds only | the oracle table of step 1 with one more row per case: step router cost, LLM rounds used, seconds | whether a router beats both policies and the random-mix line, and at what LLM usage |
| 5 | **Trigger threshold sweep, if time allows.** Two or three thresholds of the one trigger that step 3 ranked first, leave-one-case-out | re-execution from triggered states | one curve: cost against the fraction of LLM rounds, with the two policies as endpoints (RouteLLM's CPT view) | how much LLM is needed to recover how much of the gap |

If only steps 1 to 3 are done by the meeting, that is a complete report: the headroom, whether it is predictable at s_0, and where in a run the LLM earns its cost. Step 4 then has a design that follows from the data rather than from a guess.

### 5.1 How to read the result honestly

- With n cases below ten, the interval on the closed gap will include zero. The claim to make is about the oracle gap and the per-case pattern, with paired differences per case and exact intervals, not CLT error bars (Bowyer et al. 2025; Miller 2024).
- Synthetic cases can add instances, but a router trained and tested on near-duplicate synthetic scenarios scores too well. Group them by scenario family and leave one family out (the BBOB precedent in Kerschke et al. 2019).
- Do not define "easy" by the outcome. A feature that is only known after the run is not a router feature.
- Charge the router. For C, the LLM seconds of triggered rounds; for a router that samples the LLM k times to measure disagreement, k calls.

## 6. What the router changes in the harness, and what it does not

- The policy seat gets a third occupant: `router(state, history) -> rule | LLM`, called before the policy of the round. For A it is called once; for C every round. The validator, execution, State update, completion check and caps do not change. This keeps the comparison to one variable, as the baselines did.
- The step record gains one field: which policy chose the round, and the trigger values. The run record gains the router version and its parameters.
- Per the project's rule for variants: the router is a copy of the current harness package with the seat changed, not a flag inside it.

## 7. Related work, grouped by what it supports

| Thread | Work | What it gives us |
|---|---|---|
| Framing | Rice (1976), "The Algorithm Selection Problem", Adv. Computers 15 | the selector mapping instance features to one of a portfolio |
| Framing | Xu, Hutter, Hoos, Leyton-Brown (2008), SATzilla, JAIR 32, arXiv:1111.2249; SATzilla2012 (cost-sensitive pairwise classifiers) | empirical hardness models trained from logged runs; with two arms, a cost-sensitive binary classifier |
| Framing | Kerschke, Hoos, Neumann, Trautmann (2019), "Automated Algorithm Selection: Survey and Perspectives", Evol. Comp. 27(1), arXiv:1811.11597 | SBS, VBS, closed gap; selectors need complementarity and cheap features; leave-one-group-out |
| Framing | Lindauer, van Rijn, Kotthoff (2019), "The Algorithm Selection Competitions 2015 and 2017", AIJ, arXiv:1805.01214 | closed gap as the official metric; many selectors do not beat SBS |
| Framing | Mozannar, Sontag (2020), "Consistent Estimators for Learning to Defer to an Expert", ICML, arXiv:2006.01862 | deferral with a cost reduces to cost-sensitive learning |
| LLM routing | Ding et al. (2024), "Hybrid LLM", ICLR, arXiv:2404.14618 | router trained from per-query quality gaps; "easy" is relative to the pair; check gap correlation before transfer |
| LLM routing | Ong et al. (2025), "RouteLLM", ICLR, arXiv:2406.18665 | PGR and CPT(x%) metrics; off-distribution routers near random |
| LLM routing | Hu et al. (2024), "RouterBench", arXiv:2403.12031 | offline router evaluation on a fixed log; Oracle and random-mix ("Zero") bounds; most routers do not beat Zero |
| LLM routing | Dekoninck et al. (2024), "A Unified Approach to Routing and Cascading", arXiv:2410.10347 | cascade routing: features that are themselves paid |
| LLM routing | Chen, Zaharia, Zou (2023), FrugalGPT, arXiv:2305.05176; Aggarwal et al. (2024), AutoMix, NeurIPS, arXiv:2310.12963 | post-generation escalation on a judged score; the judge's cost counts |
| Step-level | Sharan et al. (2024), LLM-Assist, arXiv:2401.00125 (verify authors) | rule planner by default, LLM only when the rule's own scores fall below a threshold |
| Step-level | Lee et al. (2025), STEER, arXiv:2511.06190 | route single steps on the cheap model's confidence, no trained router |
| Step-level | Wang et al. (2025), Difficulty-Adaptive Self-Consistency, NAACL Findings, arXiv:2408.13457; TrACE, arXiv:2604.08369 | sample disagreement as a free difficulty signal |
| Offline evaluation | Li, Chu, Langford, Wang (2011), replay evaluation, WSDM, arXiv:1003.5956; Dudik, Langford, Li (2011), doubly robust, ICML, arXiv:1103.4601 | what logged decisions can and cannot estimate |
| Offline evaluation | Gonuguntla (2026), "The Replay Gap", arXiv:2608.08239 | per-step switching must be re-executed, not stitched from logs; our environment allows exact re-execution |
| Feature cost | van der Blom, Vermetten (2026), arXiv:2605.04954 | charge feature computation to the budget |
| Pitfalls | Petelin, Cenikj (2025), arXiv:2505.07750; Kassem et al. (2025), "How Robust Are Router-LLMs?", arXiv:2504.07113 | leave-instance-out can be gamed; routers decide by category |
| Small n | Bowyer, Aitchison, Ivanova (2025), ICML position, arXiv:2503.01747; Miller (2024), arXiv:2411.00640 | paired differences, exact intervals, report n |
| Greedy grounding | Golovin, Krause (2011), Adaptive Submodularity, JAIR 42, arXiv:1003.3967 | when adaptive greedy is near-optimal; the router question is where that condition fails |
| LLM for sequential queries | Hu et al. (2024), Uncertainty of Thoughts, NeurIPS, arXiv:2402.03271; Choudhury et al. (2026), BED-LLM, ICLR, arXiv:2508.21184 | LLM query selection as approximate information gain; wins when the generative model is poorly specified |
| Alternative | Liu et al. (2024), EoH, ICML, arXiv:2401.02051; Ye et al. (2024), ReEvo, NeurIPS, arXiv:2402.01145; Novikov et al. (2025), AlphaEvolve, arXiv:2506.13131; Wu et al. (2025), TN-AutoRCA, arXiv:2507.18190 | the LLM improves the rule offline instead of running at inference time; TN-AutoRCA does this in telecom |
| Telecom | Roy et al. (2024), arXiv:2403.04123; TeleLogs, arXiv:2507.21974 (verify); arXiv:2601.07342 | LLM agents replace rules in incident analysis; none routes between a rule and an LLM |

Positioning sentence for the slide: per-instance selection between a rule policy and an LLM policy over paid queries, tuned offline by exact re-execution on stored data, has no precedent found in telecom or in the LLM-routing literature; the closest designs are LLM-Assist (rule first, LLM on hard steps) and RouterBench (offline router evaluation on logs). This is the absence of evidence from about 25 searches, not a systematic review.

## 8. Decisions needed before the work starts

1. Which cases count: the real cases with both a rule run and an LLM run under the same harness version and the same limits. Runs under different harness versions are not comparable for the oracle table.
2. The penalty for incomplete runs and the value of `u_time` (section 4).
3. Whether the step router may also fire the LLM on a round where the rule's action was rejected by the validator. That is the cheapest trigger and the most defensible: the rule had no valid move.
