---
name: get-my-time-entries
description: Fetch the user's own recorded Laurel time entries (work date, narrative, duration, matter or engagement, work codes). Use when the user asks about their time entries, hours, billables, or what they recorded for a day, week or matter. Don't use for what Laurel captured or what the user actually worked on (use get-my-activities), for creating, editing or submitting time entries, or for other people's time.
---

# Get my time entries

Call the Laurel MCP tool `get_my_time_entries` to fetch the time entries the signed-in user recorded.

## Steps

1. **Pick the period.** Use the period the user names. If none, use the current week (Monday to today) in the user's timezone.
2. **Call `get_my_time_entries`** with `workDateStart` and `workDateEnd` (ISO dates, `YYYY-MM-DD`). Add filters only when the user asks for them:
   - `search`: text in the narrative (3–100 characters)
   - `initiativeId` or `clientId`: a specific matter or client
   - `status`: entry status
3. **Page through all results.** Pass `page` (starting at 1) and `pageSize` (at most 150). Keep requesting the next page until one comes back with fewer than `pageSize` entries. Never total a partial result.
4. **Split long periods.** One call covers at most 90 days of work dates. For a longer period, use consecutive windows.
5. **Report.** Hours = `durationInSeconds` / 3600. Show totals by matter (initiative name) and by day, plus a grand total. The three totals must agree.

## Rules

- Use the user's terms: "matter" and "billables" for law firms, "engagement" for accounting, "project" for consulting.
- If a call returns nothing, say so for that period. Don't guess.
