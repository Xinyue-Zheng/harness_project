# Training the step-level router with reinforcement learning: full design

Date: 2026-12-09. Companion to
`Step_Level_Router_Related_Work_and_Proposal_2026-12-09.md`, section
4.5. This document specifies every part needed to train the router
on-policy, so that it can be built when enough cases exist, and so
that the pieces built now (simulator, features, iteration-zero
classifier) are the same pieces the RL stage uses.

Nothing here is implemented. The simulator, the feature extractor and
the router are new components. The State, the executor, the validator,
`completion_v5` and the reference reader exist in the packages and are
reused as they are.

## 1. The decision process

One episode is one case run in the simulator from round 0 to the end.
The end is the completion check's `complete`, or the locations budget
of the case, or the round cap, whichever comes first.

| element | definition |
| --- | --- |
| state s_t | the feature vector of the State before round t (section 3); the router never sees the rendered text |
| action a_t | `rule` or `llm`: who proposes the action of round t |
| transition | the chosen policy proposes; the validator checks; the executor runs the action against the simulator (section 2); the State updates; the completion check runs |
| reward r_t | covered locations found in round t, divided by the case scale (section 4), minus λ if a_t = `llm` |
| horizon | finite, undiscounted (γ = 1): the return is the covered count at the end in case units, minus λ times the number of LLM calls |
| policy π_θ(a \| s) | Bernoulli: the probability of `llm` given the features |
| value V_φ(s) | the expected return from s under the current policy; the critic |

The return under the router includes every later switch of the router
itself. That is the property the labels of iteration zero lack, and
the reason to train on-policy once the cases allow it.

Both policies are fixed. The rule is deterministic. The LLM runs at
the temperature of the stored runs. The router does not change what
either policy proposes; it only chooses the proposer.

## 2. Simulator

Inputs: a case folder with a complete reference (ring 1 at least), the
stored KPI results of the case, the case's budget from the rule run's
`run.json`, and the two policy packages.

Behaviour:

- A coverage read of a location returns the reference's sample for
  that location. A location absent from the reference stops the
  episode with an error that names the location; the episode is
  discarded, not padded.
- A KPI query returns the stored KPI result for the cells and window
  requested. A request for cells or windows not stored stops the
  episode with an error.
- Seconds are not simulated. The budget is locations, as in the live
  runs.
- The rest of the loop is the live loop: same validator, same
  executor code path with the data source swapped, same
  `completion_v5`, same State.

Validation of the simulator, before any training: replay a stored rule
run through the simulator from round 0. The sequence of actions, the
State after every round and the final covered count must be identical
to the stored run. The same for a stored LLM run with the stored
decisions substituted for model calls. If either differs, the
simulator is wrong and nothing else is built.

## 3. Features (router input)

A fixed vector of program-computed numbers from the State, each scaled
by a constant fixed before training. No text, no location
identifiers, no raw KPI rows.

| group | features |
| --- | --- |
| open items | count by kind: interior, rim, beyond, no-evidence, edge, KPI |
| work left | unsettled locations; sum of sparse_r costs over open beyond items; lower bound of the remaining cost from the completion check |
| budget | locations left as a fraction of the budget; rounds so far |
| progress | covered found so far, in case units; rounds since the last covered find; covered found per location over the last five rounds |
| last round | kind of the last action (one-hot); whether it found coverage; which policy proposed it; whether it was rejected |
| geometry | number of areas; number of bins with F at the window edge; p_samp of the case so far |

About twenty numbers. The scale constants are stored with the policy.
The feature extractor is one function of the State, used unchanged by
iteration zero, by the branched relabeling and by RL.

## 4. Reward

Covered counts differ by an order of magnitude between cases, so the
reward is in case units. The scale of a case is the larger of the two
single-policy covered counts at the case budget, which exist from the
runs. Then:

- r_t = (covered found in round t) / scale − λ · 1[a_t = llm]
- the undiscounted return of an episode is (final covered / scale) − λ · (LLM calls)

Per-round covered counts sum to the final count, so this dense reward
has the same optimum as a terminal reward and lower variance. λ is the
price of one LLM call in units of "fraction of the better single
policy". Start with λ such that one LLM call costs one per cent of
the scale; sweep later.

Boundary normalization, from budget-aware agentic routing: the
advantage of an episode is computed against the better of the two
single-policy returns of the same case, not only against the batch
mean. An episode that does not beat the better single policy of its
case gets no positive advantage. This is what prevents the collapse
to "always rule", which is the cheap policy and the documented
failure mode of vanilla training.

## 5. Networks

- Actor: input the feature vector, two hidden layers of 64 units
  with tanh, one output logit; π(llm | s) = sigmoid(logit).
- Critic: same input, separate network of the same shape, one scalar
  output V(s). Separate networks, not shared layers, because the
  inputs are twenty numbers and sharing saves nothing.
- Parameters: under ten thousand in total. Training runs on a CPU.
- Warm start: the actor is initialized from the iteration-zero
  classifier (logistic regression or the small MLP) trained on the
  sweep labels, as budget-aware routing starts from its SFT policy.
  The critic starts at zero.

## 6. Algorithm: PPO with GAE

The choice follows TRIM-Agg, which trains the same shape of policy on
the same shape of input with PPO.

Per iteration:

1. Rollout. For each case in the training set, run E episodes with
   the stochastic actor in the simulator. Record (s_t, a_t,
   log π(a_t | s_t), r_t, done) for every round. Rollouts of one
   case can run in parallel if the model endpoint serves concurrent
   requests; nothing else in the simulator is shared.
2. Advantage. Compute returns and GAE advantages with λ_GAE = 0.95,
   γ = 1. Then apply the boundary rule of section 4: subtract the
   better single-policy return of the case from the episode return
   before the group normalization, and clip the advantage of
   episodes below that boundary at zero.
3. Update. K epochs of minibatch gradient steps on the clipped PPO
   surrogate with clip ratio 0.2, an entropy bonus of 0.01 on the
   Bernoulli entropy, a value loss on the critic, and a KL penalty to
   the warm-start policy with a small coefficient. Adam, learning
   rate 1e-4.
4. Evaluate. Run the deterministic policy (llm if π > 0.5) on the
   held-out cases, record covered at the budget and LLM calls. Keep
   the parameters with the best held-out covered count. Stop when it
   has not improved for a fixed number of iterations.

An alternative without a critic: group-relative updates (GRPO) with
the E episodes of a case as the group, and the boundary rule applied
to the group. Use it only if the critic's value loss does not fall;
with twenty input numbers and a few hundred states per case the
critic should fit.

## 7. Data and cost

Per episode: about 40 rounds; the LLM is called only on rounds where
the router chooses it, so about 20 model calls at a 50 per cent
share, fewer as the router learns where the LLM pays. No data call.

| quantity | value |
| --- | --- |
| episodes per case per iteration (E) | 8 |
| model calls per case per iteration | about 160 |
| iterations to convergence | 50 to 100 (TRIM converges within about 100 PPO steps; Router-R1 within about 100) |
| model calls per training case in total | about 10,000 |

What this means for the number of cases: on-policy training needs
environment diversity, not episode count. TRIM uses 7,500 problems;
budget-aware routing uses about 2,000 tasks and 105 in its smallest
environment. For this harness, with its small router and twenty
features, a training set of 30 to 50 cases with complete ring 1
references is the smallest that can be defended, with 5 to 10 held
out. Every case needs its reference, which is the expensive part:
the reference is the simulator.

Two ways to reach that count sooner:

- Synthetic worlds. The packages have a synthetic case. Generate
  worlds with random activity areas, random covered patches of
  varied width and random no-sample zones, each with its full
  reference by construction. Pretrain the router on them, then train
  and evaluate on the real cases. The claim is then "pretrained on
  synthetic, trained on N real", stated as such.
- Several outage cells per reference window. A reference is specific
  to the down cell, so it does not transfer. This path does not
  reduce reference cost and is listed only to close it.

## 8. Evaluation

Held-out cases, never used for training or for choosing λ or the stop
point. Per held-out case, covered found at the rule's budget, LLM
calls, and the number of switches, for: rule alone, LLM alone,
greedy, oracle handoff, best fixed k, the iteration-zero classifier,
the branched-relabeling router, the RL router. All from the
simulator. Then one live run of the RL router on one held-out case,
with the live covered count next to the simulated one.

Noise control, from the Replay Gap paper: run the LLM policy twice
from the same State on a sample of rounds and record how often the
action differs. If it differs often, report the held-out numbers as
mean and range over three seeds of the whole pipeline.

## 9. Components to build, and their tests

| component | reuses | new | test (synthetic, under tmp_path) |
| --- | --- | --- | --- |
| simulator | State, executor, validator, completion_v5, reference reader, KPI store | data source swap, error on missing location | replay of a stored rule run is identical; a read outside the reference stops with the location named |
| feature extractor | State | one function State → vector, scale constants | same State gives the same vector; every feature within its scale |
| router policy | | actor, critic, save and load with scales | a saved policy reloads and gives the same probabilities |
| rollout runner | loop of the rule and LLM copies | the router seat, logging of (s, a, log π, r) | an episode with π fixed to `rule` reproduces the rule run |
| trainer | | PPO with GAE, boundary advantage, warm start, KL | on a toy world where one policy is always better after round 10, the router learns to switch there |
| evaluation table | existing table code | the rows of section 8 | rows for the single policies equal the stored runs |

Rules for the build, the same as for the rest of the project: no
fallback and no default; an episode that cannot be simulated is
discarded with its reason logged; nothing is written outside the
output folder; the packages of the policies are not edited.

## 10. What is decided now and what is open

Decided: the decision process of section 1, the features of section 3,
the reward in case units with the boundary rule, PPO with a warm start
from the iteration-zero classifier, leave-cases-out evaluation.

Open until data exists: λ, E, the number of real cases, whether
synthetic pretraining is used, whether a critic or group-relative
advantages work better on this data. Each is a sweep, not a design
decision.

## Sources

- TRIM: https://arxiv.org/abs/2601.10245 (PPO on terminal correctness minus token cost; two-layer MLP over four numbers; hyperparameters in its Table 12)
- Budget-Aware Agentic Routing via Boundary-Guided Training: https://arxiv.org/abs/2602.21227 (SFT warm start, boundary-normalized reward, reference-guided advantage)
- Router-R1: https://arxiv.org/abs/2506.09033 (PPO, convergence within about 100 steps)
- The Replay Gap: https://arxiv.org/abs/2608.08239 (serving noise, control branches)
- Learning whom to trust in navigation: https://arxiv.org/abs/2307.16710 (per-step binary switch trained with PPO; switch trained on data the learned policy never saw)
