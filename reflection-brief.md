# Reflection Brief — Harness Engineering Capstone

**Name:** Veduruparthi Hema Ratnankitha
**Date:** 2026-12-14

Replace each `→` with your answer. **Every answer cites at least one artifact from your own runs** — a run ID, file path, token count, claim outcome, or test count. Uncited answers do not pass. 3–6 sentences each unless noted. Paste short artifact snippets where they help.

**Environment**

- Model(s): `claude-sonnet-4-6` (System 1 primary run) and `claude-haiku-4-5-20251001` (System 1 first run + System 2 default); System 3 needs no API; System 4 ran offline against a recorded response. All API traffic routed through the Vocareum gateway (`ANTHROPIC_BASE_URL=https://claude.vocareum.com`).
- OS / Python: macOS (darwin 25.6.0); Python 3.12.3 in a separate `.venv` per system (`anthropic==0.39.0` for System 1 vs `0.69.0` for System 2, so they cannot share an env).
- Approx. API spend: ~$1.05 total (System 1: $0.1103 haiku + $0.7256 sonnet for the post-fix run of record `20260913_131144` in `evidence/system-1-claims/summary.md`, plus iteration re-runs; System 2: ~$0.20; smoke tests negligible).

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** Quote the `stop_reason` sequence from one trace. Name the file and function that decides continue-vs-stop, and how.
   → From `evidence/system-1-claims/traces/claim_04_neighbor_injury.jsonl` (run of record `20260913_131144`) the per-turn `stop_reason` sequence is `tool_use → tool_use → tool_use → tool_use → end_turn` (turns 1–5). The decision lives in `run()` in `claims_intake/loop.py`: it runs a `while True:` and branches purely on `response.stop_reason` — it appends the assistant turn and `continue`s on `"tool_use"`, returns a `FinalState` on `"end_turn"`, and raises `UnexpectedStopReason` on anything else. No assistant text or turn counter is consulted; `stop_reason` is the only control signal crossing the model/harness boundary.

2. **Anti-pattern.** Name one anti-pattern `test_antipatterns.py` checks for. What would break in your run if the loop used it?
   → `test_no_integer_literal_iteration_cap_in_loop` forbids a `while turn < N` / `for _ in range(N)` cap as the stopping mechanism (only a config-sourced `Budget` is allowed). In my sonnet run `claim_05_auto_collision` took 6 turns and `claim_02_stolen_bike` took 6 (`evidence/system-1-claims/summary.md`); a hardcoded cap of, say, 5 would have truncated those two mid-claim *before* `route_to_adjuster` fired, silently converting successful routes into incompletes. The companion `test_no_string_membership_against_text_in_loop` would likewise break control flow if the loop keyed off prose like `"done" in text`.

3. **Tool design.** Pick two tools with overlapping inputs. How do the descriptions prevent misrouting? What did a structured tool error let the agent do that a generic string would not?
   → `route_to_adjuster` and `escalate_to_human` (in `claims_intake/tools.py`) both terminate the claim and both take a summary field, so they overlap. Their descriptions both start `TERMINAL TOOL.` but give mutually exclusive triggers — route when "classification confidence is at least 0.6", escalate when "confidence is below 0.6 even after clarification" — which keeps the model from firing both. Structured errors follow `{"is_error": true, "error_category": ..., "is_retryable": ..., "message": ...}`; e.g. `route_to_adjuster` returns a `permanent`, non-retryable error `"classify_claim must be called before routing"` if prerequisites are missing, so the agent can self-correct by calling the missing tool rather than blindly retrying an opaque string.

4. **Your numbers.** Quote the turn count and cost for one claim. How does it differ from the README sample, and why?
 → In run 20261211_112841, claim_04_neighbor_injury routed to the liability queue at high severity in 5 turns, using 21,859 input tokens and 1,247 output tokens, at an estimated cost of $0.0028 (exercises/03-dynamic-decomposition/solution/runs/20261211_112841/summary.md). The full eight-claim run cost $0.0220. This differs from the earlier Sonnet experiment because this run used Haiku, which has a lower token price. The result demonstrates why model identity and run ID must accompany cost comparisons.

### System 2 — Context strategy

5. **The reduction.** From `budget.json`: baseline tokens, assembled tokens, reduction %. Which section dominates the assembled context, and why keep it verbatim?
   → In runs/20261214-085850/budget.json, the baseline is 52,347 tokens and the assembled context is 22,828 tokens, a reduction of 56.39%. The active section dominates with 21,374 tokens, approximately 93.6% of the assembled context. It is the still-open payment-method-update issue, so it is preserved verbatim to retain the customer's exact wording, the AVS_MISMATCH failure code, and the payment-method status. The 270-token case_facts block separately preserves structured facts needed for reliable retrieval.

6. **Summarize vs preserve.** State the rule for what gets summarized vs kept byte-exact, citing your per-section token numbers.
   → The rule is to summarize resolved conversations while preserving the active conversation byte-exact. In runs/20261214-085850/budget.json, the resolved refund section is compressed to 640 tokens from 16,357 input tokens, while the resolved subscription section is compressed to 565 tokens from 15,836 input tokens. The active section remains at 21,374 tokens, and the structured case_facts block occupies just 270 tokens. This balances context reduction with the need to preserve exact information for unresolved customer requests.

7. **Facts block.** Compare `eval.jsonl` to `eval_control.jsonl`. Which question regressed, and what does that prove?
  → runs/20261214-085850/eval.jsonl shows 6/6 questions passing with the case-facts block included. In runs/20261214-085850/eval_control.jsonl, removing the facts block causes Q6 to fail: the model cannot recover the exact structured status token in_progress. Q1 still passes because the $22.14 refund amount is also available in the retained conversation history. This demonstrates that the facts block is particularly valuable for preserving exact structured fields that may otherwise be lost during summarization.

### System 3 — Claude Code config

8. **Path-scoped rules.** Quote the glob frontmatter from one rule file. Why is it better than a directory-level CLAUDE.md for cross-cutting conventions?
   → From `evidence/system-3-claude-code/config_snippets.txt`, `.claude/rules/tests.md` declares:

   ```yaml
   paths:
     - "**/*.test.tsx"
     - "**/*.test.ts"
   ```

   A single glob rule activates for co-located test files *anywhere* in the monorepo — under both `src/components/**` and `src/api/**` — whereas a directory-level `CLAUDE.md` would force you to duplicate the same testing conventions into every directory that happens to hold tests, and they'd drift out of sync. `.claude/rules/api.md` scopes narrowly with `paths: ["src/api/**/*"]`, so API conventions never leak into React edits.

9. **Forked skill.** Quote the `context: fork` and `allowed-tools` lines. What does running forked + read-only buy you? What breaks without it?
   → From `evidence/system-3-claude-code/config_snippets.txt`, `.claude/skills/deploy-check/SKILL.md` sets `context: fork` and an `allowed-tools:` list of read-only entries (`Read`, `Grep`, `Glob`, `Bash(git status:*)`, `Bash(git diff:*)`, `Bash(git log:*)`, `Bash(git rev-parse:*)`, `Bash(git ls-files:*)`, `Bash(gh pr view:*)`). Forked + read-only buys isolation and safety: the pre-deploy validation runs in a sub-agent whose verbose output never pollutes the main session's context, and the allowlist makes it structurally incapable of writing files or triggering a deploy. Without `context: fork` the check's output balloons the main context; without the read-only allowlist a "check" could mutate the repo or actually push.

10. **Scope.** From the validator output: project-level vs user-level scope. Give one example of each from this config.
    → The validator prints `OK` / exit 0 (`evidence/system-3-claude-code/validator_stdout.log`) after checking the project-level `.claude/` hierarchy committed to the repo — `claude_tree.txt` shows `.claude/rules/`, `.claude/commands/review.md`, and `.claude/skills/deploy-check/SKILL.md`, all project-scoped (shared with the whole team via version control). A user-level example is a personal `~/.claude/CLAUDE.md` — the same instruction location but scoped to one engineer's machine and not validated by `python -m ecommerce_team_config .`, which only walks the project tree.

### System 4 — Orchestration

11. **Push work down.** Defects the SQL query returned vs warm-tier total. Name the indexed query. Why does the model never see the full history?
    → The indexed query is WarmStore.defects_since() in shift_monitor/warm.py, using SELECT * FROM defects WHERE ts > ? ORDER BY ts DESC LIMIT ?, backed by CREATE INDEX idx_defects_ts ON defects(ts). In my submitted System 4 run, evidence/system-4-shift/shift_stdout.log records 17 new defects returned for the April 1 cutoff, out of 40 total defects in the warm tier (metrics.txt). The model never receives the complete defect history because filtering and retrieval happen directly in SQLite. Only the relevant results are passed into the current session, reducing unnecessary context and keeping the orchestration bounded.

12. **Crash recovery.** The resume-vs-fresh decision and its staleness threshold (`recovery.py`). Why is a fresh start with an injected summary sometimes more reliable than resuming?
    → `recovery.decide()` uses `STALE_RESUME_THRESHOLD_MINUTES = 30`: with no steps or a completed manifest it returns `"fresh"`; if the last step's timestamp is within 30 minutes of `now` it returns `"resume"`, otherwise `"fresh"` (`shift_monitor/recovery.py`, confirmed by `test_threshold_constant_is_30_minutes` in `evidence/system-4-shift/pytest.log`). A stale partial (older than 30 min, ~1/16 of the 8-hour cycle) may reference tool state or a defect set that has since changed, so replaying it risks acting on inconsistent mid-flight assumptions; restarting fresh but injecting the manifest's captured findings as a summary preserves the useful conclusions while dropping the brittle in-progress state.

13. **Small state.** Byte size of your `hot_state.json`. Why does the budget matter for a system run once per shift, indefinitely?
   → The submitted System 4 hot_state.json is 965 bytes, as recorded in evidence/system-4-shift/metrics.txt. It stores only compact information such as recent defect hashes, the current shift summary, active alerts and threshold statuses. The approximately 5 KB budget matters because the orchestrator runs once per shift indefinitely. Without a size limit, historical information could accumulate across shifts, increasing prompt size, cost and latency. Keeping hot state compact ensures future runs remain predictable and pushes historical information into retrievable warm storage.

---

## Part 2 — Synthesis

*Graded on connecting two or more systems. Cite a named file/artifact from each.*

14. **Three layers.** Point to a file/artifact for each layer and justify.
    → Model: `claims_intake/system_prompt.py` + the `classify_claim` tool calls visible in `evidence/system-1-claims/traces/claim_04_neighbor_injury.jsonl` — the LLM owns the domain judgment (claim type, severity, confidence).
    → Harness: `run()` in `claims_intake/loop.py` — the deterministic `stop_reason`-driven loop that turns model decisions into tool executions, proven by the 29 passing tests in `evidence/system-1-claims/pytest.log`.
    → Orchestration: `shift_monitor` `run-shift` pipeline with tiered hot/warm state — `evidence/system-4-shift/shift_stdout.log` (`run_shift start/done`) plus the 661-byte `hot_state.json` — coordinating one bounded invocation per 8-hour shift.

15. **Deterministic vs prompt.** Cite one behavior guaranteed in code (terminal tool, read-only allowlist, atomic write, byte budget) and one guided by prompt. When is each right?
    → Guaranteed in code: `route_to_adjuster` in `claims_intake/tools.py` returns a `permanent` error unless `classify_claim` *and* `assess_severity` ran first, and a `terminal_called` guard blocks a second terminal call — invariants that must never depend on model whim. Guided by prompt: *which* severity bucket to pick is left to the model via the dollar-range rules in `system_prompt.py`, reflected in the `high` severity chosen for `claim_04` in `evidence/system-1-claims/summary.md`. Code enforcement is right for safety/ordering invariants; prompt guidance is right for open-ended judgment that can't be exhaustively enumerated.

16. **Context, two faces.** Compare context management in System 2 (intra-session) and System 4 (cross-session) with cited numbers from both. Same principle, different mechanism — how?
 → System 2 manages context within a conversation: runs/20261214-085850/budget.json shows a reduction from 52,347 to 22,828 tokens (56.39%), preserving the 21,374-token active section while compressing resolved sections. System 4 manages context across separate shifts: evidence/system-4-shift/metrics.txt records a 965-byte hot state, while the warm SQLite tier contains 40 defects, with 17 returned for the April 1 cutoff. Both systems follow the same principle: keep the immediately relevant working context small and preserve the remaining information in retrievable storage. System 2 achieves this through summarization and structured facts; System 4 uses persistent hot and warm storage with indexed SQL retrieval.

17. **Reliability you can't see in one run.** Name one behavior a test guarantees that a single successful run would not reveal. Why does it matter before shipping?
    → `test_antipatterns.py` (part of the 29 in `evidence/system-1-claims/pytest.log`) statically guarantees the loop never drives control flow via string-membership on assistant text or an integer iteration cap. A single green run — even my clean `claim_04` route — can't reveal this: the loop could "work" by accident on these fixtures while being one prose change away from breaking. Before shipping this matters because production inputs vary far more than eight fixtures, and a text-keyed loop would fail silently on the first unexpected phrasing. (System 4's `test_two_forks_produce_independent_scratchpads` similarly guarantees fork isolation that a single non-forked run never exercises.)

18. **Blast radius.** Pick one system. What's the blast radius if it misbehaves, and what's the kill switch? Ground it in that system's tools, enforcement points, and state.
    → System 1. The blast radius is bounded by its seven tools (`claims_intake/tools.py`): the only side effects are appending to `queues/*.jsonl` and `escalations.jsonl` inside the per-run `run_dir` — no tool deletes data or calls an external system, and the `terminal_called` guard prevents double-routing a claim. The kill switch is the `Budget` (token + wall-clock, `max_wall_clock_s=180`) which raises `BudgetExceeded` instead of looping forever, plus `UnexpectedStopReason` which halts loudly on any unplanned `stop_reason`. State is a per-claim `ClaimSession`, so a misbehaving claim can't corrupt its neighbors — and the orchestrator's completion guard (see Q20) now guarantees each claim independently reaches a terminal state (`evidence/system-1-claims/summary.md`: 8/8 terminal).

---

## Part 3 — Honest assessment

19. **What broke.** One thing that failed first try in your environment, and how you fixed it. (If nothing, what you checked to be sure.)
    → System 1's first live run crashed instantly with `TypeError: Client.__init__() got an unexpected keyword argument 'proxies'`. Root cause: `anthropic==0.39.0` passes a `proxies` kwarg that the freshly-installed `httpx 0.28.1` removed. I fixed it by pinning `httpx<0.28` (resolved to `0.27.2`) in that venv, after which the run completed. I also had to `export ANTHROPIC_BASE_URL=https://claude.vocareum.com` — without it the `voc-` key is sent to `api.anthropic.com` and 401s. Separately, haiku left 5/8 claims `incomplete` and the pre-fix sonnet run left 4/8 (`standout/model-comparison.md`, runs `20260913_112904` and `20260913_113120`), confirming that is genuine model behavior (the model ends its turn in prose instead of calling a terminal tool), not a harness bug — the 29 tests including the anti-pattern suite still pass. I subsequently addressed this at the harness level (see Q20): after strengthening the terminal-action mandate and adding an orchestrator completion guard in `run.py`, the full `--all` sonnet run of record `20260913_131144` now terminates 8/8 with 0 incomplete (`evidence/system-1-claims/summary.md`).

20. **What you'd change.** One architectural decision you'd make differently, grounded in what you observed — and what I then implemented.
    → One honest caveat: claim_06_low_confidence_escalation was designed to escalate, but in run 20261211_112841 the model classified it as property_damage with high severity and routed it in 5 turns. The expected outcome is informational rather than asserted by the tests. The harness completion guard guarantees a terminal outcome, but it does not guarantee a particular classification or confidence judgment. Forcing escalation would require overriding the model's own confidence assessment, which the design intentionally leaves to the model.
