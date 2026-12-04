# Guide for Claude: the garden website

This file tells Claude (or any helper) everything needed to keep working on this site. The owner is a gardener whose yard was featured on a local garden tour. He is not a programmer. Do the technical work for him, explain things in plain language, and don't ask him to edit code.

## The site

- **Live site:** https://jackvandusen.github.io/garden/
- **Repository:** https://github.com/jackvandusen/garden (public, branch `main`)
- **Hosting:** GitHub Pages, free, publishing from `main` / root. Every commit to `main` goes live in about 1–2 minutes. Progress shows at https://github.com/jackvandusen/garden/actions
- **How it's built:** plain HTML, CSS and JavaScript. No WordPress, no frameworks, no build step, no database. Keep it that way so it stays free and needs no maintenance.

## What the site does

1. The owner's hand-drawn map of the house and garden (numbered areas), with a clickable outline over each area.
2. On a computer, hovering over an area shows a small card listing its plants. Clicking an area, or tapping it on a phone, shows that area's plants as large photo cards below the map.
3. Clicking a plant opens a photo viewer with a large photo, next and previous arrows (swipe on phones), the botanical name and notes.
4. An A–Z list of every plant at the bottom.
5. There are no area buttons: the owner had them removed (Dec 2026), so the map is the only way to choose an area.

## Files

| File | Purpose |
|---|---|
| `index.html` | Page structure. The title, the "On the garden tour" line and the intro sentence live here. |
| `style.css` | All colors, fonts and layout. |
| `app.js` | All behavior: reads the plant list, draws the map areas, cards and viewer. |
| `data/plants.csv` | **The plant list. Most updates happen here.** |
| `data/sections.js` | Garden area names, one-line descriptions and outlines on the map. |
| `images/garden-map.svg` | Map background (Dec 2026): a clean vector redraw of the owner's hand-drawn map, same 2000×1671 grid. Built from `images/garden-map.jpg` by `tools/redraw-map.py` (kept on his Mac only, not on GitHub): it traces the colour shapes, softens the palette, and draws stones, pond, shrubs and tree as symbols. |
| `images/garden-map.jpg` | His hand-drawn map (areas 7/8 merged). The source for the SVG; no longer shown. (`images/yard-satellite.jpg` is the old Google satellite map, no longer used.) |
| `images/plants/` | Full-size plant photos. |
| `images/plants/thumbs/` | Small versions (same file names) used on the cards. If one is missing, the full photo is used. |
| `README.md` | Short human-readable overview. |

### data/plants.csv

```
section,common_name,botanical_name,notes,photos
west,Bigleaf hydrangea,Hydrangea macrophylla,Planted 2015,hydrangea-1.jpg;hydrangea-2.jpg
```

- `section` must match an `id` in `data/sections.js`.
- Every area starts with an "Area Shots" row (owner's request) for photos of the whole area. It shows as the first card but is left out of the hover list and the A–Z list.
- `photos` = file names in `images/plants/`, separated by semicolons. The first one is the card photo. Blank = "photo coming soon."
- Wrap any field that contains a comma in double quotes.
- **Current state:** the real list (common names only, no botanical names or photos yet), built from the owner's "Plant Names by Areas" Pages document via `Plant list.csv` on his Desktop. His "7 / 8" list is all in a7; his "22" (Nootka rose) was deleted at his request.

### data/sections.js

Each area has `id`, `name`, `blurb` and `points`, which are x,y pixel corners of the outline on the 2000×1671 hand-drawn map. The areas follow the numbers on his drawing: ids `a1`…`a21` (no `a8`: the owner merged areas 7 and 8 into Area 7 and the drawing was repainted to match), with `a3-1`…`a3-4` for the beds inside area 3 (listed after `a3` so they sit on top). Names are "Area 1" and so on until he gives real names; blurbs are empty. The outlines are invisible until hovered or chosen, because the drawing already shows the beds. Outlines can be any polygon, not just rectangles. The numbered markers and the House/Carport/Driveway labels are in `index.html` (`<g id="map-labels">`), placed by hand; move them there if an area changes. If you rename an `id`, update the `section` column in `plants.csv` to match.

## Look and feel (chosen by the owner, keep it)

- Layout: centered header, wide map (no area buttons, by the owner's choice), then photo cards (4 across on desktop, 2 on phones), then the A–Z list.
- Colors: dark forest green background `#1c2620`, panels `#243129` / `#2c3a31`, lines `#34433a`, cream text `#ece5d5`, muted `#b9b3a3`, gold highlights `#e3b45a`.
- Fonts (Google Fonts): **Fraunces** for headings, **Source Sans 3** for body text.
- Photo cards are tall (4:5). If most of his photos are wide landscape shots, consider changing the card shape in `style.css` (`.card-photo { aspect-ratio }`).
- Must keep working well on phones. Garden-tour visitors mostly use phones.

## Rules

- **Google credit:** removed now that the map is his own drawing. If the Google satellite image is ever used again, put back "Imagery ©2026 Airbus, Maxar Technologies, Vexcel Imaging US, Inc. · Map data ©2026 Google" under the map.
- **Privacy:** the site intentionally shows no street address and no owner last name. The title uses his first name, "Jack", at his request (Dec 2026). Don't add more unless he explicitly asks.
- **Photos:** before adding, resize to about 1600 px on the long side (JPEG quality ~82), make ~400 px thumbnails with the same name in `thumbs/`, and **remove GPS/location data** (EXIF). Use simple lowercase file names with hyphens (for example `bleeding-heart-1.jpg`).
- **Browser caching:** `index.html` loads `style.css?v=6`, `app.js?v=6` and `data/sections.js?v=4`, and the map picture as `images/garden-map.svg?v=1`. Whenever you change one of those files, bump its number in `index.html` so visitors get the new version. `plants.csv` is always fetched fresh, so it needs no number.
- Test changes before publishing if you can, at both phone and computer widths.

## Still to do (as of the handoff)

1. Done: intro is "An all-Oregon native garden with diverse habitats from shady, tree-filled areas, to full-sun areas." and title is "Jack’s Oregon Native Plants Garden" (owner's choice, Dec 2026).
2. Real names (and optional one-line descriptions) for the numbered areas. The outlines are done.
3. Done: plant list in `data/plants.csv` (botanical names still optional to add).
4. Plant photos (the owner has high-quality photos).
5. Done: the satellite image is replaced by his drawing. If the drawing changes, redraw outlines on the new image's pixel grid and keep the `viewBox` in `index.html` matching the image size.
6. Optional: an "About this garden" section, or a custom domain (about $10–15/year, the only part that costs money).

## How the owner will send content

- **Plant info:** a spreadsheet (Excel, Google Sheets or Numbers) with one row per plant: Area, Common name, Botanical name (optional), Notes (optional), Photo files (original camera file names, comma-separated). A second tab can describe new areas in words.
- **Plan B:** photos named after the plant ("Bleeding heart 1.jpg") inside folders named for each area. Build the list from that.
- **Photos:** a folder attached to the chat (zip), a shared Google Drive or Box link, or a folder on his computer connected through the Claude desktop app.

## How to publish changes

Use whichever works in the current session:

1. **Browser (how it has been done so far):** with the owner signed in to GitHub in the browser Claude can control, open `https://github.com/jackvandusen/garden/upload/main` (add `/data`, `/images/plants` and so on to the URL for subfolders), upload the changed files, add a short commit message and click **Commit changes**. Then wait about a minute and check the live site. Uploads are limited to a few MB per batch, so send photos in small batches.
2. **If Claude can't control a browser (for example, on the free Claude plan):** do all the preparation, and give the owner short, exact steps:
   - **Text changes (plant list, area names, wording):** give him the complete new file contents in one code block. He opens the file on GitHub (for example `https://github.com/jackvandusen/garden/edit/main/data/plants.csv`), selects everything in the editor, pastes, and clicks **Commit changes**. Always give the whole file, never a partial snippet.
   - **Photos:** resize them, make thumbnails and strip the GPS data, then give him a zip with the folder structure already in place (`images/plants/...` and `images/plants/thumbs/...`). He unzips it, opens `https://github.com/jackvandusen/garden/upload/main`, drags the `images` folder onto the page (GitHub keeps the folders), and clicks **Commit changes**. Work in batches of about 10–20 photos so each step stays small.
   - Tell him what to expect: the site updates in a minute or two; refresh the page to see it.
3. Never ask for, or type in, his GitHub password. He signs in himself.
