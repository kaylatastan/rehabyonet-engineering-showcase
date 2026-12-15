# Local application architecture

![Request path](../assets/diagrams/platform.svg)

The Vue client uses versioned FastAPI routes alongside compatibility endpoints. A modular Python backend keeps authorization, business rules and transactions together. SQLite WAL supports concurrent readers while writes serialize. That trade-off fits a small team and keeps backup and recovery local.

## Money and time

Monetary helpers convert decimal amounts to integer kuruş at storage boundaries. Saved salary records preserve the period calculation. Invoice accrual and collection are separate events. The analytics service computes period income less expenses and guards margin calculations when revenue is zero.

## Planning

The scheduler constructs a minimized snapshot of demand, resources and availability. CP-SAT searches for feasible assignments under scheduling constraints. A separate validator checks concrete assignments. Capacity estimates are planning outputs and cannot establish completed attendance.

The [copilot experiment](AI_AND_MCP.md) uses its own fixture and has no database connection to this system.
