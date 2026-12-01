# Oblivion (classic)

Modding The Elder Scrolls IV: Oblivion (original Gamebryo release) in this repo.

For the Unreal remaster, see [oblivion-remastered](../oblivion-remastered).

## Prerequisites

| Tool | Role |
|------|------|
| Oblivion (+ SI/KotN if you depend on them) | Base game |
| **TES Construction Set** | Official editor |
| **TES4Edit** | Inspect / edit plugins, cleaning, patches |
| **OBSE** (Oblivion Script Extender) | Required by many advanced mods |
| Mod Organizer 2 or Vortex | Deploy and manage load order |

Install the Construction Set against your Oblivion directory. Prefer MO2 for isolation and reproducible load orders.

## Initialize a mod

See [docs/initialize-mod.md](docs/initialize-mod.md). Copy `templates/basic-plugin` → `mods/<mod-name>`, then create the `.esp` in the Construction Set or TES4Edit.

## Script extender (OBSE)

For OBSE script functions and native `Data/OBSE/Plugins` DLLs, see [docs/script-extender.md](docs/script-extender.md). Launch with `obse_loader.exe` whenever scripts call OBSE commands.

## Develop

- Author under `mods/<mod-name>/Data/` with the plugin at the Data root.
- Oblivion uses compiled scripts (`.sco` under `Data/Scripts` when using OBSE workflows; CS compiles into the plugin for vanilla scripts).
- Keep meshes (`.nif`) and textures (`.dds`) on correct relative paths referenced by your records.
- Never set `Oblivion.esm` as the active file; always save into your own plugin.

## Test

1. Enable masters + your `.esp` in MO2.
2. Launch Oblivion (via OBSE launcher if needed).
3. Console (`~`): `coc ImperialCityMarketDistrict`, `player.additem <formid> 1`, `player.placeatme <formid>`.
4. Review Construction Set warnings; use TES4Edit to check for unintended ITMs/UDRs and clean if appropriate.
5. Confirm mesh/texture paths resolve (purple/missing assets mean bad paths or missing files).

## Run

1. Load order: `Oblivion.esm` → DLC masters → your plugins.
2. Launch through MO2 with OBSE enabled when your mod (or dependencies) need it.
3. Verify the plugin is active and content appears in-game.
