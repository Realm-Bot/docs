# Graph Commands

Graph commands show recorded playtime for a selected Realm in Discord. They count **player-minutes**, not unique players or Realm uptime: two people playing for one hour each contribute **120 minutes**, even if they play at the same time.

| Command | Use it to answer |
| --- | --- |
| [`/graph realm`](realm.md) | How much was played on each date? |
| [`/graph realm-summary`](realm-summary.md) | Which hours or weekdays account for the most playtime? |

Both graphs use the last **7 complete UTC days** by default, excluding today. Seven days is free; **14 or 30 days** requires Realm Bot Premium on the linked Realm owner's account.

For one player's total rather than the whole Realm, use [`/realm playtime`](../Realm/playtime.md). For session counts and unique players, see [Realm Activity](<../../Realm Page/realm-activity.md>).
