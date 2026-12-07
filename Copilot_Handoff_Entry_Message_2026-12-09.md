# Reply to the Copilot: how to continue the rule graph from the LLM's saved State

Send this in the same chat. The Copilot reported that `handoff.py` and
`discovery.py` do not exist yet, that the rule graph has no entry that
accepts a saved State, and that the instruction forbids editing the
rule package. Before sending, fill the path of
the existing metrics table in point 3; it holds a cell name, so it is
not stored here.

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

3. Reference metrics in the handoff table. This table was made for one
   case already and holds the metrics I want for every row:

   <path of the existing table>

   Read it, find the code that produced it, and append its columns to
   every row of handoff_table.md when --reference <reference folder>
   is given, computed by the same code: among them the run's queried
   points with coverage from the outage cells as a share of the
   reference's points with that coverage, and the coverage-hole points
   the run detected as a share of the reference's. Keep its column
   names. If an input is missing for a run, leave the column out for
   that run and say so under the table. Do not write a second version
   of that code.

Then run the tests, and give me the discovery command and the oracle
handoff command per case.
```
