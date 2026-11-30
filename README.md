# agent-eval

A tool-using refund support agent with an evaluation suite that scores both its answers and its actions.

## Overview

The agent handles refund requests using four tools: purchase lookup, refund-window check, refund amount calculation, and simulated ticket creation. It uses conversation memory (LangGraph) and returns structured Pydantic responses.

DeepEval traces each run and scores it, so changes to prompts and tools are measured instead of guessed.

## Evaluation

Seven metrics: Task Completion, Step Efficiency, Plan Quality, Plan Adherence, Tool Correctness, Argument Correctness, and Answer Correctness (GEval).

Eight scenarios: eligible refund, outside refund window, specific item, multiple items, info-only question, missing username, unknown customer, item never purchased.

## Tech Stack

Python 3.12+, LangChain, LangGraph, OpenAI, DeepEval, Pydantic, uv

## Setup

```bash
git clone https://github.com/AbhishekMankame/agent-eval.git
cd agent-eval
uv sync
echo "OPENAI_API_KEY=your_key" > .env
```

```bash
uv run python main.py       # run the agent
uv run python evaluate.py   # run the evaluations
```

## Author

Abhishek Mankame · [@AbhishekMankame](https://github.com/AbhishekMankame)
