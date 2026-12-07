# Raid Tools

## Raid night report

<img src="https://raw.githubusercontent.com/wiki/Rizilla-OG/EQ-Linux-Parse/images/raid-night-report.png" width="640" alt="Raid night report: Raid from 8:00 PM to 8:13 PM, Show and Loot boxes, and the attendance table with made-up names; Velka dropped at 8:06 PM, went linkdead at 8:05 PM and came back at 8:09 PM">

**File > Raid night report...** One night on one page. A night runs 6 am to 6 am, since raids go past midnight. Times show as 12-hour (7:30 PM).

- **Attendance**: who was in the raid and when, from the raid's join and leave lines. Someone who dropped and came back gets two spans with a gap (`8:00 PM-8:06 PM, 8:09 PM-end`), and the **Linkdead** column says when they went linkdead. **Time** is their time in the raid.
- **Loot**: who looted what, from whom. The **Loot:** boxes pick which:
  - **Given**: handed out by the master looter
  - **Raid targets**: looted off a raid target's corpse (the built-in list, see [Raid records](#raid-records))
  - **Need/greed rolls**: won on an advanced loot roll (often trash)
  - **Other**: looted off anything else (trash)
- **Show:** **Randoms** adds `/random` rolls, grouped by range, best first. **Kills** (every named mob killed, with zone, time, length, DPS, the top three and deaths) and **Deaths** (every player death and what killed them) are off unless ticked.

### When you camp, crash or go linkdead

EverQuest drops you from the raid and your log goes quiet, so everyone's time stops there: the log can't see who stayed.

- Back in the raid within 30 minutes (a restart, say): everyone who was in is taken as still there from your rejoin on. The time you were gone counts for nobody.
- Gone longer: the next raid starts fresh.
- A raid the log never saw you leave (you camped while EQ-Linux-Parse wasn't running) ends at its last raid line when you join a new one, so its people don't carry over into a raid days later.

### Raid from / to

The raid's start and end come from its own join and leave lines. To keep an XP group before or after the raid out, type them in **Raid from** and **to**: `7:30 PM`, `7pm` or `19:30` all work, and a time after midnight counts as this night. They are kept per night in `raid_times.txt`. **auto** goes back to the raid's own lines.

### Missing people: the raid roster dump

EverQuest doesn't always list everyone already in the raid when you join, so some people can be missing. Type `/outputfile raidlist` in game. That writes a `RaidRoster_<server>-<date>-<time>.txt` in your EverQuest folder, and the report reads it to fill in the people who were already in the raid before you joined.

### Sharing it

**Copy text** copies it ready for Discord. **Copy image** copies the window as a picture. **Post** sends one message to the webhook you set (Settings > Sharing > Raid night report), with a `.txt` file for each part (attendance, loot, randoms, kills, deaths) instead of many messages.

## Raid records

<img src="https://raw.githubusercontent.com/wiki/Rizilla-OG/EQ-Linux-Parse/images/raid-records.png" width="640" alt="Raid records window: Overlord Vexxa and Captain Morvane with kills, fastest kill, top DPS and who did it">

**Log > Raid records...** The fastest kill and the top DPS by anyone for each raid target, with the day each was set. **search mobs** narrows the list. Only named kills of 15 seconds or more count.

When a record falls you get an alert, like "Fastest Overlord Vexxa kill: 2:48 (was 3:01)" or "Top DPS on Overlord Vexxa: Ishar 850 (was 794, Ishar)". The first run fills the records from your fight history, oldest day first. They are kept in `records.txt`.

### The raid target list

Raid records, and the report's **Raid targets** loot filter, count only the built-in list of 412 raid bosses and named raid mobs, Classic through Seeds of Destruction. The names come from the [EQProgression](https://www.eqprogression.com/) raid guides; Legacy of Ykesha's come from [Allakhazam](https://everquest.allakhazam.com/)'s zone pages. Case doesn't matter, and `'` and `` ` `` count as the same.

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
