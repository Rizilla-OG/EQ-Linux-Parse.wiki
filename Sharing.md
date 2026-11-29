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

The meter table as a PNG on the clipboard, to paste in Discord.

## Webhooks

Triggers can post their text to a Discord webhook, and the raid night report has a **Post** button. Webhooks must be `https://`. At most 5 posts go out in 10 seconds, and `--replay` never posts. A trigger pack's webhook URL is never imported.
