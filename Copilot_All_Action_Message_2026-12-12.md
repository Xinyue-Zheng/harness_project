# Reply to the Copilot: the area-wide read returns to the LLM copy's action set

The author sends this block after the LLM copy, with sparse_r as its
only beyond action, found fewer covered locations than the earlier
LLM copy that could read a beyond part in full.

```
Add the area-wide read back to the LLM copy's action set: kind "all"
on a coverage request, area and bin as the other kinds, no count.
It reads every unread location of the item's part, the same request
the greedy copy's "all" candidate sends, built by the same function.
It is valid on every open coverage item, and its cost in the item
line is the number of unread locations. The schema test gains one
case: a coverage object with kind "all" and no n passes. Report
the final action set of the LLM copy with the fields of each kind.
```

## Note for the author

The LLM's action set is then inside, rim, sparse_r, all, near_edge,
expand, the two KPI actions and finish: the list the greedy copy
scores. The rule copy stays as it is and never sends all. With all
the LLM decides where to read densely and where sparsely, which is
the decision the policy comparison measures.
