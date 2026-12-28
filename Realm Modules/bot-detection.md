---
label: Bot Detection
description: Detect and remove suspected automated accounts and raids from connected Realms, with configurable protection profiles, automatic raid defense, auto-ban, and freeze recovery.
order: 70
nav:
  badge: Premium|warning
image: /images/modules/rb_banner_bot-detection.png
authors:
  - name: Frazer
    avatar: https://avatars.githubusercontent.com/u/136254012?s=96&v=4
  - name: Serial-V
    avatar: https://avatars.githubusercontent.com/u/295983043?s=96&v=4
---

# Bot Detection

Bot Detection is a moderation module for Realms affected by automated joins, spam, or coordinated raid activity. It evaluates live Realm activity and removes suspected automated accounts according to your chosen protection profile.

> **Important:** Automated detection reduces common disruption but cannot guarantee complete prevention. False positives remain possible, particularly under stricter protection profiles.

## Current Behaviour

- Choose from four **Protection Profiles** (**Standard**, **Balanced**, **Strict**, or **Monitor**) to control how aggressively Realm Bot responds.
- Suspected bot accounts are removed from the Realm with a kick by default.
- **Raid Mode Auto-Defense** can automatically lock down or close your Realm during sustained bot raids.
- **Auto-Ban Confirmed Bots** can additionally ban accounts flagged by high-confidence detections.
- **Freeze Detection** monitors your Realm and automatically restarts it if it stops responding.
- Users on the Realm Bot allowlist are exempt from enforcement.
- Enforcement actions, Raid Mode notices, and Monitor observations are recorded in the configured Automod logging channel.

The dashboard's master enable control is currently limited. Treat the available protection profile, response toggles, and connected Relay Account state as the practical controls, and contact support before relying on a master switch to suspend all detection.

## Requirements

Bot Detection requires:

- An active Realm Bot [!badge Premium|warning] subscription
- A Relay Account connected to and present in the correct Realm
- A healthy Realm event connection
- A configured Automod logging channel for staff visibility

The GameTest Pack is not required for Bot Detection.

## Configuration

![Bot Detection Configuration](/images/modules/bot-detection/showcase.png)

### Protection Profiles

Choose the profile that best matches your Realm's size and exposure:

| Profile                      | Description                                                                                                   |
| :--------------------------- | :------------------------------------------------------------------------------------------------------------ |
| **Standard**                 | Essential protection against common bots and spam while keeping intervention minimal.                         |
| **Balanced** _(Recommended)_ | Comprehensive bot and raid protection tuned to keep legitimate players uninterrupted.                         |
| **Strict**                   | Heightened protection built for public or high-traffic Realms facing frequent raids.                          |
| **Monitor**                  | Runs detection and logs findings to your Automod channel without kicking, banning, or muting players in-game. |

> **Tip:** If you manage a large or established community and want to observe how Bot Detection behaves before taking action, start on **Monitor** and review your Automod log channel before switching to **Balanced**.

### Raid Mode Auto-Defense

When enabled, Realm Bot can automatically protect your Realm if sustained bot activity is detected:

- **Lockdown Realm (operators only):** Engages Realm Lockdown so only operators and exempt players can remain online.
- **Close Realm completely:** Immediately closes the Realm and disconnects all players until you reopen it with `/realm open` or from the dashboard.
- **Sensitivity threshold:** Choose how many detections trigger the defense action (`3`, `5`, `8`, or `10` detections).

_Disabled automatically while the **Monitor** profile is active._

### Auto-Ban Confirmed Bots

When enabled, accounts matched by high-confidence detections are banned in addition to being kicked. Begin with kick-only enforcement while evaluating behaviour in your community.

_Disabled automatically while the **Monitor** profile is active._

### Freeze Detection [!badge Beta|warning]

Continuously monitors your Realm and automatically restarts it if it freezes or stops responding.

> **Warning:** Recovery restarts your Realm, which disconnects online players and may lose progress since the last save. Severe lag may occasionally be mistaken for a freeze.

## Recommended Use

- Use **Balanced** as the default for most public or semi-public Realms, and **Strict** for widely advertised Realms facing regular raids.
- Start with **Monitor** if you want to verify detection behaviour with zero player impact first.
- Keep the Relay Account online during high-risk periods.
- Maintain a clear appeal process and record the player's gamertag, join time, and the rule code from the Automod log.
- Use controlled Invite Links and other access measures alongside Bot Detection.

## Troubleshooting

### Spam was blocked but no player was removed

Realm Bot can stop suspected spam from reaching [Chat Relay](chat-relay.md) even when it cannot attribute the sender. A suppressed message is not a kick or ban. Check the Automod log before concluding that a player was removed.

### Suspected bots are not removed

- Confirm your Protection Profile is not set to **Monitor**.
- Confirm the Relay Account is online in the selected Realm.
- Confirm the Realm connection is receiving live events.
- Check the configured Automod log channel for errors or enforcement records.
- Reconnect the Microsoft/Xbox account if authentication has expired.

### A legitimate player is removed

- Step down your Protection Profile (for example, from **Strict** to **Balanced** or **Standard**, or use **Monitor** while reviewing).
- Disable **Auto-Ban Confirmed Bots** while reviewing false positives.
- Add confirmed trusted players to the allowlist (or use `/unban` if they were banned).
- Provide support with the gamertag, approximate join time, and the rule code shown in the Automod log.

### My Realm was locked or closed unexpectedly

- Check your Automod log channel to confirm whether **Raid Mode Auto-Defense** was triggered during a raid.
- Unlock a locked Realm via `/lockdown` or the dashboard, or reopen a closed Realm with `/realm open`.
- If it triggered too easily, switch the action from **Close Realm** to **Lockdown Realm** or raise the detection threshold.
