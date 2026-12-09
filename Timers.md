# Timers

Every timer shows as a bar in the Alerts window. Most need no setup: they come from the log and from EverQuest's own spell file (`spells_us.txt` in the game folder).

## Mob spells

Mob spells are timed by your triggers (see [[Triggers]]): import a raid pack, or right-click a cast line in the [[Log Window]] to make a trigger from it. Since v0.2.1 nothing is learned or timed on its own.

## Buff timers are triggers

Since v0.2.4 buff timers are ordinary triggers, the way EQLogParser and GINA do them. Make them in **Triggers > Buffs** (the trigger editor's second tab); they go into the **Buffs** folders of the trigger list, where you can change, share and export them, then **Save**. Lengths come from the game's spell file.

The tab lists the buffs seen on you, your spells seen on others and the "worn off" lines from your log, each with **Make trigger** (or **Make all N shown**), and a search of the whole spell file for anything else. The two sliders set the warning for triggers made from then on: how long before a buff on you fades, and before your spell on others fades. A buff with no set length in the spell file shows "can't time".

- **On you** (green bars): the landing line ("Your feet glow with mystic power.") starts a bar as long as the spell; the wear-off line or your death ends it; "**<buff> fading**" comes before it ends. Landing again restarts it. Disciplines are buffs too.
- **Your spells on others** (purple bars, one per target): "Druey is surrounded by a brief lupine aura." after your own cast of the spell starts "Spirit of Wolf Druey", with "**fading on <target>**". Your wear-off line, the target's death or your kill ends it.
- **Worn off**: "**<spell> worn off <name>**" when your spell drops off someone.

Helper triggers in **Buffs / Your casts**, added when needed:
- **Your last cast** remembers the spell you began casting, for 15 s, so on-others bars start only from your own casts. **Your cast failed** forgets it when it's interrupted, fizzles or is resisted.
- **Casts seen** remembers for 15 s each spell anyone begins casting. Some buffs land with the same line as other spells of other lengths (bard songs: "You feel replenished."); their triggers start only when someone was seen casting that spell. Spells that land with the same line and last as long share one trigger.
- These three switch on and off by themselves: on while any trigger that needs them is on, so ticking an on-others timer in the list is enough.

When you first start v0.2.4, your earlier picks (buffs that spoke or showed a bar, your spells on others, worn-off alerts) are turned into triggers once. Buffs already up when you start get their bars back from the log's last 4 hours. Timers don't hold still in the Nexus or PoK (EQLogParser's don't either). Each discipline you start still gets a green mark on the [[Fight Replay]] scrub bar.

## Melee range coach

Three "Your target is too far away" (or "You cannot see your target") within 6 seconds and it says "**too far**" (or "**can't see**"), at most every 15 seconds. Settings > Timers > Melee > **Range coach**.

## Recast timers

Your spells and disciplines with a reuse of 10 seconds or more (from the spell file) get a bar until they're ready again, then a "**ready**" alert, spoken for reuses of a minute or more. A fizzle, interrupt or resist drops the bar. Timers still running come back after a restart. Settings > Timers.

## Spawn timers

<img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/spawns.png" width="640" alt="Spawn timers window">

**Log > Spawn timers...** Every named mob killed by a player or pet is noted with the zone you were in. The shortest time between two kills of the same mob becomes its respawn (at least 2 minutes, so two up at once don't count), or type one in (`6:40`, `18` for minutes, `1:02:00`).
- Bars for mobs in your zone, "X soon" 30 s before and "X is up" when it's up. **Show when one is up** turns that text off, **Say when one is up** speaks it.
- Bars for mobs in your zone, "X soon" 30 s before and "X is up" when it's up.
- **killed now** starts one by hand, **forget** removes one.
- **Time every mob** (Settings > Timers) includes trash too.
- Kept in `spawns.txt`; your past kills in the log teach it from the start.
