---
label: "Subscription Management"
description: "Manage payment details, billing periods and renewal for a paid Realm Bot subscription."
order: 97
authors:
  - name: Frazer
    avatar: https://avatars.githubusercontent.com/u/136254012?s=96&v=4
---

# Subscription Management

Open [Subscriptions](https://dashboard.realmbot.dev/subscriptions) while signed in with the Discord account used for the purchase. Check the current plan and billing period before making changes. Use checkout for the current price.

## Manage a Stripe Subscription

| Under **Subscription Management** | What to do |
| --- | --- |
| **Update Payment Method** | Select **Update** to open the Stripe customer portal and change payment details. |
| **Change Billing Period** | Select **Switch to Yearly** or **Switch to Monthly**. Review the change before confirming. |
| **Cancel Subscription** | Select **Cancel** and confirm. Cancellation is scheduled for the end of the current billing period; access continues until then. |
| **Reactivate** | If cancellation is scheduled and the period has not ended, select **Reactivate** to resume renewal. |

## If a Control Is Missing

Payment updates require a linked Stripe customer. Billing-period changes, cancellation and reactivation require a Stripe subscription. If you paid through a different provider, check the provider on your receipt and use its subscription controls. If you cannot identify a charge, [contact support](<../Troubleshooting/support.md>) with the receipt reference, not your card details.

[Gifted Premium](../Commands/Utility/premium.md#claim-a-premium-gift) and [referral rewards](referrals.md) grant time without starting a recurring subscription. If you also pay for Premium, check that subscription separately.
