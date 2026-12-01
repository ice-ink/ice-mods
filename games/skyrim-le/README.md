# Skyrim Legendary Edition (2011)

Modding The Elder Scrolls V: Skyrim (original / Legendary Edition) in this repo.

For Special / Anniversary Edition, see [skyrim-se](../skyrim-se). LE and SE plugins are **not** interchangeable.

## Prerequisites

| Tool | Role |
|------|------|
| Skyrim Legendary Edition | Base game |
| **Creation Kit** (LE) | Official editor |
| **TES5Edit** | Inspect / edit / clean plugins |
| **SKSE** | Skyrim Script Extender |
| Mod Organizer 2 or Vortex | Deploy and manage load order |
| Optional: NifSkope, BSA unpacker, Cathedral Assets Optimizer | Meshes / archives / packaging |

Install the LE Creation Kit for the 2011 Skyrim install. Launch CK and the game through MO2 when possible.

## Initialize a mod

See [docs/initialize-mod.md](docs/initialize-mod.md). Copy the template, create `YourMod.esp` in the Creation Kit or TES5Edit.

## Script extender (SKSE)

For SKSE Papyrus natives and `Data/SKSE/Plugins` DLLs, see [docs/script-extender.md](docs/script-extender.md). Launch with `skse_loader.exe` when testing SKSE mods (LE only — not SKSE64).

## Develop

- Sources live in `mods/<mod-name>/Data/` with the `.esp` at the Data root.
- Papyrus scripts: author `.psc` under `Data/Scripts/Source`, compile to `.pex` in `Data/Scripts` (CK or command-line compiler). Prefer committing `.psc`; `.pex` is gitignored by default.
- Meshes `.nif`, textures `.dds` under `Meshes/` / `Textures/`.
- Never save over `Skyrim.esm` / DLC masters; always use your own active plugin.

## Test

1. Enable masters + your plugin in MO2; launch with SKSE if needed.
2. Console (`~`): `coc Riverwood`, `player.additem <formid> 1`, `player.placeatme <formid>`.
3. Check Papyrus logs under `Documents\My Games\Skyrim\Logs\Script\` when scripts misbehave.
4. Run TES5Edit checks for dirty edits; fix CK save warnings (missing masters, unresolved forms).

## Run

1. Load order: `Skyrim.esm` → `Update.esm` → DLC → your `.esp` files.
2. Launch via `skse_loader.exe` through MO2 when SKSE is required.
3. Confirm the plugin is active and content appears in-game.
