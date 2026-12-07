# Fight Replay

The **Replay** tab in the main window plays a fight back a second at a time: how the meter built up, who cast what, and what everyone was doing. Pick a fight in the list and open the tab.

![Replay](https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/replay.png)

## Controls

- **< 1s** and **1s >** step one second back or forward. **Play** plays from where you are (from the start if you're at the end).
- **1x 2x 5x 10x** set the speed.
- The **bar** under the buttons scrubs through the fight. The marks below it are the boss's casts (purple), deaths (red) and your disciplines (green): hover one to see what it was, click it to jump there.
- The **clock** shows where you are and how long the fight was.

A finished fight opens at its end, so you see the final numbers first. The fight going on right now can be replayed too, up to the last line read.

## What it shows

The dropdown next to the speeds picks the view:

| View | Shows |
|---|---|
| **Damage**, **Healing**, **Taken** | the meter as it stood at that second, each player's rate over the last 10 seconds, and how their place changed (+1, -2) |
| **Damage by ability**, **Healing by spell** | the same, one row per player's spell or ability, with its kind: "Punch (Melee)", "Glacial Lance (DD)", "Wither of Ages (DoT)", "Thorns (DS)", procs and bane too. A pet's attacks show as "Bite (Melee) (pet)" under its owner |
| **What each did** | each player's last 20 seconds as a strip (melee on top, spells in the middle, heals at the bottom, a dim band where only a DoT ticked), and what they did that second in words: "slash x2 1680, 1 miss", "casts Glacial Lance", "heals Brakka 511 (Radiant Mending)". Nothing? It says how long they've been idle |
| **Casts** | who cast what and when: a lane across the whole fight with a tick per cast (hover for the spell), and their latest spells with how long ago, newest caster on top |

| What each did | Casts |
|---|---|
| <img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/replay-doing.png" width="520" alt="What each did"> | <img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/replay-casts.png" width="520" alt="Casts"> |

On the right, always: the last 5 seconds of hits, heals, casts and deaths, and who was engaged (hit or healed in the last 6 seconds).

A pet's damage counts for its owner, as on the meters, and at the fight's end the totals match the Damage tab exactly.

**Casts** needs EverQuest's "begins casting" lines, which show when other players' spells aren't filtered out in game. For anyone whose casts don't show, it lists the spells of theirs that landed instead.

## Export replay

**Export replay...** saves the fight as **one web page** (`.html`). Anyone can open it in a browser: no install, no account, works offline, and nothing is uploaded anywhere. It has the same controls and every view above. A 3 minute boss fight is about 200 KB, a 15 minute raid boss about 1.5 MB, so it's easy to drop in Discord.

The page holds everyone's names and numbers from that fight, so share it where you'd share a parse.

![An exported replay](https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/replay-export.png)

## Limits

- The log stamps whole seconds, so events inside one second are in log order, with no finer timing.
- There's no mob health in the log, so there's no health bar.
- Fights from past days in history keep totals only, so they can't be replayed. Replay works on fights in the open log.
