# Reply to the Copilot: the decision schema declares every action's parameters

The author sends this block after the Copilot confirmed that the
model-facing decision schema lists only the coverage parameters
under action.parameters (runner.py:22).

```
The decision schema is the cause. Change it in
outage_harness_langgraph_sparse, runner.py, and nothing in the text.

1. action.parameters is one object per action, selected by the
   action name: a oneOf (or the equivalent the client supports) with
   one branch per declared action, each branch listing that action's
   fields as required and no other field allowed. The branches come
   from the tool declarations that already specify the KPI fields;
   build the decision schema from them, so there is one definition.
   Coverage keeps its requests; query_lte_rrc_prb and the NR action
   have cell_ids (array of strings), start_time, end_time; expand has
   bin; finish has no field.

2. Remove the JSON-object fallback of the client. If the endpoint
   rejects the schema, the run stops with the endpoint's message. A
   run that silently went on without the schema is not comparable to
   one that had it.

3. One test: the decision schema and the tool declarations name the
   same actions with the same fields; a KPI object with a coverage
   field fails validation against the schema; a coverage object with
   cell_ids fails.

Then replay round 1 of both failing runs as in part 6 of the short
context instruction, and report whether the endpoint accepted the
schema in each call.

Run 1: <run folder>
Run 2: <run folder>
```
