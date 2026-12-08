# Reply to the Copilot: gap targets are item identifiers, and a bad gap does not reject the action

The author sends this block after the replay produced a valid
coverage request that the validator rejected because gap.targets
held a bin description instead of an area ID.

```
Change the gap validation in outage_harness_langgraph_sparse.

1. A gap target is the identifier of an open item exactly as the
   item line prints it: for a coverage item the area ID and the bin
   (one string, the form the item line uses, for example "S01 bin
   4"); for a KPI item the cell ID; for an edge item the bin. The
   item lines, the action forms block and the example object use
   this form, and the gap schema describes targets as an array of
   such strings. If an item line prints an identifier in any other
   form, change the line, not the validator.

2. The validator rejects a decision only for the action: unknown
   action, wrong fields, precondition not met, not affordable. A gap
   whose targets do not match any open item is recorded in the step
   record as gap_unmatched: true and the action is executed. The gap
   is the model's report; the action is what the program runs.

3. Two tests: a decision with a valid action and a gap target that
   matches no item is executed and its step record has
   gap_unmatched: true; a gap target in the printed item form
   matches its item.

Report the exact target form the item lines now print for each item
kind.
```
