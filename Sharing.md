# Sharing

The buttons in the main window's header share the fight (or fights) you're looking at.

## Copy for chat

One line sized for EverQuest's chat. Paste with `/rs` then Ctrl+V. Hover the button to preview it.

**format...** changes it:

- **fight part**: `{fight} {name} {killed} {time} {total} {what} {rate} {per} {players}`
- **each player**: `{n} {name} {class} {total} {dps} {pct}`
- **between**: what goes between parts
- **players at most** and **characters at most**

The default is `{fight} {time} | {total} {what} @{rate} {per}` then `{n}. {name} {total}@{dps} {pct}%`. **back to the default** resets it. The same settings are in Settings > Sharing.

## Copy table

Every player and column, tab separated, for a spreadsheet.

## Copy image

<img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/damage.png" width="520" alt="What Copy image copies: the meter table">

The meter table as a PNG on the clipboard, to paste in Discord.

## Export a replay

The **Replay** tab's **Export replay...** saves the fight as one web page anyone can open in a browser, with no install. See [[Fight Replay]].

## Webhooks

Triggers can post their text to a Discord webhook, and the raid night report has a **Post** button. Webhooks must be `https://`. Trigger posts are limited to 5 in 10 seconds; the raid report's parts go out one after another, in order, none dropped. `--replay` never posts. A trigger pack's webhook URL is never imported.
