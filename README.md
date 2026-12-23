# Cobblet

Cobblet is a simple planner for a single day. You lay out your day on a vertical timeline using **blocks** for things that take time, like a gym session, and **markers** for single moments, like a dentist appointment. It is one HTML file that works offline, needs no account, and keeps your plans in your own browser.

## Getting started

1. Download the Cobblet HTML file and open it in your browser. There is nothing to install.
2. Click a time to add a marker, or drag up or down to add a block. On a touch screen, hold first, then drag.
3. Your timeline saves automatically as you go.

## Planning your day

### Blocks and markers

- **Add:** click or drag on the timeline, or use the **+** button.
- **Move:** drag a block or marker. Everything lands on 15-minute steps.
- **Resize:** drag the bottom edge of a block. The shortest block is 30 minutes.
- **Edit:** click an item to change its name or time. Blocks also have a duration and a choice of five colours.
- **Pin:** use the pin button to stop an item being dragged by accident.

A timeline holds up to 50 items, counting blocks and markers together.

### Overlapping items

Overlapping blocks sit side by side, longest on the left. If they need more room, the timeline scrolls sideways. Markers at the same time also sit side by side.

### Visible hours

Choose the hours your timeline covers. The default is 6:00AM to 11:00PM. If an item falls outside those hours, a notice lists it so you can bring it into view. Nothing is deleted when you change the hours.

### Undo and Clear

**Undo** steps back through changes to your blocks and markers, and can also reverse loading a saved day. **Clear** empties the timeline and can be undone. Undo history ends when you close or reload the page.

## Saving days

Cobblet has 20 save slots for keeping different days. You can name, load, overwrite, export and delete them. Lock a slot to prevent it being overwritten or deleted.

A dot on the save button means the timeline has changes you haven't saved to a slot. Cobblet warns you before loading another day over them.

## Exporting and importing

Save a day to a slot, then use the slot's export icon.

| Format | What you get |
| --- | --- |
| Calendar (`.ics`) | Events for Google Calendar, Apple Calendar and others, for the date and time zone you choose |
| Image (`.png`) | A picture of the day in your current theme |
| Text | A plain list to copy and paste |
| Backup (`.json`) | A complete copy of the day that Cobblet can import |

Calendar, image and text exports include only the slot's visible hours. Calendar exports are copies, so later changes in Cobblet won't update your calendar.

**Back up all** in Settings saves every used slot and the current timeline to one file. **Import** reads Cobblet backups, lets you choose which days to bring in, and only fills empty slots.

## Themes

Choose from Classic, Lemon, Ocean, Lavender and Seasons. Seasons changes with the month.

Each theme has its own moving scenery. You can turn it off with **Theme effects** in Settings, and it holds still if your device is set to reduce motion.

## Keyboard shortcuts

| Keys | Action |
| --- | --- |
| `Tab` | Move between times, items and buttons |
| `Enter` on a time | Add a marker |
| `Shift` + `Enter` on a time | Add a block |
| `Enter` or `Space` on an item | Edit it |
| `Alt` + `↑` / `↓` | Move the selected item by 15 minutes |
| `Alt` + `Shift` + `↑` / `↓` | Shorten or lengthen the selected block by 15 minutes |
| `Ctrl` + `Z` or `⌘` + `Z` | Undo |
| `Esc` | Cancel a drag or close a pop-up |

## Privacy and your data

Everything stays in your browser on your device unless you export it. Cobblet has no accounts, ads or tracking, and the page is set up to block connections to the internet.

- Anyone who uses the same browser profile can see your plans.
- Clearing your browser data deletes them, so use **Back up all** to keep a copy.
- **Delete all my data** in Settings removes everything Cobblet has stored in that browser.

See [`privacy.html`](privacy.html) for the full privacy policy.

## Credits

Made by ethan. Some icons are from, or based on, [Feather Icons](https://feathericons.com) by Cole Bemis, used under the MIT License. The full licence text is inside the Cobblet HTML file.
