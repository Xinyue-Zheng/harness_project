# How a router can be designed: the eight method groups, with the literature behind each

Date: 2026-12-04. Written for the project owner. This file replaces the taxonomy view of `Router_Methods_Survey_2026-12-04.md` with a view by design idea: each group is one way to decide between the rule policy and the LLM policy. The survey stays as the reference for citations and reading status.

The router's job in one line: given what is known at decision time, choose the rule or the LLM so that the expected cost to complete the investigation, with LLM time included, is lowest.

Every method group answers the same three questions in a different way:

1. **What does the router look at** (the decision-time information)?
2. **What does it compute from it** (the decision rule)?
3. **What is it fitted on** (the training signal)?

The eight groups, in one table, then one section each.

| Group | The idea in one sentence | Looks at | Decision rule | Fitted on | Case router (A) | Step router (C) |
|---|---|---|---|---|---|---|
| 1 Predict each policy's cost | estimate how much each policy would cost here, take the cheaper | instance or state features | argmin of predicted cost | both policies' costs on past cases | weak at n under 30 | usable with step features |
| 2 Classify the instance | learn directly whether this is a "rule case" or an "LLM case", weighting mistakes by what they cost | features | classifier output, cost-weighted | winner labels and cost gaps | the standard selector; needs tens of cases | the standard step router; thousands of steps exist |
| 3 Decide by similarity | do what worked on the most similar past cases | features or an embedding | vote or cost average over k neighbours | the performance table of past cases | the best fit at small n | works over states too |
| 4 Cheap first, escalate on a signal | always start with the rule; hand over when a program-computed signal says the rule is in trouble | the rule's own scores and the run's progress | threshold on the signal | a threshold tuned on replay | as a schedule: rule, then LLM if the check fails | the main design in driving, robotics and AIOps |
| 5 Gate with a guarantee | same as group 4, but the threshold is set so the rule's failure rate is provably bounded | a calibrated score | conformal or Clopper-Pearson threshold | a calibration set with "rule was acceptable" labels | bound loose at n under 50 | good: hundreds of step labels |
| 6 Learn the switching as a sequential decision | treat "rule or LLM at each round" as its own control problem with a budget | a small state: progress, budget left, score bucket | a learned policy | reward from replayed branches | not applicable | the most expressive step router; keep it tabular |
| 7 Ask the LLM itself | let the LLM say how hard the case or round is, or read its internal confidence | the LLM's confidence, log-probabilities or hidden states | threshold on the LLM's signal | step labels for calibration | costs an LLM call to avoid an LLM call | only if the rule's own signal is uninformative |
| 8 Remove the router | distil the LLM into a rule, or evolve the rule with the LLM, so one policy serves every case | the LLM's decisions, or a fitness on replay | none at inference | LLM labels on visited states, or replay fitness | replaces the router | replaces the router; keeps a fallback gate |

---

## Group 1. Predict each policy's cost, take the cheaper

**Idea.** Fit one model per policy that predicts its cost on an instance from cheap features, then route to the policy with the lower prediction. The decision is the comparison of two numbers.

**Where it comes from.** Empirical hardness models for SAT and combinatorial auctions: Leyton-Brown, Nudelman, Shoham, JACM 2009; the 2014 CACM survey by Leyton-Brown, Hoos, Hutter, Xu; the SATzilla 2008 version (Xu et al., JAIR 32). Hutter et al., "Algorithm runtime prediction", AIJ 2014, arXiv:1211.0906, found random forests the most reliable regressor and that forward selection usually keeps under five features. Run2Survive (Tornede et al., ACML 2020, arXiv:2007.02816) extends this to costs cut by a cap, which is the case for runs that stop at the budget. In LLM routing the same idea appears as FORC (Šakota, Peyrard, West, WSDM 2024, arXiv:2308.06077), which predicts cost and quality per candidate model and then assigns under a budget.

**What it needs.** Both policies run on every training case, and features known before the choice. The predictions must be good on the cases where the two policies are close, which is where the regressors are least accurate.

**For this project.** At 10 to 30 cases two regressors overfit; the method becomes usable with generated cases (group 3 of the survey's ladder). At the step level, a regressor of "cost to complete from here" per policy is possible but group 2 is the simpler object.

## Group 2. Classify the instance, with mistakes weighted by their cost

**Idea.** Skip the cost prediction and learn the choice directly: a classifier that outputs "rule" or "LLM", trained so that a wrong choice on a case where the gap is large costs more than on a case where the gap is small.

**Where it comes from.** SATzilla2012 (Xu, Hutter, Shen, Hoos, Leyton-Brown, 2012): one cost-sensitive decision forest per solver pair, each training instance weighted by the runtime it would lose; with two policies this is a single weighted binary classifier. The same object appears in machine learning as learning to defer: Mozannar and Sontag, ICML 2020, arXiv:2006.01862, give a consistent surrogate loss for "predict or defer to the expert" with a deferral cost; Mao, Mohri, Zhong extend it to several experts (ICML 2025, arXiv:2506.20650); arXiv:2410.15761 applies it to routing among LLMs with a cost term. The LLM-routing routers of 2024 are classifiers of this kind: Hybrid LLM (Ding et al., ICLR 2024, arXiv:2404.14618) trains a text encoder to output the probability that the small model is at least as good; RouteLLM (Ong et al., ICLR 2025, arXiv:2406.18665) trains win-probability models from preference pairs; AgentRouter (Paul and Nandy, 2026, arXiv:2609.22951) trains a 12M-parameter classifier over the trajectory prefix to choose a model tier per step from 50k labelled steps.

**What it needs.** Winner labels with their gaps. Enough labels of the minority class. At the case level that is tens of cases; at the step level the labels are per-step regrets, which replay can produce.

**For this project.** The natural method for the step router (S2 in the survey): a logistic model or shallow boosted trees over the counts the program already renders, weighted by per-step regret, validated with grouped cross-validation by case. For the case router it is the method to grow into once generated cases exist.

## Group 3. Decide by similarity to past cases

**Idea.** No model is fitted. The router finds the k past cases most similar to the current one and does what was cheaper on them. Similarity is in a feature space or an embedding space.

**Where it comes from.** SUNNY (Amadini, Gabbrielli, Mauro, TPLP 2014; sunny-as2, JAIR 2021, arXiv:2009.03107): kNN over instance features; the neighbours' outcomes also produce a schedule of solvers with time slices. ZeroFolio (Szeider, 2026, arXiv:2604.19753): the raw instance text embedded by a pretrained model, weighted kNN, beating a hand-feature random forest on 9 of 11 ASlib scenarios. For LLM routing, Lee, arXiv:2505.12601, shows a tuned kNN over query embeddings matches or beats learned routers because correctness is local in embedding space and kNN has lower sample complexity. ISAC (Kadioglu et al., ECAI 2010) is the clustering version.

**What it needs.** The performance table of past cases and a distance that reflects difficulty. Nothing else. k is tuned leave-one-out.

**For this project.** The best fit for the case router at 10 to 30 cases, because it has no parameters beyond k and degrades gracefully. It also gives the schedule of group 4 for free: the neighbours' rule costs set how long to let the rule run before handing over. At the step level, kNN over the rendered context's embedding is a reasonable alternative to the classifier of group 2.

## Group 4. Run the cheap policy first, escalate on a signal

**Idea.** Do not predict anything in advance. Start with the rule, and hand over to the LLM when something observable says the rule is in trouble. The router is a condition, not a model. Three kinds of signal exist: the rule's own scores (its top candidate is weak, or its top two are close), the run's progress (open items grew, no new covered location for m rounds, the rule's action was rejected), and the completion check (the rule finished its budget and the check still fails).

**Where it comes from.** In algorithm selection this is a schedule: aspeed (Hoos, Kaminski, Lindauer, Schaub) computes a static "run A for t, then B" that minimizes timeouts; 3S and SUNNY build per-instance schedules; Lindauer, Bergdoll, Hutter (LION 2016) found schedules add robustness when features are uninformative. In LLM systems it is the cascade: FrugalGPT (Chen, Zaharia, Zou, 2023, arXiv:2305.05176) calls models cheapest first and escalates when a learned scorer rejects the answer; AutoMix (Aggarwal et al., NeurIPS 2024, arXiv:2310.12963) lets the small model verify itself; Dekoninck et al., arXiv:2410.10347, show routing and cascading are the two ends of one family. In agents and control it is the fallback pattern: LLM-Assist (Sharan et al., 2024, arXiv:2401.00125) runs a rule-based driving planner and calls the LLM only when the planner's own scores fall below thresholds; DualAD (arXiv:2409.18053) does the same with a text encoder; Hy-LIFT (Computers 14(12):551, 2025) runs a rule engine first for known faults and the LLM for novel ones in 5G fault management; STEER (Lee et al., 2025, arXiv:2511.06190) routes single reasoning steps on the small model's logit confidence with no trained router; TRIM (Kapoor et al., ICLR 2026, arXiv:2601.10245) sends only the steps a process reward model flags, and reports that the plain threshold rule alone gave five times the cost efficiency of earlier routers.

**What it needs.** A signal the program can compute, and replay to tune its threshold. No labels.

**For this project.** The first thing to build for both routers. For the case router it is the static schedule: rule on every case, LLM only on cases the rule cannot close. For the step router it is the handoff rule on the rule's score margin, the open-item growth, or a rejected rule action. Everything learned in groups 2, 5 and 6 is measured against this.

## Group 5. Gate with a guarantee

**Idea.** Same structure as group 4, but the threshold is not tuned by hand. A calibration set of decisions labelled "the rule's choice was acceptable here" is used to set the threshold so that, among the decisions kept with the rule, the failure rate stays below a chosen alpha with high probability.

**Where it comes from.** Conformal prediction and selective prediction. KnowNo (Ren et al., CoRL 2023, arXiv:2307.01928): a conformal prediction set over an LLM's scored options; the robot acts if the set is a singleton and asks for help otherwise, reaching a user-set success rate with less help. Uddin and Bauer (ACL 2026 SRW): a logistic gate on query embeddings with a Clopper-Pearson threshold, which held the target violation rate where a validation-tuned threshold did not. CP-Router (AAAI 2026, arXiv:2505.19970) uses the cheap model's conformal set size as the uncertainty. ASK (arXiv:2604.02226): uncertainty gating of a learned policy, which helped only out of distribution.

**What it needs.** A score (any of the group 4 signals) and a calibration set of binary labels. The bound's width depends on the calibration size: zero failures in 20 decisions still leaves a 95 percent upper bound near 0.14, so at the case level the guarantee is nominal; at the step level, 200 labelled rounds give a usable bound.

**For this project.** The second rung of the step router: it turns the tuned threshold of group 4 into a stated miss rate, which is a claim a reviewer can check. The labels come from replay: at a recorded state, the realized gain of the rule's action against the best gain among all candidate queries, which needs no LLM call, or against the LLM's action, which needs one.

## Group 6. Learn the switching as a sequential decision

**Idea.** The choice at each round depends on how many LLM calls are left and how much of the run is left. Treat "rule or LLM now" as a control problem: a small state (a score bucket, the LLM budget left, rounds left, a progress bucket), two actions, a reward of gain minus the cost of an LLM call, and a policy learned from replayed trajectories with branches.

**Where it comes from.** Dynamic algorithm configuration (Biedenkapp et al., ECAI 2020; Adriaensen et al., JAIR 2022, arXiv:2205.13881) formulates per-step configuration choice as a contextual MDP solved by RL. When2Ask (Hu et al., RLC 2024, arXiv:2306.03604) learns when an agent should query an LLM planner, with a penalty for redundant queries. "Self-regulation and requesting interventions" (arXiv:2502.04576) learns an offline helper policy from scored transitions with tabular RL under an intervention budget, and reports robustness to off-policy data. "Help, Anna!" (Nguyen and Daumé, EMNLP 2019, arXiv:1909.01871) learns to predict its own chance of progress to decide when to ask. Dey et al. (IROS 2023, arXiv:2307.16710) learn a per-step switch between a classical and a neural planner with PPO; the hybrid beat both, but random switching already captured most of the gain in simulation.

**What it needs.** Replayed branches: at sampled rounds, the continuation under the rule (free) and under the LLM (one call per sampled round and onward), so that the value of switching is observed, not guessed. A discretized state small enough for tabular methods; with 10 to 30 cases deep RL is not justified.

**For this project.** The most expressive step router and the only group that allocates a fixed LLM budget across the horizon. It is a third rung, after groups 4 and 5 have shown that the signal is informative.

## Group 7. Ask the LLM itself

**Idea.** The LLM, or its internals, says how hard the case or round is. Three forms: the LLM judges difficulty from the rendered state in words or as a probability; the LLM's token log-probabilities or hidden states before it answers are read as confidence; the LLM is sampled several times and disagreement is the hardness signal.

**Where it comes from.** Verbalized confidence: Tian et al., EMNLP 2023, arXiv:2305.14975; Xiong et al., ICLR 2024, arXiv:2306.13063, which documents systematic overconfidence. Internal signals: "LLMs encode their failures" (ICLR 2026, arXiv:2602.09924), linear probes on pre-generation activations predict success and cut routing cost up to 70 percent on MATH; arXiv:2605.02241 shows average token log-probability matches supervised routers in distribution and beats them out of distribution; AS-LLM (arXiv:2311.13184) and Da Ros et al. (arXiv:2512.13374) use LLM embeddings as selector features. Disagreement: TrACE (arXiv:2604.08369) allocates LLM calls across agent steps by inter-rollout action agreement; arXiv:2610.07354 warns that a question-only difficulty rule often matches these signals and that live sampling can cost more than the large model.

**What it needs.** Access to the model's logits or hidden states for the internal signals; step labels to calibrate any of them.

**For this project.** Last resort. A judge costs an LLM call to avoid an LLM call. Internal signals need logit access to the internal endpoint and only pay off if the rule's own signal is uninformative. Disagreement does not apply, since the rule is deterministic.

## Group 8. Remove the router

**Idea.** Instead of choosing between two policies at run time, make one policy good enough for all cases: distil the LLM's decisions into a rule, or let the LLM improve the rule offline, or let the LLM write the switching condition itself. The LLM's cost moves from inference to an offline phase.

**Where it comes from.** Distillation: DAgger (Ross, Gordon, Bagnell, AISTATS 2011); VIPER (Bastani, Pu, Solar-Lezama, NeurIPS 2018, arXiv:1805.08328) extracts decision-tree policies that match a neural oracle and can be verified; structured agent distillation (arXiv:2505.13820, arXiv:2505.17612) distils agent trajectories into small models. Heuristic evolution: FunSearch (Romera-Paredes et al., Nature 2023), EoH (Liu et al., ICML 2024, arXiv:2401.02051), ReEvo (Ye et al., NeurIPS 2024, arXiv:2402.01145), where the LLM proposes heuristic code and a simulator scores it; TN-AutoRCA (Wu et al., 2025, arXiv:2507.18190) does this in telecom alarm analysis. InstSpecHH (arXiv:2506.00490) evolves one heuristic per instance sub-class and reintroduces a selector.

**What it needs.** For distillation, LLM labels on the states the student visits, cheap in environment cost through replay. For evolution, a fast fitness function, which replay provides, and enough diverse cases to avoid overfitting.

**For this project.** An alternative, not a rung. A distilled decision tree over the rendered-state features would suit the mentor's preference for inspectable control flow, at the risk of learning case-specific strategies from 10 to 30 cases; a fallback gate from group 5 would still be advisable. For a paper, one of these beside the router gives a four-way comparison on the same replay: rule, LLM, routed, distilled.

---

## Which group for which router

| | Case router (A) | Step router (C) |
|---|---|---|
| Build first, no labels | group 4 as a schedule: rule on every case, LLM only when the completion check fails | group 4 as a handoff rule on the rule's score margin, open-item growth or a rejected action |
| Second, with the cases that exist | group 3, kNN over initialization features, leave-one-case-out | group 5, a calibrated gate on one scalar, 200 labelled rounds from replay |
| Third, with more data | group 2 or group 1 on generated cases | group 2, a cost-sensitive classifier on rendered-state features |
| Fourth | not applicable | group 6, a tabular budget-aware policy on replayed branches |
| Only if the above plateau | group 7 | group 7 |
| Instead of a router | group 8 | group 8 |

The three questions at the top are the slide. Each group is one answer to "what does the router look at, what does it compute, what is it fitted on", and the project's two routers climb the groups in the order of the table.
