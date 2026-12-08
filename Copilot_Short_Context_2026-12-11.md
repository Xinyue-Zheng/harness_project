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
fields and wrote an action name that does not exist. The same case
has not run under v4, and a v4 text on it is as long, so the length
is not caused by v5; v5 added to it.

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
it, `context_tokens`, for the text of that round.
`MAX_CONTEXT_CHARS`, a constant at the top of the renderer, set to
the longest text of the run that performed well in the author's
message; if a rendered text exceeds it, the run stops with the count
and the round.

## 5. Tests, synthetic, under `tmp_path`

1. A State with 200 open items renders 40 item lines, one summary
   line per remaining kind, and a lower bound equal to the validator's
   over all 200.
2. Every number on a listed item line equals the cost the validator
   gives that action.
3. With a rejection message present, it is the last line of the text.
4. A text above `MAX_CONTEXT_CHARS` stops the run with the count.

## 6. Report back

The two measurements of part 0, the files and lines changed, and
anything that could not be done as written. Then one command, ready
to copy and not run: the LLM copy on the failing case.

## The author's message

```
Apply Copilot_Short_Context_2026-12-11.md.

LLM copy:        outage_harness_langgraph_sparse
Failing run:     <run folder>
Good run:        <run folder of a run that performed well, for MAX_CONTEXT_CHARS>
```
