# Explaining an increase in profit

A center can bill for services, collect payment later and still need to plan payroll today. A single balance hides those differences. At the same time, staff who plan lessons need access to availability without seeing salaries or operating margins.

I separated invoices, collections and payroll history behind a local service layer. Period reports calculate profit and margin from recorded amounts. The scheduling engine receives opaque identifiers and constraints. A separate experiment explores how an owner could question the financial report without giving a language model access to individual records.

Consider the question “Why did profit rise when transport got more expensive?” In the synthetic example, revenue rose from TRY 785,000 in November to TRY 812,400 in December. Expenses rose from TRY 652,000 to TRY 658,200. The difference explains the TRY 21,200 increase in operating profit. Transport alone rose by TRY 10,200, so the remaining expense categories together fell by TRY 4,000.

That reconciliation provides a concrete test for a conversational interface. The prototype retrieves period totals, categories and trends before generating an explanation. A separate scenario tool models a 10% transport reduction as TRY 6,120 in potential monthly savings. The report stays unchanged. An owner can compare the scenario with the original figures and inspect the inputs behind each result.

I kept the experiment separate from the institutional runtime. That lets me evaluate tool contracts on invented data while preserving a deterministic application that works without a model subscription. Connecting the two would require independent permission checks, data minimization and tests for unsupported claims.
