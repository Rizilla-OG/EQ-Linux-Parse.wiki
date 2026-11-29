# Raid Tools

## Raid night report

<img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/report.png" width="640" alt="Raid night report">

**File > Raid night report...** One night on one page. A night runs 6 am to 6 am, since raids go past midnight.

- **Kills**: every named mob killed, with zone, time, length, DPS, the top three and deaths. Each death counts once, at the biggest kill going on, since pulls overlap.
- **Deaths**: every player death and what killed them.
- **Loot**: who looted what, from whom.
- **Attendance**: who was at how many kills.

**Copy text** copies it ready for Discord. **Copy image** copies the window as a picture. **Post** sends it to the webhook you set, split to fit Discord's 2,000 characters; the parts go out one after another, in order, and the window counts down the parts still to go.

## Buff check

<img src="https://raw.githubusercontent.com/wiki/Rizilla-OG/EQ-Linux-Parse/images/buff-check.png" width="600" alt="Buff check: who is missing Haste, Clarity, SoW">

**Log > Buff check...** Who's missing your raid's key buffs.

**Key buffs...** sets the buffs as groups, `label=spell,spell;label=spell`. Any spell in a group counts, for example `Haste=Celerity,Swift Like the Wind;SoW=Spirit of Wolf`. A spell name that isn't a buff in the game's spell file is pointed out.

The list is everyone who fought or healed in the last 30 minutes, and you, with each group's time left or **not seen** / **ran out**. The line under it sums it up ("3 missing Haste, 1 low on SoW"), and **Say it** speaks that line.

It works from the "lands on someone else" text EverQuest shows ("Brakka feels much faster."). The log never says when a buff leaves someone else, so this is an estimate: "not seen" means no landing was seen (out of range, filtered, or before you logged in), not that they surely lack it.

## Loot helper

<img src="https://raw.githubusercontent.com/wiki/Rizilla-OG/EQ-Linux-Parse/images/loot-helper.png" width="600" alt="Loot helper: who has won what and who is due">

**Log > Loot helper...** Who's won what, and who's due.

Every loot line is kept for good in `~/.local/share/eq-linux-parse/loot.txt`, so a month of loot builds up even though only the newest part of the log is read. Reading the same lines again adds nothing.

One row per player: items won, raid nights attended (a night counts when they were in a named kill), nights since their last item, and that item. Whoever has the most nights per item comes first: the people who are due. Search by name or item, keep to **Only loot from named mobs**, and **Copy as text** for Discord.

## Death recap

<img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/death-recap.png" width="372" alt="Death recap in the Alerts window">

When you die, the Alerts window shows the 10 seconds before it for 20 seconds: who killed you, damage taken and healed, the last hits and heals, and who hurt most. **Triggers > Show my last death** brings it back any time. Settings > Alerts turns it off.

## Personal bests

<img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/bests.png" width="640" alt="Personal bests window">

**Log > Personal bests...** Your DPS on every named kill of 15 seconds or more (if you did at least 1% of the damage). The best is kept with its date, along with your last DPS and kills. A new best gets an alert, and while you fight a mob you have a best on, the overlay shows `PB 312  now 290 (93%)`. Kept in `bests.txt`.

## Experience and AA

<img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/exp.png" width="640" alt="Experience window">

**Log > Experience...** For this session (it starts after 30 minutes away, or **Reset**):

- kills that gave experience, and per hour
- experience percent gained, from the lines that show it (EverQuest only shows it now and then)
- AA points, per hour, time per AA and when the next one should come
- unspent AA points

The same can show as a line on the DPS meter (Settings > Overlay).
