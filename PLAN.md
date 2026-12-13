# Plan

Working plan for Terrain Mapping. The README covers what the project *is*; this file covers what to do next, in order, and why.

Each task lists a **learning goal** so the point stays on understanding, not just getting output.

---

## How to use this file

- Work top to bottom. Phases build on each other.
- Tick a box when the task is merged to `main`.
- One task ≈ one branch ≈ one or a few commits.
- If you learn something non-obvious while doing a task, add a line under **Notes** at the bottom.

## Conventions

### Branches
`<type>/<short-name>` — e.g. `fix/gitignore`, `feat/landsat-scaling`, `doc/plan`.

### Commit messages
Keep the prefix style already in the history:

| Prefix | Use for |
|---|---|
| `FEAT:` | new capability |
| `ENH:` | improvement to an existing capability |
| `FIX:` | bug fix |
| `REF:` | restructuring with no behaviour change |
| `DOC:` | README, PLAN, docstrings, comments |
| `CHORE:` | gitignore, requirements, tooling |

Format: `PREFIX: imperative summary under ~60 chars`, then a blank line and a short *why* if it isn't obvious.

### Documentation rule
When a task changes behaviour, update the README section for that script in the same branch.

---

## Phase 0 — Housekeeping

Small fixes so the repo is a clean base.

- [ ] **Fix `.gitignore`** — the last line `data_ingestion/raw__pycache__/` is two entries merged together. Split into `data_ingestion/raw/` and `__pycache__/`.
  *Learn:* how gitignore patterns match (leading `/`, trailing `/`, `**`). Check with `git check-ignore -v <path>`.
- [ ] **Rename `readme.md` → `README.md`** (`git mv`). GitHub shows either, but uppercase is the convention.
- [ ] **Pin versions in `requirements.txt`** (`pip freeze | grep -iE 'rasterio|numpy|matplotlib|pyvista'`).
  *Learn:* why unpinned deps break reproducibility.
- [ ] **Make `meta_data.py` output readable** — values are written with no separator; write one `label: value` per line.

## Phase 1 — Correctness of the science

The scripts run, but some outputs aren't physically right yet. This phase is the most valuable for learning remote sensing.

- [ ] **Apply Landsat C2 L2 scale factors** before computing NDVI / RGB.
  SR bands are stored as integers: `reflectance = DN * 0.0000275 - 0.2`. The offset means raw-DN NDVI ≠ true NDVI.
  *Learn:* read the `MTL` file you already have; find the scale/offset fields there.
- [ ] **Mask invalid pixels** — fill value `0` and saturated pixels, using the `QA_PIXEL` band (clouds, cloud shadow, water bits).
  *Learn:* bitwise flags (`(qa >> bit) & 1`).
- [ ] **Clip NDVI to [-1, 1]** and set the colour bar range explicitly (`vmin=-1, vmax=1`) so maps from different dates are comparable.
- [ ] **ΔNDVI alignment check** — before subtracting, assert both rasters have the same CRS, transform and shape. The two scenes are from different satellites (L8 vs L9) and ~6 months apart; note that seasonal change is in the signal.
  *Learn:* why two rasters with the same shape can still be misaligned; what `rasterio.warp.reproject` does.
- [ ] **Use a diverging colour map centred on 0 for ΔNDVI** (`RdBu` / `TwoSlopeNorm`) and give it a correct title/label.
- [ ] **DEM nodata handling** — `np.nan_to_num` turns nodata into `0`, which equals the *minimum* elevation after normalising, so holes look like valleys. Decide: keep NaN (PyVista can hide them) or fill with interpolation.

## Phase 2 — Structure

Move from "scripts that run on import" to "functions you can reuse". Do this *after* Phase 1 so you're restructuring code you already trust.

- [ ] **Replace the `NDVI_1` / `NDVI_2` classes in `del_ndvi.py` with one function** `compute_ndvi(red_path, nir_path)`. The classes are used as namespaces and run at import time.
  *Learn:* difference between class bodies and functions; why import-time side effects hurt.
- [ ] **Add `if __name__ == "__main__":`** to every script so importing (e.g. `dem_norm` into `3D_mesh.py`) doesn't also plot or print.
- [ ] **Pull paths into one place** — a small `config.py` with the input folder and scene IDs, so you stop editing every file when data changes.
- [ ] **Run from the repo root** instead of requiring `cd data_ingestion` (build paths with `pathlib.Path(__file__).parent`).
- [ ] **Save outputs** to `data_ingestion/processed/` (already gitignored) as GeoTIFF via rasterio, not just `plt.show()`.
  *Learn:* writing a raster with the source profile so CRS/transform are preserved.

Target layout at the end of Phase 2:

```
data_ingestion/
├── config.py
├── io.py            # read bands, write rasters
├── indices.py       # ndvi, delta_ndvi
├── dem.py           # load, clean, normalise
├── composite.py     # rgb
├── mesh.py          # 3D grid
└── metadata.py
```

(Rename freely — the point is grouping by responsibility.)

## Phase 3 — Coordinate-aware terrain

Matches the first open item in the README roadmap.

- [ ] **Build the mesh in real units** — use the DEM's affine transform to get x/y in degrees, then reproject to a metric CRS (UTM zone for 21°N 83°E is EPSG:32644) so x, y and z are all metres.
  *Learn:* geographic vs projected CRS; why vertical exaggeration is only meaningful once units match.
- [ ] **Replace 30× magic number** with exaggeration computed from real units (start at 1×, then tune).
- [ ] **Check overlap** between the DEM tile (`n21_e083`) and the Landsat scene (path 141 row 045) — print both bounds in the same CRS.

## Phase 4 — Texture mapping

- [ ] **Reproject + resample Landsat RGB onto the DEM grid** (`rasterio.warp.reproject` with the DEM's transform).
- [ ] **Drape RGB onto the mesh** in PyVista (per-point RGB scalars or texture coordinates).
- [ ] **Drape NDVI** as an alternative scalar layer.
  *Learn:* resampling methods (nearest vs bilinear) and when each is right.

## Phase 5 — Library (later)

- [ ] `pyproject.toml`, package name, `pip install -e .`
- [ ] Docstrings on public functions
- [ ] A few tests with `pytest` on tiny synthetic arrays (e.g. NDVI of known values, normalisation range)
- [ ] Example notebook or script in `examples/`

---

## Notes

<!-- Things learned along the way. One line each, newest at top. -->
