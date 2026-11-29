# Raid Tools

## Raid night report

**File > Raid night report...** One night on one page. A night runs 6 am to 6 am, since raids go past midnight.

- **Kills**: every named mob killed, with zone, time, length, DPS, the top three and deaths. Each death counts once, at the biggest kill going on, since pulls overlap.
- **Deaths**: every player death and what killed them.
- **Loot**: who looted what, from whom.
- **Attendance**: who was at how many kills.

**Copy text** copies it ready for Discord. **Copy image** copies the window as a picture. **Post** sends it to the webhook you set (split to fit Discord's 2,000 characters).

## Death recap

When you die, the Alerts window shows the 10 seconds before it for 20 seconds: who killed you, damage taken and healed, the last hits and heals, and who hurt most. **Triggers > Show my last death** brings it back any time. Settings > Alerts turns it off.

## Personal bests

**Log > Personal bests...** Your DPS on every named kill of 15 seconds or more (if you did at least 1% of the damage). The best is kept with its date, along with your last DPS and kills. A new best gets an alert, and while you fight a mob you have a best on, the overlay shows `PB 312  now 290 (93%)`. Kept in `bests.txt`.

## Experience and AA

**Log > Experience...** For this session (it starts after 30 minutes away, or **Reset**):

- kills that gave experience, and per hour
- experience percent gained, from the lines that show it (EverQuest only shows it now and then)
- AA points, per hour, time per AA and when the next one should come
- unspent AA points

The same can show as a line on the DPS meter (Settings > Overlay).
