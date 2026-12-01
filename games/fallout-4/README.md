# Fallout 4

Modding Fallout 4 in this repo.

## Prerequisites

| Tool | Role |
|------|------|
| Fallout 4 (PC) | Base game |
| **Creation Kit** (Steam: “Fallout 4: Creation Kit”) | Official editor |
| **FO4Edit** | Inspect / edit / clean plugins (xEdit `-fo4`) |
| **F4SE** | Fallout 4 Script Extender |
| Mod Organizer 2 or Vortex | Deploy and manage load order |
| Optional: Material Editor, NifSkope, Archive2 / BAE | Materials, meshes, BA2 archives |

Enable loose files if needed (`bInvalidateOlderFiles=1` in `Fallout4Custom.ini` under `[Archive]`) — MO2 often handles this. Extract CK scripts so Papyrus compilation works.

## Initialize a mod

See [docs/initialize-mod.md](docs/initialize-mod.md). Copy the template; create `.esp` / `.esl` in the Creation Kit or FO4Edit.

## Script extender (F4SE)

For F4SE Papyrus natives and `Data/F4SE/Plugins` DLLs, see [docs/script-extender.md](docs/script-extender.md). Launch with `f4se_loader.exe`; update F4SE after every Fallout 4 patch.

## Develop

- Project root: `mods/<mod-name>/Data/` with the plugin at the Data root.
- Papyrus: `.psc` in `Data/Scripts/Source/User` (or the CK source path you configure), compiled `.pex` in `Data/Scripts` (`.pex` gitignored by default).
- Materials (`.bgsm`), meshes, textures under the usual Data subfolders; BA2 packing is optional for distribution.
- Light plugins (`.esl` / ESPFE) have FormID limits — plan large content as full ESPs when needed.

## Test

1. Enable masters + your plugin; launch via `f4se_loader.exe` through MO2 when F4SE is required.
2. Console: `coc SanctuaryExt` (or another cell), `player.additem <formid> 1`, `player.placeatme <formid>`.
3. Papyrus logs under `Documents\My Games\Fallout4\Logs\Script\`.
4. FO4Edit for conflicts; Creation Kit warnings for missing properties / materials.

## Run

1. Load order: `Fallout4.esm` → DLC → your plugins.
2. Launch with F4SE through your manager when required.
3. Confirm the plugin is active and content loads. After game updates, re-check F4SE compatibility.
