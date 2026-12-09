# Step-level routing between a rule policy and an LLM policy: related work and a training proposal

Date: 2026-12-09. Scope: published and preprint work from 2024 on,
plus the classical lines they build on. The question it answers: how
does a step-level router get its training signal when the value of
choosing a policy at one round depends on what the router does at the
later rounds.

## 1. The problem

The harness runs a loop. At every round the program renders the State,
one policy proposes an action, the validator and executor run it, and
the completion check decides whether the run is done. A step-level
router chooses, at every round, which policy proposes: the vanilla
rule or the LLM. Both policies share one action set, so the router
changes only who proposes.

A case-level label is cheap: run each policy alone, compare. A
step-level label is not, for one reason. The value of choosing the
LLM at round t is the covered count the run reaches at the budget,
and that count depends on every later choice of the router. A label
computed as "LLM at t, then the rule to the end" is the value of a
handoff at t, not the value of the router's own behaviour. The
literature has three answers to this, and they are not exclusive.

## 2. How published work gets the step-level signal

### 2.1 No step labels: outcome reward and on-policy training

The router is trained on trajectories it produces itself, with the
return of the whole trajectory as the signal. Later switches are the
router's own, so the objection of section 1 does not arise.

- TRIM (Kapoor et al., ICLR 2026) routes each reasoning step between a
  cheap and a strong model. TRIM-Seq and TRIM-Agg are trained with
  PPO on the terminal correctness minus a per-token cost of the strong
  model. No rollouts, no per-step labels. After one strong step,
  control returns to the cheap model. The ablation where the strong
  model keeps control after the first escalation is much worse
  (MATH-500 incremental benefit per cost 1.10 against 4.75). A
  two-layer MLP over four numbers (current step score, minimum of
  earlier scores, token count, step index) matches a transformer over
  the full sequence. The authors note that RL under sparse,
  long-horizon reward is sample-inefficient; TRIM-Agg trains on 7,500
  MATH problems and under 500 AIME problems.
- Router-R1 (Zhang et al., NeurIPS 2025) trains an LLM router with PPO
  on exact-match outcome plus a cost term, at most four routing rounds
  per query, 14,000 training questions. The reward is per trajectory.
- Budget-Aware Agentic Routing (Zhang et al., 2026) routes each agent
  step between a small and a large model under a hard budget. Warm
  start: for hard tasks, sample 20 trajectories with the large-model
  probability swept from 1/20 to 1, keep the successful ones, take the
  cheapest as the SFT target. Then GRPO with a reward normalized
  between the always-small and always-large costs, and an advantage
  that is positive only when a trajectory beats both the group mean
  and the SFT expert. Without this, vanilla RL collapses to
  always-small and performs close to random. Environments: 2,420,
  2,120 and 105 training tasks.
- Learning whom to trust in navigation (Dey et al., 2023) trains a
  per-step binary switch between a classical and a neural planner
  with PPO and a dense reward, no switching cost. The hybrid beats
  both planners on success and the random switch. It reports a
  failure mode where a few classical actions put the neural planner's
  recurrent state into an unstable condition. The switch is trained on
  scenes the neural planner never saw, to avoid imitating an
  overconfident planner.

### 2.2 Per-step labels under a stated convention for the rest of the trajectory

The label at step t is computed by executing alternatives at t with a
fixed rule for what happens before and after t. The rule is the
convention, and every paper here states it.

- AgentRouter (Paul and Nandy, ICML 2026) labels each step with the
  cheapest tier whose quality is within 2 percent of the frontier
  tier, conditioned on steps 1 to t-1 routed to their own labels. The
  policy is a greedy per-step classifier over five features; the
  trajectory-level constraint it formalizes is never solved. The
  method assumes the step sequence is known in advance; agents that
  generate the next step from the previous output are stated to be
  out of scope. Reported quality is measured after a fallback that
  re-executes failed steps on the frontier model using held-out
  ground truth.
- TwinRouterBench (2026) builds execution-verified step labels with a
  greedy sequential-locking downgrade search: earlier steps keep their
  verified tiers, later steps use the strong tier, and the cheapest
  candidate at the current step is accepted only if the full
  trajectory still passes with the same number of steps. Each
  candidate re-executes the rest of the trajectory. The search is
  O(tiers × steps) trials instead of tiers to the power of steps. The
  paper reports that a rule-based router scores 88 percent per step
  statically and 62 percent per trajectory, and recommends static
  labels for fast iteration followed by live end-to-end validation.
- STEPGATE (2026) scores the local small model's proposed action at
  every step with a logistic regression, gradient-boosted trees or a
  small MLP over token uncertainty, tool margin, schema, consistency
  across samples, state signals and risk tags. The label is whether
  the environment would judge the local action incorrect, computed
  before any cloud correction. Step-level gating beats query-level
  routing by 12 points of trajectory success at the same 30 percent
  cloud share. This label needs a per-step correctness check, which
  tool-use tasks have and open-ended tasks do not.
- TRIM-POMDP needs no policy training. It estimates two numbers from
  training data, the next-step accuracy of each model, and an
  observation model of the process reward scores, then solves the
  resulting POMDP offline. In the low-budget setting it beats the RL
  variants.

### 2.3 Counterfactual branches: the step value must be executed, not replayed

- The Replay Gap (2026) tests whether a model switch in an agent can be
  scored from a logged trajectory. Swaps rewrite 61 to 94 percent of
  post-fork actions, and only 3 to 8 percent of replayed post-fork
  states ever occur live. The replay evaluator mispredicted every
  switch success. Recommendation: live branching with prefix replay
  and a same-model control branch to measure serving noise, which was
  large for one quantization and near zero for another.
- Counterfactual Rollout Replay (NeurIPS 2026) selects up to four
  high-entropy state-changing steps per trajectory, restores the
  state, samples one alternative action, rolls the branch forward
  under the policy, and uses the difference of terminal returns as
  the advantage at that step. Device time is 1.7 times GRPO; under
  equal wall-clock it still wins by 5 points. The gain disappears when
  replay cost rises four-fold.
- Twin-world credit assignment (2026) runs the counterfactual with the
  same sampling noise as the factual episode, so the paired difference
  has lower variance. The paper is withdrawn for an affiliation error;
  the idea stands.

### 2.4 Classical lines

- Selection hyper-heuristics choose a low-level heuristic at every
  step of a search. The 2024 review (Zhao et al.) reports that the
  dominant reward is the immediate improvement of the solution,
  tabular Q-learning is the most common learner, and policy-gradient
  methods are judged less sample-efficient. No switching cost is
  discussed.
- Dynamic algorithm configuration (Adriaensen et al., JAIR 2022; the
  2025 OneMax study) casts per-step parameter control as an MDP and
  shows that the reward design decides whether learning scales.
- Online switching control as learning with experts (2026) chooses a
  controller at every step among candidates. Because the dynamics are
  known, the counterfactual cost of every candidate is reconstructed
  each step (full information), so Hedge applies. A dwell-time filter
  guarantees stability; without it, adversarial costs induce rapid
  switching and large state norms.
- SOFAI (Fabiano et al., 2024; Ganapini et al., 2025) pairs a fast
  LLM solver with a slow symbolic solver under a metacognitive
  module. In SOFAI-v2 the rule is fixed: escalate after five
  iterations without improvement of a correctness score. Learned
  policies are listed as future work. The claim that the pair beats
  both solvers alone holds on unsolvable and mixed instances and is
  roughly tied on solvable ones.
- Learning When to Switch (Tava, 2025) learns a one-way coverage
  threshold with tabular Q-learning, re-evaluated every 50 steps, with
  a reward that hard-codes the preferred window. No oracle and no
  threshold sweep. It is a caution, not a model.

## 3. What this means for the label question

Three honest answers exist, and they form one procedure.

1. The handoff label is iteration zero, not a mistake. Labeling a
   state with "policy X from here to the end" is the value V under a
   base policy. Training a router on it and relabeling the router's
   own states with the router's own continuation is policy iteration
   with branched evaluation. AgentRouter and TwinRouterBench stop at
   iteration zero with a strong-model suffix; Counterfactual Rollout
   Replay is the per-step version of the relabeling step; on-policy
   RL (TRIM, Router-R1, budget-aware routing) is the limit where the
   labels are replaced by the return of the router's own rollouts.
2. The branch must be executed. Every paper that checked found that
   scoring a switch on a logged trajectory is wrong, because the
   action at t changes the observation at t+1. In this harness the
   branch is cheap: the State plus the full-read reference is a
   simulator, the rule's continuation costs nothing, and the LLM's
   continuation costs model calls only.
3. The informative states are few. In TRIM, one to three strong steps
   per problem account for almost all of the gain. In this harness,
   rounds where the rule and the LLM propose the same action carry no
   label, and those are most interior and rim rounds. The decision
   lives at beyond, no-evidence and KPI rounds.

Two differences from the routing papers favour this harness. The
policies share one action set and one State, so a switch has no
hidden state cost of the kind the navigation paper reports, and no
dwell time is needed. And the outcome is a count on a known grid, so
the simulator is exact where the reference is complete, with no judge
and no noise beyond the LLM's own.

## 4. Proposal

Preconditions: the full-read reference of a case from the current
site center, ring 1 complete; the rule copy, the LLM copy and the
greedy copy under completion_v5 with the shared action set; the
stored runs of each.

### 4.1 Simulator

State plus reference. Every coverage read is answered from the
reference, every KPI query from the stored KPI results of the case.
A rule rollout from any State makes no model call and no data call. An
LLM rollout makes one model call per round. An action that reads a
location outside the reference stops the rollout with an error; the
rollout is then unlabeled, not approximated.

### 4.2 Features of a round

Program-computed numbers from the State, about twenty: open items by
kind (interior, rim, beyond, no-evidence, edge, KPI); unsettled
locations in total; the sum of sparse_r costs; budget left as a
fraction; covered found so far; rounds since the last covered find;
covered found per location over the last five rounds; kind of the
last action and whether it found coverage; which policy proposed
last; rejections so far; areas; bins with F at the window edge;
p_samp. Each normalized by a fixed scale. No text.

### 4.3 Iteration zero: labels from the two-direction sweep

The forward sweep (LLM until round k, then the rule) and the reverse
sweep (rule until round k, then the LLM), k on every round in the
simulator, give at every state of both single-policy runs the value
of each continuation. Label LLM when the LLM continuation beats the
rule continuation by more than a margin m, rule when the reverse
holds, no label otherwise. Train logistic regression on the labeled
states; keep a two-layer MLP of 32 units only if it beats logistic
regression under leave-one-case-out.

### 4.4 Iteration one and after: branched relabeling under the router

Run the router in the simulator on every case. At every round t where
the rule and the LLM propose different actions, fork: one branch
executes the rule's action at t, the other the LLM's action at t, and
both continue under the router to the budget. Label by the
difference of the covered count at the budget, with the margin m, and
add the LLM call cost as a fixed penalty so that ties go to the rule.
Rounds where the proposals agree get no fork and no label. Retrain on
all labels collected so far, old and new, and repeat until the
router's choices stop changing on the held-out case. This is the
DAgger pattern with counterfactual labels, and the continuation is
the router's own, which answers the objection of section 1.

Cost estimate per case and iteration: about 40 rounds, 10 to 15 forks,
two branches of about 20 remaining rounds with about half of the
proposals from the LLM, so about 300 model calls. Four cases: about
1,200 model calls per iteration, no data call.

Control branch: on a sample of forks, run the LLM branch twice with the
same inputs. If the two covered counts differ by more than m, the
margin is too small for the serving noise, and m is raised.

### 4.5 When more cases exist: on-policy training

With a few hundred cases, replace labels by the return of the router's
own rollouts: reward = covered found at the budget minus a cost per
LLM call, normalized between the rule-alone and the LLM-alone results
of the case as the budget-aware routing paper does, with an advantage
that is positive only when a rollout beats both the group mean and
the better single policy. This prevents collapse to always-rule,
which is the cheap failure mode. The router stays the small network
of 4.3; the policies stay fixed.

### 4.6 Evaluation

Leave one case out at every stage. Report, per held-out case, covered
found at the rule's budget for: rule alone, LLM alone, greedy, oracle
handoff, best fixed k, router from iteration zero, router after
branched relabeling. Add the number of switches per run and the
number of LLM calls. Then one live run of the final router on one
case, as the two-track protocol of TwinRouterBench prescribes, and the
live covered count next to the simulated one.

### 4.7 What the slides can claim now

The method is defined and the data engine exists: the simulator is
the reference plus the State, the labels are executed branches, the
router is a classifier over program-computed numbers. With four
cases the result is the pipeline and the leave-one-out table, not a
trained router. The ask is cases: each new case with a complete ring 1
reference adds about 40 states and 10 to 15 labeled forks per
iteration.

## Sources

- TRIM: Hybrid Inference via Targeted Stepwise Routing in Multi-Step Reasoning Tasks. https://arxiv.org/abs/2601.10245
- Router-R1: Teaching LLMs Multi-Round Routing and Aggregation via Reinforcement Learning. https://arxiv.org/abs/2506.09033
- Budget-Aware Agentic Routing via Boundary-Guided Training. https://arxiv.org/abs/2602.21227
- Learning whom to trust in navigation: dynamically switching between classical and neural planning. https://arxiv.org/abs/2307.16710
- AgentRouter: Heterogeneous Model Routing for Cost-Optimal Multi-Step Agentic Workflows. https://arxiv.org/abs/2609.22951
- TwinRouterBench: Fast Static and Live Dynamic Evaluation for Realistic Agentic LLM Routing. https://arxiv.org/abs/2605.18859
- Do I Need the Cloud? Uncertainty-Aware Step-Level Handoff for Small Language Model Agents (STEPGATE). https://arxiv.org/abs/2610.07816
- The Replay Gap: Static Evaluation of Model Switching in LLM Agents Scores the Wrong World. https://arxiv.org/abs/2608.08239
- Counterfactual Rollout Replay: Forkable Environments as Free Process Rewards for Software Engineering Agents. https://arxiv.org/abs/2609.33875
- Same Luck, Different Choice: Twin-World Credit Assignment for Agentic Reinforcement Learning (withdrawn). https://arxiv.org/abs/2610.31544
- Agentic Routing: The Harness-Native Data Flywheel. https://arxiv.org/abs/2607.11399
- A review of reinforcement learning based hyper-heuristics. https://pmc.ncbi.nlm.nih.gov/articles/PMC11232579/
- On the Importance of Reward Design in Reinforcement Learning-based Dynamic Algorithm Configuration. https://arxiv.org/abs/2502.20265
- Online Switching Control as Learning with Experts. https://arxiv.org/abs/2611.18352
- A Neurosymbolic Fast and Slow Architecture for Graph Coloring (SOFAI-v2). https://arxiv.org/abs/2412.01752
- Fast, slow, and metacognitive thinking in AI. https://www.nature.com/articles/s44387-025-00027-5
- Learning When to Switch: Adaptive Policy Selection via Reinforcement Learning. https://arxiv.org/abs/2512.06250
- Dynamic Model Routing and Cascading for Efficient LLM Inference: A Survey. https://arxiv.org/abs/2603.04445
