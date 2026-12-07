# Reply to the Copilot: oracle handoff instead of a sweep

Send this in the same chat, after `handoff.py` exists. It replaces the
default sweep with the oracle handoff, makes the handoff command write
the three-row table directly, and adds the reference columns and the
issue map when the workspace has them.

```
Three changes to handoff.py, then run the tests again and give me the
command lines.

1. No default sweep. Drop --every. --k keeps its meaning: exactly the
   rounds listed. Add --oracle, which needs --rule-run <rule run folder
   on the same case>. With --oracle, choose k as follows:
   a. Discoveries: the covered locations the LLM run charged that the
      rule run did not charge, with the LLM round that charged each.
   b. Attribution: each discovery counts under the earliest LLM round
      that charged a covered location in the same area, so a later
      query of an area already found counts under the round that
      found the area.
   c. k is the largest round with a count after attribution. If there
      is no discovery, k is 0 and the table says so.
   Write above the table: the attributed histogram (round, count,
   areas), the chosen k, and the cumulative locations at k.

2. The table. handoff_table.md has one row per run, in this order,
   each with the eight columns of quick_table.py:
   - "rule alone": the metrics of --rule-run as stored; no new run;
   - "LLM alone": the metrics of --llm-run as stored; no new run;
   - "oracle handoff, k = <k>": the new run, rounds 1..k copied from
     the LLM run, the rule from the State after round k;
   - with --k, one more row per listed k, labelled "handoff, k = <k>".
   Add two columns: LLM rounds and rule rounds in the run. The best-k
   line is not needed when only the oracle row exists.

3. The reference columns and the map. Find the module that writes
   reference_comparison.md for a run and the function that draws the
   issue map of a run. Add --reference <reference folder>; when it is
   given, append to every row the values that reference_comparison.md
   reports for a run, computed by that module's own functions, and
   write the issue map of each handoff run into its run folder with
   that function. Do not write a second version of either. If the
   module or the function does not exist, or needs an input the
   handoff run does not have, report it and leave the columns out.

Everything else stays as built. Then give me, per case, the discovery
command and the oracle command:

python -m outage_harness_impact.handoff --rule-package <package> --out <case folder>/handoff --llm-run <LLM run> --rule-run <rule run> --oracle [--reference <reference folder>]
```

Why the oracle k is the last attributed discovery round: the handoff
keeps everything the LLM found in rounds 1 to k, so the smallest k that
keeps every discovery is the round in which the LLM first hit the last
of the areas the rule never found. Any earlier k loses an area; any
later k spends LLM rounds on queries the rule does itself.
