# That's Not A 10 — shop preview (demo)

A single page, one scroll area: a **booth entrance** (still + optional ~4 s walk-up video), then the **inventory grid** with search and filters. No 3D / WebGL, no framework (about 8 KB of gzipped JS). DEMO · NOT FOR SALE: prices are "Price TBD", Qty 1, Add to cart is disabled.

Published from `SShoe1024/tna10-shop-demo` (built `dist/` on `main`) at https://sshoe1024.github.io/tna10-shop-demo/. The earlier three.js version is kept in `legacy-3d/` for reference (not built).

## Entrance
- Opens instantly on the **first frame** of the walk-up video (a sharp WebP, preloaded). Buttons: **Walk up to the table** and **Browse cards** (scrolls straight to the grid, never waits on the video).
- The video plays once per session automatically (muted); afterwards the button reads **Replay entrance**. Skip and a Sound toggle (only if the video has audio) sit over the video. Esc skips.
- When the video ends it holds on its last frame, then crossfades (~250 ms) to a sharp still of Scott's booth photo (`booth-1.png`) when that photo lines up with the video. If the photo is noticeably misaligned, the still is the video's own last frame, upscaled and sharpened. On desktop, **Shop Slabs** / **Shop Singles** buttons sit over the left/right tabletops (positioned in % of the still; the stage keeps the still's aspect ratio so they stay on the tables when resized). They set the Type filter and scroll to the inventory.
- Phones (<= 700 px wide), any portrait viewport, and short landscape phones use the **same 16:9 booth**, shown full width and uncropped (`object-fit: contain`, natural 16:9 aspect) so both tables stay in frame. Large Slabs / Singles buttons sit below the image (not over it). A smaller 16:9 video (960w or 1280w, <= ~1 MB) and the 1280w WebP stills are served to those viewports. There is no 9:16 crop.
- Reduced motion, Save-Data, a shared filter URL, a returning visitor in the same session, a blocked autoplay or a failed video all open/fall back to the final still with working buttons. Skip / Esc / a failed play cut straight to the still (no crossfade).
- When opened as `?embed=1` (used on thatsnota10.com/shop), the demo hides its own top nav so the site header is the only one. The DEMO · NOT FOR SALE strip stays visible, and a cart button sits in the inventory bar.

### Replacing the entrance assets
Put the 16:9 video and optional end-still photo in `assets-src/entrance/`. Preferred names: `walkup-booth1-16x9.mp4`, `booth-1.png`. `walkup-16x9.mp4` / `desktop.mp4` also work. Then:
```bash
python3 scripts/build-entrance.py   # needs ffmpeg, ffprobe, pillow
npx vite build
```
It encodes two H.264 MP4s of the same 16:9 picture (desktop 1280w, CRF raised until <= ~1.5 MB; phone 960w or 1280w, <= ~1 MB; WebM only if clearly smaller) and keeps the audio track if present. Opening stills are the first frame of the encoded 1280w MP4 (1280 and 1920 WebP). Ending stills prefer the booth photo, exported as sharp WebP at 1280, 1600 and 2560, after a shift check against the encoded last frame. The 9:16 assets are not used. Without a video it generates a clearly-labelled placeholder from `assets-src/scott-booth-still.png`.
Button positions for the desktop overlay are `HOTSPOTS` in `scripts/build-entrance.py` (percent x,y of the centre; currently slabs 28,47.5 and singles 69.5,47.5, measured on booth-1). The output list lives in `public/entrance/entrance.json`, which `vite.config.js` inlines into the page.

## Inventory data
`public/products.json` (inlined into the page at build time). Fields: `id`, `title`, `name`, `image` (+ `w`,`h`), `game` (pokemon | onepiece | other), `type` (slab | single), `grader` (PSA | BGS | CGC | TAG | Raw), `grade` (number or null), `gradeLabel`, `set`, `number`, `variant`, `year`, `price` ("Price TBD"), `sample` (true shows a "Sample item" tag), `order` (display order; higher = newer).
`python3 scripts/build-products.py` regenerates the extra fields from the table inside it. Slab grader/grade/set/number were **read off the slab labels visible in Scott's photos** (cert numbers stay blurred); singles are Raw with no grade, and a set is only filled when the original listing named it. Scott should confirm before real listings.
Photos: slabs ~360x604 JPEG in `public/photos/`, singles ~600 px WebP in `public/photos/singles/` (helpers: `scripts/process-slabs.py`, `scripts/process-singles.py`). Slab photos must keep cert numbers/barcodes blurred (this site is public).

## Spatial browsing ("Browse the table")
After the walk-up lands on the booth photo, four display cases on the tables are tap/click hotspots (`src/spatial.js`, `CASES`; rects are percentages of `assets-src/entrance/booth-1.png`, read off the real photo):

| Case (photo) | Shows | Items |
|---|---|---|
| Slab stands, left table end | Slabs · Pokémon | 9 |
| Card box, left table | Singles · Pokémon | 14 |
| Card box, right table | Singles · One Piece & more | 15 |
| Slab stands, right table end | Slabs · One Piece & more | 11 |

- Tap a case: the booth photo zooms (CSS `transform` on the photo layer; the full-resolution `booth/booth-zoom.webp`, ~570 KB, is fetched on first hover/focus/tap only) and a tray lists the placeholder items from `products.json`. Prev/next hops between cases; "See all of these in the grid" applies the matching Type + Game filters.
- Tap an item: large viewer. Drag (touch or mouse) tilts it in CSS 3D with a moving glare that eases back on release; arrow keys tilt too. Shows title, set, grader/grade, Price TBD, Qty 1, disabled Add to cart and the DEMO · NOT FOR SALE tag.
- Escape / Back: viewer -> case -> booth, focus returns to where you came from. "Browse the table" buttons (desktop button bar, phone row under Shop Slabs/Singles) open the first case.
- `prefers-reduced-motion`: instant zoom, no tilt or glare. Works inside `?embed=1`. Tray sits over the photo on desktop, below it on phones, and docks to the bottom on short landscape screens.
- Rebuild the zoom image with `python3 scripts/build-zoom.py`; test with `node tests/spatial.mjs http://127.0.0.1:8793/ tag` (screenshots in `shots/spatial/`).

## Grid
Search (name, set, number, grader, grade; accent-insensitive; all words must match), filters Game / Type / Grader / Grade (multi-select, OR within a group, AND across), live counts per option, chips, Clear all, result count, sort (Featured / Newest / Name), URL-synced (`?find=&game=&type=&grader=&grade=&sort=`), mobile bottom-sheet filter drawer, empty state.

## Build and test
```bash
npm install
python3 scripts/build-entrance.py && npx vite build        # dist/ (HTML + one 4 KB JS file; CSS is inlined)
python3 -m http.server 8793 --bind 127.0.0.1 --directory dist
node tests/entrance.mjs http://127.0.0.1:8793/ v3          # entrance, buttons, keyboard, reduced motion, blocked video, shared URL
node tests/grid.mjs http://127.0.0.1:8793/ v3g             # search, each filter, combos, empty state, URL share, sort
```
Tests use Playwright + /usr/bin/google-chrome and write screenshots to `shots/rev/`.

## Homepage concept: `/home-3d/` (WD-8)
https://sshoe1024.github.io/tna10-shop-demo/home-3d/ is a **homepage concept** for thatsnota10.com (not live, `noindex`). A big graded slab floats in a dark space, lit and with a soft shadow and a color glow matched to the card. The page uses very little text.
- **Hero:** a poster paints instantly. The poster is a still rendered headlessly from the same Three.js scene, so the hand-off is seamless. After load and idle (or on first interaction), `src/home3d/scene.js` lazy-loads Three.js (~130 KB gzipped, its own chunk). The real-time slab is built from two rounded acrylic halves (transmission, clearcoat), the photo insert, a branded back, and a view-dependent glare. It floats, follows the pointer, and tilts with device orientation when the browser sends it without asking. It never shows a permission prompt.
- **Software GL:** real-time mode only runs on a hardware GPU. Software GL (SwiftShader/llvmpipe) stays on the poster. Add `?force3d=1` to force it, for testing and recordings.
- **Featured slabs:** arrows, swipe, or ←/→ cycle six featured slabs (Pokémon + One Piece). The slab spins once and the glow color shifts.
- **Scroll:** scroll moves the slab and drives the sections:
  - Cleaning: a light sweep.
  - Pre-grading: an exploded view with gold centering guides.
  - Restoration: the slab turns to the back.
  - Shop.
  - Contact.
- **Reduced motion:** a static poster hero with no scroll motion.
- **Rebuild assets:**
  - `python3 scripts/build-home3d.py` builds the textures, colors and logo.
  - Then `npx vite build`, serve `dist/`, and run `node tests/home3d-render.mjs`. This makes transparent posters from `?render=<id>`.
  - Then `python3 scripts/posters-home3d.py` and `npx vite build` again.
- **Tests:** `node tests/home3d.mjs` takes screenshots at 390x844, 844x390 and 1280x800, plus reduced motion. `node tests/home3d-record.mjs` makes the recordings.
