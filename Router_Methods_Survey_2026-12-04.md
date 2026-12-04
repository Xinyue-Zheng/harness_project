# Router methods between a rule policy and an LLM policy: a survey with two method ladders

Date: 2026-12-04. Written for the project owner. Companion to `Router_Rule_LLM_Design_and_Test_Plan_2026-12-03.md`, which gives the framing and the test plan; this file gives the methods above a one-feature threshold and ranks them for this project's data.

Reading status: works marked [read] had their abstract, page or full text read on 2026-12-04; [snippet] means search-result excerpts only; [not fetched] means cited from memory. Verify any [snippet] or [not fetched] item before it goes into a paper.

## 1. Two facts about this project that decide which methods apply

1. **The environment is replayable.** Queries read stored data, so any policy can be run from any recorded state of any case. At the case level this gives full-feedback labels (both policies' costs on every case) without any bandit or off-policy correction. At the step level it gives counterfactual labels: at a recorded state, what each policy would do and what it would earn. The only scarce resource is LLM calls for the LLM side of those labels.
2. **Few cases, many steps.** With 10 to 30 cases, the case router has 10 to 30 training points: only threshold, nearest-neighbour or schedule methods are identifiable, validated leave-one-case-out. With 150 to 600 steps, the step router has thousands of correlated decision points: a small classifier or a calibrated gate is identifiable, validated with grouped cross-validation by case, never random step splits.

A third fact matters for the step router: the cheap policy is deterministic. Disagreement-based hardness signals, which sample the cheap model several times, do not apply.

## 2. Taxonomy

| Family | Router model | Trained on | Data it needs | Cost-aware | Per-step | Fit at 10 to 30 cases |
|---|---|---|---|---|---|---|
| 1a Hardness regression per policy | one cost regressor per policy, pick the predicted cheaper | measured cost of each policy per case | both policies on all cases; 3 to 10 features | yes | case; step if step features exist | weak: two regressors on 30 points overfit |
| 1b Cost-sensitive pairwise classifier (SATzilla2012) | one binary classifier, each case weighted by the cost gap | winner label and gap | same as 1a | yes | case; step with labels | moderate: weighted logistic or shallow tree is the ceiling |
| 1c Configured RF selectors (AutoFolio) | random forest or boosted trees with a tuned pipeline | full performance matrix | hundreds of cases | yes | case | poor |
| 1d Nearest neighbour (SUNNY, ZeroFolio, kNN LLM router) | weighted kNN in feature or embedding space | performance matrix | both policies on all cases | yes, through neighbours' costs | case; step over states too | best classical fit: no parametric model, k tuned leave-one-out |
| 1e Clustering (ISAC) | one policy per cluster | per-cluster tuning | many cases per cluster | indirect | case | poor |
| 1f Per-instance schedule (aspeed, SUNNY, 3S) | run A for a budget t, then B; t static or from neighbours | cost matrix | same as 1d | yes | sequential by construction | good: "rule first, LLM if the check fails after t" needs no learning |
| 1g Few-instance selection: instance generation, instance space analysis, dyadic features | any selector on an augmented case set | labels on generated cases | a generator with controllable features (exists: the synthetic prototype) | yes | case | the only way past 30 case-level points |
| 2a Dynamic algorithm configuration (RL) | RL policy over (case context, run state) | per-step reward with cost | many simulated episodes | yes | yes | tabular only; deep RL not justified |
| 2b Online bandit selection | Thompson sampling over policies | chosen policy's outcome | a stream of cases | yes | per case | poor without a deployment stream |
| 2c Per-step planner switching (Dey 2023, PLANRL) | learned switch, or a score with a threshold | RL reward, or an out-of-distribution score | simulator rollouts | via reward | yes | score-threshold variant good; learned variant poor |
| 3a Off-policy and bandit routers (BaRP, Causal LLM Routing, ParetoBandit) | linear or MLP policy with a preference vector | logged one-sided outcomes with propensities | thousands of logged decisions | yes | per query; per step in AgentRouter | unnecessary here: replay gives full feedback |
| 3b Learning to defer (Mozannar and Sontag) | classifier plus rejector with a consistent cost-sensitive surrogate | labels and a deferral cost | cheap policy's correctness labels; LLM outcomes on a sample | yes, explicit | yes, with step labels | moderate at step level, weak at case level |
| 3c Conformal or selective gate (Uddin and Bauer, CP-Router, KnowNo) | any score plus a threshold from Clopper-Pearson or split conformal | binary "cheap policy was acceptable" labels | 50 to a few hundred calibration points | indirect: a bound on the cheap route's failure rate | yes | case level: bound loose at n = 20; step level: good |
| 3d Bayesian and Thompson routers | Bayesian linear model per policy with priors | online reward | priors from replay; about 100 decisions to converge | yes | per query | moderate only with priors from replay |
| 3e Meta-learned routers (MetaRouter, GraphRouter) | router meta-trained across tasks | multi-task routing data | a pool of related tasks | yes | per query | not applicable |
| 3f Preference or quality-gap routers (RouteLLM, Hybrid LLM, FORC) | win-probability or gap regressor, threshold swept for cost | pairwise preferences or judged gaps | tens of thousands of comparisons | yes | per query | poor at case level; the gap-regression idea is fine at step level |
| 4a LLM as difficulty judge | prompted score | none | none | only if cost is in the prompt | yes | costs an LLM call per decision; poorly calibrated |
| 4b LLM hidden states or embeddings as features (AS-LLM, Da Ros, ZeroFolio, failure probes) | linear probe or kNN over embeddings | success or failure labels | hidden-state access; hundreds of labels | via labels | yes, before generation | kNN viable; probes need hundreds of step labels |
| 4c Sample disagreement (TrACE, ACAR, semantic entropy) | agreement among k samples | none | k samples per decision | no | yes | not applicable: the cheap policy is deterministic |
| 4d Verbalized confidence | prompted probability | none | none | no | yes | overconfident; usable only after calibration on step labels |
| 5a Step-level model switching in agents (TRIM, STEER, DMR, AgentRouter) | PRM threshold, logit confidence, small transformer on hidden state, classifier on the trajectory prefix | PRM scores, step labels, RL reward | TRIM: a PRM and a budget; AgentRouter: 50k labelled steps | yes | yes | threshold variants transfer; learned variants need thousands of labelled steps, which exist here |
| 5b Small policy with LLM fallback (LLM-Assist, DualAD, Hy-LIFT) | a program-side condition on the base policy's own scores | none; threshold tuned | threshold-tuning data | implicit | yes | good: current practice in driving, robotics and AIOps |
| 5c Learned "when to ask" (When2Ask, Self-Regulation, KnowNo) | RL asking policy with an asking penalty, or tabular RL on labelled transitions, or a conformal set size | reward with query cost; PRM labels; calibration labels | simulator episodes | yes | yes | the tabular offline variant is feasible on replay |
| 6a MoE gating with two experts | softmax gate with a load-balancing loss | task loss | differentiable experts | no | per token | not applicable: fixed, non-differentiable policies; reduces to 3b |
| 6b Distillation (DAgger, VIPER, agent distillation) | decision tree or small model imitating the LLM policy | LLM actions on visited states | LLM labels on student-visited states, cheap through replay | zero at inference | replaces the step router | good; interpretable |
| 6c LLM-generated heuristics (FunSearch, EoH, ReEvo) | evolved program scored on replay | fitness on training cases | a fast fitness function (replay) and diverse cases | fitness can include cost | replaces the rule, not the router | moderate: overfits 10 to 30 cases without generated instances |

## 3. The families, with representative work

### 3.1 Classical algorithm selection

- Leyton-Brown, Nudelman, Shoham, "Empirical hardness models", JACM 2009; Leyton-Brown, Hoos, Hutter, Xu, CACM 2014 [snippet]. Regress each algorithm's cost on instance features, run the predicted cheapest. Hutter et al., "Algorithm runtime prediction", AIJ 2014, arXiv:1211.0906 [snippet]: random forests dominate; forward selection usually keeps under five features.
- Xu, Hutter, Shen, Hoos, Leyton-Brown, SATzilla2012 solver description, 2012 [snippet]. One cost-sensitive decision forest per solver pair; the loss of a misclassification is the runtime lost. With two policies, one weighted binary classifier.
- Lindauer, Hoos, Hutter, Schaub, AutoFolio, JAIR 53, 2015 [snippet]. The selector type and its hyperparameters chosen by SMAC per scenario; needs scenario-scale data.
- Amadini, Gabbrielli, Mauro, SUNNY, TPLP 2014; Liu et al., sunny-as2, JAIR 2021, arXiv:2009.03107 [snippet]. kNN over features; the neighbours' outcomes produce a schedule of solvers with time slices.
- Kadioglu, Malitsky, Sellmann, Tierney, ISAC, ECAI 2010 [snippet]. Cluster instances, one configuration per cluster.
- Hoos, Kaminski, Lindauer, Schaub, aspeed [snippet]; Lindauer, Bergdoll, Hutter, "An empirical study of per-instance algorithm scheduling", LION 2016 [read, first pages]. Schedules add robustness when features are uninformative; capping the schedule length and tuning k in a training phase was decisive.
- Tornede, Wever, Werner, Mohr, Hüllermeier, Run2Survive, ACML 2020, arXiv:2007.02816 [read abstract]. Survival models handle runs cut by a cap (censored costs); risk-averse decision rule.
- Few instances: Smith-Miles and Bowly, Computers and OR 2015; Smith-Miles and Muñoz, ACM CSUR 2023 [snippet]: evolve instances to fill gaps in feature space. Bossek et al., FOGA 2019; Bossek and Wagner, GECCO 2021, arXiv:2104.14275; Bossek and Neumann, arXiv:2202.02077 [snippet]: evolve instances diverse in features and in which algorithm wins, to train selectors. Tornede, Wever, Hüllermeier, "Extreme algorithm selection with dyadic feature representation", DS 2020, arXiv:2001.10741 [snippet]. Szeider, ZeroFolio, arXiv:2604.19753 [read abstract]: raw instance text, pretrained embedding, weighted kNN; beats a hand-feature random forest on 9 of 11 ASlib scenarios.
- Survey: Kerschke, Hoos, Neumann, Trautmann, Evolutionary Computation 2019, arXiv:1811.11597 [read abstract].

### 3.2 Online and per-step selection

- Biedenkapp, Bozkurt, Eimer, Hutter, Lindauer, "Dynamic algorithm configuration", ECAI 2020 [snippet]; Adriaensen et al., JAIR 2022, arXiv:2205.13881 [read abstract]. A contextual MDP: per step choose a configuration given instance context and run state; solved with RL on white-box benchmarks.
- Gagliolo and Schmidhuber, "Algorithm selection as a bandit problem with unbounded losses", LION 2010, AMAI 2011, arXiv:0807.1494 [snippet]. Bandit over time allocators, no training phase.
- Degroote, De Causmaecker, Bischl, Kotthoff, "A regression-based methodology for online algorithm selection", SoCS 2018 [snippet]; Tornede, Bengs, Hüllermeier, AAAI 2022, arXiv:2109.06234 [read abstract]: bandits under right-censored losses; Thompson sampling best.
- Dey et al., "Learning whom to trust in navigation: dynamically switching between classical and neural planning", IROS 2023, arXiv:2307.16710 [read full text]. A recurrent high-level policy chooses classical or neural planner every step, trained by PPO. Simulation: hybrid 90.6 percent success, neural 89.2, classical 78.7; on the real robot the hybrid's path efficiency was 72.5 against 58.6 for neural alone. Random switching already reached 88.9 percent, which shows how little the learned switch adds in distribution.
- Matsumoto et al. (via arXiv:2608.00625) [snippet]: likelihood of the scene under a normalizing flow; learned policy in distribution, classical fallback otherwise. PLANRL, arXiv:2408.04054 [snippet]: learns when to use motion planning against a learned policy.
- Background [not fetched]: Sutton, Precup, Singh, options, AIJ 1999; Dragan and Srinivasa, policy blending, IJRR 2013.

### 3.3 Learned routers from logged data with limited labels

- BaRP, arXiv:2510.07429 [read abstract]. Contextual bandit over prompt features plus a preference vector; trained from the chosen model's outcome only; the trade-off is set at test time.
- Tsiourvas et al., "Causal LLM routing: end-to-end regret minimization from observational data", arXiv:2505.16037 [read abstract]. Doubly robust correction (Dudík et al. 2011); regret surrogates; interval-conditioned architecture for cost preferences.
- ParetoBandit, arXiv:2604.00136 [read abstract]. Cost-aware contextual bandit with a primal-dual budget pacer; budget compliance within 0.4 percent.
- Mozannar and Sontag, "Consistent estimators for learning to defer to an expert", ICML 2020, arXiv:2006.01862 [snippet]; later H-consistent variants (Mao et al. 2023; arXiv:2410.15729) [snippet]; learning to defer for LLM query routing, arXiv:2410.15761 [read abstract].
- Uddin and Bauer, "Conformal LLM routing with distribution-free safety guarantees", ACL 2026 SRW [read page]. Logistic gate on query embeddings; Clopper-Pearson sets the threshold; the violation rate among queries sent to the cheap model stays below alpha with probability 1 minus delta; a validation-tuned threshold violated the bound. CP-Router, AAAI 2026, arXiv:2505.19970 [snippet]; RACER, arXiv:2603.06616 [snippet].
- BayesianRouter, arXiv:2510.02850 [snippet]; dueling-feedback routing, arXiv:2510.00841 [snippet]. Thompson sampling with offline priors for cold start.
- MetaRouter, IJCAI 2026 [snippet]; GraphRouter, arXiv:2410.03834 [snippet]. Need a pool of related tasks.
- Ong et al., RouteLLM, ICLR 2025, arXiv:2406.18665 [snippet]; Ding et al., Hybrid LLM, ICLR 2024, arXiv:2404.14618 [snippet]; Šakota, Peyrard, West, FORC, WSDM 2024, arXiv:2308.06077 [snippet]: a meta-model predicts cost and performance per candidate, then an assignment under a budget.
- Lee, "Rethinking predictive modeling for LLM routing: when simple kNN beats complex learned routers", arXiv:2505.12601 [read abstract]. Correctness is local in embedding space; kNN has lower sample complexity. "The routing plateau", arXiv:2606.07587 [read abstract]: 21 routers on 5 benchmarks sit in a narrow band below the oracle; more data adds about 1.2 points; the authors recommend partial trajectories as router input. This supports step-level over case-level routing.

### 3.4 LLM-based routers and hardness signals

- AS-LLM, Wu et al., arXiv:2311.13184 [snippet]; Da Ros, Di Gaspero, Roitero, arXiv:2512.13374 [snippet]: pooled hidden states of the instance text as selector features, comparable to hand features on four combinatorial problems.
- ProbeDirichlet, in arXiv:2602.11877 [snippet]; "LLMs encode their failures", ICLR 2026, arXiv:2602.09924 [read abstract]: linear probes on pre-generation activations predict success; routing cut cost up to 70 percent on MATH.
- Zero-shot confidence against supervised routers, arXiv:2605.02241 [read abstract]: average token log-probability matches supervised routers in distribution and beats them out of distribution.
- Disagreement: TrACE, arXiv:2604.08369 [snippet]; ACAR, arXiv:2602.21231 [snippet]; "Evaluating escalation signals for LLM routing: five ways to fool yourself", arXiv:2610.07354 [read abstract]: semantic entropy reached AUROC 0.87 but a question-only difficulty rule matched it; live sampling can cost more than the large model.
- Verbalized confidence: Tian et al., EMNLP 2023, arXiv:2305.14975 [snippet]; Xiong et al., ICLR 2024, arXiv:2306.13063 [snippet]: systematic overconfidence.
- InstSpecHH, arXiv:2506.00490 [read abstract]: one heuristic per instance sub-class, with a selection step.

### 3.5 Routers in agentic and sequential settings

- Kapoor et al., TRIM, ICLR 2026, arXiv:2601.10245 [read abstract]. Route only critical steps to the large model, found by a process reward model; the plain threshold rule alone gave five times the cost efficiency of prior routers; budgeted policies match the strong model with 80 percent fewer expensive tokens.
- STEER, arXiv:2511.06190 [read abstract]. The small model's own logit confidence before each step; no trained router; the authors note that trained routers need rollout labels and are fragile under shift.
- Li et al., DMR, arXiv:2602.02711 [read abstract]. Per-step router on hidden state; about 1 percent of steps are critical. Routes between precisions of one model.
- Paul and Nandy, AgentRouter, ICML 2026 workshop, arXiv:2609.22951 [snippet]. A 12M-parameter classifier over the trajectory prefix picks a model tier per step; 50k annotated steps; 72 percent cost reduction with under 3 percent completion loss. TwinRouterBench, arXiv:2605.18859 [read abstract]: step-level routing benchmark with execution-verified targets.
- Sharan, Pittaluga, Kumar, Chandraker, LLM-Assist, arXiv:2401.00125 [snippet]. Rule planner by default; the LLM is invoked when conditions on the rule planner's scored proposals fire. DualAD, arXiv:2409.18053 [snippet].
- Hy-LIFT, Computers 14(12):551, 2025 [snippet]: rule engine first for known faults, LLM for novel faults, in 5G and 6G fault management. IETF draft-cui-nmrg-llm-nm [snippet] and an AIOps survey, arXiv:2507.12472 [snippet]: LLM outputs are recommendations validated before action; small models or rules for high-frequency structured data.
- Learned "when to ask": Hu et al., When2Ask, RLC 2024, arXiv:2306.03604 [read abstract]; "Self-regulation and requesting interventions", arXiv:2502.04576 [read abstract]: offline helper policy from PRM-scored transitions and tabular RL under an intervention budget, robust to off-policy data; Nguyen and Daumé, "Help, Anna!", EMNLP 2019, arXiv:1909.01871 [snippet]; Ren et al., KnowNo, CoRL 2023, arXiv:2307.01928 [snippet]: conformal prediction set over options, act if singleton, else ask; ASK, arXiv:2604.02226 [read abstract]: uncertainty gating helped only out of distribution.

### 3.6 Gating and the alternatives to routing

- MoE gating [not fetched: Shazeer 2017; Switch Transformer 2022]; Wang et al., auxiliary-loss-free balancing, arXiv:2408.15664 [read abstract]. With two fixed, non-differentiable policies and asymmetric cost, a balancing loss pushes toward even usage, and without it the gate collapses to the policy that wins the training loss. EquiRouter, arXiv:2602.03478 [read abstract] documents the over-selection of the expensive model on ties and fixes it with a cost-aware ranking objective.
- Distillation: DAgger, AISTATS 2011; Rusu et al., policy distillation, ICLR 2016 [not fetched]; Bastani, Pu, Solar-Lezama, VIPER, NeurIPS 2018, arXiv:1805.08328 [snippet]: decision-tree policies extracted by a DAgger variant, verifiable; LLM-GS, ICLR 2025, arXiv:2405.16450 [snippet]; agent distillation, arXiv:2505.13820 and arXiv:2505.17612 [snippet].
- Heuristic evolution: FunSearch, Nature 2023 [not fetched]; Liu et al., EoH, ICML 2024, arXiv:2401.02051 [read abstract]; Ye et al., ReEvo, NeurIPS 2024, arXiv:2402.01145 [read abstract]; HSEvo, arXiv:2412.14995; EoH-S, arXiv:2508.03082 [snippet].

### 3.7 Objectives and evaluation under cost

- Objectives: weight each case by the cost gap (SATzilla2012); consistent surrogates with an explicit deferral cost (Mozannar and Sontag; arXiv:2410.15761); regret surrogates (Causal LLM Routing); preference-conditioned policies so one router serves several trade-offs (BaRP); budget pacing (ParetoBandit); tie-breaking toward the cheaper policy (EquiRouter).
- Summaries: the cost-quality curve from sweeping the threshold; quality-neutral cost; area under the curve; and the algorithm-selection convention: oracle, single best, closed gap = (single best minus selector) divided by (single best minus oracle), with a penalty for incomplete runs (Kerschke et al.; Lindauer et al. 2019).
- Calibration: AUROC of the router score against "cheap policy was acceptable"; expected calibration error if the score is used as a probability. Uddin and Bauer's result, that a tuned threshold violated the target failure rate while the Clopper-Pearson threshold held it, is the reason to calibrate rather than tune.
- Controls (arXiv:2610.07354): always score a state-only difficulty baseline beside any learned signal; report both definitions of "routing worked" (strict match of quality, and quality within a tolerance); report always-LLM and random-at-matched-cost; include the router's own cost.
- Few-instance protocol (a synthesis; no paper treats it directly): leave-one-case-out at the case level with the threshold chosen inside the fold; grouped cross-validation by case at the step level; paired per-case differences with a sign test or a bootstrap over cases; and, because replay is deterministic, the per-case oracle and the per-step switching oracle computed by replay, so the gap to the oracle is measured, not estimated.

## 4. Two ladders for this project

Each rung names what it adds over the rung below and what extra data it needs. Ranked by expected value for 10 to 30 cases and 150 to 600 steps.

### 4.1 Case router (A)

| Rung | Method | Extra data | What it adds |
|---|---|---|---|
| C0 | Static schedule (aspeed, 3S): run the rule on every case; invoke the LLM only if the completion check fails or the cost ceiling is hit | none | a correct baseline that is already a per-instance schedule; the LLM cost is paid only on cases the rule cannot close |
| C1 | One-feature threshold or kNN over 3 to 10 initialization features (SUNNY, ZeroFolio; under five features usually suffice) | the LLM policy run on every case (one run each) | case-specific choice; the neighbours' costs can also set the rule budget t of C0, SUNNY-style |
| C2 | Cost-gap regression with a conformal threshold (Hybrid LLM, SATzilla2012 weighting, Uddin and Bauer): weighted logistic or ridge model of the gap on the features, threshold by Clopper-Pearson | none beyond C1 | a cost-sensitive decision and a stated failure rate instead of a tuned split; at n = 20 the bound is loose (zero failures in 20 gives a 95 percent upper bound near 0.14), so the guarantee is nominal until C3 |
| C3 | Instance generation and instance space analysis (Smith-Miles and Bowly; Bossek et al.), then a random-forest or pairwise selector (AutoFolio-style) on the augmented set | generated cases: the rule side is free, the LLM side costs one run per generated case, so generate a few hundred and label the LLM side on a stratified subset; use survival-style censoring (Run2Survive) for LLM runs cut by a cap | enough case-level points for a parametric selector and a real conformal bound; also a map of where each policy wins, which is a deliverable on its own |

What the ladder says about next week: C0 and C1 are reachable with the cases that exist; C2 is a small step after that; C3 is the only route to a tuned and defensible case router, and it depends on the synthetic generator varying the suspected difficulty factors.

### 4.2 Step router (C)

| Rung | Method | Extra data | What it adds |
|---|---|---|---|
| S0 | Fixed handoff rule (aspeed presolving, LLM-Assist, Hy-LIFT): rule by default; the LLM decides when a program-computed condition fires: the rule has no candidate, its top candidate's score is below a threshold, the open items grew, or the completion check fails after t rule rounds. Threshold and t from a grid on replay | none beyond replaying the rule | the baseline and the cost accounting. TRIM's plain threshold rule alone gave five times the cost efficiency of prior routers; Dey et al.'s random switch reached most of the learned switch's gain |
| S1 | Calibrated gate on one scalar (KnowNo, Uddin and Bauer, STEER, ASK): the rule's score margin between its top two candidates, or the kNN distance of the state to states where the rule was acceptable; threshold by Clopper-Pearson so the failure rate among rounds kept with the rule is below alpha | step labels: at a recorded state, the rule action's realized gain against the LLM action's realized gain (one LLM call per labelled step), or, without LLM calls, against the best gain among all candidate queries computed by replay, which gives a per-step regret; 10 cases times 20 sampled steps already gives 200 | a bound on the miss rate instead of a tuned threshold |
| S2 | Cost-sensitive step classifier on rendered-state features (SATzilla2012 weighting, learning to defer, AgentRouter, Dey et al.): logistic regression or shallow boosted trees over counts the program already renders (open items, unqueried share, budget left, last gains, score margin), weighted by per-step regret, with the deferral cost explicit; grouped cross-validation by case. Or kNN over an embedding of the rendered context (arXiv:2505.12601, ZeroFolio) | regret labels on a stratified sample of steps across cases, extending S1's set | state-dependent routing instead of one scalar; the routing-plateau result says trajectory-visible inputs are what let routers beat query-only ceilings |
| S3 | Budget-aware sequential policy (DAC as a contextual MDP; Self-Regulation; When2Ask; TRIM's budgeted policies): state = a small discretized tuple (S2 score bucket, LLM budget left, rounds left, progress bucket); action = rule or LLM; reward = gain minus lambda times LLM cost; tabular value iteration or offline Q-learning on replayed trajectories with branches at sampled steps | the S2 labels plus rule-only continuations, which are free | allocation of a fixed LLM budget to the rounds where it matters across the horizon, which S2 cannot express; keep the state tabular |
| S4 | Online adaptation: Thompson sampling over S2 score buckets with a budget pacer (Tornede 2022; ParetoBandit) | live outcomes from a stream of new cases | drift tracking; skip unless the system runs on new cases regularly |

### 4.3 LLM-side signals (only if both ladders plateau)

- H1: the LLM's log-probability or a linear probe on its pre-generation activations over the rendered context (arXiv:2605.02241; arXiv:2602.09924). Needs logit or hidden-state access to the internal model and the S1 step labels. One forward pass per round; pays off only if the rule's own signal is uninformative.
- H2: the LLM as a difficulty judge on the rendered state, calibrated on step labels. A full LLM call per decision and known overconfidence; keep as a baseline for the write-up.
- H3: disagreement signals do not apply here; the cheap policy is deterministic, and sampling the LLM several times per round costs more than one call.

## 5. Alternatives to a router

- **D1, distil the LLM policy into a rule** (VIPER, DAgger). Run the LLM on all cases, fit a decision tree over the rendered-state features to its actions, run the tree on replay, query the LLM at the states the tree visits, refit, two to four rounds. Zero LLM cost at inference and an inspectable policy, which matches the mentor's preference for clear control flow. Risk: with 10 to 30 cases the tree learns case-specific strategies (the 30 km window and the roadside-first choice are exactly that); a fallback gate from S1 is still advisable, which brings a small router back.
- **D2, evolve the rule with LLM-generated heuristics** (EoH, ReEvo, FunSearch) using replay as the fitness function. The rule improves instead of being bypassed; fitness can include query cost. Risk: overfitting the training cases, and the evolved code must respect the data semantics of handoff section 3, so fitness needs programmatic checks for them.
- **D3, evolve the router condition itself**: search the space of handoff predicates over rendered-state features with replay fitness. Both policies stay fixed; the result is an inspectable switching rule between S0 and S2.

For a paper, D1 or D3 beside ladder S gives a clean four-way comparison on the same replay: rule only, LLM only, routed, distilled.

## 6. Recommendation

1. Build S0 and C0 first. They are the baselines every later number is measured against, and they cost no model calls.
2. Spend the first LLM budget on step labels (S1), not on more cases: 200 labelled rounds come from 10 cases, and they serve S1, S2 and S3.
3. Treat the case router as a two-stage job: C1 now on the cases that exist, C3 later on generated cases if the generator can vary sample rate, area count and budget pressure.
4. Report the oracle, the single best, the closed gap, the random-mix line and the router's own cost in every table, with paired per-case differences and grouped cross-validation. That protocol is what makes a small-n result credible.
