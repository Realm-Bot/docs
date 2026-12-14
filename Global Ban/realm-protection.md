---
label: Realm Protection
description: Configure which active Realm Hub Global Ban categories Realm Bot applies to a connected Realm.
order: 99
image: /images/global-ban/rb_banner_global-ban-protection.png
authors:
  - name: Frazer
    avatar: https://avatars.githubusercontent.com/u/136254012?s=96&v=4
---

# Realm Protection

Global Ban protection lets a Realm owner apply active Realm Hub records to a connected Minecraft Realm. Each Realm keeps its own protection setting and category selection.

## Default State of the Realm Hub Database

Realm Hub protection is on by default. **Enabled** or **Disabled** means the owner has explicitly set a preference. If the dashboard shows **Temporarily unavailable**, refresh later rather than assuming protection has changed.

## Configure Protection

1. Sign in to the Realm Bot dashboard with Discord.
2. Select the Discord server containing the connected Realm.
3. If no Realm is connected, follow [Getting Started](../setup.md) and review the migration warning before connecting.
4. Select the Realm.
5. Open **Tools > Ban List** and turn on the main protection switch.
6. Under **Official Database / Realm Hub**, enable the official source and select the categories to enforce. Saved lists have separate switches and category settings.
7. Turn on **Realm ban and unban logs** if you want ban-list actions sent to this Realm's configured log channels.

The Banlist page is not a Premium-only feature.

## Protection Categories

Each category can be enabled or disabled independently.

| Category    | Typical coverage                                               |
| ----------- | -------------------------------------------------------------- |
| Nuking      | Deliberate large-scale destruction of a Realm                  |
| Crashing    | Deliberately disrupting or crashing a Realm                    |
| Cheating    | Unfair gameplay modifications or prohibited advantages         |
| Exploiting  | Abuse of vulnerabilities, commands, packets, or game behaviour |
| Harassment  | Targeted or repeated harmful behaviour                         |
| Threats     | Credible threats against players, communities, or services     |
| Ban Evasion | Returning through another account to avoid an existing ban     |
| Other       | Serious conduct that does not fit another category             |

Use **Enable All** to select every category or **Disable All** to clear every category.

> **Important:** Leaving the Realm Hub Database switch enabled while disabling every category means no records from that database are enforced. Check custom source assignments separately.

## Assign a Saved List

1. [Preview and save the GitHub source](ban-list-explorer.md#save-to-my-ban-lists). Check the publisher, records and last successful refresh before using it to decide who may join.
2. As a manager, open the Discord server's **Realm > Tools > Ban List** for the intended Realm and select **Add Ban List**.
3. Choose your saved source. Select the categories to enforce and whether to include uncategorised records.
4. Enable protection for that source on the intended Realm.

A Realm supports up to **10 enabled custom lists**, and a user can have up to **100 active assignments**. Removing a list from **My Ban Lists** queues cleanup for its assignments. Do not assume immediate unbans; check the native banlist. This does not remove a different account's saved copy or change the publisher's file.

## How Realm Hub Enforcement Works

When protection is active, Realm Bot compares active Realm Hub records with the categories enabled for that Realm. Matching records are applied through the Realm's native ban system.

Processing is asynchronous. **Ban list protection** counts recorded Realm bans attributed to ban lists, not everyone on the Realm's blocklist. **Last known data** may be stale; an unavailable count does not mean zero bans.

Use **Refresh** to reload the displayed information, or **Open Ban List Explorer** to inspect a source. Refreshing does not force immediate enforcement. To check whether a specific player is actually blocked on this Realm, use [`/banlist lookup`](../Commands/Banlist/lookup.md).

## Disabling Protection

Turning protection off stops new Global Ban entries from being applied. It does **not** remove bans already present in the Realm's native banlist.

Review existing entries separately before unbanning anyone. Use `/realm unban` only after confirming that removing the native ban is appropriate.

## Troubleshooting

### Protection is temporarily unavailable

- Refresh the page and try again later.
- Confirm the correct Discord server and Realm are selected.

### A Global Ban is not appearing

- Check both the main protection switch and the switch for the source that contains the record.
- Confirm the record is active and its category is selected for this Realm.
- Select **Refresh**, check whether the information is current, then verify the player's native Realm ban separately.

### A ban remains after protection is disabled

Disabling protection stops new bans; it does not remove existing ones. Review the record before removing a native ban.

## Related Pages

- [Global Ban Overview](overview.md)
- [Ban List Explorer](ban-list-explorer.md)
- [`/realm ban`](../Commands/Realm/ban.md)
- [`/realm unban`](../Commands/Realm/unban.md)
