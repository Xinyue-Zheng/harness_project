# Short rendered context for the LLM copy (instruction for the Copilot)

Applies in the workspace `outage_agentic_analysis`, to the LLM copy
`outage_harness_langgraph_sparse` only. The rule and greedy copies
are not touched; they do not read the text. It changes how the State
is rendered into the text the model reads, so that the length grows
with the number of open items in lines, not in blocks, and every fact
stays in the text once.

## Why

On rural cases the rendered text is long: many areas, many open
items, and every open item lists every pattern with its cost. Two
runs on one case failed in the same way, the model dropped output
fields and wrote an action name that does not exist. No run on these
cases has performed well, so the test is a replay: the stored rounds
of a failing run, rendered by the new code, sent to the model, and
checked by the validator, with no data call.

## Rules

- Edit only the renderer of the copy (the module that builds the
  text from the State; find it, likely `context_builder.py`) and the
  step record writer, for one new field. Do not change the validator,
  the valid action lists, the check, or the fixed task text.
- Every number printed comes from the same functions the validator
  uses; do not compute a cost in the renderer.
- No `uv`, no Ruff, no ty, no new dependency, no git. No point or
  KPI call. Tests are synthetic under `tmp_path`.
- No truncation anywhere. If the text is too long after this change,
  the run stops with the count; it does not cut the text.

## 0. Measure first

Take the step record of the first rejected round of the failing run
named in the author's message. Report the character count of its
rendered text per section: fixed task text, budget block, lower
bound, areas, open items, rejection. Then apply parts 1 to 4 and
report the same counts for the same State rendered by the new code.

## 1. Areas

One line per area that has an open item or a covered location: id,
kind (settlement or corridor), distance from the nearest site in m,
read, sampled, covered. All other areas in one line: the count, and
"all settled". Nearest first.

## 2. Open items

One line per open item, grouped by area in the order of part 1,
nearest first, in this form and no other:

```
<area> bin <b> inside: <n>
<area> bin <b> rim: <n>
<area> bin <b> beyond: unsettled <U>, sparse_r <m>, all <cost>
<area> bin <b> no evidence: <nearest area>, <cost>
<site> bin <b> edge: expand <direction>
KPI: <cells pending>, <cell-queries that fit>
```

`MAX_ITEMS_LISTED = 40`, a constant at the top of the renderer. The
first 40 items are listed; the rest in one line per kind: "<K> more
<kind> items in <area ids>; their cost is in the lower bound". The
lower bound line stays exact over all items.

## 3. Patterns, once

After the items, one fixed sentence: "On any beyond item you may also
request beyond, near_edge, far_edge, sparse or roadside with n >= 10
at cost n, radius 4 or 10." No per-item pattern lines.

## 4. Order and the record

The text ends with the last rejection message, if there is one. It
is never shortened.

Every step record gets `context_chars` and, if the client reports
it, `context_tokens`, for the text of that round. No limit on the
length in this instruction; the measurement decides it later.

## 5. Tests, synthetic, under `tmp_path`

1. A State with 200 open items renders 40 item lines, one summary
   line per remaining kind, and a lower bound equal to the validator's
   over all 200.
2. Every number on a listed item line equals the cost the validator
   gives that action.
3. With a rejection message present, it is the last line of the text.

## 6. Replay on the failing run

For every round of the failing run named in the author's message,
in order: take the State before the round from its step record,
render it with the new code, send it to the model with the same
fixed text and the same client settings the run used, and pass the
output through the copy's validator against that State. Execute
nothing; make no point or KPI call. Write `<out>/replay.md` with one
row per round:

| round | chars old | chars new | old output: purpose, gap, action valid | new output: purpose, gap, action valid | action old | action new |

"valid" is the validator's answer. Under the table: the count of
rounds where the old output failed and the new one is valid, and the
reverse. Print the file.

## 7. Report back

The two measurements of part 0, the replay table, the files and
lines changed, and anything that could not be done as written.

## The author's message

```
Apply Copilot_Short_Context_2026-12-11.md.

LLM copy:     outage_harness_langgraph_sparse
Failing run:  <run folder>
Replay out:   <output folder>
```
