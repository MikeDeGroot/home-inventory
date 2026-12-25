# Home Inventory — Requirements

A specification detailed enough to rebuild the app from scratch. `index.html` is the reference implementation.

## 1. Purpose and users

- Owner catalogues household items by photographing them and dictating details, so the inventory can later be queried and exported for **movers, insurance, and an interior designer**.
- Used on several devices (iPhone, iPad, laptop, desktop), mostly Safari on iOS and Chrome/Edge on computers.
- Others (e.g. movers) may be given a read-only view.

## 2. Platform constraints

- **One self-contained HTML file** (inline CSS and JS, no libraries, no build step, no external requests). Hosted on GitHub Pages; also runs as a claude.ai artifact.
- **No server, no accounts, no cloud database.** Data lives in JSON files the user saves — typically to iCloud Drive — plus a local working copy in IndexedDB.
- Mobile-first: works one-handed on a phone, respects safe-area insets, light and dark mode (`prefers-color-scheme`), installable via Add to Home Screen (`apple-mobile-web-app-*` meta tags).
- Must degrade gracefully where APIs are missing (File System Access, Web Share, Speech Recognition, Clipboard images).

## 3. Data model

Data file (`version: 2`):
```json
{
  "app": "home-inventory",
  "version": 2,
  "saved": "ISO timestamp",
  "savedOn": "iPad Safari",
  "listName": "Books",
  "listId": "stable random id, created when a list is started or first named",
  "listNameAt": "ISO timestamp of the last rename",
  "items": [ Item, ... ],
  "deleted": { "<item id>": "ISO timestamp of deletion" }
}
```
A bare array of items must also be accepted on open. Files without `listName` show as **Home Inventory**; files without `listId` (made before list names) match any list.

Item:
| Key | Type | Meaning |
|---|---|---|
| `id` | string | Internal unique id (time-based base-36 + random). Never shown. |
| `num` | number | **Item #** — user-facing unique whole number ≥ 1. Written on boxes/tags. |
| `name` | string | Item name. |
| `room` | string | Current **Location** (key kept as `room` for compatibility). |
| `origin` | string | Where the item was before (for moving). |
| `category` | string | |
| `brand` | string | Brand / model. |
| `purpose` | string | |
| `w`, `d`, `h` | number \| "" | Inches. |
| `weight` | number \| "" | Pounds. |
| `value` | number \| "" | Dollars. |
| `acquired`, `disposed`, `reckoned` | `YYYY-MM-DD` \| "" | Reckoning = date to decide keep or dispose. |
| `processed` | `YYYY-MM-DD` \| "" | Local date the Processed box was ticked; blank = not processed. |
| `notes` | string | |
| `dictation` | string | Raw dictated text, kept for search and re-editing. |
| `photos` | string[] | JPEG data URLs. |
| `created`, `updated` | ISO timestamp | `updated` drives merge conflict resolution. |

## 4. Item list (main screen)

- Sticky header: **list name** as title (tap to rename unless view-only; ellipsis if long; also sets the page title), **Save** button (only when there are unsaved changes), **File** menu, status line, search box, **Filter** toggle.
- Status line shows: unsaved-changes warning, or "Last saved <when> on <device>"; the current file name; folder being watched; progress messages while reading/combining files.
- Cards: first photo thumbnail (or "No photo"), **#num badge** (red if the number is duplicated), name, dimensions "W × D × H in", meta line (location · from origin · category · Disposed date · ✓ Processed date · value), "Decide by <date>" (highlighted when due).
- Summary line: "N of M items · $total value · <ownership filter> · <processed filter>".
- Floating **+ Add item** button.
- Empty states for no items / no matches.
- Copyright footer: "© <current year> Henri De Groot. All rights reserved." (also on the printed report).

## 5. Search, filter, sort

- Search: all words must match (case-insensitive) across `#num`, name, location, origin, category, brand, purpose, notes, dictation. A query that is just a number (`12`, `#12`, `no 12`, `item 12`) matches exactly that Item #.
- Filters: Location, Origin, Category (dropdowns built from values in use); ownership: **Owned now** (default), **Owned on date…**, **All including disposed**, **Decision due** (reckoned ≤ today, not disposed), **Upcoming decisions** (has reckoned, not disposed); processed: **Processed or not** (default), **Not processed**, **Processed**.
  - Owned on date D: not (acquired > D) and not (disposed ≤ D). Blank acquired = always owned; blank disposed = still owned.
- **Fits in** W/D/H: show items with known size where h ≤ H and the footprint fits either way round (w×d or d×w).
- Sort: by location (default), Item #, or origin; then location, then name. Decision filters sort by reckoning date first.
- A "⏰ N decisions due" button under the status line applies the Decision due filter.

## 6. Add / edit item

- Full-screen sheet with Cancel / Done; Delete (with confirm) when editing.
- Photos: **Take photo** (camera capture) and **From library** (multiple). Resize longest side to 1600 px, JPEG quality 0.75. Thumbnails grid with × to remove (confirm). Tap a photo for a full-screen viewer with **Copy photo** (PNG to clipboard; fall back to share/download) and Close.
- **Describe it** textarea for dictation via the keyboard mic; optional in-page **Start dictation** button where Web Speech API exists. Parse ~350 ms after typing stops and show "Filled: …".
- Fields: Item #, Item, Location, Origin, Category, W/D/H, Weight, Value, Brand/model, Purpose, Acquired, Disposed, Reckoning, Processed (checkbox: ticking stores today's date and shows it beside the box, unticking clears it; disabled in view-only), Notes. Location/Origin/Category have suggestion lists (values in use + defaults: Great room, Kitchen, Dining, Primary bedroom, Bedroom, Study, Garage, Patio, Storage / Furniture, Electronics, Appliance, Art & decor, Lighting, Rug, Kitchenware, Tools, Outdoor, Other).
- **Item # rules**: new items prefilled with max(num)+1; blank → next free; must be a whole number ≥ 1; must not equal another item's number (alert names the clashing item and suggests the next free number).
- Per-item **Add reckoning reminder to Calendar** button.
- Done with no name, photo or dictation discards the new item. Saving sets `updated`.
- Deleting records `deleted[id] = now` so deletions propagate when files are merged.

## 7. Dictation parsing

From free speech, extract (case-insensitive):
- **Item #**: "item number 12", "number twelve", "#12".
- **Sizes**: "60 by 20 by 34 inches" → w/d/h; "8 by 10 feet" → w/d; "width 60", "34 inches tall", "60 wide", "20 deep", "34 high/tall", "long" = width. Units: inches (default), feet, cm, mm, metres → inches. Fractions: "and a half", ½, 1/2, 3/4, "three quarters", 1/4, "a quarter".
- Spoken numbers (zero–ninety-nine) converted when followed by a unit/axis word or preceded by by/x/width/…/number.
- **Weight**: "weighs 120", "120 pounds/lbs", kg converted.
- **Value**: "worth/value/cost/paid/price 800", "$800", "2k", "2 thousand dollars".
- **Labelled text**: name/item, location/room, origin, category/type, brand, model (appended to brand), purpose. "room"/"model"/"type" only count as labels after punctuation or with "is/:".
- **Notes**: everything after "note(s)".
- Unlabelled leading text (< 80 chars) becomes the name. Capitalise name, location, origin, category.

## 8. Files, saving and merging

- Working copy (items, deleted, dirty flag, last saved info, last file action) persisted to **IndexedDB** after every change; restored on launch. Warn on page unload when dirty.
- **Save**: always a new timestamped name (see *List name* below for the pattern).
  - Chrome/Edge (File System Access): save picker, starting in the last-used folder; later saves overwrite the chosen handle; **Save as new file…** forces the picker.
  - iOS/Android: Web Share with the file (lets user save to Files/iCloud). Avoid sharing extra text (no text.txt).
  - Other computers: plain download.
- **Open / combine files…**: pick one or many JSON files. Show progress (file i of n, MB read). Merge local + all files:
  - per id keep the version with the latest `updated || created`;
  - union `deleted`, keeping latest timestamp; drop items whose deletion is ≥ their stamp.
  - Assign Item # to any items missing one.
  - Report: files combined, new/updated/removed counts, items newly numbered, **duplicate Item # list**, skipped non-inventory files.
  - Mark dirty unless the result equals one of the opened files; if dirty, tell the user to Save once and delete older copies.
- **Migration**: on launch and after merge, items without `num` get numbers continuing from the max, ordered by `created` then `id` (deterministic across devices).
- **Watch folder** (Chrome/Edge only): choose a folder; every 60 s while visible, look for `*inventory*.json` files not yet seen (name + lastModified); show a banner "Newer copy found … Load & combine / Ignore". Remember the folder handle; if permission lapses after reload show "🔄 Resume watching folder".
- **Welcome back** (when not watching): if the app was hidden/closed ≥ 30 min and has items, show a banner with the last file opened/saved on this device and when, noting another device may have saved since, with an **Open / combine files…** button.
- **List name**: File → **Rename list…** or tap the title (prompt, max 60 chars). Renaming sets `listNameAt` and marks unsaved; it creates `listId` if missing but never changes an existing one. **Start a new inventory** prompts for a name (default Home Inventory; cancel aborts) and creates a new `listId`.
- **Different lists on open**: a file is the same list if the open list is empty, the file has no `listId`, the ids match, or the file shares any item or deleted id with the open list. If every picked file is one other list, confirm: OK = switch (clear local items, adopt that list), Cancel = ask to combine into the open list, Cancel again = abort. Mixed lists: confirm combining all into the open list, else abort. Otherwise the name with the newest `listNameAt` wins, and an open list without `listId` adopts the file's.
- Save file names: `<list name> YYYY-MM-DD HHMMSS.json`, with ` inventory` appended if the name doesn't contain "inventory" (folder watch needs it); characters other than letters, digits, space, `. _ -` are dropped.
- Detect device name from user agent (iPad/iPhone/Android/Mac/Windows + Safari/Chrome/Edge/Firefox) for "saved on".

## 9. View-only mode

- **File → Switch to view only / Switch to editing**, remembered per device in IndexedDB.
- URL containing `?view` (or `#view`) forces view-only and hides the switch.
- In view-only: hide Add, Save, Delete, Done, photo add/remove, dictation, Save/Save as/Start new menu items; fields read-only (dates disabled), placeholders hidden; sheet title "Item", Cancel becomes Close; "View only" badge in header; status says nothing can be changed or saved. Search, filters, open/combine (local copy only), CSV, print and calendar exports still work. No unload warning.
- **File → Share view-only link…**: share (mobile) or copy (desktop) `origin + path + ?view`; inside claude.ai explain it only works on the GitHub Pages copy.

## 10. Exports (all use the current filtered, sorted list)

- **CSV** `<list name> inventory.csv`: Item #, Item, Location, Origin, Category, Brand/Model, Width, Depth, Height, Weight, Value, Purpose, Acquired, Disposed, Date of reckoning, Processed, Notes, Photos (count), Added (date).
- **Print / PDF report** (print stylesheet): list name as title, date, item count, total value, active filters, copyright; table grouped by location with #, photo (+N more), item/brand/origin, category, size, weight, value, dates, purpose/notes; rows don't split across pages.
- **Calendar (.ics)**: one all-day event per item with an upcoming reckoning date (not disposed), summary "Keep or dispose? #num name", description with location, origin, category, purpose, size, value, acquired, notes; display alarm at 9 am; RFC 5545 escaping and line folding. On mobile open as a data: URL; on computers download.

## 11. Non-functional

- All user text HTML-escaped when rendered.
- Stays usable with large inventories with photos (data files can be tens of MB); show progress during long reads.
- No data sent anywhere; no analytics.
