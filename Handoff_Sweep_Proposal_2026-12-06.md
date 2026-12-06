# Handoff sweep: a one-day test for the step router

Date: 2026-12-06. Written for the project owner. This proposal follows the router proposal of 2026-12-03 and the literature review by method group of 2026-12-04. It picks the step router over the case router, defines one test that runs on the runs you already have, and lists the steps after it.

## 1. The observation that decides the router position

The LLM policy spends a few early queries on sparse, far locations and finds coverage that the nearest-first rule never reaches. The rule then expands cheaply from what it knows. Three consequences:

- A case router at the first state has to predict whether far coverage exists before any query. That is the hidden quantity. The features available at the first state are geometry and land use, and land use is not a proxy for coverage (handoff of 2026-09-29, section 3). A case router would guess islands from maps.
- The evidence the router needs is bought by probing. After a few sparse queries, "did we find coverage beyond the rule's reach" has a program-computed answer. In algorithm selection this is a probing feature (SATzilla: a short run of the solver is itself a feature). Here the probe is a sparse coverage query.
- The step router learns from every round, so ten cases give a few hundred labelled decisions. The case router gets one label per case.

The design that follows is phased: the LLM runs the exploration phase, the rule runs the expansion phase, the program decides the handoff.

## 2. The handoff sweep

Every LLM run stores one Step per round with the State after that round: queried locations, found coverage, remaining budget. The rule is deterministic and the environment replays exactly. The LLM run at temperature 0 is deterministic too.

```
LLM run on case c:   s0 --r1--> s1 --r2--> s2 --r3--> s3 ... --rN--> sN

k = 0:   rule from s0 ............................ (pure rule)
k = 1:   LLM r1, then rule from s1
k = 2:   LLM r1 r2, then rule from s2
...
k = N:   LLM r1 .. rN ............................ (pure LLM)
```

For each k, record the cost (locations queried) and the quality (the metric already computed against the reference: covered locations found, no-backup locations found, reportable impact) of the combined run. The result per case is one curve with N+1 exact points and a best k. No new LLM calls are needed; the first k rounds are already recorded. The rule continues from a stored State the same way the checkpoint resume continues the loop.

Precondition: the rule must expand from every found coverage location, not from the down cell only. If the rule package builds its candidate set from the down cell outward, change the candidate set first, otherwise the handoff cannot use what the LLM found.

Limits: the sweep covers one switch, from LLM to rule, along the LLM's own trajectories. It says nothing about calling the LLM back when the rule stalls, and nothing about trajectories the LLM never produced.

## 3. What to do in one day

Three results in this order; each stands on its own.

| Step | Needs | Output | What it shows |
| --- | --- | --- | --- |
| 1. Oracle table | existing runs, no code | per case: cost, quality, winner for rule and LLM | neither policy wins everywhere; the reason a router exists |
| 2. Discovery analysis | analysis script over existing runs | per case: coverage found by the LLM and not by the rule, with the round index and the distance from the down cell; histogram of the round index | whether the LLM's advantage is early exploration |
| 3. Handoff sweep | rule-from-State plus a loop over k | per case: quality-cost curve with pure rule and pure LLM marked; table of best k | whether a fixed handoff after k rounds beats both policies |

If time remains: the rule with a fixed probe phase, one query per far area before expansion. It answers whether the LLM's probing beats a fixed sparse pattern. If it is not run, name it on the slide as the next baseline, because it is the question a reviewer asks.

The claim for the talk: both policies have cases they win; the LLM wins by early exploration; a handoff after k rounds captures most of the gain on these cases with no learned model. The learned step scorer and the budget-aware policy are named as next rungs, not claimed.

## 4. What the sweep brings

1. An exact upper bound for any single-switch step router. The best k per case is the virtual best of the two policies combined once. Every later router is measured against it.
2. The first router, with no learned part. If the best k is similar across cases, "LLM for k rounds, then rule" is the group 4 schedule and the baseline every later design must beat.
3. Labels for a learned router. Each point of each curve is a decision at a State, continue with the LLM or hand off, with exact cost for both. The difference is the regret. Ten cases with ten rounds give about a hundred labelled decisions with exact regret.
4. A test of the exploration story. If the hybrid at small k matches the pure LLM at much lower cost, the phased design is right. If no k beats both pure policies, the policies differ throughout the run and the phased design is wrong.

## 5. Steps after the sweep

| Step | Method group | Input | Decision it answers |
| --- | --- | --- | --- |
| A. Condition instead of fixed k | 4, cheap first with a signal | the States at the best k across cases | which program-computed fact marks the handoff, for example "the last m probes found no new coverage seed"; validated leave-one-case-out |
| B. Rule with a probe phase | 8, remove the router | the rule package plus a fixed sparse probe | whether exploration alone, without the LLM, closes the gap |
| C. Learned step scorer | 2, cost-weighted classifier | the per-round regret labels from the sweep, over the counts the context already renders | whether a learned trigger beats the condition from A; grouped cross-validation by case |
| D. Both directions, budget aware | 6, sequential decision | more cases from background LLM runs | rule first with an LLM call-back when the frontier stalls; a policy over the small state |
| E. Distilled rule | 8 | the LLM's probing decisions | whether a router is still needed once the rule has learned to probe |

Step B decides between two papers: a router paper if the hybrid beats both policies and the probe-enabled rule, or an exploration paper if the probe-enabled rule matches the LLM.

## 6. How the group 1 and group 2 labels map here

- FORC (group 1): predict pass or fail quality per candidate, take the cheapest candidate predicted to pass. Cost is never predicted. The predictor is DistilBERT because the instance is text; here the instance is a handful of program-computed numbers, so a logistic model or a single threshold plays the same role.
- Hybrid LLM (group 2): the label is "the small model is good enough", estimated from repeated runs, with a slack t so that the label is not always zero. Here the small model is the rule, the large model is the LLM, the rule is deterministic, and the LLM at temperature 0 is deterministic, so one run of each gives the label; t stays as the one knob.
- The decisive point: cost alone sends every case to the rule. The label must be a quality gap at matched cost, and the reference result is computable from the full data, so the gap is a program-computed number, not a text score or a human vote.
