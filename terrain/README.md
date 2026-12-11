# Ia Drang Valley — Real-World 3D Terrain

Real-DEMs terrain for **Highlands '68**, generated with the
[Geo-3D-Terrain skill](https://github.com/chwang9/geo-3d-terrain-skill2.0) (v3.1.1).

## Coverage

| | |
|---|---|
| Location | Ia Drang Valley / LZ X-Ray area, Central Highlands, Vietnam |
| Center | 13.5850° N, 107.7500° E |
| Extent | 7.12 km × 7.12 km |
| Elevation | 199 – 341 m (real DEM, 9.3 m/px grid, 768×768) |
| Imagery | Esri satellite, source z17 (1.16 m/px), 2560×2560 texture, hillshade baked |
| Runtime | Three.js embedded in the HTML — fully offline, single file |

## Files

- **`ia_drang_terrain.html`** (~6.1 MB) — open in any modern browser. Fully
  self-contained: terrain mesh, satellite texture, and Three.js runtime are
  embedded. Includes measuring tools, elevation profiles, and GLB export.
- **`terrain.json`** (~4.7 MB) — intermediate data (DEM grid + texture + meta),
  used to re-render HTML with different vertical exaggeration:
  `python scripts/generate_html.py --data terrain.json --out out.html --exaggeration 5`
- **`check.png`** — headless render verification screenshot
  (`ok: true, hasCanvas: true, loadingHidden: true, errors: []`).

## Game integration

`../game/index.html` is the full Highlands '68 game with this terrain merged in:

- The real DEM (resampled to a 384×384 int16 grid, embedded as base64) is added
  as a relief layer inside the game's `heightAt()` — sampled at 4× horizontal
  scale with ±5 m playable amplitude, so all mission features (trails, LZs,
  paddies, river, trenches) keep working on top of real Ia Drang topography.
- LZ flatten zones now anchor to the real terrain height.
- The real satellite image (1280×1280 JPEG) modulates the terrain's vertex
  colors at 50%, blended with the game's palette cues (trail dirt, paddy mud).
- Verified in-game headlessly (see `../game/verification/`): player ground-snap
  matches `groundY()`, no console errors, satellite coloring and distant hills
  render correctly.

## Notes

- GitHub does not preview HTML files — download and open locally to view.
- This is the same real-world elevation used for the battle of Ia Drang
  (November 1965); candidate heightfield for the game's fBm terrain replacement.
