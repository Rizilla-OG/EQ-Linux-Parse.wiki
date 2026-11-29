# Timers

Every timer shows as a bar in the Alerts window. Most need no setup: they come from the log and from EverQuest's own spell file (`spells_us.txt` in the game folder).

## Mob spells

<img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/alerts-raid-live.png" width="300" alt="A countdown to the boss's next Shadow Tempest in an alert window">

When a named mob begins casting, it's shown and spoken, no trigger needed. The gaps between its casts (your whole log counts) teach how often that mob casts that spell, and when it comes at a steady pace a "next cast" bar starts, with a warning 5 seconds before it runs out. Spells with no steady pace get no bar, and if they come often they're shown but not spoken. Lines one of your own triggers already handled stay quiet. You can mute a spell or fix its timer in the trigger editor's **Mob spells** tab; it's all kept in `mob_spells.txt`. Settings > Timers > **Mob spell alerts**.

## Buffs on you

Every buff that lands on you is found through the spell file. A "**<buff> fading**" alert comes before it wears off (Settings > Buffs: how many seconds before). Bars are optional. Debuffs are off by default; pick which buffs alert or show a bar in the trigger editor's **Buffs** tab.

**Real lengths are learned.** How long a buff really lasts depends on who cast it: their level, focus items and AAs. When "Druey begins casting Haste" comes just before Haste lands on you, the length learned is Druey's. When the caster isn't seen, the shortest length anyone's lasted is used, so the warning comes early rather than late.

## Your spells on others

Your mez, slow, DoTs and buffs on others get purple bars, with "**fading on <target>**" warnings (Settings > Timers). When your buff wears off a player you get "**<spell> worn off <name>**".

Their real length is learned from "Your X spell has worn off of Y": the longest believable run per spell and per character. A mez broken early by damage doesn't count.

## Learned lengths after a gear upgrade

**Settings > Buffs > Learned lengths** shows how many are learned and has a **Reset** for buffs on you and for your spells on others, to learn them again after an upgrade.

## Zones that stop buffs

EverQuest stops buffs counting down in the Nexus, the Plane of Knowledge, the Bazaar, the Guild Lobby, guild halls and the Barter Hall. Timers here hold still there too, and pick up when you leave. The list is in Settings > Buffs (parts of zone names, split by `;`).

## Recast timers

Your spells and disciplines with a reuse of 10 seconds or more (from the spell file) get a bar until they're ready again, then a "**ready**" alert, spoken for reuses of a minute or more. A fizzle or interrupt drops the bar. Timers still running come back after a restart. Settings > Timers.

## Spawn timers

<img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/spawns.png" width="640" alt="Spawn timers window">

**Log > Spawn timers...** Every named mob killed by a player or pet is noted with the zone you were in. The shortest time between two kills of the same mob becomes its respawn (at least 2 minutes, so two up at once don't count), or type one in (`6:40`, `18` for minutes, `1:02:00`).

- Bars for mobs in your zone, "X soon" 30 s before and "X is up" when it's up.
- **killed now** starts one by hand, **forget** removes one.
- **Time every mob** (Settings > Timers) includes trash too.
- Kept in `spawns.txt`; your past kills in the log teach it from the start.
