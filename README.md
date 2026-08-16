# Chog

A personal chat log. Single HTML file, runs entirely offline in your browser, no server, no account, no tracking.

Chog is for the running commentary you'd otherwise just think and lose — what you're watching, who you talked to, what you did and for how long. It's organized like a chat app (channels → rooms → messages) because that format is easy to write in without overthinking it, and easy to read back later.

## Get started

Download `chog.html` and open it in a browser (Chrome or Edge recommended — see [Auto-save](#auto-save) below for why). That's it. Everything is stored locally in your browser via IndexedDB.

## Features

**Channels, rooms, entries.** Organize logs the way a chat server organizes conversations — a `Personal` channel might have `movies`, `calls`, and `general` rooms; a `Work` channel keeps that separate. Timestamps are automatic.

**Threads.** Reply to any entry to start a thread. Threads have a live mode — once you're replying, hitting Enter keeps posting to that thread until you deliberately leave it (Esc, the close button, or starting a new top-level entry).

**Time tracking.** Threads double as time trackers: the span from a thread's first post to its last reply is tracked automatically. You can also set a duration manually (type `time: 2h 30m` in any entry, or use "Set duration" in the entry menu, which offers one-click fills for "time since the previous entry" or "time since this entry, to now"). Tracked time shows up as a chartable series and totals in Reader.

**Tags and mentions.** `#tags` are clickable and highlight every occurrence in the room. `@mentions` open a card with that contact's info plus every time you've mentioned them, with links to jump to each one.

**Search.** Full-text search across the current channel or everywhere, with a tag cloud and word-frequency stats.

**Reader.** A date-range view across selected rooms with a keyword filter and a time-tracked summary — good for "how much movie time did I log last month" type questions.

**Quote and move.** Quote any entry into a new one; it keeps a link back to the original. Move an entry to a different channel or room if you logged it in the wrong place — replies, pins, and tracked time move with it.

**Charts.** Any entry containing `name: number` (like `weight: 182.4`) becomes a plotted series over time, with CSV export.

**Light and dark themes**, 8 accent colors.

## Data

Everything lives in your browser's IndexedDB — nothing leaves your device unless you export it.

- **Export** produces a `.zip` (`all-logs.jsonl` + `metadata.json`) you can back up or move to another device.
- **Import** offers a choice: **Replace** everything, or **Merge** — new entries from the file are added, and if the same entry was edited on both sides, the more recently edited version wins. This is the intended way to sync between devices: export from one, import-merge on the other.
- **Auto-save** (Chrome/Edge only, via the File System Access API) can keep a chosen file on disk continuously up to date in the background, on an interval you set. A manual "Save now" is always available.

## Constraints, on purpose

Single HTML file. No build step, no external dependencies, no backend. It's meant to be something you can drop on any machine and have it just work, indefinitely.

## License

MIT — see [LICENSE](LICENSE).
