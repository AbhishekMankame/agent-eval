# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A LangChain/LangGraph refund-support agent (`agent/`) plus a DeepEval suite (`evaluations/`) that scores both its final answers and its tool-calling behaviour. Python 3.12+, managed with `uv`. Needs `OPENAI_API_KEY` in `.env` (loaded via `dotenv`).

## Commands

```bash
uv sync                                          # install deps
uv run python evaluations/eval_all.py            # run all 7 metrics over the dataset
uv run python evaluations/tool_correctness.py    # run a single metric (one script per metric)
```

There is no test suite or linter configured. The README's `main.py` / `evaluate.py` do not exist; `evaluations/eval_all.py` is the real entry point. `src/agent_eval/` is an unused `uv init` stub. To chat with the agent interactively, call `run_conversation()` in `agent/agent.py` (its invocation at the bottom is commented out) and run `uv run python agent/agent.py`.

Every eval run makes real OpenAI calls for both the agent and the judge model.

## Architecture

**Import layout (non-obvious):** `agent/` is not a package. Its modules import each other flatly (`from models import model`, `from tools import ...`), so `agent/` must be on `sys.path`. Each eval script inserts `parents[1]/"agent"` into `sys.path` before `from agent import agent`, and imports `dataset`/`model` as siblings — so eval scripts must be run as files (`python evaluations/x.py`), not arbitrary module paths. `eval_all.py` additionally supports package-relative imports via `if __package__`.

**Agent (`agent/`):**
- `agent.py` builds a single module-level `agent` with `langchain.agents.create_agent`: model from `models.py`, system prompt from `prompts.py`, four `@tool`s from `tools.py`, `response_format=Answer` (structured output), and an `InMemorySaver` checkpointer (so every invoke needs a `thread_id`).
- `objects.py`: `Answer` (`answer: str`, `conversation: bool` — False once a refund decision is made) and `PurchaseItem` (tool arg schema).
- `tools.py`: `get_user_purchase_history`, `calculate_right_refund`, `issue_refund_ticket` (simulated), `get_today_date`. All read the hardcoded `users_data` dict in `data.py`.
- Business rules (30-day window, refund only requested items, invalid-username handling) live only in the prompt text in `prompts.py`; the tools do not enforce them.

**Evaluations (`evaluations/`):**
- `dataset.py`: one `EvaluationDataset` of `Golden`s with `input`, `expected_output`, and `expected_tools` (tool names only). Shared by all scripts.
- `model.py`: `eval_model` — the judge model name used by every metric.
- Two metric styles:
  - **Trace-based** (TaskCompletion, StepEfficiency, PlanQuality, PlanAdherence): iterate `dataset.evals_iterator(metrics=...)` and invoke the agent with DeepEval's LangChain `CallbackHandler`, which captures the trace that gets scored.
  - **Test-case-based** (ToolCorrectness, ArgumentCorrectness, GEval "Answer Correctness"): invoke the agent, extract `tool_calls` from `response["messages"]` into `ToolCall`s, build `LLMTestCase`s, then call `evaluate()`.
- `eval_all.py` does both in one pass: one agent run per golden feeds the trace metrics and also produces the `LLMTestCase` for the single-turn metrics. It disables DeepEval caching and keeps test cases in a local list (the per-metric scripts append to `dataset.test_cases` instead). Thresholds in `eval_all.py` differ slightly from the individual scripts (e.g. ToolCorrectness 0.9 with `INPUT_PARAMETERS`, ArgumentCorrectness no threshold).

## Gotchas

- `get_today_date` returns the real system date, while purchase dates in `data.py` are fixed (2026-07 to 2026-11). Refund-window eligibility — and therefore whether goldens' `expected_output` still holds — drifts as real time passes. Adjust `data.py` dates or the goldens when eval results change unexpectedly.
- When adding a tool, register it in the `tools=[...]` list in `agent/agent.py`, mention it in `prompts.py`, and update `expected_tools` in the relevant goldens.
