# Reinex

Reinex is a management system for therapeutic riding centers and clinics. It covers the schedule, students and their billing, employees and their pay.

> This wiki holds knowledge that does not belong in the code: known limits, decisions and how-tos. Code-level rules live in the repository (`CLAUDE.md`, `agents-docs/`).

## Start here

| Page | What it is for |
|---|---|
| [Known limitations](Current-Limitations) | Limits the system has today, why they exist, and where to look to raise them |

## Main areas of the system

| Area | Where in the code |
|---|---|
| Calendar and lessons | `api/calendar*`, `api/lesson-*`, `src/features/calendar` |
| Students and billing | `api/students-*`, `api/_shared/BillingLedgerService.js`, `src/features/students` |
| Employees, rates and pay | `api/employee-*`, `api/payroll`, `api/_shared/pay-calculation.js`, `src/features/finance` |
| Leave | `api/employee-leave`, `api/_shared/leave-entitlement.js` |
| Database schema | `src/lib/setup-sql.js` (current shape), `migrations/` (one-time changes, run first) |

## Conventions

- Money is stored in agorot (integers) and converted only with the shared helpers.
- Instants are stored in UTC. Calendar days follow the organisation's time zone through `local-time.js`.
- Settings that change money are dated: a change applies from its date and never rewrites past months.

## Adding a page

- Add a known limitation to [Known limitations](Current-Limitations). Give it the next number, the date it was learned, why it exists, what was fixed, and how to raise it.
- Link every new page from the table under "Start here".
