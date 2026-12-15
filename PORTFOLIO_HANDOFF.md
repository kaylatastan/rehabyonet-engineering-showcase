## Project Name

RehabYönet — AI-Enhanced Management & Financial Intelligence Platform

## Technical Subtitle

Local-first financial reporting and constraint scheduling with a standalone MCP research prototype

## Short Description

Built a FastAPI and Vue platform for rehabilitation centers and tested a four-tool MCP prototype for explaining changes in operating profit using synthetic financial data.

## Detailed Case Study

A center can bill for services, collect payment later and still need to plan payroll today. A single balance hides those differences. At the same time, staff who plan lessons need access to availability without seeing salaries or operating margins.

I separated invoices, collections and payroll history behind a local service layer. Period reports calculate profit and margin from recorded amounts. The scheduling engine receives opaque identifiers and constraints. A separate experiment explores how an owner could question the financial report without giving a language model access to individual records.

Consider the question “Why did profit rise when transport got more expensive?” In the synthetic example, revenue rose from TRY 785,000 in November to TRY 812,400 in December. Expenses rose from TRY 652,000 to TRY 658,200. The difference explains the TRY 21,200 increase in operating profit. Transport alone rose by TRY 10,200, so the remaining expense categories together fell by TRY 4,000.

That reconciliation provides a concrete test for a conversational interface. The prototype retrieves period totals, categories and trends before generating an explanation. A separate scenario tool models a 10% transport reduction as TRY 6,120 in potential monthly savings. The report stays unchanged. An owner can compare the scenario with the original figures and inspect the inputs behind each result.

I kept the experiment separate from the institutional runtime. That lets me evaluate tool contracts on invented data while preserving a deterministic application that works without a model subscription. Connecting the two would require independent permission checks, data minimization and tests for unsupported claims.

## Engineering Contributions

- Designed a Vue and FastAPI workflow spanning student entitlements, staffing, payroll and invoicing.
- Separated exact monetary calculations from presentation and preserved saved payroll across rule changes.
- Modeled scheduling with OR-Tools CP-SAT and an independent validator for proposed schedules.
- Tested structured financial retrieval over JSON-RPC and adapted the synthetic copilot for offline inspection.

## Core Features

- Student and staff workspaces, education plans and entitlement tracking
- Invoice calculation, collection reconciliation and historical payroll
- Monthly and annual reporting, operating margin and savings analysis
- Resource scheduling and capacity analysis

## Ai And Llm Architecture

The proposed conversational interface lets an LLM request a bounded analysis. A context layer resolves the reporting period, currency, comparison window and permitted metrics. Financial services own the arithmetic. The model would explain returned values with their period and tool provenance.

## Mcp Architecture And Status

A standalone Python prototype completed four MCP calls over stdio using synthetic aggregates. Its optional LLM adapter was inspected but no live inference was tested. The public browser demo simulates both layers. Institutional integration remains a design proposal.

## Financial Intelligence

Period P&L, margin and expense composition are implemented in the application. The prototype adds a six-month synthetic trend and a reversible transport-cost scenario.

## Technology Stack

Python, FastAPI, Pydantic, SQLite WAL, Vue 3, TypeScript, Vite, Tailwind CSS, OR-Tools CP-SAT, Playwright, Vitest

## Security And Reliability

Server-side role checks, TOTP MFA, session-bound CSRF protection, AES-256-GCM field encryption, Argon2id recovery protection and encrypted backups protect the application. The public demo contains only synthetic aggregates.

## Verified Achievements

- 15 selected backend tests passed in an isolated run
- 4 standalone MCP tools returned results on synthetic data
- 6 demo periods exercised at 320, 390, 900 and 1600 CSS pixels

## Github Showcase Url

Public access unverified

## Interactive Demo Url

Hosting unverified • demo/index.html

## Cover Image Url

assets/screenshots/profit-and-tools.png

## Screenshot Urls And Captions

- assets/screenshots/profit-and-tools.png — Interactive prototype · Inspect operating margin and the simulated tool output side by side.
- assets/screenshots/module-launcher.png — Application · The launcher groups daily work and shows masked financial totals.
- assets/screenshots/student-capacity.png — Application · Enrollment and transport indicators summarize a synthetic roster.

## Architecture Diagram Urls

- assets/diagrams/ai-mcp.svg
- assets/diagrams/platform.svg

## Cv-Ready Bullets

- Built a local-first FastAPI, SQLite and Vue platform for payroll, P&L and CP-SAT scheduling. Verified 15 backend tests covering money, migrations, encryption, recovery and access control.
- Validated four Python MCP tools over JSON-RPC stdio on synthetic financial data and shipped an offline copilot simulation. Live LLM integration remains experimental.

## Portfolio Handoff File Location

PORTFOLIO_HANDOFF.md

## Portfolio Json File Location

portfolio-project.json
