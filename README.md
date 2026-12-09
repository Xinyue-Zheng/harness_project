# harness_project

Design documents for the outage investigation harness: the rule-based policy, the LLM-based policy, and the router between them. This repository holds Markdown documents only: proposals, literature reviews, and instructions for the internal implementation. Code is in `outage_harness`.

| Date | Document | Content |
| --- | --- | --- |
| 2026-12-03 | [Router_Rule_LLM_Design_and_Test_Plan_2026-12-03.md](Router_Rule_LLM_Design_and_Test_Plan_2026-12-03.md) | Proposal: router positions A, B, C; offline tuning; cost measure; five-step test plan; decisions needed. |
| 2026-12-04 | [Router_Methods_Survey_2026-12-04.md](Router_Methods_Survey_2026-12-04.md) | Survey of router method families with citations and reading status; ladders for the case router and the step router. |
| 2026-12-04 | [Router_Literature_Review_by_Method_Group_2026-12-04.md](Router_Literature_Review_by_Method_Group_2026-12-04.md) | Literature review by design idea: eight method groups, each with its data needs and its fit for routers A and C. |
| 2026-12-06 | [Handoff_Sweep_Proposal_2026-12-06.md](Handoff_Sweep_Proposal_2026-12-06.md) | Proposal: step router over case router; the handoff sweep on existing runs; one-day test plan; steps after it. |
| 2026-12-06 | [Copilot_Handoff_Sweep_2026-12-06.md](Copilot_Handoff_Sweep_2026-12-06.md) | Copilot instruction: discovery analysis over several cases with per-round and cost-checkpoint tables, and the handoff sweep on stored runs. |
| 2026-12-08 | [Copilot_Handoff_Sweep_Message_2026-12-08.md](Copilot_Handoff_Sweep_Message_2026-12-08.md) | Reply to the Copilot after it stopped on the handoff sweep: adapter, expansion origin, live rule rounds, missing gate tools. |
| 2026-12-08 | [Copilot_Reference_Scoring_2026-12-08.md](Copilot_Reference_Scoring_2026-12-08.md) | Copilot instruction: finish the results table against the full-read reference, add recall at equal cost, score the LLM, rule and handoff runs. |
| 2026-12-09 | [Copilot_Handoff_Oracle_Message_2026-12-09.md](Copilot_Handoff_Oracle_Message_2026-12-09.md) | Reply to the Copilot: oracle handoff at the last attributed discovery round instead of a sweep; three-row table; reference columns and issue map. |
| 2026-12-09 | [Copilot_Handoff_Entry_Message_2026-12-09.md](Copilot_Handoff_Entry_Message_2026-12-09.md) | Reply to the Copilot: continue the rule graph from a saved State through LangGraph update_state, or through a copied rule package with one entry. |
| 2026-12-10 | [Copilot_Handoff_Fixed_K_Message_2026-12-10.md](Copilot_Handoff_Fixed_K_Message_2026-12-10.md) | Reply to the Copilot: handoff at every fifth round of the LLM run, same table as the oracle run, commands per case for an overnight run. |
| 2026-12-10 | [Slides_Outline_Rule_and_Handoff_2026-12-10.md](Slides_Outline_Rule_and_Handoff_2026-12-10.md) | Slide outline for the handoff meeting: the vanilla rule explained in three slides, the handoff, the per-case tables and the caveats. |
| 2026-12-10 | [Copilot_Sparse_Beyond_Check_2026-12-10.md](Copilot_Sparse_Beyond_Check_2026-12-10.md) | Copilot instruction: beyond items close by spacing, not by 10 samples; `sparse_r` action; copies of the LLM and vanilla rule packages. |
| 2026-12-10 | [Copilot_Rim_Item_Message_2026-12-10.md](Copilot_Rim_Item_Message_2026-12-10.md) | Reply to the Copilot: the rim item in completion v5, every covered location has its grid neighbours read; rule sends rim first. |
| 2026-12-11 | [Copilot_Greedy_Sparse_2026-12-11.md](Copilot_Greedy_Sparse_2026-12-11.md) | Copilot instruction: greedy rule copy against the spacing check; gain is the settled count; candidates sparse_r, all, rim, interior; commands at full and half budget. |
| 2026-12-11 | [Copilot_Greedy_Sparse_Message_2026-12-11.md](Copilot_Greedy_Sparse_Message_2026-12-11.md) | Reply to the Copilot: `all` stays the area-wide request, gain equals its cost, check unchanged. |
| 2026-12-11 | [Copilot_Greedy_One_Setting_Message_2026-12-11.md](Copilot_Greedy_One_Setting_Message_2026-12-11.md) | Reply to the Copilot: one greedy setting, the budget-aware selection; one budget per case, one command. |
| 2026-12-11 | [Copilot_Short_Context_2026-12-11.md](Copilot_Short_Context_2026-12-11.md) | Copilot instruction: short rendered context for the LLM copy, one line per open item, patterns once, measured before and after. |
| 2026-12-12 | [Copilot_Action_Forms_Message_2026-12-12.md](Copilot_Action_Forms_Message_2026-12-12.md) | Reply to the Copilot: action forms printed once, copyable KPI and edge lines, rejection messages with the expected form. |
| 2026-12-12 | [Copilot_KPI_Parameters_Message_2026-12-12.md](Copilot_KPI_Parameters_Message_2026-12-12.md) | Reply to the Copilot: one JSON parameter form for every action, KPI request printed with cells and timestamps ready to copy. |
| 2026-12-12 | [Copilot_Decision_Schema_Message_2026-12-12.md](Copilot_Decision_Schema_Message_2026-12-12.md) | Reply to the Copilot: decision schema with one parameter object per action, built from the tool declarations; no JSON-object fallback. |
| 2026-12-12 | [Copilot_Same_Action_Set_Message_2026-12-12.md](Copilot_Same_Action_Set_Message_2026-12-12.md) | Reply to the Copilot: the LLM copy declares the same coverage actions as the rule copy; no count n, locations computed by the program. |
| 2026-12-12 | [Copilot_Gap_Targets_Message_2026-12-12.md](Copilot_Gap_Targets_Message_2026-12-12.md) | Reply to the Copilot: gap targets use the printed item identifier; a gap mismatch is recorded, only the action can be rejected. |
| 2026-12-12 | [Copilot_Token_Split_Message_2026-12-12.md](Copilot_Token_Split_Message_2026-12-12.md) | Reply to the Copilot: per-round token split and request body parts of the failing and working LLM runs before any prompt change. |
