---
label: Command Settings
description: Enable or disable commands for a Discord server and choose how much player information to display.
order: 94
authors:
  - name: Frazer
    avatar: https://avatars.githubusercontent.com/u/136254012?s=96&v=4
---

# Command Settings

Open **Command Settings** for the selected Discord server to manage command availability and player information display.

![Command Settings](/images/server-command-settings.png)

---

## Player Information Display

For commands such as [`/realm players`](../Commands/Realm/players.md), choose one of the following:

| Mode | Information shown when available |
|---|---|
| **Compact Display** | Player name and device type |
| **Detailed Display** | Player name, device type and the player's Minecraft Realm permission |

Use **Compact Display** if staff do not need the extra profile details. Changing the display does not grant command permissions.

## Enabled Commands

1. Open **Command Settings > Enabled Commands**.
2. Use **Search commands** to find an individual command and switch it off. To disable a whole category, use **Disable all** beside its name.
3. To restore access, switch the command back on or use the category's **Enable all** control.

Disabled commands **still appear in Discord**, but Realm Bot refuses to run them anywhere in that server. Disabling a command does not switch off the Realm module. For commands that check role permissions, leave the command enabled and configure [Server Permissions](server-permissions.md). For [Player Lookup](../Commands/Player/lookup.md), use Discord's application-command permissions instead.

---
