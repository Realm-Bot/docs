---
label: "Subscription Management"
description: "Manage payment details, billing periods and renewal for a paid Realm Bot subscription."
order: 97
image: /images/tools/rb_banner_subscription-management.png
authors:
  - name: Frazer
    avatar: https://avatars.githubusercontent.com/u/136254012?s=96&v=4
  - name: SerialxxV
    avatar: https://avatars.githubusercontent.com/u/295983043?s=96&v=4
---

# Subscription Management

Open [Subscriptions](https://dashboard.realmbot.dev/subscriptions) while signed in with the Discord account used for the purchase. Check the current plan and billing period before making changes. Use checkout for the current price.

## Manage a Stripe Subscription

| Under **Subscription Management** | What to do                                                                                                                       |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **Update Payment Method**         | Select **Update** to open the Stripe customer portal and change payment details.                                                 |
| **Change Billing Period**         | Select **Switch to Yearly** or **Switch to Monthly**. Review the change before confirming.                                       |
| **Cancel Subscription**           | Select **Cancel** and confirm. Cancellation is scheduled for the end of the current billing period; access continues until then. |
| **Reactivate**                    | If cancellation is scheduled and the period has not ended, select **Reactivate** to resume renewal.                              |

## Manage a Discord Store Subscription

!!!warning Discord Store Purchases
If you purchased Premium through the Discord Store, you must manage and cancel your subscription directly through Discord. Subscriptions purchased through Discord cannot be canceled through the Realm Bot dashboard.
!!!

To cancel your subscription:

1. Open Discord and navigate to **User Settings > Subscriptions**.
2. Select **Manage** under your Premium Membership.
3. Locate your Realm Bot subscription and select **Cancel my Membership**.
4. Follow the prompts to confirm cancellation.

Your Premium benefits remain active until the end of your current billing period.

For more information, refer to the following Discord Help Center articles:

- [How to Cancel your Premium App Subscription](https://support.discord.com/hc/en-us/articles/26729692307351)
- [Managing Subscriptions and Billing FAQ](https://support.discord.com/hc/en-us/articles/360017693772)

If you cannot access or manage your Discord subscription, contact [Discord Billing Support](https://dis.gd/billing).

## If a Control Is Missing

Payment updates require a linked Stripe customer. Billing-period changes, cancellation and reactivation require a Stripe subscription.

If you purchased through the Discord Store, manage your subscription directly through Discord as described [above](#manage-a-discord-store-subscription). If you cannot identify a charge, [contact support](../Troubleshooting/support.md) with the receipt reference, not your card details.

[Gifted Premium](../Commands/Utility/premium.md#claim-a-premium-gift) and [referral rewards](referrals.md) grant time without starting a recurring subscription. If you also pay for Premium, check that subscription separately.
