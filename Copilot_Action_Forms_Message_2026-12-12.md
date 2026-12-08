# Reply to the Copilot: action forms in the short context

The author sends this block after the short context of
`Copilot_Short_Context_2026-12-11.md` made the model mix KPI and
coverage parameters.

```
The short text has no action form to copy from, so the model fills
the KPI action with coverage parameters. Four additions to the
renderer of outage_harness_langgraph_sparse, nothing else.

1. One block "Action forms", after the pattern sentence, printed
   once per round, with the exact action names and parameter names
   the validator accepts, one line per action: query_coverage with
   area, bin, pattern, n, radius; query_kpi with cells and weeks;
   expand with bin; finish. Take the names from the validator's own
   declaration; do not retype them.

2. The item lines for KPI and edge carry their full action text, so
   that the model can copy them:
     KPI: query_kpi cells=[<ids>] weeks=1..8, <n> cell-queries, <left> left
     <site> bin <b> edge: expand bin=<site>/<b>

3. The rejection message for an action with parameters that do not
   belong to it prints the expected form of that action, from the
   same declaration as point 1.

4. If the fixed text does not already show one example of the output
   object with purpose, gap and action, add one at its end, with a
   coverage action and a KPI action as two examples.

Then repeat the replay of part 6 on round 1 of the failing run and
on the first round of the second run where a mixed action was
rejected. Print both replay files and the new text of each.

Second run: <run folder>
Round:      <round number of the first mixed action>
```
