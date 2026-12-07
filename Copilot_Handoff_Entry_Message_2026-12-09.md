# Reply to the Copilot: how to continue the rule graph from the LLM's saved State

Send this in the same chat. The Copilot reported that `handoff.py` and
`discovery.py` do not exist yet, that the rule graph has no entry that
accepts a saved State, and that the instruction forbids editing the
rule package. Before sending, paste the workspace's
`reference_comparison.md` into the slot in point 3; it holds case
names, so it is not stored here.

```
Three answers, then write the two files and continue.

1. handoff.py and discovery.py do not exist yet: write them, as the
   instruction says. The two commands become runnable when you have.

2. Continuing the rule graph from the LLM's saved State, without
   editing outage_harness_rule_based. Do it the first way that works:

   a. Through LangGraph itself. Build the rule graph with the package's
      own graph builder and an in-memory checkpointer. Then call
      update_state on a new thread with the LLM's State after round k,
      its counters and its query cache as the values, as_node set to
      the node that precedes the loop guards, and invoke the graph
      with None as input on that thread. The graph continues from the
      loop guards with those values. Write the run folder the way the
      package writes one, with rounds 1..k copied from the LLM run.
      This needs the builder to be importable; if the package only
      exposes a compiled graph without a checkpointer, go to b.

   b. A copy of the rule package. Copy outage_harness_rule_based to
      outage_harness_rule_based_handoff from the directory that holds
      the packages, replace the package name in the copy, remove
      caches, results and runs, and add one entry to the copy's
      runner: start from a stored Step with its State, counters and
      query cache at the loop guards. Change nothing else in the copy;
      every rule, check and limit stays byte for byte. handoff.py then
      runs the copy. The source package stays unchanged, and a search
      for outage_harness_rule_based in the copy, as a package name,
      finds nothing.

   Do not write a loop of your own over the node functions in
   handoff.py. Report which way you used and why the other was not
   possible.

3. The reference columns and the map. Below is a reference_comparison.md
   that the workspace already produces for one run. Find the module
   that writes it. For every row of handoff_table.md, append the
   values of its tables, computed by that module's own functions, with
   the same names, when --reference <reference folder> is given. Use
   table.py:298 where it already computes a ratio. Draw the issue map
   of each handoff run with evaluation_figures.py:381 into its run
   folder; a handoff run is a rule run, so it has the saved state and
   the geometry, and redistribution.json exists when the rule reached
   its impact step. When an input is missing, leave that column or
   the map out for that run and say so in the table. Do not write a
   second version of any of it.

   --- reference_comparison.md, as produced today ---
   <paste the file here>
   --- end ---

Then run the tests, and give me the discovery command and the oracle
handoff command per case.
```
