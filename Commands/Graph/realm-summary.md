---
label: "/graph realm-summary"
description: Compare a Realm's recorded playtime by hour of day or weekday.
order: 99
authors:
  - name: Frazer
    avatar: https://avatars.githubusercontent.com/u/136254012?s=96&v=4
---

# `/graph realm-summary`

Groups a Realm's recorded playtime by hour of day or weekday. Use it to find the busiest hours for staff coverage or compare days when planning an event.

## Syntax

`/graph realm-summary <realm> [period] [group-by]`

| Argument | Required | Description |
| --- | --- | --- |
| `realm` | Yes | Select a connected Realm. |
| `period` | No | Last **7**, **14**, or **30** complete UTC days. Defaults to **7**; today is not included. |
| `group-by` | No | **Hour of day** (default) or **Day of week**. Both use UTC. |

## Requirements

- The Discord server must be connected. You need `command.graph.realm-summary` or Discord **Administrator** permission.
- Seven days is free. The **linked Realm owner** needs Realm Bot [!badge Premium|warning] for 14 or 30 days.

## Output

Each bar adds up **player-minutes** for the same hour or weekday across the selected period. For example, on a 14-day graph, the Monday total combines both Mondays. It is not an average or a count of distinct players.

For a separate total for each date, use [`/graph realm`](realm.md). For individual sessions, see [Realm Activity](<../../Realm Page/realm-activity.md>).
