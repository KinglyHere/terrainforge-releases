# TerrainForge v0.9.0 (Public Beta)

**Real-World Geographical Terrain & Site Generator for *Dirt Town***

TerrainForge lets you pick any location on Earth (or import your own GeoTIFF / LiDAR DEMs and Google Earth `.kml`/`.kmz` files), sculpt terrain or carve open-cut quarries, automatically detect roads, water, vegetation, and ground materials, and export ready-to-play custom Sites for *Dirt Town*.

---

## Download & Run (Windows Portable `.zip`)

1. Download **`TerrainForge-v0.9.0-win64.zip`** from the **Releases** page.
2. Right-click the `.zip` and choose **Extract All...** to a normal folder (for example `C:\Games\TerrainForge\` or `D:\Tools\TerrainForge\`).
   - **Important:** Do not run `TerrainForge.exe` directly from inside the `.zip` preview window; extract the entire folder first so `TerrainForge.exe` can load its `_internal\` libraries.
3. Double-click **`TerrainForge.exe`** to launch.

### Windows SmartScreen Notice
Because this Public Beta is an unsigned community freeware build, Windows Defender SmartScreen may display *"Windows protected your PC"*. To run it:
- Click **More info** -> **Run anyway**.
- You can verify your download against the published `.sha256` checksum on the release page (`Get-FileHash TerrainForge-v0.9.0-win64.zip -Algorithm SHA256`).

---

## Quick Start

1. **Pick a Location:** In the **World Map Picker** tab, search a place name or coordinates (`lat, lon`), or import a `.kml`/`.kmz` pin/polygon.
2. **Frame Your Site:** Choose a *Dirt Town* site size (`128 m` to `1024 m`) inside the lime box and click **Capture Site (Satellite + 3D)** (automatically fetches satellite imagery plus USGS 1 m LiDAR in the US, Geoscience Australia 5 m LiDAR in Australia, or Copernicus 30 m DEM worldwide).
3. **Preview & Edit:** Inspect the 3D terrain, sculpt with brushes, or use the **Open-Cut Pit / Quarry Carver** to dig custom benches and haul ramps.
4. **Recognize Features:** Run **Roads & Foliage AI** to extract roads, trails, water bodies, trees, and subsurface ground materials.
5. **Install to *Dirt Town*:** Click **INSTALL TO DIRT TOWN** (or export to a folder of your choice) and load the site inside *Dirt Town*.

---

## Where *Dirt Town* Sites Are Installed

On Windows, *Dirt Town* stores local custom sites in your Steam user folder under:

```text
%APPDATA%\Dirt Town\<SteamUserID>\sites\<site_name>\
```

TerrainForge automatically detects existing *Dirt Town* `sites` folders when available and prompts before overwriting an existing site.

---

## Known Beta Notes

- ***Dirt Town* Early Access Compatibility:** *Dirt Town* is actively evolving in Early Access (`0.2.0`). Exported `.toml` site schemas and terrain layers are based on *Dirt Town 0.2.0* site layouts, and future game updates may change site format expectations. Always keep backups of important custom sites.
- **Online Map & DEM Availability:** Free public tile and elevation servers (Esri, OpenStreetMap Overpass, USGS, Geoscience Australia, Copernicus, AWS) may occasionally throttle or time out during heavy load. If a source fails, retry shortly or import local GeoTIFF / LiDAR `.zip` tiles directly.
- **Tile Cache Management:** Downloaded map tiles (excluding Google Satellite, which is never cached to disk) are stored temporarily up to `250 MiB`. Use **Help -> Clear Map Tile Cache...** anytime to wipe cached tiles.

---

## Reporting Bugs

If you encounter a bug or export issue during the Public Beta, please open an issue on the Releases repository and include:
1. **TerrainForge version** (`v0.9.0`) and **Windows version** (e.g., Windows 11 24H2).
2. **Steps to reproduce** (location/coordinates, site size, or input file format).
3. **Log output** from the bottom **Log Console** (`View -> Toggle Log Console`).
4. **Screenshots** of the 2D/3D viewport or any error dialog (never include personal API keys).

---

## License & Attributions

- **License:** TerrainForge is proprietary freeware for personal and community *Dirt Town* map creation (see `LICENSE.txt`).
- **Source Code:** [KinglyHere/terrainforge](https://github.com/KinglyHere/terrainforge) *(Source-Available / All Rights Reserved for public viewing and personal inspection only).*
- **Third-Party Open-Source Software & Geodata:** Uses Qt/PySide6 (LGPL-3.0-only, dynamically linked in `_internal/`), GDAL/Rasterio, PROJ/PyProj, PyVista/VTK, OpenCV, NumPy, SciPy, and Pillow, alongside OpenStreetMap (ODbL), USGS 3DEP, Geoscience Australia (CC BY 4.0), Copernicus DEM GLO-30, AWS Terrarium, and Esri World Imagery. See `THIRD_PARTY_LICENSES.txt` for full notices.
