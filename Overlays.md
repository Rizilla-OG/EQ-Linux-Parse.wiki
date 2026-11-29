# Overlays

All overlays are separate see-through windows that stay on top of EverQuest. Play the game windowed or borderless.

## Placing and locking

<img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/alerts.png" width="380" alt="An unlocked Alerts window: gold frame and sample text, ready to drag into place">

- **Unlocked**: each overlay shows a gold frame, a title and samples. Drag to move, drag the corner to resize.
- **Overlay > Lock in place**: frames go away, the mouse clicks through to the game, and each overlay draws only what it's showing. With nothing to show, it's fully invisible.

## DPS meter

<img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/overlay-live.png" width="300" alt="The DPS meter over the game">

**Overlay > Show overlay.** The current fight (or "last: ..." after it) in class colors with you outlined. Click the DPS/HEAL/TANK button on it (unlocked) to switch. Under the title it can show:

- your **personal best** on this mob while you fight one you have a best on: `PB 312  now 290 (93%)`
- the **exp and AA rate** line: `AA 6.0/h  next ~4m  81 kills/h` (Settings > Overlay)

Locked, the meter disappears 30 seconds after the last fight and comes back with the next (**Overlay > Hide the meter when there's no fight**).

It redraws 30 times a second during a fight (10 to 60 in Settings > Overlay) and 10 times a second otherwise, to stay light beside the game.

## Alerts window

<img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/alerts-live.png" width="420" alt="The Alerts window with text, timer bars and buffs">

**Triggers > Show alerts window.** Trigger text alerts and every timer bar:

- trigger timers
- mob spells (named mobs casting)
- your spells on others (purple)
- buffs on you (optional bars, green)
- spawn timers and recast timers
- your other characters' timers, tagged `[Name]`
- the **death recap** when you die

Text alerts show for a few seconds (Settings > Alerts), under the bars.

## Extra alert windows

<img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/alerts-raid-live.png" width="360" alt="A second alert window showing a raid countdown">

**Triggers > Alert windows...** adds named windows like "Raid calls". In the trigger editor, each trigger's **Window** picks where its text and bar show. Mob spell, buff and other characters' bars stay in the main Alerts window. A removed window's alerts fall back to the main one.

## Floating combat text

<img src="https://raw.githubusercontent.com/wiki/Rizilla-OG/EQ-Linux-Parse/images/fct-live.png" width="249" alt="Floating combat text over the game while placing it: your crit up the middle in gold, damage taken on the left in red, a heal on the right in green, a dodge as a word">

*Unlocked, while you place it: the gold frame, the title and the sample numbers show where everything will go. Drag it where you want it, resize it from the corner, then choose **Overlay > Lock in place**. Locked, the frame and samples disappear: only real numbers show, over the game, and your clicks go straight through to EverQuest.*

**Overlay > Floating combat text.** Numbers rise and fade: your damage up the middle (crits bigger, in gold), damage you take on the left in red, heals on you on the right in green, misses and avoids as words. Hits EverQuest writes in the same second start a moment apart, alternating sides, so they don't stack.

## Wayland

The app runs its windows through X11 (XWayland on Wayland desktops), because Wayland lets a window neither stay on top nor place itself. It's automatic.
