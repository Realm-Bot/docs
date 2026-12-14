---
label: Referrals
description: Invite a Bedrock Realm owner, claim a friend's referral, and track the Realm Bot Premium time you earn.
order: 98
image: /images/tools/rb_banner_referrals.png
authors:
  - name: Frazer
    avatar: https://avatars.githubusercontent.com/u/136254012?s=96&v=4
---

# Referrals

Invite another Minecraft Bedrock Realm owner to Realm Bot and you can both earn **Realm Bot Premium**. The reward is granted when your friend connects an eligible Realm to their Discord server, not when they click the link, sign in, or add the bot. Neither of you needs Premium or a paid subscription to take part.

## Eligibility and Rewards

| Who              | Realm Bot Premium reward                                                                                                                                |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| You, the inviter | **30 days** per qualifying friend. The default limit is **five rewarded referrals** (**150 days**). Check **Reward Progress** for your account's limit. |
| Your friend      | **14 days** for their first qualifying connection, even if you have reached your limit.                                                                 |

Rewards are per **owner**, not per Realm or Discord member. A friend who connects three eligible Realms earns one welcome bonus and counts as one referral.

To qualify, your friend must meet these requirements:

- Their linked Microsoft/Xbox account owns at least one **initialised, non-expired Bedrock Realm**. An invitation to play on another owner's Realm does not qualify.
- Their Xbox account is not already connected to a Discord server through Realm Bot. For returning owners, Realm Bot checks the account and its Realms for connections or recorded activity in the **previous 90 days**.
- They are not referring themselves. A Discord account, Xbox account, or Realm used for a previous referral claim cannot be used for another welcome bonus.
- They apply the code **before or during the qualifying connection**. A saved referral is valid for **30 days** and cannot be applied retroactively.

## Make a Referral

1. Sign in to the dashboard with Discord. Open **Account menu > [Referrals](https://dashboard.realmbot.dev/referrals)** or **Subscriptions > Invite Friends**.
2. Under **Your Referral Link**, select **Link Xbox** if prompted. You need a linked Microsoft/Xbox account to generate a link and code.
3. Select **Copy invite link** and send it to your friend **before they connect**. You can send the **Manual code** instead. This is a Realm Bot referral code, not a Minecraft Realm invite code.

## Claim a Friend's Referral

1. Open your friend's link and sign in with the Discord account you will use for setup. On the [Referrals dashboard](https://dashboard.realmbot.dev/referrals), check **Were You Referred by a Friend?** for the inviter's name, code, and expiry date.
2. If you received a code instead of a link, enter it under **Were You Referred by a Friend? > Apply code**, or enter it in the optional `referral_code` field of [`/connect`](../Commands/Utility/connect.md) when you connect. Use one method only. Applying a different valid code replaces your pending referral.
3. [Add Realm Bot](https://realmbot.dev/invite) to the intended Discord server. In your [dashboard profile](https://dashboard.realmbot.dev/account/profile), link the Microsoft/Xbox account that **owns** the Realm.
4. Connect before the referral expires. Run [`/connect`](../Commands/Utility/connect.md) in the intended server, leaving `referral_code` blank if the referral is already saved. Alternatively, choose **Connect Realms** in the dashboard as the Discord server owner or an **Administrator**. **Manage Server** alone is not sufficient for dashboard setup. See [Getting Started](../setup.md) for the full connection steps.

## Track Your Reward

On the Referrals dashboard, **Reward Progress** shows your rewarded referrals, account limit, and total days earned as an inviter. **Total earned** is not your remaining Premium balance. Use **Referral History** to check an individual invite:

| Status              | Meaning                                                                                                                                             |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Pending Connect** | The code is saved. Your friend still needs to connect an eligible Realm before the expiry date.                                                     |
| **Completed**       | Your friend qualified and received 14 days. **+30 days** is your inviter reward; **0 days (cap reached)** means you had already reached your limit. |
| **Expired**         | The 30-day window ended or the connection did not meet the eligibility requirements.                                                                |
| **Revoked**         | Staff reversed a completed referral. Awarded time may be removed; the same account cannot claim again.                                              |

If you have no Premium time remaining, the reward starts when the referral completes. Otherwise, the days extend your existing end date. Check [Subscriptions](https://dashboard.realmbot.dev/subscriptions) for your current status. For complimentary access, look for **Free Premium** and **Expires on**. Claiming a referral does not start a paid subscription.

## Troubleshooting

### My friend opened the link but no referral appears

Ask them to sign in and check **Were You Referred by a Friend?** on the Discord account they will use to connect. If they opened the link under a different account, they can apply the manual code to the correct account before connecting.

### The Realm connected but no Premium was awarded

A server can connect successfully even if the referral does not qualify. Check the command reply if you used `/connect`, then check **Referral History**. Confirm the code was applied in time, the linked account owns an eligible Realm, and neither the account nor the Realm was used for a previous claim.

> **Warning:** Do not disconnect or move the Realm to retry a referral. This does not reset eligibility, and moving the Realm to another server can clear its module settings.

### I did not receive a Discord message

Realm Bot tries to notify the inviter by direct message. Check **Referral History** for the outcome and **Subscriptions** for your Premium time even if no message arrives.

### The invite says Not Found or Invite Unavailable

For **Not Found**, ask the inviter to use **Copy invite link** again. **Invite Unavailable** means the code was disabled; entering the same code manually will not reactivate it.
