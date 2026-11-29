# Main Window

## Fight list (left)

Every fight in the open log, newest first. Each mob is its own fight: a fight starts with the first hit and closes when the mob dies or after 15 seconds of quiet.

- **Click** a fight to see it.
- **Ctrl+click** adds or removes fights, **Shift+click** picks a range. Picked fights are filled bright blue, with "N fights picked" and a **clear** button above the list.
- **Search NPCs...** over the list shows only fights whose mob name holds what you type (any case). **x** clears it.
- **all** picks every listed fight, **kills** every kill. With a search typed, that's just the matches: search a boss, click **kills**, and every kill of it is one parse.
- Several picked fights show as one parse. DPS counts only the time spent fighting, so gaps between pulls don't drag it down.
- **Hide fights under 1k damage** keeps the list to real fights.
- The box above the list switches between the open log and past days in history.

## Header

The fight's name, length, total and raid DPS, and the share buttons: **Copy for chat**, **format...**, **Copy table** and **Copy image** (see [[Sharing]]).

## Tabs

| Tab | Shows |
|---|---|
| **Damage** | per player: total, DPS, share, melee, spell/DoT, damage shield, biggest hit. Click a name for their abilities. |
| **Healing** | per healer: healed, heals per second, overheal. Pick one to see heals by spell and whom they healed. |
| **Tanking** | damage taken, and swings avoided by miss, dodge, parry, riposte and block. Pick one to see who hit them. |
| **Charts** | damage, healing or damage taken per second across the fight (smoothing, top players or picked ones), and a hit-size chart with crits in gold. |
| **Timeline** | one row per player: a mark for every spell, song and discipline, a red cross for each death. Filter by spell. |
| **Hits & deaths** | who died, what killed them and the 20 seconds before; anyone's hit log, hit by hit. |
| **Casts** | who cast what and how often; spells, songs and abilities counted apart. |
| **NPCs** | each mob's damage taken, avoidance, resists, taunts and who hurt it most. |
| **Replay** | play the fight back second by second; see [[Fight Replay]]. |

Class tags ("SHM", "WIZ") and class colors come from `/who` lines and from the spells people cast. You are outlined in gold. A wrong guess? **Right-click** the name on a meter and pick their class, or **Don't know (guess again)**.

The detail tabs (Charts onward) work for fights in the open log. Past days in history keep totals only.

## Status bar

The open log, its line count, fights, pets known and who you are.
