# Swap-in photo guide — scoutmapping.com (Design 3, Editorial Journey)

The live site uses 7 placeholder showcase photos in the `img/` folder. To use your own real shots,
replace a file in `img/` with a photo that has the **same file name**, then commit/push to the
`mlang56277-debug/scoutmapping-site` repo (DigitalOcean redeploys automatically). Keeping the same
name means no HTML changes are needed.

Each photo on the page carries a `data-swap-slot` attribute so you can find it in `index.html`.

| Slot (`data-swap-slot`) | Where it appears | File in `img/` | Current size |
|---|---|---|---|
| `hero` | Large photo on the right of the split hero ("Perspective from Above.") | `hero-aerial-mapping.jpg` | 1280x720 |
| `journey1` | Step 01 — "Capture with Precision" | `showcase-drone-field.jpg` | 1152x864 |
| `journey2` | Step 02 — "Process into Reality" | `extra-3d-terrain-model.jpg` | 1152x864 |
| `journey3` | Step 03 — "Explore in ScoutTract" | `showcase-3d-inspection.jpg` | 1152x864 |
| `slider-bottom` | Before/after slider — bottom (starting) image | `showcase-outdoor-field.jpg` | 1152x864 |
| `slider-top` | Before/after slider — top (revealed) image | `extra-stockpile-site.jpg` | 1152x864 |
| `ed1` | Gallery — round crop, "Vertical Facade Inspections" | `extra-facade-inspection.jpg` | 1152x864 |
| `ed2` | Gallery — arch crop, "Contextual Site Mapping" | `hero-aerial-mapping.jpg` (same file as hero) | 1280x720 |

Notes
- `ed2` reuses the hero file. To give it its own photo, save it as e.g. `img/gallery-aerial.jpg` and change
  the `src` on the `<img ... data-swap-slot="ed2">` tag in `index.html`.
- Landscape photos (4:3 or 16:9), at least ~1200 px wide, look best. Photos are cropped to fill
  (`object-fit: cover`), so keep the subject near the center.
- Use `.jpg` files. If you switch to `.png`/`.webp`, update the matching `src` in `index.html`.
- Keep file sizes reasonable (under ~600 KB each) so the page stays fast on phones.

Rollback: the previous scoutmapping.com site is tagged `backup-pre-design3-20261218` in the repo.
