# Reply to the Copilot: handoff at fixed rounds

The author sends this block in the same Copilot chat after the oracle
handoff has run. It asks for a handoff at every fifth round of the LLM
run, with the same outputs as the oracle handoff, and for the commands
to run it. The author fills in the output folders.

```
Now run the handoff at fixed rounds, not only at the oracle k, with
the same outputs as the oracle run. Follow these points.

1. --k already takes the listed rounds. I want k = 5, 10, 15, ... up to
   the largest multiple of 5 not above the round count of the LLM run.
   Read the round count of each LLM run from the stored run and tell me
   the count and the k list per case. A k above the round count is an
   error; do not skip it silently.
2. Each k is one live continuation of the rule graph from the LLM's
   State after round k, exactly as the oracle k is run now, in its own
   run folder <out>/k_<k>/ with rounds 1..k copied from the LLM run.
3. handoff_table.md holds the rows "rule alone", "LLM alone", the oracle
   row, and one row "handoff, k = <k>" per k in ascending order, with
   the same columns as the oracle table, the reference columns from
   --reference, and the issue map per row as the oracle run writes it.
   Under the table, two lines: the k with the most covered locations
   found, and among the rows not below "LLM alone" in covered
   locations, the k with the fewest locations queried and the k with
   the fewest seconds. If no row reaches "LLM alone", say so.
4. Tests on the synthetic run: --k 5 10 gives two handoff rows in
   ascending order; a k above the round count stops with a message.
5. Then give me one command per case, ready to copy, with the k list
   filled in, the same rule package, LLM run, rule run and reference
   as the oracle run of that case, --oracle kept so the oracle row is
   in the same table, and the output folder below. The output folder
   is new: if it exists, stop and write nothing. Write nothing into
   the oracle output folder, the LLM run or the rule run; the oracle
   result stays as it is. Do not run the commands; I run them
   overnight.

Output folders
  city case:  <output folder>
  rural case: <output folder>
```

Why the fixed rounds: the oracle k is chosen after reading the LLM
run, so a reviewer can say it uses the result it is measured on. The
k list 5, 10, 15, ... is fixed before any run is read. The oracle row
then stands as the upper bound of one switch, and the fixed rows show
what a switch gives without that knowledge, and how much the result
moves with k.
