# Main Window

## Fight list (left)

<img src="https://raw.githubusercontent.com/wiki/Rizilla-OG/EQ-Linux-Parse/images/fight-search.png" width="360" alt="The fight list with "acolyte" typed in the search box">

Every fight in the open log, newest first. Each mob is its own fight: a fight starts with the first hit on the mob and closes when the mob dies or after 15 seconds of quiet (see [How fights are counted](#how-fights-are-counted)).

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
| **Damage** | per player: total, **DPS** (over their own time: first to last hit, hover it to see how long), **SDPS** (over the whole fight), share, and **HT**, **MB** or **LB** after a name for each Harm Touch, Mana Burn or Life Burn they landed (as EQLogParser marks them; hover for counts), melee, spell/DoT, damage shield, biggest hit. Click a name for their abilities, each with its kind (Melee, Direct Damage, DoT Tick, Proc, Bane, Damage Shield, Reverse DS, Other Damage); **By type** adds them up per kind. It also shows how much of the fight they spent swinging, and for you how many swings failed for range or sight. |
| **Healing** | per healer: healed, heals per second, overheal, top heal. Pick one to see heals by spell and whom they healed. |
| **Tanking** | damage taken (melee and spell), hits, **Avoid %** (swings avoided by miss, dodge, parry, riposte and block), healing received and deaths. Pick one to see who hit them. |
| **Charts** | damage, healing or damage taken per second across the fight (smoothing, top players or picked ones), and a hit-size chart with crits in gold. The picked player's disciplines show as green bands while they were up. |
| **Timeline** | one row per player: a mark for every spell, song and discipline, a red cross for each death. Filter by spell. |
| **Hits & deaths** | who died, what killed them and the 20 seconds before; **Feign failed** counts for monks ("Bob has fallen to the ground."; a mob's mass feign doesn't count; /who keeps classes current, personas included); **Mez broken** counts who woke a mezzed mob ("A goblin has been awakened by Bob."; a person's damage detail shows "broke mez N" too); anyone's hit log, hit by hit. |
| **Casts** | who cast what and how often; spells, songs and abilities counted apart. Tick **Disciplines** for everyone's discs in the fight: times, when, how long they were up, and DPS while up against the rest. |
| **Player breakdown** | click a name: their abilities, plus hits by tag (Riposte, Flurry, Rampage, Double Bow Shot...; hover for damage share) and each discipline they used, when, and their DPS while it was up against the rest of the fight. |
| **NPCs** | each mob's damage taken, avoidance, resists, taunts and who hurt it most. Click a mob for **Your spells by resist type**: how many of your (and your pets') spells of each type (fire, cold, magic...) landed on it and how many it resisted, so you can see what works on it. |
| **Replay** | play the fight back second by second; see [[Fight Replay]]. |

### What each tab looks like

| | |
|---|---|
| **Damage**<br><img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/damage.png" width="520" alt="Damage tab"> | **Healing**<br><img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/healing.png" width="520" alt="Healing tab"> |
| **Tanking**<br><img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/tanking.png" width="520" alt="Tanking tab"> | **Charts**<br><img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/charts.png" width="520" alt="Charts tab"> |
| **Timeline**<br><img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/timeline.png" width="520" alt="Timeline tab"> | **Hits & deaths**<br><img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/deaths.png" width="520" alt="Hits and deaths tab"> |
| **Casts**<br><img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/casts.png" width="520" alt="Casts tab"> | **NPCs**<br><img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/npcs.png" width="520" alt="NPCs tab"> |
| **Several fights combined**<br><img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/combined.png" width="520" alt="Several fights combined"> | **Replay**<br><img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/replay.png" width="520" alt="Replay tab"> |

In the meter table, the number columns are only as wide as their numbers, and the last column takes the spare room.

## Class tags and icons

Classes come from `/who` lines and from the spells people cast. You are outlined in gold. A wrong guess? **Right-click** the name on a meter and pick their class, or **Don't know (guess again)**.

**Class colors** paint each bar in its class's color. **Class tags** has three choices, in Settings > General > Meters or the **Overlay > Class tags** menu:

- **Off**: names only
- **Text**: a tag before each name ("SHM", "WIZ")
- **Icons**: EverQuest's own class picture beside the tag and the name. It stays still in the main window's table and moves in the overlay DPS meter.

The pictures are read while it runs from your own EverQuest folder (`uifiles/default`, next to `Logs`). None of EverQuest's art comes with EQ-Linux-Parse. With no EverQuest folder, or for a class with no picture, you get the text tag alone.

## How fights are counted

These rules were checked line by line against [EQLogParser](https://github.com/kauffman12/EQLogParser) (by kauffman12), and mostly count the way it does.

- **DPS and SDPS** are named as in EQLogParser. SDPS divides by the whole fight, so someone who came in late or died early looks low. DPS divides by each player's own time, from their first hit to their last; across combined fights, fights 6 s or less apart count as one stretch. **Copy table** has both.
- **Fight time** starts at the first hit on the mob, not when it first swung at the puller, so a slow pull doesn't drag DPS down. Hits in the same second as the kill still count in that fight.
- **Deaths** go to the fight with the mob that killed them.
- **Pets**: a pet's damage counts for its owner, but the hits it takes and its deaths stay on its own row (``Bob`s warder``), so they don't pile onto the owner's tanking. Only real pet names count as pets: ending in `` `s pet ``, `` `s warder ``, `` `s ward ``, `` `s familiar `` or `` `s mount ``. A summoned pet whose owner isn't known yet shows as "Vobn (pet)"; once the pet says "My leader is..." (`/pet who leader`), it folds into its owner.
- **DoTs** still ticking after their caster died ("... by a gnoll shaman's corpse") count as damage taken.
- **Damage with no caster named** ("Bob has taken 400 damage by Gnoll Rot.") is **Other Damage**, or a DoT when it's a spell players cast.
- **Crits**: Finishing Blow and Deadly Strike count as crits.
- **Avoid %** counts only swings that missed, or were dodged, parried, riposted or blocked. A rune soaking the hit, or INVULNERABLE, isn't avoiding: the hit landed.
- **Healing**: a mob healing itself or another mob isn't counted, and neither is a heal that doesn't say who cast it.
- **Players** from other servers ("Agnarr.Bob") are just Bob.

The detail tabs (Charts onward) work for fights in the open log. Past days in history keep totals only.

## Status bar

The open log, its line count, fights, pets known and who you are.
