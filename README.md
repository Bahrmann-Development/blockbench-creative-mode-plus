# Creative Mode Plus for Blockbench

Build models in [Blockbench](https://www.blockbench.net) the way you build in Minecraft creative mode:
fly through the scene with WASD, place cubes and whole groups with the mouse, pick parts into a hotbar,
copy whole areas and rotate, tilt or mirror them before placing.

## Origin and thanks

Creative Mode Plus continues the plugin
[Creative Mode](https://github.com/JannisX11/blockbench-plugins/tree/master/plugins/creative_mode)
by **Caio Raphael**. Many thanks to him for the idea and the original code. The original also contains
parts of "WASD Controls" by JannisX11 and caioraphael1. The unchanged original is kept in `original/`,
all changes are listed in [CHANGELOG.md](CHANGELOG.md).

The extension was made while building the voxel buildings for the game Humanistan.

## Installation

1. Download `creative_mode_plus.js`.
2. In Blockbench open File > Plugins, click the "Load Plugin from File" icon and select the file.
3. Requires Blockbench 5.0 or newer, desktop or web.

Once the plugin is accepted into the Blockbench plugin store, it can be installed from File > Plugins > Available.
Creative Mode Plus can be installed next to the original Creative Mode, but both use T as default key.
Change one of them in the keybindings if you keep both.

## Usage

Select a cube or group, then press **T** (or Tools > Creative Mode Plus). The selected part goes into the current slot.
The mouse turns the camera, the crosshair marks the target. **Esc** or **T** leaves the tool.

| Key | Action |
| --- | --- |
| W A S D | move |
| Q / E | down / up |
| Shift / Alt | faster / slower |
| Left click | place the part of the current slot on the face under the crosshair |
| Right click | remove the cube or top level group under the crosshair |
| Middle click | pick the part under the crosshair into the current slot |
| Shift + middle click | area: corner 1, then corner 2, everything inside goes into the collection |
| Shift + Ctrl + middle click | add a single part to the collection, or remove it |
| X | clear the collection |
| Del | delete all parts of the collection from the model |
| 1 to 9, 0 | select a slot (0 is the collection) |
| Scroll wheel | next / previous slot |
| R / Shift + R | rotate by 90 degrees |
| F / Shift + F | tilt forward / back |
| M | mirror left / right |
| H | show or hide the key overview |
| Esc | discard corner 1 of an area, otherwise leave the tool |

Slots point to templates in the model and are saved with the project. Templates in the hotbar and parts
of the collection are protected from right click removal. Camera sensitivity and speed are in
File > Preferences > Settings > Preview, the movement keys in the keybindings.

## Known limitations

- Parts are placed next to existing cubes only, not into empty space and not onto meshes.
- R, F, M, X, H, Del and the number keys are fixed. The key overview always shows the default keys.
- Cubes with uneven rotations or scales can end up with an offset.
- Ctrl + S does not work while the tool is active, leave the tool first.
- The hotbar of the original plugin is not carried over, slots start empty.

## License

GNU General Public License version 3 only (GPL-3.0-only), see [LICENSE](LICENSE), like the original plugin.

Copyright (C) 2024 Caio Raphael, Copyright (C) 2026 Steffen Bahrmann.

## Deutsch

Creative Mode Plus erweitert das Blockbench-Plugin "Creative Mode" von Caio Raphael: Bauen wie im
Kreativmodus von Minecraft, mit Hotbar, Bereichsauswahl, Drehen, Kippen und Spiegeln. Installation über
Datei > Plugins > Plugin aus Datei laden. Läuft Blockbench auf Deutsch, erscheinen Tastenübersicht,
Meldungen und Einstellungen auf Deutsch. Lizenz: GPL-3.0-only.
