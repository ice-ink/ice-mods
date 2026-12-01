# Morrowind

Modding The Elder Scrolls III: Morrowind in this repo.

## Prerequisites

| Tool | Role |
|------|------|
| Morrowind (GOTY recommended) | Base game |
| **TES Construction Set** | Official editor (ships with the game / free with MW) |
| **TES3Edit** | Inspect / edit plugins, conflict resolution |
| **Morrowind Code Patch** | Stability / engine fixes (strongly recommended) |
| **MGE XE** | Graphics extender; common baseline for modern setups |
| **MWSE-Lua** | Script extender (Lua) for advanced mods |
| Mod Organizer 2 or Vortex | Deploy and manage load order |

Install the Construction Set so it can find your Morrowind install. Prefer launching the game and tools through MO2 so your load order matches what you test.

## Initialize a mod

See [docs/initialize-mod.md](docs/initialize-mod.md). Short version: copy `templates/basic-plugin` into `mods/<mod-name>`, fill in `mod.json`, create the `.esp` in the Construction Set or TES3Edit.

## Script extender (MWSE-Lua)

For Lua event hooks, UI, and logic beyond Construction Set scripting, see [docs/script-extender.md](docs/script-extender.md). Launch through MGE XE / MWSE when testing MWSE mods; ship `MWSE/mods/.../main.lua` alongside any `.esp` you need.

## Develop

- Keep sources under `mods/<mod-name>/Data/` (plugin + `Meshes`, `Textures`, `Icons`, `Sounds`, `Scripts` as needed).
- Morrowind scripts are plain text (`.txt` in Construction Set workflows / compiled into the plugin). Prefer editing scripts in the CS.
- Deploy the `Data` contents into an MO2 mod (or the game `Data` folder) before testing.
- Do not edit vanilla masters in place; always work in your own plugin.

## Test

1. Enable only your plugin (plus required masters: `Morrowind.esm`, and Tribunal/Bloodmoon if used).
2. Launch via MO2 → Morrowind.
3. Console (`~`): `coc "Seyda Neen"` or travel to a cell you changed; `player->AddItem "item_id" 1` for items.
4. Check Construction Set warnings when saving; fix missing meshes/textures paths.
5. Use TES3Edit to confirm your records and that you did not accidentally dirty-edit masters.

## Run

1. Sort / enable plugins in MO2 or Vortex (`Morrowind.esm` first, then Tribunal/Bloodmoon, then your `.esp`).
2. Launch with MCP / MGE XE / MWSE as your profile requires.
3. Confirm the plugin appears in the Data Files list (or is active in MO2) and that in-game content loads.
