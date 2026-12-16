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
