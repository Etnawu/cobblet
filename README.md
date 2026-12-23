# Cobblet

Cobblet is a simple planner for a single day. You lay out your day on a vertical timeline using **blocks** for things that take time, like a gym session, and **markers** for single moments, like a dentist appointment.

The whole app is one HTML file. It needs no account, and your plans stay in your own browser.

## Getting started

1. Open the web version, or download `index.html` and open it in your browser. There is nothing to install, and the downloaded copy works offline.
2. Click a time to add a marker, or drag up or down to add a block. On a touch screen, tap to add a marker, or hold and then drag to add a block.
3. Your timeline saves in your browser automatically. Cobblet tells you if it can't save.

The web version and a downloaded copy keep separate data. To move your days between them, use **Back up all** and **Import backup** in Settings.

## Planning your day

### Blocks and markers

- **Add:** click or drag on the timeline, or use the **+** button.
- **Move:** drag a block or marker up or down. Times go in 15-minute steps.
- **Resize:** drag the bottom edge of a block. The shortest block is 30 minutes.
- **Edit:** click an item to rename it, change its time or delete it. For blocks, you can also set the duration and pick one of the theme's five colours.
- **Pin:** use the pin button to stop an item being moved or resized by accident. You can still edit or delete it.

You can add up to 50 items to a timeline, counting blocks and markers together.

### Overlapping items

Overlapping blocks sit side by side, with longer blocks to the left of shorter ones. Markers at the same time also sit side by side. If they need more room, the timeline scrolls sideways.

### Visible hours

Choose the hours your timeline shows. The default is 6:00AM to 11:00PM. If an item is partly or fully outside those hours, a notice lists it so you can bring it into view. Changing the hours never deletes anything.

### Undo and Clear

- **Undo** steps back through changes to your blocks and markers, up to 100 steps. It can also reverse loading a saved day. It doesn't undo changes to the theme, the visible hours or your save slots.
- **Clear** removes every block and marker from the timeline. You can undo it.

Undo history is lost when you close or reload the page, or when Cobblet picks up a change to the timeline from another tab.

## Saving days

The timeline saves itself, but it holds only one day. To keep more than one, save each day to one of the 20 save slots, using the save button above the timeline.

You can name, load, overwrite, export and delete slots. A locked slot can't be overwritten or deleted until you unlock it, except by **Delete all my data** in Settings. Slots don't store the theme.

After you have saved or loaded a slot, a dot on the save button means the timeline has changed since then. Cobblet asks before loading another day over those changes.

> **Note:** if you have never saved or loaded a slot, the dot and the warning only cover changes made since you opened the page. Save your day to a slot before loading another one.

## Exporting and importing

Save a day to a slot, then use the slot's export icon.

| Format | What you get |
| --- | --- |
| Calendar (`.ics`) | Events to import into Google Calendar, Apple Calendar and others, for the date and time zone you choose |
| Image (`.png`) | A picture of the day in your current theme, with free gaps of an hour or more shortened |
| Text | A plain list to copy and paste |
| Backup (`.json`) | A complete copy of the day that Cobblet can import |

Calendar, image and text exports cover only the slot's visible hours, and blocks that cross the edge are cut there. Calendar exports are copies, so later changes in Cobblet won't update your calendar.

**Back up all** in Settings saves every used slot and the current timeline to one file. It doesn't include your theme or settings.

**Import** reads Cobblet backup files only. You choose which days to bring in, and they go into empty slots, so nothing you already have is replaced. Locked or named slots don't count as empty.

## Themes

Choose from Classic, Lemon, Ocean, Lavender and Seasons. Seasons changes its colours and scenery each month.

Each theme has its own moving scenery, and clicking the theme's name above the timeline sets off a burst of it. You can turn this off with **Theme effects** in Settings. The scenery holds still if your device is set to reduce motion.

## Keyboard shortcuts

On a Mac, use `Option` for `Alt`.

| Keys | Action |
| --- | --- |
| `Tab` | Move between times, items and buttons |
| `Enter` or `Space` on a time | Add a marker |
| `Shift` + `Enter` on a time | Add a block |
| `Enter` or `Space` on an item | Edit it |
| `Alt` + `↑` / `↓` on an item | Move it 15 minutes earlier or later |
| `Alt` + `Shift` + `↑` / `↓` on a block | Make it 15 minutes shorter or longer |
| `Ctrl` + `Z` or `⌘` + `Z` | Undo |
| `Esc` | Cancel a drag or close a pop-up |

Pinned items can't be moved or resized with the keyboard.

## Privacy and your data

Your plans stay in your browser on your device unless you export them. Cobblet has no accounts, ads or tracking, and the page is set up to block connections to the internet.

- Anyone who uses the same browser profile can see your plans.
- Clearing your browser data deletes them, so use **Back up all** to keep a copy.
- **Delete all my data** in Settings permanently removes everything Cobblet has stored in that browser, including locked slots. Files you have exported are not affected.

The web version is hosted on GitHub Pages, and GitHub may log visitors' IP addresses. See [`privacy.html`](privacy.html) for the full privacy policy.

## Credits

Made by ethan. Some icons are from, or based on, [Feather Icons](https://feathericons.com) by Cole Bemis, used under the MIT License. The full licence text is inside `index.html`.
