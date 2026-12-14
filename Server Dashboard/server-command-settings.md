---
label: Command Settings
description: Enable or disable commands for a Discord server and choose how much player information to display.
order: 93
image: /images/server-dashboard/rb_banner_command-settings.png
authors:
  - name: Frazer
    avatar: https://avatars.githubusercontent.com/u/136254012?s=96&v=4
  - name: SerialxxV
    avatar: https://avatars.githubusercontent.com/u/295983043?s=96&v=4
---

# Command Settings

Open **Command Settings** for the selected Discord server to manage command availability and player information display.

![Command Settings](/images/server-dashboard/command-settings/showcase.png)

---

## Player Information Display

Choose how [`/realm players`](../Commands/Realm/players.md) displays online players:

| Mode         | Information shown when available                                      |
| ------------ | --------------------------------------------------------------------- |
| **Compact**  | Player name and device type                                           |
| **Detailed** | Player name, device type, and the player's Minecraft Realm permission |

**Compact** is the default. Changing the display does not grant command permissions.

## Player Avatars

Choose the picture used for players in supported command responses:

| Option          | Picture shown                                        |
| --------------- | ---------------------------------------------------- |
| **Xbox Avatar** | The player's Xbox gamerpic                           |
| **Skin Render** | A portrait rendered from the player's Minecraft skin |

**Xbox Avatar** is the default. If a saved skin is unavailable, Realm Bot falls back to the player's Xbox gamerpic.

## Enabled Commands

![Enabled Settings](../images/server-dashboard/command-settings/enabled-commands_showcase.png)

1. Open **Command Settings > Enabled Commands**.
2. Use **Search commands** to find a command, then switch it off. To disable a whole category, use the switch beside its name.
3. To restore access, switch the command or category back on.

Disabled commands **still appear in Discord**, but Realm Bot refuses to run them in that server. Disabling a command does not switch off the Realm module. For commands that check role permissions, leave the command enabled and configure [Server Permissions](server-permissions.md). For [Lookup Player](../Commands/Lookup/player.md), use Discord's application-command permissions instead.

---
