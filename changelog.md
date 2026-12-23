Cobblet – Changelog

All notable changes to Cobblet are documented here. Cobblet was called Slab until V3.9.
[Unreleased]
Planned

    Show a clearer message when importing while all 20 save slots are full.

    Improve screen reader support for blocks and their pin buttons.

    Test on iPhone, Android, Safari and Firefox, and with Google Calendar and Apple Calendar.

On hold

    Browser extension and app store release. The last extension build is V3.10.

    Trademark check for the name Cobblet, and hosting the privacy policy.

[V4.12] – 2026-12-22
Code

    Removed a redundant style rule for the Delete button in Save files.

    Simplified the height limit on the Outside visible hours pop-up. Older browsers still get a fallback.

Known Issues

    Calendar export says daylight saving time applies in Vancouver in November and December 2026, although BC is now on permanent UTC−7. Exported times are correct if the daylight saving time switch is left on.

[V4.3 to V4.11] – Themes and Effects
Features

    Added a Seasons theme that changes with the month (called Monthly until V4.7).

    Seasons shows Independence Day and Thanksgiving when the device's time zone is in the US.

    Added moving scenery for each theme, with a Theme effects switch in Settings. It holds still when the device asks for less motion.

    Click the theme's name for a burst of its scenery.

Changes

    The themes are now Classic, Lemon, Ocean, Lavender and Seasons. Anyone using a removed theme is moved to the closest one left.

    Image exports include a little of the theme's scenery.

[V4.2] – 2026-12-22
Improvements

    Overlapping blocks are now sorted from longest on the left to shortest on the right. Equal lengths go by start time.

    Image exports use the same order.

[V4.1] – 2026-12-22
Changes

    Themes are no longer stored in save slots or backups. The theme changes only when you change it.

    Image exports use the current theme.

    Backups made in V4.0 still import; the theme inside them is ignored.

[V4] – 2026-12-22
Features

    Export any save slot from its export icon: Calendar, Image, Backup or Text.

        Calendar (.ics)

            Blocks become timed events and markers become zero-length events.

            Asks for a date and time zone, filled in from your device. Falls back to Eastern.

            Time zone menu and a daylight saving time switch.

            Exporting the same day again can update existing events in calendars that support it.

        Image (.png)

            Drawn with Canvas, with a preview before saving.

            Collapses free gaps of an hour or more.

            Gives markers their own column.

            Includes the plan name, hours, overlaps and a note about items left out.

        Text: a plain list to copy and paste.

        Backup (.json)

            Back up one slot, or use Back up all in Settings for every slot plus the current timeline.

            Keeps hours, blocks, markers, pins, slot names and lock states.

    Import

        Available in Save files and Settings.

        Lists the days in the file so you can choose which to import.

        Only fills empty slots and never overwrites.

    Download damaged copies from Settings, if Cobblet has kept any.

Behaviour

    Calendar, Image and Text cover only the slot's visible hours. Blocks crossing the edge are cut there.

    Backup always includes everything.

Safeguards

    Imported files are checked and cleaned before use. Broken, oversized or newer-format files are refused with a reason.

[V3.12] – 2026-12-22
Bug Fixes

    Show the ⋯ button for items outside visible hours only when some don't fit in the preview.

    Notices open immediately, wait in a queue, and keep keyboard focus.

    Release the pointer properly when drawing a block is cancelled.

    Fix Enter doing nothing on a time slot after drawing a block.

    Keep marker names readable when four or more share a time.

    Refresh open windows when another tab changes the timeline.

Improvements

    Lock buttons are labelled Lock or Unlock to match their state.

    Edge shading stays visible over blocks and markers.

    Non-empty only starts unticked when there are no saves.

[V3.11] – 2026-12-22
UI / Cosmetic Improvements

    Reduced about 20 text sizes to five, each with a set use.

    Added a small logo in the theme's colours.

    Shorter header on phones.

    Softer block, button and overlap styling.

    Added an ✕ to close pop-ups, and a short opening animation.

    Tidied the block editor and Save files layout.

    Replaced the empty timeline paragraph with three short tips.

[V3.10] – 2026-12-22
Code

    Regrouped the script into numbered sections and the styles by page area.

    Rewrote the documentation and comments.

    Blocked the page from contacting the internet.

Bug Fixes

    Report and back up damaged save slots.

    Fix items sharing an ID being deleted together.

    Ignore a second finger during a drag.

    Warn before closing the page if work couldn't be saved.

    Keep the Tab key inside open pop-ups.

    Don't add an undo step when nothing changed.

[V3.9] – 2026-12-22
Changes

    Renamed Slab to Cobblet. Existing schedules still load.

[V3.8] – 2026-12-22
Features

    Added a privacy note and Delete all my data to Settings.

    Prepared a browser extension and a draft privacy policy.

[V3.7] – 2026-12-22
Improvements

    Changes sync between open tabs instead of overwriting each other.

    Discard and load can be undone.

    Esc cancels a drag.

    The end of the day reads 12:00AM (next day).

Bug Fixes

    Keep a backup and show a message if the timeline can't be read.

    Warn when browser storage is full.

    Fit forms on phones held sideways.

    Stop Ctrl+Z working behind open pop-ups.

    Fix blocks outside visible hours jumping when moved or resized.

    Line up grid lines exactly with their times.

[V3.6] – 2026-12-22
Timeline Improvements

    Blocks keep a minimum readable width.

    The timeline scrolls sideways when overlapping blocks need more room. Time labels stay fixed.

    A badge shows the number of overlapping columns when four or more sit side by side.

    All markers sharing a time are shown; none are hidden behind a button.

    Marker lines stay behind marker bubbles.

Item Limits

    Maximum of 50 items per timeline, counting blocks and markers together. Configurable in the code.

    A message explains when the limit is reached.

    Timelines already over the limit load, save and edit normally.

    Items are never hidden or deleted because of crowding.

Changes

    Removed Save and continue from the unsaved changes warning.

[V3.5] – 2026-12-22
Features

    Added three themes: Sunset, Lavender and Matcha.

    Added Reset "Do not show again" pop-ups to Settings.

    Added an option to hide 10 save slots.

    Added an export icon to each save slot (made functional in V4).

Changes

    Every theme now has five block colours.

    Renamed Update to Overwrite.

    Non-empty only is selected by default.

    Block and marker names: required, maximum 60 characters.

    Save slot names: optional, maximum 30 characters.

    Custom durations round to the nearest 15 minutes.

Bug Fixes

    Show Custom instead of a duration when editing a block with a custom length.

    Removed Save and continue when loading a locked slot, where it did nothing.

UI / Cosmetic Improvements

    Moved the + button to the bottom right of the timeline.

    Marker lines move with their bubble while dragging.

    Added animations when markers are stacked together.

    Lock buttons use line icons and match the theme.

[V3] – Save / Load System
Features

    Introduced a 20-slot Save / Load system.

    Added manual saving and loading.

    Added automatic slot naming.

    Added save slot renaming.

    Added overwrite confirmation.

    Added save slot locking.

    Added delete confirmation.

    Added unsaved changes protection when loading another timeline.

    Added support for saving empty timelines.

    Preserved compatibility with older schedule versions.

    Kept themes global rather than storing them per save slot.

[V2.x] – Out-of-Range Handling
Improvements

    Replaced the previous Show all action with an Outside visible hours notice.

    Displayed the number of hidden items.

    Added a preview of up to three affected items.

    Provided ways to identify and recover hidden blocks and markers.

    Preserved the user's selected timeline hours by default.

    Prevented automatic timeline expansion.

[V2] – Scheduler Refinements
Improvements

    Improved block dragging and resizing.

    Added visible end times to blocks.

    Added a Themes label beside the theme selector.

    Improved handling of short-duration blocks.

[V1] – Initial Release
Core Features

    Day-planning timeline.

    Draggable and resizable blocks.

    Timeline markers.

    15-minute time snapping.

    Adjustable visible hours.

    Theme palettes.

    Local storage persistence.

    Undo functionality.

    Clear schedule functionality.
