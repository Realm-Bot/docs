---
label: "/lookup player"
description: Look up a player's saved Realm information and inventory.
order: 99
nav:
  badge: Premium|warning
authors:
  - name: SerialxxV
    avatar: https://avatars.githubusercontent.com/u/295983043?s=96&v=4
---

# `/lookup player`

Displays a player's saved information for a selected Realm, including health, game mode, location, and last-seen time. Spawn location and tags are shown when available; a **View Inventory** button appears when saved inventory data is available.

## Syntax

`/lookup player <user> <realm>`

## Arguments

| Argument | Required | Description                                   |
| -------- | -------: | --------------------------------------------- |
| `user`   |      Yes | The player to look up.                        |
| `realm`  |      Yes | The connected Realm to look up the player on. |

## Requirements

- The Discord server must be connected to a Microsoft/Xbox account.
- Premium is required.
- The selected Realm must have a saved record for the player.
- Realm Bot does not require a server role permission for this command; Discord application-command permissions can control access.

## Example

`/lookup player user:<selected player> realm:<selected Realm>`

Realm Bot returns the player's saved Realm information and, when available, a link to their inventory.

## Notes

Saved information may not reflect the player's current state. If the player is not found in the database, check the selected Realm and player.

## Related Commands

- [`/lookup xbox`](xbox.md)
- [`/realm players`](../Realm/players.md)
- [Command Troubleshooting](../troubleshooting.md)
