# Reply to the Copilot after it stopped on the handoff sweep

Send this in the same chat. It answers the four points of the Copilot's
report: no resume entry in the rule package, expansion organized around
the down-cell sites, the handoff assumed to be offline, and the gate
tools missing from the environment.

```
Four answers, then continue with the instruction in this session.

1. Start from a saved Step. Write the adapter in handoff.py, as part 0
   says. It reads Step k of the LLM run, takes its State after, its
   counters and its query cache, copies rounds 1..k into the new run
   directory, and calls the round loop of outage_harness_rule_based
   from the loop guards with that State. If langgraph_runner.py has no
   entry below "start from a task", call the function that runs the
   rounds directly; do not edit langgraph_runner.py. For k = 0 start a
   normal run of the rule package on the task of the LLM run with its
   limits.

2. Expansion origin. Report it as found and continue. Do not change
   completion_v4.py. The handoff table shows what the rule does with
   the LLM's State; whether its open items pick up the areas the LLM
   found is a result, not something to fix now.

3. The handoff is not offline. "Read stored files only" applies to
   discovery.py and to reading the LLM run. After the switch, the rule
   rounds are live rule runs: they make point calls and KPI calls the
   way every rule run does, through the existing client and cache. The
   author runs them with the commands of part 5, not you. Do not stop
   on a missing cached response and do not substitute data; let the
   rule run query as it always does.

4. Gates. uv, Ruff and ty are not in this environment. Skip the three
   gate commands. Install nothing. Run the tests of part 3 with the
   project's Python the way the existing tests run, and report the
   result.

Then give me the command lines of part 5 with the paths filled in.
```
