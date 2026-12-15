# Reflection Brief — Harness Engineering Capstone

**Name:** Veduruparthi Hema Ratnankitha
**Date:** 2026-12-14

Replace each `→` with your answer. **Every answer cites at least one artifact from your own runs** — a run ID, file path, token count, claim outcome, or test count. Uncited answers do not pass. 3–6 sentences each unless noted. Paste short artifact snippets where they help.


**Environment**

- Model(s): System 1: `claude-haiku-5-5` (submitted run); System 2: `claude-haiku-5-5` (runtime default; transcript authoring used `claude-sonnet-5-5`); System 3: no API model required; System 4: `claude-sonnet-5-5` (configured default; actual runtime override not verified).
- OS / Python: Linux; Python 3.13.18 in the verified test environment.
- Approx. API spend: System 1 submitted run `20261211_112841`: approximately $0.0220 estimated. System 2 and System 4 costs are not included because their exact run costs have not been established from the verified artifacts.

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** Quote the `stop_reason` sequence from one trace. Name the file and function that decides continue-vs-stop, and how.
   →In the claim_04_neighbor_injury trace, the stop_reason sequence was tool_use →`tool_use → tool_use → tool_use → tool_use → end_turn`. The function run() in loop.py controls whether the agent continues or stops. It processes tool calls and continues when the response has tool_use, and returns when it receives end_turn. Unexpected stop reasons raise an error instead of silently continuing. This makes the loop dependent on the model's explicit stop reason rather than a fixed turn count.
Artifact: runs/20261211_112841/ — claim_04_neighbor_injury trace; loop.py.

2. **Anti-pattern.** Name one anti-pattern `test_antipatterns.py` checks for. What would break in your run if the loop used it?
   → One anti-pattern checked by test_antipatterns.py is a fixed integer-literal iteration cap in the agent loop. If the loop stopped after an arbitrary number of iterations, a claim requiring additional tool calls could terminate before classification or routing was complete. This would make execution dependent on an artificial limit instead of the model's stop_reason. The submitted System 1 test suite passed 30 tests, including the anti-pattern checks.
Artifact: test_antipatterns.py; System 1 test result: 30 passed.

3. **Tool design.** Pick two tools with overlapping inputs. How do the descriptions prevent misrouting? What did a structured tool error let the agent do that a generic string would not?
   → route_to_adjuster and escalate_to_human both accept information about the claim, but their descriptions distinguish normal adjuster routing from cases requiring human escalation. The routing tool requires a valid queue, summary, classification, and severity, while escalation requires a structured summary with fields such as root cause, case facts, recommended action, and confidence. Their descriptions help the model select the appropriate terminal action. Structured errors identify the specific validation failure, allowing the agent to correct its arguments or choose another action instead of interpreting an ambiguous generic error string.
Artifact: System 1 tools.py and system_prompt.py.

4. **Your numbers.** Quote the turn count and cost for one claim. How does it differ from the README sample, and why?
 → For claim_04_neighbor_injury, the submitted Haiku run used 5 turns, 21,859 input tokens, 1,247 output tokens, and an estimated cost of $0.0028. The full run processed eight fixtures at an estimated total cost of $0.0220. These figures differ from the older README/sample figures because the submitted evidence is from the later claude-haiku-5-5 run rather than the earlier Sonnet run. The actual submitted run is the correct source for this reflection.
Artifact: runs/20261211_112841/summary.md.

### System 2 — Context strategy

5. **The reduction.** From `budget.json`: baseline tokens, assembled tokens, reduction %. Which section dominates the assembled context, and why keep it verbatim?
   →The baseline context contained 52,347 tokens, while the assembled context contained 22,828 tokens, giving a 56.39% reduction. The active conversation section dominates the assembled context at 21,374 tokens. It is kept verbatim because recent unresolved conversation details can contain important wording, chronology, and user intent that could be lost through summarization. The resolved sections are compressed to save tokens while preserving the current active discussion.
Artifact: 04-assemble-and-locate/solution/runs/20261214-085850/budget.json.

6. **Summarize vs preserve.** State the rule for what gets summarized vs kept byte-exact, citing your per-section token numbers.
   →The rule is to summarize resolved historical information while preserving active conversation content and exact operational facts that must not be altered. In my assembled context, the resolved refund section used 640 tokens, the resolved subscription section used 565 tokens, and case facts used 270 tokens. The active section retained 21,374 tokens. This approach reduces repeated historical context while protecting recent conversation details and important structured facts.
Artifact: budget.json, especially per_section_tokens.
7. **Facts block.** Compare `eval.jsonl` to `eval_control.jsonl`. Which question regressed, and what does that prove?
  → All six questions in eval.jsonl passed with the assembled facts block. In eval_control.jsonl, Q6 failed because the model could not recover the exact structured status payment_update_status: in_progress without the facts block. Q1 still passed because the refund amount of $22.14 could be recovered from conversation history. This proves that conversation history alone may not reliably preserve exact operational state, and a structured facts block provides important information that summarization or conversational recall can miss.
Artifact: eval.jsonl and eval_control.jsonl.

### System 3 — Claude Code config

8. **Path-scoped rules.** Quote the glob frontmatter from one rule file. Why is it better than a directory-level CLAUDE.md for cross-cutting conventions?
→ My tests.md rule uses the following frontmatter:

```yaml
description: Conventions for test files (co-located *.test.ts and *.test.tsx)
paths:
  - "**/*.test.tsx"
  - "**/*.test.ts"
```



This applies testing conventions to matching files throughout the repository, regardless of their directory. It is better than putting everything in a directory-level CLAUDE.md because the rule follows the file type and applies consistently across different project areas. It also avoids loading testing-specific instructions into unrelated source files.
Artifact: 02-author-project-scoped-review-command/solution/.claude/rules/tests.md.

9. **Forked skill.** Quote the `context: fork` and `allowed-tools` lines. What does running forked + read-only buy you? What breaks without it?
 → The deploy-check skill includes:

```yaml
context: fork
allowed-tools:
  - Read
  - Grep
  - Glob
```


It also restricts shell commands to read-oriented Git and GitHub checks. Running it in a fork keeps verbose intermediate investigation separate from the main conversation, while the read-only allowlist prevents accidental edits, deployments, or other state-changing actions. Without these restrictions, investigation could clutter the main context or unintentionally modify project state.

Artifact: 03-author-forked-deploy-check-skill/solution/.claude/skills/deploy-check/SKILL.md.

10. **Scope.** From the validator output: project-level vs user-level scope. Give one example of each from this config.
    → The submitted configuration demonstrates project-level scope: for example,`.claude/rules/tests.md` and `.claude/commands/review.md`apply within this repository and define team conventions for this project. A user-level configuration would be a personal Claude Code preference that applies across repositories, but that scope is not represented in my submitted capstone artifacts. Therefore, the verified evidence from this project demonstrates project-level scope, not user-level scope. Artifacts: 04-plan-mode-and-explore-decision-doc/solution/system3-validator.txt, .claude/rules/tests.md, and .claude/commands/review.md.

Artifact: 04-plan-mode-and-explore-decision-doc/solution/system3-validator.txt; project files under .claude/.

### System 4 — Orchestration

11. **Push work down.** Defects the SQL query returned vs warm-tier total. Name the indexed query. Why does the model never see the full history?
    → The warm SQLite database contained 40 defects, while the query for records since April 1 returned 17 defects. The defects_since() method in warm.py executes SELECT * FROM defects WHERE ts > ? ORDER BY ts DESC LIMIT ?, supported by the idx_defects_ts timestamp index. Filtering and ordering happen in SQL rather than loading all records into Python. This means the model can receive only the relevant records and operational summary instead of the entire defect history on every run.
Artifact: 04-fork-scratchpad/solution/shift_monitor/warm.py; data/warm.sqlite.

12. **Crash recovery.** The resume-vs-fresh decision and its staleness threshold (`recovery.py`). Why is a fresh start with an injected summary sometimes more reliable than resuming?
    → The recovery logic in recovery.py uses STALE_RESUME_THRESHOLD_MINUTES = 30. If the last recorded step is within 30 minutes, the system can resume; if the state is stale or unavailable, it chooses a fresh execution. A fresh start with an injected summary can be more reliable because it reconstructs the necessary operational context from persisted state instead of depending on an incomplete or outdated execution history. The test test_threshold_constant_is_30_minutes passed, confirming the configured threshold.
Artifact: shift_monitor/recovery.py; tests/test_us03_crash_recovery.py.

13. **Small state.** Byte size of your `hot_state.json`. Why does the budget matter for a system run once per shift, indefinitely?
   → My submitted hot_state.json is 965 bytes. It contains 17 recent defect hashes, the current shift summary, three active alerts, and threshold statuses. Keeping the hot state small matters because a system running once per shift indefinitely would otherwise accumulate unnecessary historical context and increase token usage and processing cost over time. The larger historical records remain in the warm database, while the hot state contains only the information needed for current operational decisions.
Artifact: 04-fork-scratchpad/solution/data/hot_state.json; verified size: 965 bytes.

## Part 2 — Synthesis

*Graded on connecting two or more systems. Cite a named file/artifact from each.*

14. **Three layers.** Point to a file/artifact for each layer and justify.
    → Model: System 1 system_prompt.py and the claim_04_neighbor_injury trace show the model layer. The model interprets the claim, classifies it, and decides which tool to call.
    → Harness: System 1 loop.py and tools.py show the harness layer. The harness controls the tool-call loop, validates arguments, enforces terminal-action rules, and checks execution budgets.
    → Orchestration: System 4 shift_monitor/pipeline.py, recovery.py, and data/hot_state.json show the orchestration layer. These components coordinate persisted state, recovery, and the flow of work across shifts.

Together, these layers separate reasoning, execution enforcement, and longer-running workflow management.

Artifact: System 1 system_prompt.py, loop.py, tools.py; System 4 pipeline.py, recovery.py, and hot_state.json.

15. **Deterministic vs prompt.** Cite one behavior guaranteed in code (terminal tool, read-only allowlist, atomic write, byte budget) and one guided by prompt. When is each right?
    → In System 1, tools.py deterministically prevents a second terminal action through the terminal_called guard. In contrast, the confidence threshold of 0.6 is communicated through system_prompt.py and tool descriptions as guidance to the model, rather than being independently enforced as a Python routing precondition. Deterministic enforcement is appropriate for safety, validation, and state integrity because those rules must not depend on model interpretation. Prompt guidance is appropriate for reasoning and judgment where the model needs flexibility, but critical business constraints should also be validated in code.
Artifact: System 1 tools.py and system_prompt.py.

16. **Context, two faces.** Compare context management in System 2 (intra-session) and System 4 (cross-session) with cited numbers from both. Same principle, different mechanism — how?
 → System 2 manages context within a conversation by reducing 52,347 tokens to 22,828 tokens, a 56.39% reduction. System 4 manages context across shifts by keeping its hot state at 965 bytes and storing the full warm-tier history separately, with 40 defect records in SQLite. Both systems keep the information needed for the current task readily available while moving less immediately relevant information into a compressed or separately stored form. System 2 uses summarization and context assembly, whereas System 4 uses persistent state tiers and indexed database retrieval.
Artifact: System 2 budget.json; System 4 data/hot_state.json and data/warm.sqlite.

17. **Reliability you can't see in one run.** Name one behavior a test guarantees that a single successful run would not reveal. Why does it matter before shipping?
    → System 4 tests verify that two independent forks produce separate scratchpads and that creating a fork does not mutate the base state. A single successful run might show that one fork works, but it would not reveal whether multiple concurrent or sequential investigations accidentally share or overwrite state. The test suite explicitly checks this isolation behavior. This matters before shipping because state contamination can create incorrect findings and affect unrelated investigations.
Artifact: 04-fork-scratchpad/solution/tests/test_us04_fork_scratchpad.py; final System 4 result: 33 passed in 1.07 seconds.

18. **Blast radius.** Pick one system. What's the blast radius if it misbehaves, and what's the kill switch? Ground it in that system's tools, enforcement points, and state.
    → In System 1, a misbehaving model could misclassify a claim or choose the wrong routing queue, affecting how that individual claim is handled. The blast radius is limited by per-claim session state, separate run records, validated tool arguments, budget checks, and the terminal_called guard in tools.py. Those controls act as the kill switch by preventing duplicate terminal actions and bounding excessive execution, even if the model’s reasoning is imperfect. However, they do not guarantee semantic correctness: in claim_06_low_confidence_escalation, the model assigned confidence 0.6 and routed the claim instead of escalating, showing that execution safety and business-decision accuracy are not the same thing.

Artifacts: System 1 tools.py and the claim_06_low_confidence_escalation run evidence.

---

## Part 3 — Honest assessment

19. **What broke.** One thing that failed first try in your environment, and how you fixed it. (If nothing, what you checked to be sure.)
    → During setup, I treated the environment as the first thing to verify because three of the four systems depend on the shared Claude API configuration. I checked that the capstone was running in the provided Python 3.13 workspace and that the required Claude environment variables were available before running the systems. After that verification, I confirmed the environment by running the claims system successfully and producing the submitted run artifacts, including the later Haiku run 20261211_112841, which processed all eight fixtures. This gave me evidence that the provided workspace configuration was healthy enough for the capstone workflow.

Artifacts: terminal output showing python --version and environment verification, plus System 1 runs/20261211_112841/summary.md.

20. **What you'd change.** One architectural decision you'd make differently, grounded in what you observed.
    → I would strengthen the separation between terminal execution success and semantic outcome validation in System 1. In the submitted run, claim_06_low_confidence_escalation was expected to escalate, but the model assigned confidence 0.6 and routed it as property_damage. The configured threshold allowed routing at 0.6, and the harness checked that a terminal action occurred rather than enforcing the fixture's expected outcome. My proposed improvement is to add explicit fixture-outcome evaluation and stronger escalation rules for ambiguous claims so that a technically valid route cannot silently count as a correct business decision.

Artifact: System 1 runs/20261211_112841/summary.md, claim_06_low_confidence_escalation.jsonl, and the corresponding fixture JSON.
