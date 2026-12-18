# Changelog

All changes compared to "Creative Mode" 1.0.0 by Caio Raphael
(`original/creative_mode.js`, identical to
https://github.com/JannisX11/blockbench-plugins/tree/master/plugins/creative_mode).

## 1.0.0 (2026-12-18), Creative Mode Plus

### Identity
- New plugin ID `creative_mode_plus`, title "Creative Mode Plus", authors "Caio Raphael, Steffen Bahrmann".
- All internal IDs carry the new prefix, so both plugins can be installed side by side:
  tool `creative_mode_plus_tool`, settings `creative_mode_plus_*`, keybindings `creative_mode_plus_navigate_*`,
  project property `creative_mode_plus_hotbar`, local storage key `creative_mode_plus_help`.
- `min_version` raised to 5.0.0 (uses `Group.selected` as an array and the `groups` undo aspect of Blockbench 5).
- Copyright and modification notice (GPL-3.0 section 5a) at the top of the file.

### Controls
- Left click places, right click removes (swapped compared to the original).
- Middle click picks the cube or top level group under the crosshair into the current slot.
- Hotbar with ten slots: keys 1 to 9 and 0, scroll wheel moves exactly one slot per notch.
- Slots reference templates in the model and are saved with the project.
- Groups are placed and removed as a whole.
- Collection on slot 0: Shift + middle click spans an area between two corners (orange preview),
  Shift + Ctrl + middle click adds or removes single parts (red outline). X clears it, Del deletes its parts from the model.
- R / Shift + R rotates, F / Shift + F tilts, M mirrors the part before placing.
- Hotbar templates and collection parts are protected from right click removal.
- Esc first discards a pending area corner, then leaves the tool.

### Interface
- Hotbar with texture previews at the bottom of the viewport, label with name, rotation, tilt and mirror state.
- Key overview at the top right of the viewport, H toggles it (remembered across sessions).
- All texts in English, German when Blockbench runs in German (`Language.addTranslations` and `tl()`).

### Technical
- Blockbench 5: movement runs on its own 16 ms timer instead of wrapping `window.animate`, and scales with elapsed time.
- The viewport canvas is taken from `Preview.selected` instead of the first canvas in the document.
- The orbit target is moved in front of the camera before turning, so the camera no longer circles a distant point.
- After placing, only the new parts are redrawn (`Canvas.updateView` instead of `Canvas.updateAll`).
- On unload all event listeners, timers, the overlay canvas, outlines, the project property and the tool are removed.
