---
name: get-my-activities
description: Fetch the user's own Laurel captured activities (apps, documents, meetings, calls, timers) for a time window. Use when the user asks what Laurel captured for them, what they worked on, or what they did on a given day or week. Don't use for recorded time entries, hours or billables (use get-my-time-entries), for creating or editing anything in Laurel, or for other people's activity.
---

# Get my activities

Call the Laurel MCP tool `get_my_activities` to fetch the work Laurel captured for the signed-in user.

## Steps

1. **Pick the window.** Use the period the user names. If none, use today so far. Resolve "yesterday", "this week" and similar in the user's timezone.
2. **Call `get_my_activities`** with:
   - `stoppedAfter`: window start
   - `startedBefore`: window end
   Pass timestamps with the user's UTC offset (for example `2026-12-10T00:00:00-08:00`). A date-only value is read as UTC midnight.
3. **Split long periods.** One call covers at most 7 days. For a longer period, call it once per consecutive window of 7 days or less and combine the results.
4. **Report.** Group activities by day, in time order. For each, show start–stop time, title, and category or app. Total the time per day.

## Rules

- Activities are captured signals, not recorded time. Don't present them as time entries.
- If a call returns nothing, say so for that window. Don't guess.
