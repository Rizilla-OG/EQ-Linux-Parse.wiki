# Main Window

## Fight list (left)

<img src="https://raw.githubusercontent.com/wiki/Rizilla-OG/EQ-Linux-Parse/images/fight-search.png" width="360" alt="The fight list with "acolyte" typed in the search box">

Every fight in the open log, newest first. Each mob is its own fight: a fight starts with the first hit and closes when the mob dies or after 15 seconds of quiet.

- **Click** a fight to see it.
- **Ctrl+click** adds or removes fights, **Shift+click** picks a range. Picked fights are filled bright blue, with "N fights picked" and a **clear** button above the list.
- **Search NPCs...** over the list shows only fights whose mob name holds what you type (any case). **x** clears it.
- **all** picks every listed fight, **kills** every kill. With a search typed, that's just the matches: search a boss, click **kills**, and every kill of it is one parse.
- Several picked fights show as one parse. DPS counts only the time spent fighting, so gaps between pulls don't drag it down.
- **Hide fights under 1k damage** keeps the list to real fights.
- The box above the list switches between the open log and past days in history.
- The zone picker under the search box (**Every zone**, or one zone) shows only that zone's fights. Pick a zone, then **all** or **kills**: the zone's whole night is one parse. It shows once the log has a "You have entered" line.

<img src="https://raw.githubusercontent.com/wiki/Rizilla-OG/EQ-Linux-Parse/images/zone-picker.png" width="640" alt="The zone picker set to The Ashen Vault, with its three fights picked and combined into one parse">

## Header

The fight's name, length, total and raid DPS, and the share buttons: **Copy for chat**, **format...**, **Copy table**, **Copy image** and **Post to Discord** (see [[Sharing]]).

## Tabs

| Tab | Shows |
|---|---|
| **Damage** | per player: total, DPS, share, melee, spell/DoT, damage shield, biggest hit. Click a name for their abilities, each with its kind (Melee, Direct Damage, DoT Tick, Proc, Bane, Damage Shield, Reverse DS); **By type** adds them up per kind. It also shows how much of the fight they spent swinging, and for you how many swings failed for range or sight. |
| **Healing** | per healer: healed, heals per second, overheal. Pick one to see heals by spell and whom they healed. |
| **Tanking** | damage taken, and swings avoided by miss, dodge, parry, riposte and block. Pick one to see who hit them. |
| **Charts** | damage, healing or damage taken per second across the fight (smoothing, top players or picked ones), and a hit-size chart with crits in gold. |
| **Timeline** | one row per player: a mark for every spell, song and discipline, a red cross for each death. Filter by spell. |
| **Hits & deaths** | who died, what killed them and the 20 seconds before; anyone's hit log, hit by hit. |
| **Casts** | who cast what and how often; spells, songs and abilities counted apart. |
| **NPCs** | each mob's damage taken, avoidance, resists, taunts and who hurt it most. |
| **Replay** | play the fight back second by second; see [[Fight Replay]]. |

### What each tab looks like

| | |
|---|---|
| **Damage**<br><img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/damage.png" width="520" alt="Damage tab"> | **Healing**<br><img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/healing.png" width="520" alt="Healing tab"> |
| **Tanking**<br><img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/tanking.png" width="520" alt="Tanking tab"> | **Charts**<br><img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/charts.png" width="520" alt="Charts tab"> |
| **Timeline**<br><img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/timeline.png" width="520" alt="Timeline tab"> | **Hits & deaths**<br><img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/deaths.png" width="520" alt="Hits and deaths tab"> |
| **Casts**<br><img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/casts.png" width="520" alt="Casts tab"> | **NPCs**<br><img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/npcs.png" width="520" alt="NPCs tab"> |
| **Several fights combined**<br><img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/combined.png" width="520" alt="Several fights combined"> | **Replay**<br><img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/replay.png" width="520" alt="Replay tab"> |

Class tags ("SHM", "WIZ") and class colors come from `/who` lines and from the spells people cast. You are outlined in gold. A wrong guess? **Right-click** the name on a meter and pick their class, or **Don't know (guess again)**.

The detail tabs (Charts onward) work for fights in the open log. Past days in history keep totals only.

## Status bar

The open log, its line count, fights, pets known and who you are.
