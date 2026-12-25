# Home Inventory

A single-file web app for cataloguing household items: photograph each item, dictate its details, and keep the data in a file you control (e.g. in iCloud Drive). Useful for moving, insurance, and working with an interior designer.

**App:** https://mikedegroot.github.io/home-inventory/
**View-only link:** https://mikedegroot.github.io/home-inventory/?view

### Several inventories, one icon each
Add `?inv=<name>` to the address — e.g. `https://mikedegroot.github.io/home-inventory/?inv=garage` — or use **File → Another inventory (own Home Screen icon)…**. Each name gets its own local working copy, default list name, file names and accent colour, so inventories never mix. Open each address in Safari and tap **Share → Add to Home Screen** to give it its own icon. The plain address (no `?inv=`) is your original inventory, unchanged. View-only links keep the `inv` part.

**Icons:** each inventory draws its own Home Screen icon in its colour, with an emoji picked from the name (garage 🚗, books 📚, storage 📦, wine 🍷 …) or its initials. Add `&icon=🎸` to the address to choose the emoji yourself. The plain address gets 🏠. An icon is captured when you tap Add to Home Screen, so to change one, delete it and add it again.

Everything runs in the browser. There is no server and no account; your data never leaves your devices except in files you save or share.

---

## Using the app

### Add an item
1. Tap **+ Add item**.
2. **Take photo** or pick **From library** (photos are resized to 1600 px and stored inside the data file).
3. In **Describe it**, tap the keyboard mic and talk, e.g.:
   > *Item number 12, walnut dresser, room primary bedroom, origin old house guest room, category furniture, 60 wide by 20 deep by 34 high, 120 pounds, worth 800, brand Room and Board, notes small scratch on top*

   The fields below fill in automatically. Check them and fix anything by hand.
4. Tap **Done**.

### Name the list
Each data file is one list — e.g. *Home Inventory*, *Books*, *Albums*. Tap the title at the top (or **File → Rename list…**) to rename it any time; **File → Start a new inventory** asks for a name. The name is stored in the data file, so every device shows it, and it's used for the page title, saved file names (`Books inventory 2026-12-15 064200.json`), the CSV, the printed report and calendar files. Files saved before list names existed open as *Home Inventory*.

### Fields
| Field | Notes |
|---|---|
| **Item #** | Unique whole number. New items get the next free number; you can change it. Write it on the box, tag or label to find this entry later. |
| Item | Name. |
| **Location** | Where it is now (stored as `room`). |
| **Origin** | Where it was before — handy when moving. |
| Category | Furniture, Electronics, etc. (free text with suggestions). |
| Size | Width × depth × height in inches. Dictation converts feet, cm, mm and metres. |
| Weight / Value | Pounds / dollars. |
| Brand / model, Purpose, Notes | Free text. |
| Acquired / Disposed | Blank Acquired = owned since the beginning. Blank Disposed = still owned. |
| Reckoning | Date to decide whether to keep or get rid of it. |
| Processed | Checkbox. Ticking it stores today's date; unticking clears it. Shown on the item's card, in the CSV and in the report. |

### Find things
- **Search** matches name, location, origin, category, brand, purpose, notes and dictation. Type `#12` or `12` to jump to Item #12.
- **Filter** by location, origin, category, ownership (owned now / on a date / all / decision due / upcoming decisions), processed / not processed, and **Fits in** (W/D/H — items that fit in a space; width and depth may be swapped).
- **Sort** by location, Item # or origin.

### Save and sync between devices
- Tap **Save** (or File → Save data file). Each save makes a new timestamped file named after the list, e.g. `Home Inventory 2026-12-15 204512.json` ("inventory" is always in the name so folder-watching finds it). Save it to an iCloud Drive folder.
- On another device, **File → Open / combine files…** and pick one or more saved files. The app merges them: for each item the most recently edited version wins, and deletions carry over. After combining, Save once and you can delete the older copies.
- On Chrome/Edge on a computer, **Watch folder for newer copies…** checks that folder every minute and offers to combine new files.
- Elsewhere, if you return after 30+ minutes, the app reminds you which file you last opened or saved, in case another device has saved a newer one.
- If you open a file from a **different list** (e.g. *Albums* while *Books* is open), the app asks whether to switch to that list or combine its items into the open one. Copies of the same list never trigger this, even if it was renamed in between.
- If two devices give the same Item # to different items before combining, those numbers turn **red** and the combine message lists them — open one and renumber it.

Unsaved changes are kept on the device (in browser storage) until you save, so closing the tab doesn't lose them — but they aren't on your other devices until you save and combine.

### View only
- **File → Switch to view only** hides Add, Save and Delete and makes items read-only on this device. Switch back from the same menu.
- The **`?view` link** is always view-only. **File → Share view-only link…** copies or shares it. The person opening it still needs a data file (File → Open).

### Export
- **Export spreadsheet (CSV)** — the current filtered list.
- **Print / PDF report** — grouped by location, with photos, sizes, values and dates.
- **Add decision reminders to Calendar** — an .ics file with an all-day event for each upcoming Reckoning date (also available per item).

### Add to Home Screen (iPhone/iPad)
Open the app in Safari → Share → **Add to Home Screen**. Add the `?view` link too if you want a separate view-only icon.

---

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML, CSS, JavaScript). |
| `REQUIREMENTS.md` | Functional spec detailed enough to rebuild the app. |
| `README.md` | This file. |

Data file format: see `REQUIREMENTS.md` → *Data model*.

---

## Changes

**2026-12-25**
- **Processed** checkbox on each item: stores the date it was ticked.
- Filter by processed / not processed.

**2026-12-15**
- **List name**: rename any time by tapping the title or File → Rename list…; asked for when starting a new inventory. Stored in the data file and used in the page title, file names, CSV, report and calendar files.
- Opening a file from a different list asks whether to switch lists or combine.

**2026-12-10**
- View-only mode: File menu switch (remembered per device) and an always-read-only `?view` link.
- Unique **Item #** for every item: auto-assigned, editable, searchable (`#12`), sortable, dictated ("item number 12"); existing items numbered in the order they were added; duplicates from combined files flagged in red.
- **Origin** field (where an item was before), with filter, sort, CSV and print support. Room relabelled **Location**.

**2026-11-28 – 11-29**
- Watch a folder for newer copies and offer to combine (Chrome/Edge on computers).
- Welcome-back reminder showing the last file opened or saved and when.

**2026-11-24**
- Purpose, Acquired, Disposed and Reckoning (keep-or-dispose decision) fields; "owned on date", "decision due" and "upcoming" filters; due badge.
- Calendar (.ics) reminders for Reckoning dates.
- Progress shown while opening and combining files.
- Copyright notice.

**2026-11-07**
- Copy photo button in the photo viewer.
- Open and combine multiple data files; timestamped saves; shows which device last saved and the file name.
- On computers, save downloads the file instead of opening the share menu; Chrome/Edge dialogs start in the last-used folder.
- Fixed iOS share sheet creating extra text files.

**2026-11-06**
- First version: photos, dictation parsing, sizes, search, fits-in filter, CSV and print exports.

---

© 2026 Henri De Groot. All rights reserved.
