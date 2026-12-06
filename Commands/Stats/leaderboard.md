---
label: "/leaderboard"
description: Open the Discord server's public Realm Bot web leaderboard.
order: 96
authors:
  - name: Kaii
    avatar: https://avatars.githubusercontent.com/u/72093371?s=96&v=4
  - name: Frazer
    avatar: https://avatars.githubusercontent.com/u/136254012?s=96&v=4
---

# `/leaderboard`

Provides a button linking to the current Discord server's public Realm Bot web leaderboard.

## Syntax

`/leaderboard`

## Requirements

- Run the command in the Discord server whose leaderboard you want. A connected Xbox account is not required to get the link; ranks appear only if the server has recorded Leveling data.
- No Realm Bot custom command-role permission is required.
- Premium is not required.

## Output

The command links to:

`https://dashboard.realmbot.dev/leaderboard/<server_id>/`

For Minecraft scoreboard values posted directly in Discord, use [Scoreboard Leaderboards](<../../Realm Modules/scoreboard-leaderboards.md>) instead.

## Related Commands

- [`/rank`](rank.md)
- [`/realm playtime`](../Realm/playtime.md)
- [Command Troubleshooting](../troubleshooting.md)
