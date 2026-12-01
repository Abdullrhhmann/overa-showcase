<p align="center">
  <img src="images/hero.png" alt="Overa" width="100%">
</p>

<h3 align="center">Overa: HR, time tracking and operations, in Arabic and English</h3>

<p align="center">
  <a href="https://www.overasystem.com">overasystem.com</a>
</p>

---

Overa is a platform I build at **Branspect**. Branspect's own team runs on it every day: clocking in,
tracking time, managing tasks, getting paid. It started as a time tracker and grew into a full suite
for running a company.

> This repository is a showcase. The product source code is private.

<p align="center">
  <img src="images/tour.gif" alt="A short tour of Overa: task board, task page, Arabic view, payroll and team" width="100%">
</p>

## Inside the app

Screens from a demo company. Every name, client and amount below is made up.

| | |
|---|---|
| ![Task board](images/app-board.jpg) | ![Task page](images/app-task.jpg) |
| **Task boards.** One board per client account, columns for each workflow stage, late and urgent at a glance. | **The task page.** Every field, the 14-stage workflow and its rules, autosave, and a read-only lock once a task is closed. |
| ![All tasks](images/app-tasks.jpg) | ![Arabic](images/app-arabic.jpg) |
| **All tasks.** Columns, sorting, export, and an Excel round trip for bulk edits. | **The same screen in Arabic.** The whole layout flips right to left. |
| ![Payroll](images/app-payroll.jpg) | ![Team](images/app-team.jpg) |
| **Payroll runs.** Each month shows its total and what is waiting for a reviewer. | **Team.** Every person's workload by stage, in one list. |

## What it does

| | |
|---|---|
| ![Attendance](images/attendance.png) | ![Payroll](images/payroll.png) |
| **Attendance and time tracking.** Shifts, check-in from phone or office, a Windows desktop agent, leave and permissions. | **Payroll.** From tracked hours to payslip: deductions, advances, reviewers and approvals, PDF payslips. |
| ![People](images/people.png) | ![CRM](images/crm.png) |
| **People and hiring.** Employee profiles, careers pages, applicant tracking, interviews and onboarding. | **CRM and tasks.** Leads, routing and follow-ups; task boards with a 14-state review workflow. |
| ![AI](images/ai.png) | ![Arabic](images/arabic.png) |
| **AI features.** Document understanding, writing help, agents that propose actions for a human to approve. | **Arabic first.** Every screen in Arabic and English, full right-to-left layout. |

Also inside: team chat, notices, custody of company assets, publishing schedules, finance and invoices,
a client portal, reports, and a mobile app for iPhone and Android.

## The sign-in page

A new illustration and headline on every visit.

| | |
|---|---|
| ![Overa sign-in](images/signin-1.png) | ![Overa sign-in](images/signin-2.png) |

## Architecture

```mermaid
flowchart LR
  subgraph Clients
    W[Web app<br/>React 19 + Vite + Tailwind<br/>PWA, AR/EN RTL]
    M[Mobile app<br/>Expo, iOS + Android]
    D[Desktop agent<br/>Windows, Python]
  end
  subgraph Server
    A[API<br/>Python, Starlette / ASGI]
    B[Background workers<br/>leases + fencing tokens]
    DB[(MongoDB)]
    F[(Object storage<br/>files and uploads)]
  end
  AI[LLM providers<br/>Claude, Gemini]

  W --> A
  M --> A
  D -->|activity events| A
  A --> DB
  B --> DB
  A --> F
  A --> AI
```

**Delivery:** web on Cloudflare Pages; API and database in Docker behind Cloudflare; GitHub Actions on
self-hosted runners that run only the tests a change touches; deploys of the exact commit with automatic
rollback on a failed health check; nightly off-site backups.

## Engineering highlights

- **Safe background work.** Every worker claims its job with a lease and a fencing token, so a second
  server process or a worker that lost its lease can never write twice.
- **Idempotent writes.** Commands carry idempotency keys and compare-and-set versions, so a retry or a
  double-click never doubles a payment, a leave request or a task move.
- **Permissions that update live.** Role-based access, checked on the server before any search, count or
  export, and re-synced to open sessions when an admin changes a role.
- **Feature flags per module.** Every new module ships off by default and is switched on per company.
- **Bilingual by design.** Arabic and English text, RTL layouts, and dates and numbers in the company's
  time zone, with automated checks that block a raw `new Date()` in the frontend.
- **A team of humans and AI agents.** Over 1,200 merged pull requests. AI coding agents work in parallel
  git worktrees under written guardrails, a pre-merge review bot, and CI rules that refuse a bug fix with
  no regression test.

## My role

I work across the whole product: architecture, backend, frontend, CI/CD and infrastructure, plus the
AI features and the prompt and eval work behind them. I also review and merge the team's work.

---

<p align="center"><sub>Images from <a href="https://www.overasystem.com">overasystem.com</a>.</sub></p>
