# Fallout 3

Modding Fallout 3 in this repo.

## Prerequisites

| Tool | Role |
|------|------|
| Fallout 3 (GOTY recommended) | Base game |
| **GECK** (Garden of Eden Creation Kit) | Official editor |
| **FO3Edit** | Inspect / edit / clean plugins |
| **FOSE** | Fallout Script Extender |
| Mod Organizer 2 or Vortex | Deploy and manage load order |
| Optional: ArchiveInvalidation / BSA management via MO2 | Loose file overrides |

Install GECK for Fallout 3. Many modern setups use FOSE + a mod manager; launch GECK and the game through MO2 when possible.

## Initialize a mod

See [docs/initialize-mod.md](docs/initialize-mod.md). Copy `templates/basic-plugin` into `mods/<mod-name>`, create the `.esp` in GECK or FO3Edit.

## Script extender (FOSE)

For FOSE script functions and `Data/FOSE/Plugins` DLLs, see [docs/script-extender.md](docs/script-extender.md). Launch with `fose_loader.exe` when scripts call FOSE commands.

## Develop

- Author under `mods/<mod-name>/Data/` with the plugin at the Data root.
- GECK scripts compile into the plugin; keep notes or exports under `Data/Scripts` if useful.
- Meshes `.nif`, textures `.dds` under `Meshes/` / `Textures/`.
- Always save to your own active plugin — never overwrite `Fallout3.esm` / DLC masters.

## Test

1. Enable masters + your `.esp` in MO2.
2. Launch via FOSE when required.
3. Console (`~`): `coc Megaton`, `player.additem <formid> 1`, `player.placeatme <formid>`.
4. Check GECK warnings on save; use FO3Edit for dirty edits and conflicts.
5. Confirm Archive Invalidation is handled (MO2 usually does this) so loose textures show up.

## Run

1. Load order: `Fallout3.esm` → DLC → your plugins.
2. Launch through MO2 with FOSE if your mod or load order needs it.
3. Verify the plugin is active and content appears in-game.
