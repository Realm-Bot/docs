---
label: Permissions
description: Control which Discord roles can use specific Realm Bot commands by assigning granular permissions per role.
order: 92
image: /images/server-dashboard/rb_banner_permissions.png
authors:
  - name: Frazer
    avatar: https://avatars.githubusercontent.com/u/136254012?s=96&v=4
---

# Permissions

Assign Realm Bot commands to Discord roles under **Permissions**.

![Role Permissions Overview](/images/server-dashboard/permissions/showcase.png)

---

## How the Permission System Works

Grant individual actions or command groups. Changes apply immediately to every member with the selected role.

Discord members with the **Administrator** permission bypass Realm Bot's custom role map. Other Discord permissions, such as Manage Server, do not automatically grant every Realm Bot command.

> **Important:** Only commands that participate in Realm Bot's permission framework are governed by these role settings. In particular, [Lookup Player](../Commands/Lookup/player.md) does not enforce the role editor's Lookup Player setting. Use Discord's application-command permissions or disable the command for the server.

Channel-based systems are separate:

- **Realm Console** access is controlled primarily by who can send messages in its Discord channel.
- **Discord-to-Realm Chat Relay** access is controlled primarily by who can send messages in the relay channel.
- **Embed Panel** buttons are available to users who can view and interact with the panel.

Realm Bot role settings do not replace careful Discord channel permission configuration.

---

## Managing Role Permissions

### 1) Select a Role

Find the role in **Manage Role Permissions**. Search by role name if needed.

### 2) Edit the Role

Select the edit icon on the role card to open that role’s permission configuration.

---

## Permission Categories

Permissions are grouped by feature area. When editing a role, you will see categories such as:

- **Realm** (invites, kicks/bans, realm code, open/close, slots, players, backups)
- **World** (execute, broadcast, join/leave, live actions)
- **Warn** (add/lookup/remove warnings)
- **Allowlist** (add/check/list/remove allowlist entries)
- **Player** (lookup and player-level info commands)
- **Verify** (verification/embed or onboarding utilities)
- **Banlist** (lookup or list ban records, where supported)
- **Watchlist** (add, list, and remove watched players)
- **Invites** (create/temp/list/delete invite links)
- **Banlist** (all, lookup)

Each category includes a **Select All** option to quickly grant everything within that section—use this cautiously.

![Role Permission Editor](/images/server-dashboard/permissions/settings_showcase.png)

### Security Commands

- **Manage Lockdown System** permits `/realm lockdown` and `/realm unlock`.
- **Watchlist Add**, **Watchlist List**, and **Watchlist Remove** control the corresponding `/watchlist` actions separately.

These permissions do not exempt a staff member's Minecraft account from Lockdown. Configure the Lockdown Exempt List and Watchlist notification settings separately under [Realm Security](<../Realm Modules/realm-security.md>).

---

## Recommended Role Model (Best Practice)

### Owner / Head Admin

Grant full permissions, including:

- Realm code changes
- Ban/unban
- World execute
- Backups/world replacement tools (if present)
- Permission editing itself (if available)

### Senior Staff / Managers

Grant operational moderation + management, but limit high-risk actions:

- Kick/ban/unban (optional)
- Realm players and recents
- Warnings and allowlist management
- Limited world actions if required (broadcast/live), avoid `World Execute` unless fully trusted

### Moderators

Grant routine moderation only:

- Kick (optional)
- Warn add/lookup/remove
- Allowlist check/list
- View realm players

### Support / Helpers

Minimal access:

- Allowlist check/list
- Verify tools (if your server uses them)
- No kick/ban and no realm management

> **Security guideline:** Treat `World Execute` and realm code management as **high-risk**. Only grant these to trusted administrators.

---

## Common Misconfiguration Pitfalls

### “Staff can’t use commands they should have”

- Confirm the correct role was edited (many servers have similarly named roles).
- Ensure the user actually has that role in Discord.
- Check that you enabled the specific permission (e.g., `Realm Kick` is separate from `Realm Ban`).

### “Too many people can run dangerous commands”

- Remove **Select All** usage for broad categories.
- Create a dedicated “Technical Admin” role for high-impact permissions.
- Split moderation (Warn/Kick) from infrastructure controls (Code Change/Execute).

---

## Operational Tips

- Keep permission sets **as small as possible** per role.
- Review your permissions after staff changes or major server restructuring.
- If you use automated onboarding roles, ensure new members do **not** inherit staff permissions accidentally.

---
