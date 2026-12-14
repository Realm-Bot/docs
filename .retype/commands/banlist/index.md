# Banlist Commands

Banlist commands inspect the official blocklist maintained by each Minecraft Bedrock Realm. This is separate from Realm Bot's **Global Ban** review system.

The `/banlist` commands require a connected server and their named Realm Bot command permission. Discord Administrators bypass the custom role map.

## Commands

- [`/banlist all`](all.md) - list the selected Realm's official blocklist.
- [`/banlist lookup`](lookup.md) - check whether a player is blocked.

## Realm Hub Database

These Discord commands do not require a connected Xbox account, custom Realm Bot role permission or Premium:

- [`/db lookup`](db-lookup.md) - check a player's current Realm Hub case.
- [`/db stats`](db-stats.md) - see database-wide ban, appeal and protection counts.
- [`/db report`](report.md) - submit a player for review. The command reply is not private.

See [Global Ban](<../../Global Ban/index.md>) for the system boundaries and custom-list format.

Use [`/realm ban`](../Realm/ban.md) and [`/realm unban`](../Realm/unban.md) to change official Realm blocklists. For shared failures, see [Command Troubleshooting](../troubleshooting.md).
