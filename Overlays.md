# Overlays

All overlays are separate see-through windows that stay on top of EverQuest. Play the game windowed or borderless.

## Placing and locking

<img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/alerts.png" width="380" alt="An unlocked Alerts window: gold frame and sample text, ready to drag into place">

- **Unlocked**: each overlay shows a gold frame, a title and samples. Drag to move, drag the corner to resize.
- **Overlay > Lock in place**: frames go away, the mouse clicks through to the game, and each overlay draws only what it's showing. With nothing to show, it's fully invisible.
- **Overlay > Hide all overlays** (also in the tray menu): hides every overlay at once (meter, Alerts windows, floating combat text, Discord voice). Untick it and each comes back where it was, with its own switch as before. They stay on top of the game as before.

## DPS meter

<img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/overlay-live.png" width="300" alt="The DPS meter over the game">

**Overlay > DPS meter.** The current fight (or "last: ..." after it) in class colors with you outlined. Click the DPS/HEAL/TANK button on it (unlocked) to switch. Its DPS is over the whole fight (SDPS) unless you tick **Overlay > DPS over each player's own time** (also in Settings > Overlay). Under the title it can show:

- your **personal best** on this mob while you fight one you have a best on: `PB 312  now 290 (93%)`
- the **exp and AA rate** line: `AA 6.0/h  next ~4m  81 kills/h` (Settings > Overlay)

With **Overlay > Class tags > Icons**, each row shows its class's picture from your EverQuest folder, moving, each row on its own beat (see [[Main Window#class-tags-and-icons]]). **Overlay** also has **Meter** (damage, healing or tanking), **Rows** and **Background**.

Locked, the meter disappears 30 seconds after the last fight and comes back with the next (**Overlay > Hide the meter when there's no fight**).

It redraws 30 times a second during a fight (10 to 60 in Settings > Overlay) and 10 times a second otherwise, to stay light beside the game.

## Alerts window

<img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/alerts-live.png" width="420" alt="The Alerts window with text, timer bars and buffs">

**Triggers > Show alerts window.** Trigger text alerts and every timer bar:

- trigger timers
- your spells on others (purple)
- buffs on you (green) and your spells on others (purple), from the buff triggers
- spawn timers and recast timers
- your other characters' timers, tagged `[Name]`
- the **death recap** when you die

Text alerts show for a few seconds (Settings > Alerts), under the bars.

## Extra alert windows

<img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/alerts-raid-live.png" width="360" alt="A second alert window showing a raid countdown">

**Triggers > Alert windows...** adds named windows like "Raid calls". In the trigger editor, each trigger's **Window** picks where its text and bar show. Buff and other characters' bars stay in the main Alerts window. A removed window's alerts fall back to the main one.

## Floating combat text

<img src="https://raw.githubusercontent.com/wiki/Rizilla-OG/EQ-Linux-Parse/images/fct-live.png" width="249" alt="Floating combat text over the game while placing it: your crit up the middle in gold, damage taken on the left in red, a heal on the right in green, a dodge as a word">

*Unlocked, while you place it: the gold frame, the title and the sample numbers show where everything will go. Drag it where you want it, resize it from the corner, then choose **Overlay > Lock in place**. Locked, the frame and samples disappear: only real numbers show, over the game, and your clicks go straight through to EverQuest.*

**Overlay > Floating combat text.** Numbers rise and fade: your damage up the middle (crits bigger, in gold), damage you take on the left in red, heals on you on the right in green, misses and avoids as words. Hits EverQuest writes in the same second start a moment apart, alternating sides, so they don't stack.

## Discord voice

<img src="https://raw.githubusercontent.com/wiki/Rizilla-OG/EQ-Linux-Parse/images/voice.png" width="240" alt="Discord voice window, unlocked: two made-up names talking, each with a round picture and a green ring">

**Overlay > Discord voice.** While someone talks in your Discord voice channel, their avatar (with a green ring) and name pop up, and fade out a second after they stop. Locked and quiet, it shows nothing. **Settings > Overlay > Show everyone in the channel** lists the whole channel instead, dimmed, with whoever talks lit up. Muted and deafened people get a red mark.

It needs the Discord desktop app running. The first time, Discord asks you to **Authorize**; after that it signs in by itself. It signs in the way Discord's own StreamKit overlay does, so there's no Discord developer app to make. **Settings > Overlay > Sign out** forgets the sign-in. No Discord running: it tries again every 10 seconds.

## Discord Rich Presence

Your Discord profile shows "Playing EverQuest" (or whatever you name it), your name and class, and a line you pick:

- **Average DPS** (the default) or **Average heals**: yours over your last 30 fights (change the number under it), total over total time, so long fights count most. "12.3k avg DPS, last 30 fights".
- **Zone**: "In Vex Thal".
- **This fight's DPS**: live while you fight, the zone between fights.
- **Custom**: your own text. Codes: `{dps}` and `{hps}` your averages, `{zone}` where you are, `{fights}` how many fights the DPS covers. "{dps} avg DPS in {zone}".

**"Fighting <mob>" while fighting** puts the mob in front while you fight: "Fighting Emperor Ssraeshza, 12.3k avg DPS, last 30 fights". It needs the Discord desktop app.

Discord only shows a game it knows by an Application ID, so you make a free app of your own once:

1. Go to [discord.com/developers/applications](https://discord.com/developers/applications) and click **New Application**.
2. Its name is what shows after "Playing" (say, EverQuest). Give it an icon if you like: that's the picture.
3. Copy the **Application ID** from its General Information page.
4. Paste it in **Settings > Overlay > Discord Rich Presence** and tick **Show what I'm doing on my Discord profile**. **Shows** picks the line.

In Discord, **User Settings > Activity Privacy > Share your detected activities with others** must be on, or nobody sees it. The status line under the ID says how it's going. It's sent again every minute, and cleared when you turn it off or quit. No sign-in is needed.

## Wayland

The app runs its windows through X11 (XWayland on Wayland desktops), because Wayland lets a window neither stay on top nor place itself. It's automatic.
