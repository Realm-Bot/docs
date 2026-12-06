---
label: "/player lookup"
description: Retrieve enriched live player details when available, with a potentially older stored fallback.
order: 97
nav:
  badge: Premium|warning
authors:
  - name: Kaii
    avatar: https://avatars.githubusercontent.com/u/72093371?s=96&v=4
  - name: Frazer
    avatar: https://avatars.githubusercontent.com/u/136254012?s=96&v=4
---

# `/player lookup`

Retrieves detailed information about a player associated with a selected Realm. Realm Bot attempts live enriched retrieval first and can use its most recent stored player record when the live path is unavailable.

## Syntax

`/player lookup <realm> <user>`

## Arguments

| Argument | Required | Description |
|---|---:|---|
| `realm` | Yes | The connected Realm to search. |
| `user` | Yes | The player's Xbox gamertag. |

## Requirements

- The Discord server must be connected to a Microsoft/Xbox account.
- Realm Bot [!badge Premium|warning] must be active.
- No custom Realm Bot role permission is checked for this command.
- Live enriched data requires the Relay Account to be online with a compatible GameTest Pack.
- **Beta APIs** must be enabled where required by the installed GameTest Pack.

See [Relay Account and GameTest Dependencies](<../../Realm Modules/relay-account-and-gametest.md>) for the live setup.

## Information Returned

Where available, the response can include:

- Health and gamemode
- Coordinates and dimension
- Spawn coordinates and dimension
- Player tags
- Last recorded observation
- A **View Inventory** web link

The Discord command does not attach an inventory image. Inventory is opened through the Realm Bot web interface when suitable data is available.

## Live and Stored Results

If the player is online and the Relay/GameTest request succeeds, the result can contain current enriched information. Otherwise, Realm Bot can fall back to a stored player record.

> **Current limitation:** Stored data may be older, incomplete, or shaped differently from a live result. Do not treat an offline location or inventory as current.

## Privacy

Coordinates, tags and inventory can reveal private player information. To limit who can run lookup, restrict the command through Discord's application-command permissions, or [disable it for the server](<../../Server Dashboard/server-command-settings.md#enabled-commands>). The Player Lookup switch in Realm Bot's role editor does not restrict this command. Using it in a staff channel does not prevent members from running it elsewhere.

## Common Issues

### Live data cannot be retrieved

Confirm the player is online, the Relay Account is connected, the GameTest Pack is compatible, and required Beta APIs are enabled.

### No stored player is found

The player may not have been observed while data collection was operational. Allow the player and Relay Account to be online before retrying.

## Related Commands

- [`/realm players`](../Realm/players.md)
- [Relay Account and GameTest Dependencies](<../../Realm Modules/relay-account-and-gametest.md>)
- [Command Troubleshooting](../troubleshooting.md)
