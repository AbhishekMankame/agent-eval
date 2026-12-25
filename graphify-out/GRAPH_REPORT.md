# Graph Report - agent_eval  (2026-12-25)

## Corpus Check
- 21 files · ~4,773 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 5 file(s) not represented in the graph (top: (none) 3, .example 1, .lock 1)

## Summary
- 81 nodes · 171 edges · 12 communities (5 shown, 7 thin omitted)
- Extraction: 88% EXTRACTED · 12% INFERRED · 0% AMBIGUOUS · INFERRED: 21 edges (avg confidence: 0.93)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `a9d432d6`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- agent-eval: Interview Study Guide
- calculate_right_refund
- CLAUDE.md
- agent-eval
- Architecture
- get_today_date
- build_metrics
- agent-eval

## God Nodes (most connected - your core abstractions)
1. `get_today_date()` - 9 edges
2. `calculate_right_refund()` - 8 edges
3. `issue_refund_ticket()` - 7 edges
4. `Answer` - 6 edges
5. `PurchaseItem` - 6 edges
6. `get_user_purchase_history()` - 6 edges
7. `run_conversation()` - 3 edges
8. `build_metrics()` - 3 edges
9. `main()` - 2 edges
10. `this tools takes the user username and return a dict of the user purchase…` - 1 edges

## Surprising Connections (you probably didn't know these)
- `Gotchas` --references--> `get_today_date()`  [INFERRED]
  CLAUDE.md → agent/tools.py
- `2. How one request flows through the system` --references--> `Answer`  [INFERRED]
  tutorial/interview-guide.md → agent/objects.py
- `3. Each file and what to say about it` --references--> `Answer`  [INFERRED]
  tutorial/interview-guide.md → agent/objects.py
- `3. Each file and what to say about it` --references--> `PurchaseItem`  [INFERRED]
  tutorial/interview-guide.md → agent/objects.py
- `Architecture` --references--> `get_user_purchase_history()`  [INFERRED]
  CLAUDE.md → agent/tools.py

## Import Cycles
- None detected.

## Communities (12 total, 7 thin omitted)

### Community 1 - "agent-eval: Interview Study Guide"
Cohesion: 0.18
Nodes (10): 1. The 30-second pitch (memorize this), 4. The evaluation, metric by metric (the most important part), 5. Why these design choices (they will ask "why?"), 7. Likely questions with short answers, 8. Preparation checklist, agent-eval: Interview Study Guide, Commands reference, Group A: trace-based (they judge the *process*) (+2 more)

### Community 2 - "calculate_right_refund"
Cohesion: 0.31
Nodes (4): calculate_right_refund(), get_user_purchase_history(), issue_refund_ticket(), 6. Weak spots: know them before the interviewer finds them

### Community 3 - "CLAUDE.md"
Cohesion: 0.25
Nodes (6): run_conversation(), Commands, Gotchas, What this is, 3. Each file and what to say about it, Concepts you must be able to explain

### Community 5 - "agent-eval"
Cohesion: 0.29
Nodes (6): agent-eval, Author, Evaluation, Overview, Setup, Tech Stack

### Community 6 - "Architecture"
Cohesion: 0.47
Nodes (3): Answer, PurchaseItem, Architecture

## Knowledge Gaps
- **1 isolated node(s):** `agent-eval`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 36 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **7 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `agent-eval: Interview Study Guide` connect `agent-eval: Interview Study Guide` to `calculate_right_refund`, `CLAUDE.md`, `get_today_date`?**
  _High betweenness centrality (0.204) - this node is a cross-community bridge._
- **Are the 5 inferred relationships involving `get_today_date()` (e.g. with `agent.py` and `Architecture`) actually correct?**
  _`get_today_date()` has 5 INFERRED edges - model-reasoned connections that need verification._
- **What connects `agent-eval` to the rest of the system?**
  _1 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `get_today_date()` connect `get_today_date` to `calculate_right_refund`, `CLAUDE.md`, `agent.py`, `Architecture`, `tools.py`?**
  _High betweenness centrality (0.126) - this node is a cross-community bridge._
- **Are the 4 inferred relationships involving `calculate_right_refund()` (e.g. with `agent.py` and `PurchaseItem`) actually correct?**
  _`calculate_right_refund()` has 4 INFERRED edges - model-reasoned connections that need verification._
- **Why does `6. Weak spots: know them before the interviewer finds them` connect `calculate_right_refund` to `agent-eval: Interview Study Guide`, `get_today_date`?**
  _High betweenness centrality (0.097) - this node is a cross-community bridge._