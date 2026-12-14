---
label: Overview
description: Understand the Server Dashboard overview, including Premium status, linked account details, connected Realms, and where to configure server-wide settings.
order: 100
image: /images/server-dashboard/rb_banner_server-dashboard.png
authors:
  - name: Frazer
    avatar: https://avatars.githubusercontent.com/u/136254012?s=96&v=4
---

# Server Dashboard

Open your Discord server's **Overview** to check Premium status, verify the linked accounts, or select a connected Realm.

![Server Dashboard Overview](/images/server-dashboard/overview/showcase.png)

---

## Premium Status

**Premium Status** shows whether Premium is active and how much time remains.

---

## Bot Server Profile

With Premium, use **Bot Server Profile** to change Realm Bot's avatar and nickname for this Discord server.

See [Bot Server Profile](bot-server-profile.md) for supported images, nickname limits, and reset controls.

---

## Bot Updates & Announcements

Choose a Discord channel to receive official Realm Bot announcements. See [Updates Channel](server-setup.md#updates-channel) for subscribing, changing the destination or stopping delivery.

---

## Linked User Information

Check the Discord username and Xbox gamertag. The Xbox account identifier (XUID) may also be shown.

- If a Realm is missing, check that the correct Microsoft/Xbox account is linked.
- Unexpected permissions or access issues can be caused by linking a non-owner account.

---

## Connected Realms

Select **View** beside the Realm you want to manage.

---

## Navigation Sidebar

![Server Dashboard Navigation List](/images/server-dashboard/overview/list_showcase.png)

### Overview

- [Server Setup](server-setup.md) - configure logging, role permissions, warning presets and account linking.

### Manage

- [Log Channels](server-logs.md) - choose Discord destinations for moderation logs.
- [Account Linking](server-account-linking.md) - assign roles or invite verified members to a Realm.
- [Message Actions](server-message-actions.md) - customise the messages players receive after moderation actions.
- [Warn Settings](server-warnings.md) - set warning reasons and ban thresholds.
- [Ban Appeals](ban-appeals.md) - <!-- This needs to be done -->
- [Command Settings](server-command-settings.md) - enable or disable commands for the server and choose how much player information appears in Discord.
- [Permissions](server-permissions.md) - assign commands to staff roles.
- [Allowlist](server-allowlist.md) - exempt trusted players from automated checks.
- [Moderation Logs](server-mod-logs.md) - review past actions by player or action type.
- [Invite Links](server-invites.md) - create and manage Realm invitations.

### Insights

- [Players](insights-players.md) - find a recorded player across this server's Realms or narrow the search to one Realm.
- [Statistics](insights-statistics.md) - compare cumulative counts and recent activity trends by Realm.

### Realms

A list of all connected Realms is shown at the bottom. Selecting a Realm expands its available Realm pages and configuration areas.

---

## Recommended Setup Order

1. Confirm Premium status (if applicable)
2. Verify **Linked User Information** (correct Discord + Xbox account)
3. Confirm your Realms appear under **Connected Realms**
4. Configure **Permissions / Allowlist** before enabling staff tooling
5. Configure **Log Channels** so actions are auditable
6. Proceed into Realm-specific pages for modules and world configuration

---

## Common Issues

### “My Realms are not showing.”

- If only one Realm is missing, check whether it is [hidden in the owner's account settings](../setup.md#hide-or-restore-a-realm).
- Ensure the correct Microsoft/Xbox account is linked.
- Re-run the linking flow in **Account Linking** if needed.
- Confirm the account actually owns or has access to the Realms expected.

### “Staff can see things they shouldn’t.”

- Review **Permissions** and **Allowlist** first.
- Restrict high-impact areas to trusted administrator roles only.

### “I can’t access a page from the sidebar.”

- Confirm your role has permission for that section.
- Ensure the bot has the required Discord permissions in the server.

---
