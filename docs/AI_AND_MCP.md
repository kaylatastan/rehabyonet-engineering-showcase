# From a financial question to evidence

![Proposed connection](../assets/diagrams/ai-mcp.svg)

A standalone Python prototype completed four MCP calls over stdio using synthetic aggregates. Its optional LLM adapter was inspected but no live inference was tested. The public browser demo simulates both layers. Institutional integration remains a design proposal.

## What runs today

The standalone orchestrator sends initialize, an initialized notification, tools/list and tools/call messages to a Python subprocess over standard input and output. It chooses a fixed set of calls before the optional model step. The adapter can send the question and synthetic context to the OpenAI Responses API. A deterministic fallback is available. Model-directed tool selection has yet to be evaluated.

| Tool | Inputs | Result |
| --- | --- | --- |
| get_profit_loss | period | Income, expense, profit and margin |
| get_expense_breakdown | period | Current and previous category totals |
| get_financial_trend | period | Time series through the selected period |
| simulate_cost_savings | period, rate | Monthly and annualized savings and projected profit |

## Proposed application boundary

The proposed conversational interface lets an LLM request a bounded analysis. A context layer resolves the reporting period, currency, comparison window and permitted metrics. Financial services own the arithmetic. The model would explain returned values with their period and tool provenance.

For “Why did margin change?”, request only two periods of totals and category deltas. Resolve the institution and role from the authenticated session. Reject unknown tools, inaccessible periods and out-of-range rates before retrieval. Repeat authorization inside each service. Return currency, period, basis and aggregate values with a trace ID. Exclude identities, health information and raw ledger descriptions.

Require the answer to distinguish percentage points from relative change. If a prior period is missing, omit the comparison. If a tool fails, identify the missing evidence. Reconcile numeric claims against tool results before display. Evaluate scope denial, prompt injection, zero revenue and stale results before considering a live connection. No write tools are proposed.
