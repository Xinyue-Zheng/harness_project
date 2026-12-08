# Reply to the Copilot: one greedy, one budget

The author sends this block after the `all` reply. It keeps the
budget-aware selection as the only setting of the greedy copy and
replaces the four commands with one.

```
Two corrections to Copilot_Greedy_Sparse_2026-12-11.md.

1. One setting. The copy always selects as part 3 says: the highest
   gain over cost among the candidates that keep the other open
   items affordable while the lower bound is within the locations
   left, and the highest expected covered locations per location
   read when it is not. Remove the expected_cost setting and the
   RULE_SCORE setting; if a run passes RULE_SCORE, stop with a
   message. For the second case, rim reads use the copy's existing
   p_cov by direction bin and distance band like every other read;
   the rim p_cov of part 3 is withdrawn. Test 2 runs under the one
   setting; test 5 runs once.

2. One budget. The limits of a run are those of the case, read from
   the rule run's run.json as the copy already does, never changed
   per method. Give me one command, ready to copy and not run: the
   greedy copy on the case below at those limits.
```
