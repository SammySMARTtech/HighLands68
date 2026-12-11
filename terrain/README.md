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

## Notes

- GitHub does not preview HTML files — download and open locally to view.
- This is the same real-world elevation used for the battle of Ia Drang
  (November 1965); candidate heightfield for the game's fBm terrain replacement.
