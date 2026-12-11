# Laurel

Your Laurel time entries and captured work activity in Antigravity.

- What did Laurel capture for me yesterday?
- Show my recorded time entries for this week.

## Overview

Your own Laurel time in Antigravity: the time entries you recorded and the
work activity Laurel captured for you. See what you worked on, and total your
hours by day and by matter.

## Commands

| Command | Description |
| --- | --- |
| `/get-my-activities` | Fetch your Laurel captured activities (apps, documents, meetings, calls, timers) for a time window. |
| `/get-my-time-entries` | Fetch your recorded Laurel time entries (work date, narrative, duration, matter or engagement, work codes). |

## Version

0.1.0

## Install

From the repo root:

```sh
agy plugin install .
```

To reinstall after a change:

```sh
agy plugin uninstall laurel
agy plugin install .
agy plugin list
```

Then start a new `agy` session.
