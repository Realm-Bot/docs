---
label: "/graph realm"
description: Chart the total recorded player-minutes for each date on a selected Realm.
order: 100
authors:
  - name: Frazer
    avatar: https://avatars.githubusercontent.com/u/136254012?s=96&v=4
---

# `/graph realm`

Shows how much playtime was recorded on each date for one Realm. Use it to compare daily totals across the selected period.

## Syntax

`/graph realm <realm> [period]`

| Argument | Required | Description |
| --- | --- | --- |
| `realm` | Yes | Select a connected Realm. |
| `period` | No | Last **7**, **14**, or **30** complete UTC days. Defaults to **7**; today is not included. |

## Requirements

- The Discord server must be connected. You need `command.graph.realm` or Discord **Administrator** permission.
- Seven days is free. The **linked Realm owner** needs Realm Bot [!badge Premium|warning] for 14 or 30 days.

## Output

The graph shows total **player-minutes** per date. If two people play together for an hour, that date gains 120 minutes, not 60. If no playtime was recorded in the selected period, Realm Bot reports that instead of posting a graph.

Use [`/graph realm-summary`](realm-summary.md) to compare hours or weekdays, or [`/realm playtime`](../Realm/playtime.md) to look up one player.
