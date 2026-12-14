---
label: Live Map
description: Share a browser map of your Realm's Overworld, Nether, and End, and choose which player locations and landmarks visitors can see.
order: 9
nav:
  badge: Beta|info
image: /images/modules/rb_banner_live-map.png
authors:
  - name: Frazer
    avatar: https://avatars.githubusercontent.com/u/136254012?s=96&v=4
---

# Live Map

Live Map shows terrain from your Minecraft Bedrock Realm as Realm Bot receives it. Visitors can explore the Overworld, Nether, and End in a browser without Minecraft, a Discord account, or Realm Bot Premium.

> **Before sharing:** Anyone with the link can open or forward it. **Self Only** hides other players' locations, not terrain. Bases, builds, and routes can still be visible. There is no password or Discord-role restriction for viewing the map.

---

## Set Up Live Map

1. Select the connected server and Realm in the [Realm Bot Dashboard](https://dashboard.realmbot.dev). For a new connection, follow [Getting Started](../setup.md) using the Realm owner's Microsoft account and a Discord server you own or administer. Do not move an already connected Realm just to enable the map: moving it can clear its module settings.
2. Check [!badge Beta|info] access. Live Map is available to Premium users and selected free accounts. The administrator configuring the map needs access. On a free Realm, the linked Realm owner must also have access for the bot to join.
3. Open **Overview > Bot Join Settings** and turn on **Enable Bot to Join Game**. The account the bot uses must have access to the Realm. **Use Beta Joining** is not required for Live Map.
4. For player locations, open **Overview > Gametest Pack Management**. Select **Install Pack** or **Update Pack**, check the version against **Latest build**, and make sure the pack is active on the world slot you play. Terrain does not require the pack; player coordinates do, including in **Self Only** mode. See [Relay Account and GameTest Dependencies](relay-account-and-gametest.md).
5. Open **Live Map** in the Realm sidebar or under **Overview > Realm Modules**. Set **Live Map Configuration** to **Enabled**. The map starts empty and fills as the bot receives terrain; it does not load a world backup.
6. Choose the [visibility settings](#visibility-settings), then select **Your Map > Open map**. Check the signed-out view in a private browser window before using **Copy link** to share the public map.

In a connected Discord server, `/map` provides **View Map** and **Map Settings**. Use its optional `realm` field to select a Realm. The command opens an existing map; it does not enable one.

---

## Visibility Settings

| Setting              | Default | What visitors see                                                                                                                                                                                                                                                                                   |
| -------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Show Players**     | On      | The online roster and any available player positions. Turn it off to share terrain without player locations.                                                                                                                                                                                        |
| **Self Only**        | Off     | Signed-out visitors see no players. A visitor signed in with Discord can see only their own marker while their linked Xbox account is playing and its position is available. Enabling this turns off **Show Players**; turn **Show Players** back on explicitly if you want public positions again. |
| **Show Structures**  | On      | Available landmarks. Under **Structure types**, search or hide individual types. With a search active, **Show all** and **Hide all** apply only to matching types.                                                                                                                                  |
| **Show World Clock** | On      | The Realm's in-game time of day when the bot receives it.                                                                                                                                                                                                                                           |

## Using the Map

- **Explore terrain:** Select a dimension, pan, or zoom. Use **Map settings > Fit mapped terrain** to return to the mapped area. Select a chunk to inspect its block-coordinate range or copy its centre coordinates. The optional grid marks 16-by-16-block chunks. **Save map screenshot** captures the current view.
- **Find a structure:** Open **World information** to check the last update or search visible landmarks by name or biome. Select a result to centre the map. Markers are predictions checked against mapped terrain, not confirmation that a structure is intact. The public map does not show the world seed.
- **Find a player:** When positions are public, select a name under **Online** to centre the map on that player, even in another dimension. Select their marker or double-click their name for details. **Last known** is not a current position; **AFK** indicates inactivity.
- **Find yourself:** Select **Sign In** and use Discord. If the account menu says **Not linked**, select **Open dashboard** and link the Microsoft account you play with, then join the Realm with that gamertag. The viewer's **Show only me** setting changes only your own view, unlike the Realm's **Self Only** setting.

### In-Game Actions

With a [!badge Premium|warning] command connection, a signed-in player whose linked account is in the Realm can teleport themselves to another visible online player or to a mapped location. Teleporting moves the player in Minecraft; selecting a player under **Online** only moves the map view.

A linked Realm owner or Minecraft operator can also whisper to or kick an online player. Discord Administrator permission alone does not grant these actions. A free map-only connection cannot run in-game commands.

---

## Disable or Reset the Map

| Action               | Effect                                                                                                                                                |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Disable**          | Stops the public link from showing the map. Re-enable within **48 hours** to restore the same link and terrain. After that, the saved map is deleted. |
| **Reset Map**        | Permanently clears mapped terrain and starts mapping again. It **keeps the same public link** and does not reset your Minecraft world.                |
| **Reset Structures** | Recalculates landmarks without clearing mapped terrain.                                                                                               |

## Troubleshooting

### Live Map is missing or the bot cannot join

Check the selected Discord account, server, and Realm. An administrator with beta access can see the settings even if the linked owner of a free Realm is not eligible for bot joining.

### The map is blank, incomplete, or offline

Select the correct dimension and use **Fit mapped terrain**. Confirm bot joining is enabled and have a player explore while the bot is connected. The bot can visit players to collect nearby terrain; fast travel or players exploring apart can leave gaps. A sparse map does not need a reset.

If the map says **Realm Bot is not connected** or Discord shows **Offline**, visitors can still view previously mapped terrain, but it will not update. Check that the bot account can still join the Realm. Reconnect its Microsoft account if authentication has expired.

### Terrain appears but player locations are missing

Check **Show Players**, **Self Only**, and the viewer's display settings. Confirm a player is online, the bot is connected, and the current GameTest pack is active on the correct slot. A player can appear in the roster before their coordinates arrive.

### Custom blocks look wrong or rendering fails

After adding or updating Realm resource packs, let the bot rejoin, then use **Live Map > Resource Packs > Refresh packs**. The normal refresh cooldown is **30 minutes**. Encrypted packs cannot be read, so affected blocks may use fallback colours. Removing a pack here removes only the map's cached copy.

If rendering fails, select **Try again**. If it still fails, contact [Realm Bot support](https://discord.gg/realmbot) with the status message, dimension, and whether terrain, player markers, or both are missing.
