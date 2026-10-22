This guide walks through generating scenery for [FlightGear](https://www.flightgear.org/) with OSM2XP. It is the FlightGear counterpart of the X-Plane [Quick Start](https://github.com/32kda/osm2xp/wiki/Quick-Start) guide.

## Before you start

* Install Java 11 or newer - OSM2XP 4.7+ requires Java 11.
* OSM2XP builds on top of FlightGear terrain but does not create it. When terrain is needed (building elevation probing, airfield BTG patching or forests) it automatically downloads the BTG tiles for the input area from the FlightGear TerraSync mirrors. If **FlightGear scenery path** points at a scenery root that already contains those tiles, they are copied from there instead of being downloaded, which saves bandwidth and generation time.
* Get an OSM extract for the area of interest, e.g. from [bbbike.org](https://extract.bbbike.org/).
* Optionally, have an existing FlightGear scenery folder and the `fgelev` utility ready. `fgelev` is only needed for terrain formats that cannot be read in-process; the default BTG terrain is read by OSM2XP itself.

## Generating scenery

0. Edit/elaborate the area of interest on the OSM site first if needed.
1. Launch OSM2XP and choose **FlightGear Mode** from the toolbar **Modes** menu.
2. On the **Scenery** tab, set **Scene file** to your OSM `.pbf` (use **Browse** or paste the path) and adjust **Scene name** - the generated folder will use this name.
3. Go to the **FlightGear Sim** tab and set **FlightGear scenery path** to the root of an existing FlightGear scenery installation (the folder containing `Terrain/`, `Objects/`, ...). The terrain tiles needed for the run are taken from there when present, otherwise downloaded from the configured TerraSync mirrors. Original tiles are cached in `source_tiles` in the working folder (falling back to the input folder, then the OS temp folder) and reused on later runs. The **fgelev executable** field is optional and only used for terrain that cannot be read in-process.
4. On the **FlightGear Buildings** tab:
   * **Generate buildings (OSMBuildings shader)** writes buildings as a `BUILDING_LIST` rendered by FlightGear's OSMBuildings shader. Rectangular and near-rectangular footprints are supported directly; complex shapes fall back to 3D objects or are skipped.
   * **Place buildings at terrain elevation** probes the terrain so building bases follow the ground.
   * Adjust the building size/level thresholds, footprint deviation and roof shape ratios if the defaults do not suit your area.
5. On the **FlightGear 3D Objects** tab enable what you need:
   * **Generate 3D objects (by rules)** - objects matched by the OSM tag rules in the *objects rules* section (lighthouse, water tower, wind turbine and crane are configured by default).
   * **Generate buildings by size** - substitutes a prefab model whose footprint best matches the OSM building.
   * **Generate chimneys**, **Generate cooling towers**, **Generate silos**, **Generate tanks/gasometers** - special objects chosen by height or diameter.
6. The **FlightGear Power Lines** tab places shared pylon models along `power=line` / `power=minor_line` ways. Only pylons are generated for now; wires are not rendered.
7. The **FlightGear Airfields** tab can generate airports and patch the terrain:
   * **Generate airfields (apt.dat)** - writes `NavData/apt/<ICAO>/apt.dat` per airport.
   * **Patch BTG terrain** - bakes runways, taxiways, aprons and the grass skirt into the terrain tiles (experimental).
   * **Cut intersecting terrain (experimental)** - cuts a hole in the terrain and fills it with a flat airfield plate connected by a skirt.
   * **Ignore existing** - skips airports already present in the downloaded terrain.
   * Use the exclusion list to skip specific ICAO codes.
8. The **FlightGear Forests** tab scatters trees into the terrain BTG for OSM forest areas by setting the mean tree spacing. This is highly experimental, can be slow and can produce large scenery folders.
9. Click **Build** (hammer icon) on the toolbar. When generation finishes the scenery folder appears next to the input `.pbf` file.

## Installing the generated scenery

The output folder contains, among other things:

* `Objects/<band>/<bucket>/` - `.stg` scenery scripts with `BUILDING_LIST`, `OBJECT_SHARED_AGL` and `LINE_FEATURE_LIST` entries.
* `Models/` - the bundled 3D models (`.ac`) and their textures referenced by the `.stg` files.
* `NavData/apt/<ICAO>/apt.dat` - the generated airports.
* `Terrain/` - the terrain tiles for the generated area (present when terrain preparation ran, which is the default).

Copy `Objects/`, `Models/`, `NavData/` and `Terrain/` into a FlightGear scenery root, or use the generated folder itself as a scenery root. The `Terrain/` folder contains the tiles for the generated area - downloaded or copied from your scenery path, and patched when airfield patching was enabled - so terrain is not missing inside that area. Buckets outside it still come from another terrain source, so keep TerraSync or `$FG_ROOT/Scenery` **after** this root in the search order. Then add the root via `--fg-scenery`, the `FG_SCENERY` environment variable or the FlightGear Launcher, and let the navigation cache rebuild.

See the full [FlightGear scenery installation guide](https://github.com/32kda/osm2xp/blob/master/docs/flightgear-scenery-installation.md) for details, including `apt.dat` handling, `fgelev` and troubleshooting.

## Notes and limitations

* Buildings are rendered through the OSMBuildings shader; only rectangular / near-rectangular footprints are supported directly.
* Power lines are pylons only - no wires yet.
* Roads and railways use `LINE_FEATURE_LIST`, which requires the VPB (WS3.0) terrain (FlightGear 2020.3+); they are ignored on legacy WS2.0 tiles.
* Airfield terrain patching and forests are experimental and may produce terrain artifacts ("sawtooth"), large folders or long generation times.
* OSM2XP can only use data present in the OSM map, so expect generic rather than exact results.

## Further reading

* [X-Plane Quick Start](https://github.com/32kda/osm2xp/wiki/Quick-Start)
* [Generating airfields](https://github.com/32kda/osm2xp/wiki/Airfield-Generation)
* [OSM2XP directory structure](https://github.com/32kda/osm2xp/wiki/OSM2XP-directory-structure)
* [FlightGear scenery installation](https://github.com/32kda/osm2xp/blob/master/docs/flightgear-scenery-installation.md)
