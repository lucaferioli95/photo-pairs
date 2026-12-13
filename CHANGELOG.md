# Changelog

All notable changes to Photo Pairs, newest first. The version number is also shown in the app header.

## 2.9.0 - 2026-12-13
- Collage: new "File size" option (no limit, under 20, 10 or 5 MB). The app lowers the JPEG quality a little first and only then the number of pixels (never below 300 ppi) until the file fits.

## 2.8.0 - 2026-12-13
- Collage: HEIC/HEIF photos (iPhone) now work, in the library and in the frames. Browsers that cannot open them (Chrome, Edge, Firefox) use a built-in reader, downloaded the first time you need it (needs an internet connection that once). Photos are decoded without re-compressing them, so quality is kept.

## 2.7.1 - 2026-12-13
- Collage library: each photo now has a coloured border showing its orientation: blue for horizontal, orange for vertical (square photos have no colour), with a small legend.

## 2.7.0 - 2026-12-13
- Collage: a small photo library on the left. Add whole folders (subfolders become their own groups) and/or loose photos from as many places as you like. The library is kept in order: folders first, in the order you added them, and inside each folder by file name (1, 2, 10 sort naturally). Tap a photo to put it in the selected frame, or drag it onto a frame; photos already used are dimmed.
- "Fill collages" puts every unused photo into collages two at a time, in library order, adding new collages as needed.
- The library lasts while the app is open; after a reload, add the folders again.

## 2.6.0 - 2026-12-13
- Collage: the controls (zoom, angle, rotate, swap, format, save) now sit in a panel beside the collage, and on a computer the whole collage and its controls fit on screen without scrolling, in both landscape and portrait.
- Several collages: "+ New" adds another 6×4 collage; switch between them with the numbered buttons (✓ = both photos in). "Save all" saves every finished collage at once, into a folder you choose, or as one zip file where the browser can't write to folders. "Save this" saves only the current one.
- The white border between the photos is now off by default.

## 2.5.0 - 2026-12-13
- New Collage tab: a 6×4 in print (or 4×6 portrait) with two photos, each in its own frame. Cropping is done by zooming and moving the photo inside its frame (drag, pinch or mouse wheel), plus an angle slider (-45° to 45°) and a 90° rotate. The photo always fills its frame, so there are no empty corners.
- Quality: the collage is saved at the photos' full resolution (never lower than 300 ppi), as a maximum-quality JPEG with the print size written into it, or as a lossless PNG. Nothing is shrunk to the preview size.

## 2.4.0 - 2026-12-12
- Library: new "+ Year" button. Type the year and how many rows you want and they are created at once, with an option to fill the months 01, 02, 03… The Library then switches to that year.

## 2.3.0 - 2026-12-12
- New Compare tab: pick two folders (A and B) and see the files that are only in A, only in B, or in both. Tick the extras you want and copy or move just those into a new folder (you choose where, and its name). A move copies first, checks the copy, and only then removes the original. Optional: include subfolders, and ignore the file extension when matching (so a JPEG matches its RAW).

## 2.2.0 - 2026-11-28
- Library: the HDD boxes now have a third state. Tap cycles empty → green ✓ (copy is on that disk) → red ✕ (not on that disk) → empty.

## 2.1.1 - 2026-11-28
- New Refresh link in the footer: clears the app's cached files and reloads it from the website, so you can pick up a new version straight away. Your saved data is not touched.

## 2.1.0 - 2026-11-28
- Library: month is now a number (01 to 12).
- New GP column after HDD3. Tap it to paste a link (for example the Google Photos album); the box turns green with a link icon once a link is saved. Tap it again to open, change or remove the link.

## 2.0.0 - 2026-11-28
- The Library tab was rebuilt from blank, and the old library data was cleared (a copy of the old list was kept in the database as a backup). It now has just these columns: Year, Month, Name, HDD1, HDD2, HDD3 and Status (free text), and a single filter on the year.
- Tap an HDD box to mark a copy on that disk. Rows are listed newest year and month first; new rows are added at the top and syncing between your devices still works.
- The old stages, safety flag, places dashboard, import, columns and CSV export were removed for now.

## 1.5.1 - 2026-11-15
- Fixed a yellow frame that could show around a photo the first time it was loaded in the viewer (a photo with no Best/Delete state yet was being treated as marked).
- Full screen: the top and bottom bars stay hidden while you move through photos, and only appear when the mouse is near the top or bottom edge.

## 1.5.0 - 2026-11-15
- Review viewer: true full screen with the F key or the new Full screen button. In full screen the photo fills the whole screen and the bar fades away until you move the mouse.
- Review viewer: a marked photo now stays obvious while you are on it: a red frame and a big D badge for delete, a gold frame and a big B badge for best (the photo is dimmed less). Press D or B again to undo.
- Review viewer: new "Move to next after D / B" tick. Turn it off to stay on the photo after marking it. The choice is remembered.

## 1.4.1 - 2026-11-08
- Library: new Month column next to Year (pick Jan to Dec).
- Library: new "Sort" drop-down next to the search box: as added, oldest first or newest first. It sorts by year, then month; albums with no year go to the bottom. The choice is remembered.
- Export and import include the Month column.

## 1.4.0 - 2026-11-08
- Library: each album now has a Stage (Imported, Reviewed, Selected, Edited / printed) so you can see how far it has got.
- Library: a dashboard above the table with tap-to-filter tiles: All albums, To review, To select, At risk and Edited / printed. A line under it counts the albums in each place (Computer, HD1, HD2, GP...) and a "Missing from..." filter lists the albums not yet copied to a given place.
- Library: places now cycle empty, ✓ copied, ✓✓ checked, – not needed. Existing ticks are untouched.
- Library: a Safe dot on every row. Safe means the album is in at least 2 places and at least one is not the computer or an SD card. Review and Stampa are treated as steps, not places.
- Export and import include the Stage column.

## 1.3.1 - 2026-11-01
- Fixed the install button saying "Uninstall app" on a phone where the app is not installed. The button now only switches to "Uninstall" in a real app window. If it ever shows "Uninstall" by mistake, tapping it offers "This is not an installed app, show Install instead".

## 1.3.0 - 2026-11-01
- The Library now syncs across your devices. Press "Sign in to sync" in the Library tab and sign in with Google (same allowed list as the Control Room, so only you). Changes made on one device appear on the others within about 30 seconds, or straight away when you open the app.
- Safe merging: rows are merged by their own id, so editing different albums on two devices never overwrites either. Deleted rows stay deleted.
- Works offline: the list is always saved on the device first and syncs when the connection is back.

## 1.2.0 - 2026-11-01
- New "Library" tab to keep track of your photo albums: one row per album with a name, a year and a column for each place it is kept (Review, Stampa, Computer, HD1, HD2, GP, MicroSD).
- Add as many rows as you like, filter by year (with a count for each year), search by name, tap a cell to cycle empty / ✓ / –, double-click or long-press to type your own text (for example a name).
- Columns can be added or removed. Paste rows from a spreadsheet with Import, and Export CSV for a backup.
- The list is saved on the device you use (browser storage), not in the repository, so it stays private.

## 1.1.0 - 2026-11-01
- New "Best" mark (gold star on each photo, or B in the full-screen view). "Copy best" copies the JPEG and RAW of every Best photo into a "_best" folder inside the folder you opened, and leaves the originals where they are. Photos already copied show a green tick, so they are not copied twice. Optional: copy the XMP/PP3/DOP sidecars too.
- A photo is either marked for deletion or Best, never both.

## 1.0.0 - 2026-11-01
- First release. Open a folder and the app matches each JPEG with its RAW file (same name, any RAW format: CR2, CR3, NEF, ARW, RAF, ORF, RW2, DNG and more).
- Browse as a thumbnail grid, filter by Pairs / JPEG only / RAW only, and open any photo full screen. Arrow keys move, Space or D marks a photo for deletion.
- Marking a photo marks both files; "Delete" removes the JPEG and the RAW together. Optional: also remove XMP/PP3/DOP sidecar files.
- Safe by default: deleted files are moved into a "_deleted" folder next to them. Untick the option to delete permanently.
- Works on desktop Chrome, Edge and other Chromium browsers (the only ones that allow editing a folder). Installable, works offline, nothing is uploaded.
