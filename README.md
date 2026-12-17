# Model Ship Builder

A Windows desktop app that turns a ship hull (IGES / STEP / STL) into a printable model-ship kit: hull segments with bevelled tenon joints, sized walls and infill, laser-cut acrylic plates, deck tiles, and optional propulsion, steering and stand parts, with a report and a bill of materials.

This repository holds the **releases** only.

## Download and run

1. Open [Releases](../../releases/latest) and download `ModelShipBuilder-<version>-win64.zip`.
2. Unzip it anywhere you can write to (for example `Documents` or `D:\Apps`); not `C:\Program Files`, since the app updates its own folder.
3. Run `ModelShipBuilder\ModelShipBuilder.exe`.

Projects and outputs are kept in `Documents\ModelShipBuilder`, outside the program folder.

## Updates

The app checks this repository's latest release when it starts. When a newer version exists, the version button next to the title turns orange; open it and choose **Install and restart**. The app downloads the zip, checks its SHA-256 against `latest.json`, swaps in the new version and restarts. The previous version is kept beside it as `ModelShipBuilder.old`, and your projects are not touched.

Each release carries two files: the zip and `latest.json` (version, file name, SHA-256, size, date, notes).

## Examples (from 1.2.0)

Step 1 of the app has **Open an example…**: it creates a project with the hull, the settings and the placed modules, ready to build.

| Example | Hull | Modules |
|---|---|---|
| KCS container ship, single screw | KCS_hull_SVA.igs, 1500 mm model | KP458 prop file (×0.5) as a stand-in, automatic placement |
| KVLCC2 tanker | as-designed 1:213.3 model hull with a 15° shaft boss | KP458 Ø90 mm prop, 15° shaft and rudder at the model's design position |
| DTMB 5415, twin screw | 5415.igs, 1500 mm model | 5415M arrangement scaled: twin props on V-brackets, twin raked rudders |

### Sources and credits

- **KCS** (KRISO Container Ship) and **KVLCC2** (KRISO VLCC): hull forms by KRISO, distributed for the SIMMAN 2008 and Tokyo 2015 CFD workshops.
- **DTMB 5415**: hull form from the SIMMAN 2014 workshop. The twin-screw arrangement follows MARIN report 23848-1-SMB, fig. F2.
- **KP458**: KRISO's propeller for the KVLCC2.

These benchmark geometries belong to their original publishers. They are included here only as examples for building research models.
