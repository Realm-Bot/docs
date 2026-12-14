---
label: Live Playerlist
description: Show online Realm players and recent sessions in one Discord message, with optional join dates, total playtime, and device information.
order: 10
nav:
  badge: Premium|warning
image: /images/modules/rb_banner_live-playerlist.png
authors:
  - name: Frazer
    avatar: https://avatars.githubusercontent.com/u/136254012?s=96&v=4
---

# Live Playerlist

Live Playerlist shows who's online in a Realm in one Discord message. Player joins, leaves, and Realm connection events trigger a refresh. Realm Bot also checks every **five minutes** as a fallback and replaces the message if the original is unavailable.

An active Realm Bot [!badge Premium|warning] subscription is required. The connected Relay Account provides live updates. During a temporary disconnection, Realm Bot can use Microsoft's player list or a saved snapshot instead. The GameTest Pack and Beta APIs are not required.

---

## Example Output

![Live Playerlist Example](/images/modules/live-playerlist/example.png)

Each online entry shows a gamertag. Use **Display Settings** to choose which details appear beside it.

---

## Configuration

![Live Playerlist Configuration](/images/modules/live-playerlist/showcase.png)

In **Realm Modules**, enable **Live Playerlist** for the selected Realm. Under **Discord Destination**, select a channel such as `#players-online`.

Ensure the bot has:

- **View Channel**
- **Send Messages**
- **Embed Links**
- **Read Message History**

### Display Settings

- **Display Playtime** shows the player's recorded total across sessions, not the length of the current session.
- **Display Join Date** shows the first date Realm Bot recorded for the player and, when observed, the start of their current session. The first recorded date is not necessarily their first visit to the Realm.
- **Device Identification** shows the platform, such as Android, Windows or a console, when it can be detected.

For a read-only player list, restrict who can post in the destination channel.

### Recent Sessions

Under **Hourly Playerlist**, enable **Show activity history** and choose a window from **1 to 24 hours** (default **12 hours**). This adds each player's latest **completed** session within that window to the same Discord message. It does not post a new report every hour.

---

## Troubleshooting

### The playerlist does not appear

- Confirm Live Playerlist is enabled in the module.
- Confirm a Discord Destination channel is selected.
- Verify permissions: View Channel, Send Messages, Embed Links, and Read Message History.
- Confirm the Relay Account is connected to the selected Realm.

### The playerlist is not updating

- Check the message's **As of** time. If the relay disconnects, a saved list may still be visible; it is not confirmation those players are still online.
- Check the Relay Account's connection if joins or leaves are missing. The five-minute fallback can refresh the list if an event was missed.
- Confirm the bot remains online and has access to the destination channel.
- Reconnect the Microsoft/Xbox account if authentication has expired.

### Player details or recent sessions are missing

- Ensure the corresponding Display Settings toggles are enabled.
- Device, playtime, and join details depend on what Realm Bot could detect or record. A missing session start does not mean the player is offline.
- For recent sessions, check **Show activity history** and the selected window. A session still in progress is not a completed session.

---
