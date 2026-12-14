---
label: "/lookup xbox"
description: Look up an Xbox profile and recently played games.
order: 98
authors:
  - name: SerialxxV
    avatar: https://avatars.githubusercontent.com/u/295983043?s=96&v=4
---

# `/lookup xbox`

Displays an Xbox profile, including its XUID, online status, gamerscore, social counts, and up to five recently played games. Current activity is shown when available.

## Syntax

`/lookup xbox <user>`

## Arguments

| Argument | Required | Description                      |
| -------- | -------: | -------------------------------- |
| `user`   |      Yes | The gamertag or XUID to look up. |

## Requirements

- The Discord server must be connected to a Microsoft/Xbox account.
- Premium is not required.
- Realm Bot does not require a server role permission for this command; Discord application-command permissions can control access.

## Example

`/lookup xbox user:<gamertag or XUID>`

Realm Bot returns the available Xbox profile information and recent games.

## Notes

Profile information depends on what Xbox returns. If Realm Bot cannot find the player, check the gamertag or XUID and try again.

## Related Commands

- [`/lookup player`](player.md)
- [Command Troubleshooting](../troubleshooting.md)
