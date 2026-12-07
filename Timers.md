# Timers

Every timer shows as a bar in the Alerts window. Most need no setup: they come from the log and from EverQuest's own spell file (`spells_us.txt` in the game folder).

## Mob spells

Mob spells are timed by your triggers (see [[Triggers]]): import a raid pack, or right-click a cast line in the [[Log Window]] to make a trigger from it. Since v0.2.1 nothing is learned or timed on its own.

## Your buffs and disciplines

Your own buffs are found through the spell file and timed for as long as it says. A buff counts as yours when you began casting it just before it landed, or when every spell with that landing text is self-only (disciplines, self AAs: they have no cast line, and nobody else can put them on you). A "**<buff> fading**" alert comes before it wears off (Settings > Buffs: how many seconds before). Bars are optional; pick which buffs alert or show a bar in the trigger editor's **Buffs** tab.

Buffs other people put on you get no timer here: make a trigger if you want one. Each discipline you start also gets a green mark on the [[Fight Replay]] scrub bar.

## Your spells on others

Your mez, slow, DoTs and buffs on others get purple bars, as long as the spell file says, with "**fading on <target>**" warnings (Settings > Timers). When your buff wears off a player you get "**<spell> worn off <name>**". If your spell is interrupted or fizzles, or the target resists it ("a gnoll resisted your Root!"), no bar starts.

## Melee range coach

Three "Your target is too far away" (or "You cannot see your target") within 6 seconds and it says "**too far**" (or "**can't see**"), at most every 15 seconds. Settings > Timers > Melee > **Range coach**.

## Zones that stop buffs

EverQuest stops buffs counting down in the Nexus, the Plane of Knowledge, the Bazaar, the Guild Lobby, guild halls and the Barter Hall. Timers here hold still there too, and pick up when you leave. The list is in Settings > Buffs (parts of zone names, split by `;`).

## Recast timers

Your spells and disciplines with a reuse of 10 seconds or more (from the spell file) get a bar until they're ready again, then a "**ready**" alert, spoken for reuses of a minute or more. A fizzle, interrupt or resist drops the bar. Timers still running come back after a restart. Settings > Timers.

## Spawn timers

<img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/spawns.png" width="640" alt="Spawn timers window">

**Log > Spawn timers...** Every named mob killed by a player or pet is noted with the zone you were in. The shortest time between two kills of the same mob becomes its respawn (at least 2 minutes, so two up at once don't count), or type one in (`6:40`, `18` for minutes, `1:02:00`).

- Bars for mobs in your zone, "X soon" 30 s before and "X is up" when it's up.
- **killed now** starts one by hand, **forget** removes one.
- **Time every mob** (Settings > Timers) includes trash too.
- Kept in `spawns.txt`; your past kills in the log teach it from the start.
