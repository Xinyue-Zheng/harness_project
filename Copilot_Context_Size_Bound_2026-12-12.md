# Instruction for the Copilot: the rendered text carries counts, not records

Applies to `outage_harness_langgraph_sparse` only. The measured
round-2 text of the failing run was 322,845 chars: open items
226,226 chars in 44 lines, other evolving evidence 68,418 chars in
376 lines, fixed text 26,228, areas 4,427. The model had 58 output
tokens left in a 131,072-token window.

```
The rendered text must not scale with the number of locations read
or the number of KPI rows returned. Only with the number of printed
items, areas and cells. Change the renderer of
outage_harness_langgraph_sparse and nothing in the check, the
validator or the executor.

1. Open item lines. An item line holds only: area ID, bin, item
   kind, the count of unsettled locations, and the cost of each
   valid action on it (sparse_r m, all n, inside n, rim n, near_edge
   n). No location identifiers, no coordinates, no grid ids. If the
   line today lists the item's locations, remove the list; the
   executor selects locations from the State, not from the text.
   Every item line is under 160 chars. A KPI item line holds the
   complete request as it does now.

2. The evidence section. Report what the 376 lines contain. Then
   render one line per KPI cell and technology with the summary
   numbers the KPI step already stores in State for that cell, and
   nothing per week or per hour. Provenance (which round read which
   location) is not in the model's text; it stays in the step
   record. Anything else in this section that is a record rather
   than a computed number is removed in the same way; list what was
   removed.

3. Fixed text. Report the 229 lines by part (task, geography,
   action forms, example). No change unless a part repeats
   information that an item line already carries.

4. Tests, synthetic, under tmp_path:
   a. Render the same State with 100 and with 10,000 unread
      locations per open item: the open items section has the same
      chars in both.
   b. Render with 8 and with 80 weeks of KPI rows for one cell: the
      evidence section has the same chars.
   c. Every item line is under 160 chars and contains no location
      identifier of the State.

5. Report: the section split of the failing run's round-2 State
   rendered by the new renderer, same table as before, and the
   total chars and local tokens.

No point or KPI call. No run.

Failing run: <run folder>
```

## Note for the author

Why this and not a token budget: a cap would cut the list at some
item and the model would then act on a truncated State without
knowing it. The location list has no use in the text, because the
program, not the model, selects the locations of an action. Removing
it makes the text size a function of the number of items, which the
40-item cap already bounds, and the window stops being a variable of
the experiment.
