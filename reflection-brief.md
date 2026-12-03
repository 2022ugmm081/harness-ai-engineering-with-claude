# Reflection Brief — Harness Engineering Capstone

**Name:** Vishal Maurya
**Date:** 23 November 2026

## Environment

- **Model(s):** Claude Haiku 4.5 (`claude-haiku-4-5-20251001`) was recorded for System 1. A complete model inventory for all four systems was not captured.
- **OS / Python:** Linux (Vocareum environment), Python 3.13.18.
- **Approx. API spend:** System 1 recorded an estimated total cost of $0.1647 for eight claims. Combined API spend for all four systems was not recorded.

---

## Part 1 — Per-system

### System 1 — Agentic loop

**1. Loop control.**

The trace `runs/20261123_100832/traces/claim_05_auto_collision.jsonl` records the sequence `tool_use → tool_use → end_turn`. Loop control is implemented in `claims_intake/loop.py`, function `run()`. It continues when `response.stop_reason == "tool_use"` and returns when it equals `"end_turn"`. Any unexpected stop reason raises `UnexpectedStopReason`, while a configurable `Budget` provides token and wall-clock safety checks.

**2. Anti-pattern.**

One anti-pattern checked by `tests/test_antipatterns.py` is using string-membership tests against assistant text to control the loop. Such logic could incorrectly terminate or continue based on wording in a model response instead of the API's actual control signal. The implementation uses the structured `stop_reason` field. The tests also check for hardcoded integer iteration caps and hardcoded claim-type equality branching.

**3. Tool design.**

The `classify_claim` and `assess_severity` tools both use claim information, but their descriptions assign different responsibilities. One determines claim category and confidence, while the other assesses severity after classification. In `claims_intake/tools.py`, structured errors distinguish permanent input errors from transient retryable failures. This allows the agent to decide whether to correct its input or retry instead of treating every failure as an undifferentiated string.

**4. Your numbers.**

The trace `claim_05_auto_collision.jsonl` records 3 turns and an estimated cost of $0.0165. It ends with a successful `route_to_adjuster` action. The complete run `runs/20261123_100832/summary.md` processed eight claims: seven routed and one escalated, with total estimated cost $0.1647. The exercise README gives an approximate sample cost of $0.05; our measured total is higher, and the exact cause of the difference was not established.

### System 2 — Context strategy

**5. The reduction.**

The `budget.json` artifact for run `20261123-102634` records 38,708 baseline tokens and 16,886 assembled tokens, a reduction of 56.38%. The active section dominates the assembled context at 15,789 tokens. It remains available because it contains the ongoing conversation and unresolved customer needs. Resolved sections can be represented more compactly because their outcomes matter more than retaining their entire conversation history.

**6. Summarize vs preserve.**

The assembled context contains 15,789 tokens in the active section, 355 in `resolved_refund`, 556 in `resolved_subscription`, and 204 in `case_facts`. The strategy is to preserve the ongoing conversation and important structured facts while compacting resolved history. The `context.md` and `budget.json` artifacts from run `20261123-102634` show this allocation. This reduces token usage without discarding important information needed for follow-up.

**7. Facts block.**

The main evaluation artifact `eval.jsonl` passed all six questions. In the control evaluation `eval_control.jsonl`, where the case-facts block was removed, Q6 regressed while Q1 still passed. Q6 concerned the structured payment update status, available in the main evaluation as `in_progress`. This demonstrates that removing structured facts can cause important state information to be lost even when conversational context remains.

### System 3 — Claude Code config

**8. Path-scoped rules.**

The file `.claude/rules/api.md` contains the glob frontmatter `paths: - "src/api/**/*"`. This means the API conventions apply to matching API files instead of being loaded as general instructions everywhere. A directory-level `CLAUDE.md` is useful for local guidance, but path-scoped rules are better for cross-cutting conventions that should activate only for matching paths. The configuration was validated successfully with `python -m ecommerce_team_config .`, which returned `OK`.

**9. Forked skill.**

The file `.claude/skills/deploy-check/SKILL.md` contains `context: fork` and an `allowed-tools` list restricted to read-oriented operations such as `Read`, `Grep`, `Glob`, and selected Git and GitHub inspection commands. Running the skill in a forked context isolates its work from the main conversation. The read-only allowlist prevents the deployment check from modifying files or performing deployment actions. Without these restrictions, a validation task could have a wider operational blast radius than intended.

**10. Scope.**

The project-level scope is represented by `solution/CLAUDE.md` and the `.claude/standards/` and `.claude/rules/` directories. For example, `.claude/rules/api.md` applies API conventions to matching project files. The scope table in `CLAUDE.md` also documents user-level locations such as `~/.claude/CLAUDE.md` and `~/.claude/skills/`. These are documented user-level examples; the project validator output `OK` confirms the project configuration, not that personal user-level files were created.

### System 4 — Orchestration

**11. Push work down.**

The warm database query returned 0 recent defects, while the warm-tier total was 40. The `defects_since` query in `shift_monitor/warm.py` uses `SELECT * FROM defects WHERE ts > ? ORDER BY ts DESC LIMIT ?`. Its query plan reported `SEARCH TABLE defects USING INDEX idx_defects_ts (ts>?)`. The model receives bounded query results and summaries instead of the entire historical database, which reduces context usage and keeps retrieval efficient.

**12. Crash recovery.**

The file `shift_monitor/recovery.py` defines `STALE_RESUME_THRESHOLD_MINUTES = 30`. A partial run can resume when its last step is within 30 minutes; otherwise the system starts fresh and uses a manifest summary. A fresh start can be more reliable when old scratchpad state is stale or incomplete because it avoids continuing from potentially invalid intermediate work. The recovery decision is based on recorded state and timestamps rather than relying only on conversational memory.

**13. Small state.**

The recorded `data/hot_state.json` file was 643 bytes, and `data/shift_scratchpad.jsonl` was 322 bytes. Keeping hot state small matters because the system runs repeatedly across shifts and must retain useful state without accumulating unlimited history. Bounded state helps control context size and makes recovery easier. These measurements are recorded in `system4-results.txt`.

---

## Part 2 — Synthesis

**14. Three layers.**

**Model:** System 1 uses the model response and its structured `stop_reason` to decide whether another tool interaction is needed. The trace `runs/20261123_100832/traces/claim_05_auto_collision.jsonl` demonstrates this behavior.

**Harness:** System 3 provides project instructions and path-scoped rules through `solution/CLAUDE.md` and `.claude/rules/api.md`. These define how the coding agent should work within the repository.

**Orchestration:** System 4 coordinates durable and temporary state through `shift_monitor/warm.py`, `shift_monitor/recovery.py`, and `data/hot_state.json`. Together, these artifacts show how the system retrieves historical information and manages recovery between shifts.

**15. Deterministic vs prompt.**

In System 1, `claims_intake/tools.py` enforces terminal-action guards and prevents invalid or duplicate terminal actions. This is deterministic behavior because important safety checks should not depend only on model instructions. The system prompt guides the agent to classify the claim, assess severity, and choose an appropriate terminal action. Prompts are suitable for guiding decisions, while code enforcement is better for rules that must always hold.

**16. Context, two faces.**

System 2 manages context within a conversation: its `budget.json` records a reduction from 38,708 to 16,886 tokens, or 56.38%. System 4 manages state across shifts: `data/hot_state.json` was 643 bytes, and `recovery.py` uses a 30-minute staleness threshold. Both systems preserve useful information while avoiding unnecessary history. System 2 uses context assembly and summarization, whereas System 4 uses compact persisted state, database queries, and recovery rules.

**17. Reliability you can't see in one run.**

System 1's `tests/test_antipatterns.py` checks that assistant-text string matching does not control loop execution and that a hardcoded integer iteration cap is not used as the primary stopping mechanism. A single successful claim run would not necessarily reveal these architectural weaknesses. Automated tests help catch regressions before they affect real claims. System 3 also has 35 passing tests and a successful validator result, recorded in `system3-results.txt`.

**18. Blast radius.**

System 1 could misroute a claim or trigger an incorrect terminal action if its tools or state checks behaved incorrectly. The terminal-action guards in `claims_intake/tools.py` reduce this risk, while the loop's budget checks limit token and wall-clock consumption. There is no separately documented kill-switch artifact in the recorded run. Operationally, stopping the running process would prevent further loop iterations and tool execution.

---

## Part 3 — Honest assessment

**19. What broke.**

The initial Python environment setup failed because the system Python 3.10 environment did not have `ensurepip` available, and the shared Python 3.13 environment did not provide pip directly. I checked the available Python and package-manager paths and used the provided `uv` executable to create isolated project virtual environments. Dependencies were installed with `uv pip install --python .venv/bin/python -e ".[dev]"`. The final recorded results were 30 passing tests in System 1, 28 passed and 2 skipped in System 2, 35 passed in System 3, and 33 passed in System 4.

**20. What you'd change.**

I would improve the run reporting so every system records its model, token usage, cost, run ID, and final evaluation results in one consistent summary. System 1 recorded an estimated cost of $0.1647, but a complete cost inventory across all four systems was not captured. A common reporting format would make comparisons easier and expose differences between expected and actual resource usage. It would also make the final reflection more accurate and easier to verify.

