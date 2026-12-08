# Reply to the Copilot: one parameter form, KPI request printed ready to copy

The author sends this block after the model kept answering a KPI
action with the coverage shorthand "S1/full/10" as its parameters.

```
The model writes the coverage shorthand into the KPI action because
the text shows two parameter forms and the KPI form never with
values. Fix it in outage_harness_langgraph_sparse only.

1. One serialization. The parameters of every action are a JSON
   object with named fields, taken from the validator's declaration:
   query_coverage with area, bin, pattern, n, radius; the KPI
   actions, query_lte_rrc_prb and its NR counterpart, with cell_ids
   (a list), start_time, end_time; expand with bin; finish with none.
   The parser accepts this object and nothing else: no slash string,
   no positional list. The action forms block, the example object in
   the fixed text and every rejection message use this one form.
   Remove the shorthand wherever the text shows it.

2. The KPI item line prints the complete request, computed by the
   program, one line per technology, ready to copy:
     KPI: query_lte_rrc_prb {"cell_ids": [...pending cells of that
     technology...], "start_time": "...", "end_time": "..."}
     (<n> cell-queries, <left> left)
   cell_ids are the pending cells; start_time and end_time come from
   the function rule R3 uses for weeks 1 to 8 before the outage. Do
   not compute them in the renderer; call that function.

3. The rejection message for an action whose parameters are not the
   object of point 1 prints the expected object for that action,
   with the values from point 2 when it is a KPI action.

4. The example object in the fixed text shows one coverage action
   and one KPI action, both as the object of point 1, with made-up
   values that are not from any case.

Then replay round 1 of both failing runs as in part 6 of the short
context instruction. Print both replay files and the new text of
each.

Run 1: <run folder>
Run 2: <run folder>
```
