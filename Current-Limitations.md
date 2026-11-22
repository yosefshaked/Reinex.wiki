## Background
Reinex is a growing management system for centers and clinics to follow their schedule, semi-automate their payments and manage their employees.
The system has known limitations which stay until we get enough customers to justify improving them.
Each known limitation is listed below with the date it was learned, why it exists, and the known areas in the code. There may be more areas as the system grows.

## Limitations

| # | Limitation | Learned | Status |
|---|---|---|---|
| L1 | [Up to 150 employees per organisation](#l1-up-to-150-employees-per-organisation) | 2026-11-22 | Partly mitigated |

---

### L1. Up to 150 employees per organisation

**The limit:** an organisation should have no more than **150 employees**. Above roughly 200, some screens fail to load.

**Learned:** 2026-11-22. The local test organisation reached 220 employees, from repeated automated test runs. After that, "כספים" and the instructor list in the lesson form failed with a server error.

**Why it happens:**
- Some database reads send the full list of IDs inside the request address, as a PostgREST `.in(column, ids)` filter.
- About 200 UUIDs make the address longer than the gateway (Kong) accepts.
- The database layer then answers `414 URI Too Long`, and the API function returns 500.

**What was already fixed (2026-11-22):**
- The employee and pay paths now read long ID lists in batches of 100.
- They use the shared helper `api/_shared/query-chunks.js` (`selectInChunks`), in these places:
  - `api/_shared/rate-history.js` (`loadRateHistoryRows`)
  - `api/_shared/employee-finance.js` (`loadInstructorProfilesMap`)
  - `api/_shared/pay-calculation.js` (`loadRowsByIds`)
  - `api/calendar-instructors`, `api/instructors`, `api/waiting-list-matches`, `api/waiting-list-suggestions`

**What is still open:**
- About 200 other `.in(...)` reads in `api/` still send the full list at once. Most are student, lesson, participant, billing-ledger and correction ID lists, for example in:
  - `api/_shared/BillingLedgerService.js`
  - `api/_shared/calendar-corrections.js`
  - `api/students-list`
- They will fail the same way once a single request carries about 200 IDs. That can happen with many students, or with long date ranges.
- 150 employees is the safe limit we commit to until these reads are moved to the helper.

**To raise the limit:**
1. Find the remaining reads: `grep -rn "\.in('" api --include=*.js`. Focus on lists that grow with the organisation (employees, students, lessons, participants).
2. Wrap each in `selectInChunks` from `api/_shared/query-chunks.js`. Keep the other filters and `withOrgScope`. See its unit tests in `api/_shared/query-chunks.test.js`.
3. Test with a large organisation: create 300+ employees or students locally and open "כספים", the calendar, the students list and billing.
4. Update this page with the new limit and the date.
