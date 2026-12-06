<h1 align="center">Harsh Chauhan</h1>

<p align="center">
  <b>Software Engineer</b> · Full-stack on .NET and Java · Gurgaon, India
</p>

<p align="center">
  <a href="https://hchauhan.me/myPortfolio/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-hchauhan.me-0f172a?style=flat-square"></a>
  <a href="https://www.linkedin.com/in/harsh-chauhan-2b7ab619b/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square"></a>
  <a href="https://leetcode.com/u/Harsh-541/"><img alt="LeetCode" src="https://img.shields.io/badge/LeetCode-Harsh--541-FFA116?style=flat-square&logo=leetcode&logoColor=black"></a>
</p>

I build production software for enterprise and public-sector clients, and I own it from the requirement to the release.
In four years I have worked as a QA engineer, a Java backend engineer and a full-stack .NET engineer.
That mix shapes how I work: measure first, ship reversibly, and call nothing done until it is tested end to end.

## Highlights

| Result | What it was |
|---:|---|
| **53% faster** | Five slow screens: typical load time 15.9 s → 7.5 s, failed loads 16 → 0 |
| **55 questions, 43 calculations** | A sustainability reporting module, built from a client's spreadsheet as sole developer |
| **33 defects stopped** | An AI build loop where an independent tester gates every commit |
| **1,533 timed visits** | A real-browser performance platform that traces a slow screen down to its SQL |
| **~50 pages** | Architecture, API and runbook documentation, written from a full read of the code |

## Selected work

This is client work, so product and client names are left out.
The engineering and the numbers are real.
Open any item for the detail.

<details>
<summary><b>Sustainability reporting module</b> · sole developer, from spreadsheet to working module</summary>
<br>

A new module on a public-sector facilities platform.
Organisations file one climate report a year, pick a baseline year and track progress against 2030 and 2035 targets.

- **A form described in data.** Eight pages as versioned JSON definitions, so adding a question is a file edit, not a new screen.
- **No double entry.** Seven figures pre-fill from three existing modules: fill only when empty, never overwrite, always name the source.
- **Review workflow.** Five statuses, role-based transitions, a whole-report check before submit and a server-side lock during review.
- **Ready for outside data.** Designed and proved a read-only connector to a third-party utility benchmarking API behind one interface.
- **Built to be handed over.** Feature flag, migrations with rollbacks, 83 unit tests and a 30-page handover guide.

`.NET 10` `ASP.NET Core` `EF Core` `SQL Server` `SurveyJS`

</details>

<details>
<summary><b>Page-load performance</b> · the server said 0.35 s, users waited 18</summary>
<br>

- **Diagnosis.** Timed every screen in a real browser and traced each second to a request or a query, which left four causes.
- **Fix.** Six single-tenant stored procedures, parallel data loads and lookups cached per page (46 calls became 1).
- **Safety.** No existing database object changed, and every new procedure was proved identical across 135,032 rows.
- **Result.** Typical load 15.9 s → 7.5 s, p95 24.1 s → 8.3 s, database time per request 5.8-13.8 s → 0.7-1.3 s.

`.NET 10` `Blazor Server` `Azure SQL` `Stored procedures`

</details>

<details>
<summary><b>Performance testing platform</b> · timing screens the way a person feels them</summary>
<br>

- **Why.** HTTP load tools would have passed the slowest screen, because the page arrives empty and fills in over a live connection.
- **Runner.** A real browser that stops the clock when a person can use the screen.
- **Tracing.** OpenTelemetry across five services behind one switch, with every slow visit linked to its API call and SQL in Grafana.
- **Reuse.** p50 and p95 for every screen, and each application plugs in with its own small configuration.

`Playwright` `OpenTelemetry` `Grafana` `Docker`

</details>

<details>
<summary><b>AI-assisted UI redesign workflow</b> · a build loop with an independent tester</summary>
<br>

- **Workflow.** A Claude Code plugin that plans a module, builds it in small slices and has a separate read-only tester pass each slice before commit.
- **Safety.** Old and new screens run side by side behind per-module feature flags, so a module can ship or roll back on its own.
- **Result.** 62 slices delivered, 47 through the tester in 73 rounds, 33 defects stopped before commit.
- **Reach.** Packaged so teammates run the same workflow on their own modules.

`Claude Code` `Agent workflows` `Figma` `Feature flags`

</details>

<details>
<summary><b>Also</b> · framework upgrade, system documentation and Java integrations</summary>
<br>

- **Upgrade.** Stabilised a .NET Core 3.1 → .NET 10 upgrade across a web app and five APIs, verified with recorded regression suites.
- **Documentation.** Around 50 pages: C4 architecture, an interface spec for about 600 endpoints and 13 events, runbooks and decision records.
- **Java and Spring Boot.** A config-driven integration pipeline where a mapping change is a data change, SFTP report delivery and server-side pagination.

</details>

## Toolbox

<p>
  <img alt=".NET" src="https://img.shields.io/badge/.NET_10-1f2937?style=flat-square&logo=dotnet&logoColor=white">
  <img alt="Blazor" src="https://img.shields.io/badge/Blazor-1f2937?style=flat-square&logo=blazor&logoColor=white">
  <img alt="Java" src="https://img.shields.io/badge/Java-1f2937?style=flat-square&logo=openjdk&logoColor=white">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-1f2937?style=flat-square&logo=springboot&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-1f2937?style=flat-square&logo=react&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-1f2937?style=flat-square&logo=typescript&logoColor=white">
  <img alt="SQL Server" src="https://img.shields.io/badge/SQL_Server-1f2937?style=flat-square">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-1f2937?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="OpenTelemetry" src="https://img.shields.io/badge/OpenTelemetry-1f2937?style=flat-square&logo=opentelemetry&logoColor=white">
  <img alt="Grafana" src="https://img.shields.io/badge/Grafana-1f2937?style=flat-square&logo=grafana&logoColor=white">
  <img alt="Playwright" src="https://img.shields.io/badge/Playwright-1f2937?style=flat-square">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-1f2937?style=flat-square&logo=docker&logoColor=white">
  <img alt="Azure" src="https://img.shields.io/badge/Azure-1f2937?style=flat-square">
  <img alt="Claude Code" src="https://img.shields.io/badge/Claude_Code-1f2937?style=flat-square&logo=claude&logoColor=white">
</p>

## Background

- **2023 - present** · Software Engineer, full-stack .NET and Java across three client products
- **2023** · QA Engineer, API and integration testing across 50+ services
- **Education** · B.Tech, National Institute of Technology Uttarakhand, 2023
- **Side projects** · [Momentum](https://github.com/hchauhandev/Momentum), a goals and habit tracker, and Spring Boot e-commerce services ([user](https://github.com/hchauhandev/ecom-userService), [product](https://github.com/hchauhandev/ecom-productService))

<p align="center">
  <sub>I use AI coding assistants heavily, and their output goes through the same review and testing as mine.</sub>
</p>
