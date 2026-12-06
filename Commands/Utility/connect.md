---
label: "/connect"
description: Associate the current Discord server with the invoking member's linked Microsoft/Xbox Realm account.
order: 97
authors:
  - name: Kaii
    avatar: https://avatars.githubusercontent.com/u/72093371?s=96&v=4
  - name: Frazer
    avatar: https://avatars.githubusercontent.com/u/136254012?s=96&v=4
---

# `/connect`

Connects the current Discord server to the invoking member's linked Microsoft/Xbox account and refreshes the Realms available through that account.

> **Warning:** Check the Discord server and linked Xbox account first. If a returned Realm is associated with another server, connecting moves its association, disables its Realm Bot modules and clears their configurations. It does not copy the settings or transfer Minecraft ownership.

## Syntax

`/connect [referral_code]`

If you were referred, enter the code from your referrer. The code is optional; see [Referrals](../../Tools/referrals.md) for eligibility.

**Dashboard alternative:** In onboarding, select **Connect Realms** after linking Microsoft, or use **Server Overview > Connect Realms** on a server with no connected Realms. The same migration warning applies.

## Requirements

- The invoking Discord member must first link their Microsoft/Xbox account in the Realm Bot Dashboard.
- The member must have `command.connect`, or be a Discord Administrator.
- The linked account must own or have usable access to at least one Realm.
- Premium is not required for the connection command itself.

On a new server, a Discord Administrator is normally the practical first caller because no Realm Bot role permissions have been configured yet.

## What the Command Does

Realm Bot:

1. Refreshes the Realms available through the linked Microsoft/Xbox account.
2. Associates the Discord server with that account.
3. Reports the connected Realms.

If one Realm is missing, check **Account settings > Realms > Your Realms** before disconnecting the account. See [Hide or Restore a Realm](../../setup.md#hide-or-restore-a-realm) for applying a visibility change and rejoining a restored Realm.

Ensure each Realm has usable access or invite information, commonly a permanent official code where the configured workflow requires one.

Do not rerun `/connect` to register a missing slash command; command registration is separate from linking the server. If the Realm list cannot be refreshed, check the linked Xbox account, the Bedrock Realm and its permanent invite code. Relink the account if the refresh continues to fail.

## Related Commands

- [`/disconnect`](disconnect.md)
- [`/dashboard`](dashboard.md)
- [Getting Started](../../setup.md)
- [Command Troubleshooting](../troubleshooting.md)
