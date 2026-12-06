---
label: "/premium"
description: Open Realm Bot's subscription information and Premium management page.
order: 92
authors:
  - name: Kaii
    avatar: https://avatars.githubusercontent.com/u/72093371?s=96&v=4
  - name: Frazer
    avatar: https://avatars.githubusercontent.com/u/136254012?s=96&v=4
---

# `/premium`

Provides a link to Realm Bot subscription information in the dashboard.

## Syntax

`/premium`

No Realm Bot custom command permission, connected account, or existing Premium subscription is required. The command must still be used in a Discord server.

For payment changes, cancellation or reactivation, see [Subscription Management](../../Tools/subscriptions.md).

## Buy a Premium Gift

1. Open [Premium gifting](https://dashboard.realmbot.dev/gifting) and buy **one month** of Realm Bot Premium as a one-time gift. The current price is shown at checkout.
2. Copy the gift link from the purchase confirmation and send it privately to the recipient. Anyone with an unused link can claim it.
3. If you closed the confirmation, open **Account > Inventory > Gift Inventory** and select **Copy gift link**. You do not need to buy another gift or replace the link.

## Claim a Premium Gift

A recipient claims the gift on the dashboard, not through the `/premium` command.

1. Open the gift link. If Discord shows a **Claim Gift** button, it opens the dashboard; it does not redeem the gift.
2. Sign in with Discord if prompted. Check the account that will receive the time, the gift duration and the expiry.
3. Select **Claim Gift** on the dashboard. A successful claim uses the code once and adds **30 days per gifted month**, starting now or at the end of existing Premium time, whichever is later.

An unknown, expired or already-redeemed code cannot be claimed. The creator can regenerate an unredeemed link: the old code is replaced and the replacement is valid for **two days**. For an original link, use the expiry shown on its gift page.

For Premium time earned by referring another Realm owner, see [Referrals](../../Tools/referrals.md).

## Related Commands

- [`/dashboard`](dashboard.md)
- [Command Troubleshooting](../troubleshooting.md)
