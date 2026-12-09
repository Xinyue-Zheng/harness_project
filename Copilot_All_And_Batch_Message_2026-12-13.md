# Reply to the Copilot: "all" is selectable, and one action carries several requests

The author sends this block after checking that the LLM copy's
coverage request accepts only inside, rim, sparse_r and near_edge,
so the model reads beyond parts sparsely and rim items one per
round, and a run takes many more rounds than the rule.

```
Two changes in outage_harness_langgraph_sparse, nothing in the
rule copy or in completion_v5.

1. Add kind "all" to the coverage request. Its parameter object is
   the same as for the other kinds, the item identifier and the kind,
   and nothing else:

     {"action": "query_coverage",
      "parameters": {"requests": [{"area": "S01", "bin": 4, "kind": "all"}]}}

   Use the field names the declaration already has (if the kind
   field is called pattern, the value "all" goes there). No n, no
   radius. It is valid on every open coverage item and reads every
   unread location of the item's part, built by the same function
   the greedy copy's "all" candidate uses. Its cost in the item line is the number of
   unread locations. The tool declaration, the validator, the
   executor, the decision schema (built from the declaration) and
   the action forms text all gain it. Schema test: a coverage object
   with kind "all" and no n passes.

2. One coverage action may carry several requests, as the rule copy
   sends several items in one action. If the request list is already
   accepted, change only the text: the action forms block says that
   one action may list several requests, and the example object
   shows two requests of different kinds on different items, for
   example:

     {"action": "query_coverage",
      "parameters": {"requests": [{"area": "S01", "bin": 4, "kind": "all"},
                                  {"area": "S03", "bin": 7, "kind": "rim"}]}} If the
   validator or executor accepts one request only, make them accept
   a list, each request checked on its own, and the action rejected
   as a whole if any request fails, with the failing request named.

Report the declared coverage kinds with their fields, whether a
list of requests was already accepted, and the new example object.
```

## Note for the author

The LLM then has the same list greedy scores: inside, rim, sparse_r,
all, near_edge, expand, the two KPI actions, finish. Rounds fall
for two reasons: a beyond part can be read in one action, and
several rim items can be read in one round. Both LLM cases must run
again; the runs without "all" are the ones that lost covered points.
