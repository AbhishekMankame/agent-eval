# agent-eval: Interview Study Guide

This guide explains the project for an SDE interview: the pitch, how it works, the design choices, the evaluation, the weak spots and likely questions.

---

## 1. The 30-second pitch (memorize this)

> "I built a customer-support agent that handles refund requests. It runs on an LLM and uses four tools: look up a customer's purchases, get today's date, calculate the refund amount, and issue a refund ticket. It's built with LangChain's `create_agent` on LangGraph, keeps conversation memory with a checkpointer, and returns structured Pydantic output. The main focus is evaluation. I used DeepEval to score the agent on 7 metrics. Some judge the final answer and some judge the actions it took: which tools it called, with which arguments, and whether its plan was good and efficient. That way, when I change a prompt or a tool, I can measure the effect instead of guessing."

The key phrase: **"I evaluate the answer AND the actions, not just the answer."** That's what makes this an agent-evaluation project rather than a chatbot.

---

## 2. How one request flows through the system

User says: *"I am user123, I want a refund for the book."*

1. **`agent.invoke(...)`** is called with the message and a `thread_id`.
2. The **LLM** sees the system prompt (`prompts.py`), the user message and the **tool schemas**. LangChain builds those schemas from each `@tool` function's name, type hints and docstring.
3. The LLM decides to call `get_user_purchase_history(user="user123")`. The tool returns `{"book": {...price 23...}, "pen": {...}}`.
4. The LLM calls `get_today_date()` so it can check the 30-day window.
5. The LLM calls `calculate_right_refund(user="user123", items=[{"name":"book"}])`, which returns 23.
6. The LLM calls `issue_refund_ticket(user="user123", refund_amount=23)`.
7. The LLM produces a final answer in the **`Answer` schema**: `answer="A refund ticket of $23 was issued..."` and `conversation=False`.

```
User ──► LLM ──► tool call ──► tool result ──► LLM ──► ... ──► structured Answer
          ▲                                     │
          └──────────── loop until done ────────┘
```

This loop is called **ReAct (Reason + Act)**. The model thinks, calls a tool, sees the result and repeats until it can answer. `create_agent` builds that loop as a **LangGraph** state graph with a model node and a tools node joined by a conditional edge.

---

## 3. Each file and what to say about it

| File | What it does | What to say |
|---|---|---|
| `agent/agent.py` | Builds the agent: model, prompt, 4 tools, `response_format=Answer`, `InMemorySaver` | "One agent object, reused by the app and by every eval." |
| `agent/models.py` | `init_chat_model(...)` | "A provider-agnostic model factory, so I can swap models with one line." |
| `agent/prompts.py` | The system prompt with the 6 business rules | "Here the policy lives in the prompt. In production I'd move it into code (see section 6)." |
| `agent/tools.py` | 4 `@tool` functions | "The docstrings matter. The LLM reads them to decide when to call each tool." |
| `agent/objects.py` | `Answer` and `PurchaseItem` Pydantic models | "Structured output, so code can branch on `conversation` instead of parsing free text." |
| `agent/data.py` | A fake purchase database (a dict) | "A mock data layer that stands in for a real DB or API." |
| `evaluations/dataset.py` | 7 "goldens": input, expected output, expected tools | "My test set. Each golden covers one scenario." |
| `evaluations/eval_all.py` | Runs all 7 metrics in one pass | "One agent run per golden feeds every metric, which saves cost." |

### Concepts you must be able to explain

- **Tool calling:** the model doesn't run code. It outputs a JSON request ("call X with args Y"). The framework runs the function and feeds the result back to the model.
- **Structured output (`response_format`):** the final answer is forced to match a Pydantic schema. `conversation: bool` tells the outer loop in `run_conversation()` whether to keep asking the user for input.
- **Checkpointer + `thread_id`:** `InMemorySaver` stores conversation state per thread, which is how multi-turn memory works. Each eval uses a fresh `uuid4()` thread so test cases don't leak into each other.
- **Callbacks:** DeepEval's `CallbackHandler` hooks into LangChain and records a **trace**: every LLM call and tool call, in order.

---

## 4. The evaluation, metric by metric (the most important part)

The metrics fall into **two groups**, and interviewers like it when you can explain the split.

### Group A: trace-based (they judge the *process*)

They need the full trace recorded by the `CallbackHandler`, so they run through `dataset.evals_iterator(...)`.

| Metric | What it asks | Example failure |
|---|---|---|
| **Task Completion** | Did the agent do what the task description says? | Issued a refund for an item outside the 30-day window |
| **Step Efficiency** | Were there unnecessary steps? | Called purchase history 3 times |
| **Plan Quality** | Was the agent's plan sensible and complete? | Planned to refund without checking the date |
| **Plan Adherence** | Did it follow its own plan? | Said it would check the date, then skipped it |

### Group B: test-case-based (they judge the *output*)

I extract the tool calls from `response["messages"]`, build an `LLMTestCase` and call `evaluate()`.

| Metric | Type | What it checks |
|---|---|---|
| **Tool Correctness** | Mostly **deterministic**: compares called tools to `expected_tools` | Did it call the right tools? |
| **Argument Correctness** | LLM judge | Were the arguments right, e.g. `items=["book"]` and not `["book","pen"]`? |
| **GEval "Answer Correctness"** | LLM judge with custom criteria | Does the answer reach the same conclusion as `expected_output`? |

**GEval** is a framework for writing custom LLM-judge metrics. You give it criteria or evaluation steps, the judge reasons step by step and returns a score from 0 to 1, and you set a threshold (0.8 here).

**LLM-as-a-judge:** another LLM grades the output. It scales and handles fuzzy language, but it's **non-deterministic** and can be biased. Mitigate that with several runs, a stronger judge model and some human spot-checks.

### The 7 scenarios in `dataset.py`

1. Refund for two eligible items → ticket for $30
2. Refund for one item → ticket for $23 (*tests "refund only what was asked"*)
3. Information only → no ticket (*tests that it doesn't act when it shouldn't*)
4. Unknown user (`user999`) → ask for a valid username
5. Item outside the 30-day window → refused
6. Mixed: one eligible item and one expired → partial refund
7. Item never purchased → refused

Good line: *"I covered the happy path, partial success, policy refusal, invalid input and a no-action case. The no-action case matters because the worst agent bug is doing something it shouldn't, like issuing money."*

---

## 5. Why these design choices (they will ask "why?")

- **Why an agent instead of a hard-coded script?** Users phrase requests in many ways (several items, questions mixed with requests). The LLM handles the language and the tools handle the facts.
- **Why tools instead of putting the data in the prompt?** The data stays current, the context stays small, it scales to a real database, and each tool call can be audited.
- **Why Pydantic output?** It's reliable to parse, and the `conversation` flag drives control flow.
- **Why evaluate tool calls, not just answers?** An agent can say "refund issued" without calling the ticket tool, or call it with the wrong amount. Checking only answers misses action bugs.
- **Why one shared dataset?** Every metric scores the same scenarios, so results are comparable.

---

## 6. Weak spots: know them before the interviewer finds them

Raising these yourself makes you look senior. Say *"if I took this to production, I'd change…"*

1. **Business rules live only in the prompt.** `issue_refund_ticket` will accept any amount for any user, and the 30-day rule is never checked in code. **Fix:** enforce the policy in a deterministic tool, such as a `check_refund_eligibility(user, item)` that returns yes or no. Never trust the LLM with money.
2. **The LLM does date arithmetic itself.** LLMs are bad at this, and the dates are stored as `"2026-11-5"` (not zero-padded). **Fix:** compute eligibility in Python.
3. **No authentication.** Anyone who types "I am user123" gets that user's refunds. **Fix:** take the user's identity from the auth session, not from the chat.
4. **No idempotency.** A retry could issue two tickets. **Fix:** an idempotency key per request.
5. **`InMemorySaver` loses memory on restart.** **Fix:** use a Postgres or Redis checkpointer.
6. **The evals drift over time.** `get_today_date()` uses the real clock, so as real time passes the eligible scenarios turn into "expired". **Fix:** inject or freeze the date in tests.
7. **Small mismatches:** the prompt says `check_current_date`, but the tool is named `get_today_date`. `calculate_right_refund` is annotated to return `str` but returns a `dict` on error. The README mentions 8 scenarios, but there are 7 (the missing-username case is absent).
8. **Single-turn evals only**, although the agent is multi-turn. **Fix:** DeepEval's conversational test cases to evaluate a whole dialogue.
9. **Duplicated code** across the per-metric scripts. `eval_all.py` was the refactor that consolidated them.

---

## 7. Likely questions with short answers

- **"How would you scale this?"** Make the agent a stateless API service (FastAPI), keep state in an external checkpointer, have tools call real services with timeouts and retries, and rate-limit LLM calls.
- **"How do you handle hallucination?"** Facts come only from tools, the output is structured, the policy is enforced in code, and the evals catch regressions.
- **"How would you run this in CI?"** Run `eval_all.py` on prompt or tool changes and fail the build if scores drop below the thresholds. Freeze the date and pin the model version so runs are reproducible.
- **"What about cost and latency?"** Each request makes several LLM round-trips. Cache lookups, use a smaller model for simple turns and keep the context short. `eval_all.py` already reuses one run for all 7 metrics.
- **"What if a tool fails?"** Return a clear error string for the LLM to explain or retry, add timeouts, and never issue a ticket unless the calculation step succeeded.
- **"What did you learn?"** That you can't improve an agent you can't measure. Prompt changes that looked better sometimes broke tool usage, and only the action metrics caught it.

---

## 8. Preparation checklist

1. Practice the pitch out loud 3 times.
2. Be able to draw the flow from section 2 on a whiteboard.
3. Know the trace-based vs. test-case-based split from section 4.
4. Have 3 or 4 weak spots from section 6 ready to raise yourself.

---

## Commands reference

```bash
uv sync                                          # install dependencies
uv run python evaluations/eval_all.py            # run all 7 metrics
uv run python evaluations/tool_correctness.py    # run a single metric
```
