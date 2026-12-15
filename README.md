# RehabYönet — AI-Enhanced Management & Financial Intelligence Platform

**Local-first financial reporting and constraint scheduling with a standalone MCP research prototype**

[**Interactive demo · download the HTML**](demo/index.html)  ·  [AI and MCP design](docs/AI_AND_MCP.md)  ·  [Engineering case study](docs/CASE_STUDY.md)

![Interactive prototype · Inspect operating margin and the simulated tool output side by side.](assets/screenshots/profit-and-tools.png)

**Why did profit increase while transport costs rose?** Select December, open **MCP tools** and compare the expense breakdown with the profit trend. Move the transport slider to model savings without changing the report.

The browser preview uses six synthetic months. Questions trigger a fixed financial summary. Tool traces are simulated. To run offline, download [index.html](demo/index.html) using GitHub’s **Download raw file** button and open it in a browser.

## Product and engineering

RehabYönet connects education planning and business management for a rehabilitation center. The application runs locally. This repository contains a public walkthrough and the standalone browser demo. The institutional source and records remain private.

- Designed a Vue and FastAPI workflow spanning student entitlements, staffing, payroll and invoicing.
- Separated exact monetary calculations from presentation and preserved saved payroll across rule changes.
- Modeled scheduling with OR-Tools CP-SAT and an independent validator for proposed schedules.
- Tested structured financial retrieval over JSON-RPC and adapted the synthetic copilot for offline inspection.

### Application gallery

![Application · The launcher groups daily work and shows masked financial totals.](assets/screenshots/module-launcher.png)

_Application · The launcher groups daily work and shows masked financial totals._

![Application · Enrollment and transport indicators summarize a synthetic roster.](assets/screenshots/student-capacity.png)

_Application · Enrollment and transport indicators summarize a synthetic roster._

- Student and staff workspaces, education plans and entitlement tracking
- Invoice calculation, collection reconciliation and historical payroll
- Monthly and annual reporting, operating margin and savings analysis
- Resource scheduling and capacity analysis

## Financial intelligence and implementation status

![AI architecture](assets/diagrams/ai-mcp.svg)

A standalone Python prototype completed four MCP calls over stdio using synthetic aggregates. Its optional LLM adapter was inspected but no live inference was tested. The public browser demo simulates both layers. Institutional integration remains a design proposal.

The proposed conversational interface lets an LLM request a bounded analysis. A context layer resolves the reporting period, currency, comparison window and permitted metrics. Financial services own the arithmetic. The model would explain returned values with their period and tool provenance.

## System architecture

![Application architecture](assets/diagrams/platform.svg)

**Stack** · Python, FastAPI, Pydantic, SQLite WAL, Vue 3, TypeScript, Vite, Tailwind CSS, OR-Tools CP-SAT, Playwright, Vitest

Server-side role checks, TOTP MFA, session-bound CSRF protection, AES-256-GCM field encryption, Argon2id recovery protection and encrypted backups protect the application. The public demo contains only synthetic aggregates.

## Verification

- 15 selected backend tests passed in an isolated run
- 4 standalone MCP tools returned results on synthetic data
- 6 demo periods exercised at 320, 390, 900 and 1600 CSS pixels

[Architecture](docs/ARCHITECTURE.md) · [Security](docs/SECURITY.md) · [Test scope and results](docs/TESTING.md) · [Portfolio handoff](PORTFOLIO_HANDOFF.md)

### Static hosting

On the public showcase repository, open **Settings → Pages → Build and deployment**. Choose **Deploy from a branch**, select **main** and **/(root)**, then save. Once deployment completes, append `demo/` to the site URL displayed by GitHub. The demo requires no build step.
