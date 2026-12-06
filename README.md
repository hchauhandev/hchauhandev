# Harsh Chauhan

**Software Engineer - full-stack on .NET and Java - Gurgaon, India**

I have about four years of experience building production software for enterprise and public-sector clients.
I started in QA, moved into backend engineering on Java and Spring Boot, and now work full-stack on .NET.
Today I take work from a client's scoping document to a tested release: requirements, design, implementation, testing, documentation and rollout.

> Most of what follows is client work.
> Product and client names are left out on purpose.
> The engineering and the numbers are real.

## Selected work

### Sustainability reporting module

**Role:** sole developer, from the client's scoping workbook to a working module.

A new module on a public-sector facilities planning platform.
Member organisations file one climate and sustainability report a year, pick a baseline year, and track progress against 2030 and 2035 targets.
A central office reviews and approves each report.

- **Requirements from a spreadsheet.** The only input was a ten-sheet scoping workbook that matched each metric to the standard and outside system that defines it.
  I turned it into eight report pages, and recorded every place the module differs from the workbook and why.
- **A form described in data.** Each page is a versioned JSON definition: 55 questions and 43 live calculations.
  Adding a question means editing a file, not writing a screen.
- **Storage that tolerates change.** One report per organisation per year, with its answers stored as one JSON document and the form version recorded, so questions can evolve without a schema change per field.
  The database itself enforces one report per year and one baseline per organisation.
- **Reuse instead of re-entry.** Seven figures pre-fill from three existing modules under one rule: fill only when empty, never overwrite the user's value, always name the source.
  A source that fails or takes too long is logged and skipped, so another module's problem cannot block the report.
- **Baseline and progress.** Calculated figures are recomputed rather than trusted from storage, so a corrected formula applies to every year, including the baseline.
- **Review workflow.** Five statuses, role-based transitions, a whole-report check before submit, a server-side lock while a report is under review, and a yearly rollover that runs automatically or on demand.
- **Reviewer overview.** One table across all organisations, with totals calculated from the underlying sums so a large organisation counts for more than a small one.
- **External integration design.** Designed and proved a read-only connection to a third-party utility benchmarking API: one interface with three operations, one connector per source, and a report that reads only stored values so an outside outage cannot break it.
- **Engineering hygiene.** Off by default behind a feature flag, four migrations, seed scripts with matching rollbacks, and 83 unit tests on the rules that matter most.
- **Documentation.** Wrote the business analysis and solution plan, a business and technical overview for the client, and a 30-page handover guide that lists the known gaps as plainly as the features.

`.NET 10` `ASP.NET Core` `Razor Pages` `EF Core` `MediatR` `SQL Server` `SurveyJS` `NUnit`

### Page-load performance on a legacy data path

**Role:** found the causes, set the safety rules, ran the fix.

Monitoring said the server answered in 0.35 seconds.
Users waited 10 to 25 seconds, and one tab timed out.

- **Diagnosis.** Timed every screen in a real browser up to the moment it was usable, then used traces to tie each second to a request or a query.
  Four causes were left: all-tenant queries used to show one tenant, live recalculation of data that already had a snapshot, sequential data loads, and one lookup fetched once per table row.
- **Fix.** Six single-tenant stored procedures next to the originals, parallel data loads, and lookups cached for the life of a page (46 calls became 1).
- **Safety.** No existing database object was changed.
  Every new procedure was proved identical to the original (0 differences across 135,032 rows) and falls back to the original if missing.
- **Result.** Typical load time fell from 15.9 s to 7.5 s (53%) and p95 from 24.1 s to 8.3 s (66%), averaged over five screens.
  Failed loads went from 16 of 160 to 0 of 100.
  Database time per request went from 5.8-13.8 s to 0.7-1.3 s.

`.NET 10` `Blazor Server` `Azure SQL` `Stored procedures`

### Performance testing platform

**Role:** proposed the method, designed the platform, directed the build.

HTTP load tools would have reported the slowest screen as one of the fastest, because the page arrives almost empty and fills in over a live connection.

- A real-browser runner that stops the clock when a person can use the screen, with "usable" defined per screen.
- OpenTelemetry tracing across five services behind one configuration switch.
- Every slow visit links to the API call and the SQL behind it in Grafana.
- Every screen is reported as p50 and p95, never as an average.
- 1,533 timed visits over 51 sessions produced the before-and-after evidence for the performance work above.
- The code is shared, and each application plugs in with its own small configuration.

`Playwright` `OpenTelemetry` `Grafana` `Docker`

### AI-assisted UI redesign workflow

**Role:** designed the workflow, directed and reviewed the redesign.

A large application was being moved to a new design, screen by screen, and my own review had become the queue.

- A Claude Code plugin that plans a module, builds it in small slices, and has a separate read-only tester pass each slice before it is committed.
- Old and new screens run side by side on the same data, behind per-module feature flags, so a module can ship or roll back on its own.
- 62 slices delivered across five areas of the application.
- 47 slices went through the independent tester in 73 rounds, and 33 defects were stopped before commit.
- Packaged so teammates use the same workflow on their own modules.

`Claude Code` `Agent workflows` `Figma` `Feature flags` `Blazor Server`

### Framework upgrade and regression safety

- Stabilised a .NET Core 3.1 to .NET 10 upgrade across a web app and five backend APIs, fixing the regressions it left behind.
- Verified every module end to end with recorded regression suites, handed over so the client can rerun them.

### System documentation

- Wrote the platform's documentation space from a full read of the code: around 50 pages.
- It covers architecture in the C4 model, an interface spec for about 600 endpoints and 13 event messages, the data model, deployment and runbooks, architecture decision records, an incident write-up, and one page per business module.
- Client-facing documentation is kept separate from an internal register of open questions, risks and security findings.

### Earlier work on Java and Spring Boot

- A config-driven integration pipeline that pulls records from a client's API, maps fields with rules stored in the database, validates and loads them.
  Changing a mapping is a data change, not a deploy.
- Scheduled report generation with delivery to client servers over SFTP.
- A validation gate that stops bad data before it is published.
- Server-side pagination and load-on-demand tabs for a screen that loaded every record at once.

## How I work

- **Measure before fixing.** "It is slow" becomes a journey, a percentile and a trace before I change code.
- **Ship reversibly.** Feature flags, side-by-side database objects, rollback scripts and runbooks.
- **Done means tested end to end.** I started in QA and prefer tests that someone else can rerun without me.
- **AI output is reviewed, not trusted.** I use AI coding assistants heavily, and their output goes through the same review and testing as mine.

## Experience

| Period | Role | Focus |
|---|---|---|
| 2023 - present | Software Engineer, product engineering company | Full-stack .NET and Java across three client products: module ownership, performance, AI tooling, documentation |
| 2023 | QA Engineer, e-commerce SaaS company | API and integration testing across 50+ services, Python test automation, JUnit regression suites |

B.Tech, National Institute of Technology Uttarakhand, 2023.

## Stack

- **Backend:** `C#` `.NET 10` `ASP.NET Core` `EF Core` `Java` `Spring Boot` `Hibernate` `Python` `FastAPI`
- **Frontend:** `Blazor Server` `React` `TypeScript`
- **Data:** `SQL Server` `Azure SQL` `PostgreSQL` `Redis`
- **Observability and testing:** `OpenTelemetry` `Grafana` `Playwright` `Katalon` `JUnit` `Selenium`
- **Cloud and tooling:** `Azure` `AWS` `Docker` `Claude Code`

## Side projects

| Project | What it is | Stack |
|---|---|---|
| [Momentum](https://github.com/hchauhandev/Momentum) | Goals and habit tracker that compares planned time with time spent. Multi-user auth, tests, CI. | React 19, TypeScript, FastAPI, Postgres |
| E-commerce services | [User service](https://github.com/hchauhandev/ecom-userService) and [product service](https://github.com/hchauhandev/ecom-productService), one service per domain. | Java, Spring Boot, JPA |

## Contact

- Portfolio: [hchauhan.me/myPortfolio](https://hchauhan.me/myPortfolio/)
- LinkedIn: [harsh-chauhan-2b7ab619b](https://www.linkedin.com/in/harsh-chauhan-2b7ab619b/)
- LeetCode: [Harsh-541](https://leetcode.com/u/Harsh-541/)
