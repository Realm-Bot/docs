---
label: Ban Appeals
description: Configure a ban appeal portal, collect player responses and evidence, and review appeals on the dashboard or in Discord.
order: 94
image: /images/server-dashboard/rb_banner_ban-appeals.png
authors:
  - name: SerialxxV
    avatar: https://avatars.githubusercontent.com/u/295983043?s=96&v=4
---

# Ban Appeals

Ban Appeals gives your server a public portal where eligible players can appeal Realm bans. Staff can review submissions on the dashboard or in a configured Discord channel.

---

## Set Up the Appeal Portal

1. Open **Ban Appeals** for the selected Discord server and select **Settings**.
2. Enable the portal and set a **Portal Title**.
3. Add optional instructions or rules for players.
4. Choose **Eligible Realms**, or leave the selection empty to accept appeals for all connected Realms.
5. Copy the **Public Appeal Portal Link** and share it with players.

You can also set a custom URL slug using 2–48 lowercase letters, numbers, hyphens, or underscores. Settings save automatically; check the save indicator before leaving the page.

---

## Custom Appeal Questions

Use the form builder to add up to **15 questions**, or select **Load Starter Questions**. You can edit and reorder questions, provide help text, and mark answers as required.

Available field types include short text, paragraph, agreement checkbox, multiple-choice checkboxes, and a single-select dropdown.

Enable **Allow Evidence Uploads** to let players attach up to three images in PNG, JPG, WebP, or GIF format.

> **Best practice:** Ask for the information staff need to review the ban. Avoid requesting passwords or other sensitive account credentials.

---

## Player Experience

Players open the public appeal link, sign in using Xbox/Microsoft or Discord, and complete the appeal form for an eligible ban. If evidence uploads are enabled, they can attach images to support their appeal.

Share the portal link in a place banned players can access, such as your server's rules page or ban notification.

---

## Discord Staff Review and Ban Notifications

### Staff Appeals Channel

Select a **Staff Appeals Channel** for new appeal notifications. If no channel is selected, appeals can still be reviewed on the dashboard.

Choose **Discord Reviewer Roles** to allow those roles to review appeals in Discord. If no reviewer roles are selected, Discord review is limited to administrators. Enable **Ping Reviewer Roles** if you want the selected roles mentioned when a new appeal is submitted.

Use a staff-only channel and make sure Realm Bot can view and send messages in it.

### DM Banned Players

Enable **DM Banned Players** to send linked Discord users an appeal link when they are banned from a Realm. You can customise the message using `{guild}`, `{realms}`, `{reason}`, `{duration}`, and `{appeal_url}`.

A player must have a linked Discord account for Realm Bot to know where to send the message.

---

## Reviewing Appeals

Open the appeals queue in **Ban Appeals** to review submissions.

1. Filter by status or search by gamertag, XUID, or appeal number.
2. Open an appeal to inspect its details, answers, and any evidence.
3. Approve or deny the appeal from the dashboard, or use the review controls in the configured Discord channel.

The queue includes **Pending**, **Approved**, and **Denied** filters. Review evidence and the original ban before making a decision.

---

## Automated Actions and Re-Appeal Cooldown

### Auto-Unban on Approval

Enable **Auto-Unban on Approval** to automatically unban the player from the appealed Realm or Realms when their appeal is approved. This action respects Global Ban Database restrictions.

### Auto-Reinvite on Approval

Enable **Auto-Reinvite on Approval** to automatically send the player a Realm invite after approval.

Check the review result and any reported errors: an approved appeal does not guarantee every automated Realm action succeeded.

### Cooldown After Denied Appeal

Choose when a player can appeal again after a denial. Options include an immediate re-appeal, preset or custom cooldowns, and never allowing a re-appeal.

---

## Recommended Configuration

1. Enable the portal and write clear appeal instructions.
2. Select the Realms you want to include and add the questions staff need.
3. Set a staff-only appeals channel and assign reviewer roles.
4. Choose whether to notify linked players and automate unbans or reinvites.
5. Set a denial cooldown that suits your community and share the portal link.

---

## Troubleshooting

### A player cannot submit an appeal

- Confirm the portal is enabled and the player is using the current portal link.
- Check that the relevant Realm is eligible and the player signs in with the account associated with the ban.
- Check whether a previous denial has a re-appeal cooldown.

### Appeal notifications are missing in Discord

- Confirm a **Staff Appeals Channel** is selected and Realm Bot can view and send messages in it.
- Check reviewer roles and enable **Ping Reviewer Roles** if mentions are needed.
- Check the dashboard queue for the submission.

### A player did not receive a ban DM

- Confirm **DM Banned Players** is enabled and the player's Discord account is linked.
- Share the public appeal link directly if a DM cannot be delivered.

### An approved player is still banned or has no invite

- Check whether the corresponding automatic action is enabled and review any reported errors.
- Confirm the ban is not subject to Global Ban Database restrictions.
- Check the affected Realm and handle the unban or invite manually if needed.

---
