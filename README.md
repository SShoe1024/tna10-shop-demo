# That's Not A 10 — 3D shop entrance demo

Standalone demo of an interactive vendor-table shop for thatsnota10.com. Hosted at https://sshoe1024.github.io/tna10-shop-demo/.

This is **not** the live site and is **not** in the `SShoe1024/thats-not-a-10` repo. Do not publish it to thatsnota10.com without the CEO's approval.

## What it is

Tap **Shop** and the camera walks up to the table (about 3 seconds). Two 6 ft tables sit side by side wearing Scott's real show table cover (front drop `public/tablecover/front.webp`, tabletop `top.webp`; originals in `assets-src/tablecover/`).

- **Slabs table:** three Zion-style cases: Pokémon Slabs, One Piece Slabs, More Slabs.
- **Singles table:** three clear acrylic stair risers of toploaders (Pokémon Singles, One Piece Singles, More Singles). Riser size and layout follow `products.json` (up to 48 per category; leftover spots stay empty and centered). A small SINGLES placard sits on the table.
- **Scott** stands behind the tables as a still cutout from his booth photo (`assets-src/scott-booth-still.png`), standing fully behind the tables, cropped at the table top so his hands sit on the back edge. It is a flat billboard (no video, no depth warp). `?q=low` uses the same still (`scott/scott-still.webp`).
- **Backdrop** is Scott's own hall photo (`assets-src/hall-plate-scott-hires.png`, 4K master) as a camera-matched plate on a curved wall around the overview camera. The 3D floor is a shadow catcher only, so the tables sit on the photo's concrete. `hall/plate.webp` (2560 wide) is used on desktop, `hall/plate-lo.webp` (1600 wide) on phones and `?q=low`. The HDRI is used only for lighting and reflections.
- Bottom buttons (Slabs / Both / Singles) or tapping a table jump the camera between tables. Drag to look around, or tap a case to fly in and open that category's store grid. **Skip** goes straight to the store. Prices are "Price TBD", quantity is 1, and Add to cart is disabled. The DEMO badge stays on.

The slabs in the cases are photos of Scott's own inventory. Cert numbers and barcodes are blurred because this demo is public.

## Adding or replacing slab photos

1. Photograph the slab straight-on, well lit, with as little glare as possible. Crop tight to the slab front (the photo should show the real graded case and label).
2. Blur the cert number and barcode on the label so they are not readable. The demo is public — never ship a readable cert.
3. Save a compressed JPEG under `public/photos/`, around 360×604, aiming to keep all photos together under about 1.5 MB.
4. Add or edit an entry in `public/products.json`:

```json
{
  "id": "unique-slug",
  "category": "pokemon",
  "name": "Card name #number",
  "image": "photos/unique-slug.jpg",
  "price": "Price TBD"
}
```

`category` must be one of `pokemon`, `onepiece`, `more` (slabs, up to 9 each) or `pokemon_s`, `onepiece_s`, `more_s` (singles; riser layout is driven by how many entries you add). Singles photos go in `public/photos/singles/` as ~600px-tall WebP, tightly cropped to the card front. A crop helper is `scripts/process-singles.py`. Fewer than 9 are laid out centered (4 becomes a 2×2, 7 becomes 3-2-2) with empty gaps — they are not filled with placeholders.

A helper that crops, straightens, lightly color-corrects, and re-blurs cert areas lives at `scripts/process-slabs.py` (edit the source list in that file if the input photos change).

## Build and test

```bash
npx vite build && cp dist/index.html shop-demo.html
# public/ (HDRI, products.json, photos) is copied into dist/ automatically
python3 -m http.server 8765 --bind 127.0.0.1 --directory dist
node test.mjs   # Playwright + /usr/bin/google-chrome; writes shots/
```

GitHub Pages publishes from `SShoe1024/tna10-shop-demo` (the built `dist/` contents on `main`).

## Regenerating Scott and the hall plate

```bash
# new still of Scott (hands-on-table booth photo at assets-src/scott-booth-still.png)
python3 scripts/build-scott-still.py
# needs python3, rembg, numpy, scipy, opencv-python-headless, pillow
# then tune size/placement in src/main.js (SCOTT_H, SCOTT_Z, SCOTT_Y0) or with URL knobs sh/sz/sy/sx
# new hall photo: replace assets-src/hall-plate-scott-hires.png (16:9), then
python3 scripts/build-hall-plate.py
npx vite build
```

URL tuning knobs: `?q=low|high`, `plate=hi|lo`, `pw`, `py`, `pfov`, `hor`, `bg`, `sh` (Scott height in metres), `sz`, `sy`, `sx`.
