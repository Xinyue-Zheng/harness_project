# Reply to the Copilot: the LLM copy uses the same coverage actions as the rule copy

The author sends this block after the validator of the LLM copy kept
rejecting the model's coverage requests because the request form
still requires a count n, while the rule copy under completion_v5
sends actions without a count. No replay: round 1 is a KPI request,
and beyond items are only reached in later rounds.

```
The LLM copy still declares the old coverage request form with a
count n. Under completion_v5 no action has a count: the program
computes the locations. Make the LLM copy declare exactly the
actions the rule copy sends, and nothing else. Change
outage_harness_langgraph_sparse only.

1. Open the rule copy (outage_harness_rule_based_sparse) and list
   the action objects its rule sends: the inside read, rim, sparse_r,
   expand, the two KPI actions, finish, with the fields each carries.
   That list is the action set of the LLM copy.

2. In the LLM copy, replace the coverage tool declaration, the
   validator's coverage check and the executor's coverage branch so
   that a coverage request has only the fields the rule copy's
   action has (the item it reads: area and bin, and the kind: inside,
   rim or sparse_r). Remove n, the count patterns (nearest n and the
   others) and every other field the rule copy does not send. The
   number of locations and the locations themselves are computed by
   the same functions the rule copy calls; call those functions, do
   not reimplement them. If the rule copy fixes a value as a constant
   (for example the read radius or R_SCREEN_M), the LLM copy uses the
   same constant and does not expose it as a parameter.

3. The decision schema is built from the tool declarations (previous
   message), so it follows. Update the action forms block, the item
   lines and the example object in the rendered text to the new
   fields. Nothing in the text names n any more.

4. Extend the existing schema test: a coverage object with n fails
   validation; a coverage object with area, bin and kind passes; the
   LLM copy's declared actions equal the rule copy's action set
   (same names, same fields).

No replay. Run the test and report the LLM copy's declared action
set with the fields of each action.
```

## Note for the author

A run started under the old action form cannot continue under the
new one: its early rounds chose from a different action set, and the
harness has no resume step. Stop the LLM run and start it again
from round 1 with the changed package. Rule and greedy runs are not
affected by this change and can continue.
