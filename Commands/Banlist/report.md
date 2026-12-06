---
label: "/db report"
description: Submit an evidence-backed Minecraft player report for Realm Hub Global Ban review.
order: 95
authors:
  - name: Frazer
    avatar: https://avatars.githubusercontent.com/u/136254012?s=96&v=4
---

# `/db report`

Submit a player to Realm Hub for moderation review. A successful submission creates a pending case, not an immediate ban.

> **Before submitting:** There is no second confirmation. The reply includes the target, reason and case number and is not private. Do not put sensitive evidence in a Discord channel. For image uploads, use the [website report form](https://dashboard.realmbot.dev/ban-list/report).

## Syntax

`/db report <user> <reason> <category> [evidence]`

| Field | What to enter |
| --- | --- |
| `user` | The player's exact gamertag or Xbox user ID (XUID). |
| `reason` | A factual description of the incident, suitable for the channel. |
| `category` | Choose the closest option offered by Discord. |
| `evidence` | Optional text, such as a relevant message link. This is not an attachment field. |

Run the command in a Discord server. Unlike the native Realm banlist commands, it does not require a connected server account, a custom Realm Bot role permission, or Premium.

## After Submission

Keep the case number and check [Your Reports](<../../Global Ban/reporting-players.md#track-your-reports>) before retrying. If Realm Bot reports an existing active ban, it shows the existing case rather than creating another. An authorised reviewer decides whether a pending report becomes a Realm Hub record.

See [Reporting Players](<../../Global Ban/reporting-players.md>) for website evidence requirements, reporting limits and case statuses.
