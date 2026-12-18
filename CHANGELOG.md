# Changelog

All notable changes to TerrainForge are documented in this file.

## [0.9.0] - Public Beta Release Preparation (2026-12-18)
- **Public Beta Packaging & Distribution:** Added Windows portable `onedir` PyInstaller spec (`packaging/terrainforge.spec`) and PowerShell build pipeline (`packaging/build_release.ps1`) producing `TerrainForge-v0.9.0-win64.zip` with SHA-256 checksum.
- **Runtime & Brand Assets:** Added frozen PyInstaller asset resolution (`ui/brand.py`), `--smoke-test` headless verification mode (`app.py`), and `None` stdio guards for GUI builds.
- **API Compliance & Hardening:**
  - Unified all outbound HTTP `User-Agent` headers to `TerrainForge/0.9.0 (Desktop; Dirt Town Terrain Converter)`.
  - Switched `fetch_osm_features_for_bbox()` and `fetch_osm_roads_for_bbox()` defaults to Overpass mirrors (`use_osm_map_api=False`) instead of hitting `api.openstreetmap.org/api/0.6/map.json` by default.
  - Added `250 MiB` LRU disk cache pruning to `TileCache`, enforced memory-only caching for `google_satellite`, and added `Help -> Clear Map Tile Cache...` (`clear_tile_cache()`).
  - Hardened `parse_kml_or_kmz()` with a `20 MiB` uncompressed size limit and rejection of `<!DOCTYPE` / `<!ENTITY` XML declarations.
- **Licensing & Attributions:** Added `LICENSE.txt`, `THIRD_PARTY_LICENSES.txt`, `packaging/PUBLIC_RELEASE_README.md`, and upgraded `Help -> About TerrainForge` with Public Beta notices and full geodata/OSS attributions.

## [0.8.3] - 2026-12-17
- Preserved short steep earth banks as cohesive clay while locking tall cliffs to rock.

## [0.8.2] - 2026-12-17
- Added Esri placeholder tile auto-fallback to lower-zoom imagery and location-aware coastal water/beaches.

## [0.8.1] - 2026-12-17
- Refined physics-matched steep-slope clay, subsurface soil thickness, undergrowth, and hillside tree retention.

## [0.8.0] - 2026-12-16
- Added multi-source online elevation fetching (USGS 3DEP 1 m LiDAR, Geoscience Australia 5 m LiDAR, Copernicus DEM GLO-30 COG, AWS Terrarium fallback).
- Added multi-tile LiDAR / ELVIS ZIP mosaic importer and interactive Open-Cut Pit / Quarry Carver with haul ramp and single-step undo/redo.

## [0.7.2] - 2026-12-16
- Normalized exported heightmap datum to ground-relative `0.0 m` (shifting water levels by `-low_m`).
- Stabilized `>= 36°` sheer slopes to `ROCK`/`QUARTZ` and tapered subsurface soil/mineral layers cleanly across steep cliffs.

## [0.7.1] - 2026-12-16
- Expanded recognition and surface detail to 15 global biome profiles, fixed arid canyon shadow classification, and decluttered Advanced mode into collapsible sections.

## [0.7.0] - 2026-12-16
- Introduced Hi-Vis Dark + Lime theme, persistent top bar, Simple/Advanced mode switcher, official vector brand logo/icon assets, and 6-layer deep excavation subsurface ore veins (`10 m` / `20 m` / `26 m`).

## [0.6.0 - 0.6.14] - 2026-12-14 to 2026-12-16
- Implemented *Dirt Town* `.toml` + PNG site exporter, pre-export compatibility validator, Overpass mirror fallback, road clipping/merging/T-junction joins, parking lots, polygon/linear water carving & levees, subsurface geological strata, motocross/dirtbike track rules, and satellite-driven biome adaptation.

## [0.5.0 - 0.5.5] - 2026-12-14
- Added North-up PyVista 3D terrain preview, procedural/material PBR terrain textures, batched 3D road/vegetation/tree overlays, and Ground Material prediction & interactive painting.

## [0.3.0 - 0.4.0] - 2026-12-13 to 2026-12-14
- Added interactive terrain sculpting brushes with `Ctrl+Z`/`Ctrl+Y` undo/redo and *Dirt Town*-compatible road, trail, tree, and vegetation recognition.

## [0.1.0 - 0.2.5] - 2026-12-13
- Built desktop shell, `.tforge.json` project persistence, multi-format raster/DEM importers, metric calibration, AWS Terrarium online DEMs, 16-bit PNG heightmap export, and interactive World Map Picker with KML/KMZ import.
