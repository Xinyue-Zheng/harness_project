# Reply to the Copilot: token split per round before any prompt change

The author sends this block after one LLM rerun ended at the
rejection cap with HTTP 200, finish_reason length, no visible text,
and input plus output tokens equal to 131072 on every failing call.

```
Before changing the prompt or the endpoint, give me the numbers.
From the stored step records and the client log of the two runs,
one table per run, one row per round:

round, prompt_tokens, completion_tokens, visible_text_chars,
finish_reason, context_chars, open_items_printed, areas_printed,
rejections_so_far

Then for the failing run, the rendered text of the last successful
round and of the first failing round, split by section with the
chars of each section (the same split as part 0 of the short
context instruction), and the diff of the two in one line per
section: which section grew, by how many chars.

Also answer: does the request to the endpoint carry anything beyond
the rendered text of the current round, such as earlier rounds'
messages, earlier model outputs, or the tool results? List every
part of the request body and its token count for the failing round.

What is the output token cap (max_tokens or max_completion_tokens)
and the reasoning setting in each call, and were they the same in
the working run?

No code change yet.

Failing run: <run folder>
Working run: <run folder>
```

## Note for the author

The two readings of "input plus output equals the window" need
different fixes, and the split tells them apart:

- Prompt tokens close to the window: the request carries more than
  the rendered State. If the body includes earlier rounds, the prompt
  grows every round and fails at a round count that depends on the
  case. The fix is to send the rendered State of the current round
  only, as the design says, not a shorter renderer.
- Prompt tokens small, completion tokens filling the rest: the model
  spent the whole output budget on reasoning and produced no visible
  text. The fix is an explicit output cap and reasoning setting in
  the call, the same values as the working run.
