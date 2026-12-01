# Fallout: New Vegas

Modding Fallout: New Vegas in this repo.

## Prerequisites

| Tool | Role |
|------|------|
| Fallout: New Vegas (+ DLC if depended on) | Base game |
| **GECK** (New Vegas) | Official editor |
| **FNVEdit** | Inspect / edit / clean plugins |
| **xNVSE** (or NVSE) | Script extender — xNVSE is the modern maintained fork |
| Mod Organizer 2 or Vortex | Deploy and manage load order |
| Optional: JIP LN NVSE / JohnnyGuitar / ShowOff | Common NVSE plugin baselines for advanced mods |

Install the New Vegas GECK. Prefer launching GECK, xNVSE, and the game through MO2.

## Initialize a mod

See [docs/initialize-mod.md](docs/initialize-mod.md). Copy the template; create the `.esp` in GECK or FNVEdit.

## Script extender (xNVSE)

For xNVSE script APIs, events, and `Data/NVSE/Plugins` (including JIP LN and similar), see [docs/script-extender.md](docs/script-extender.md). Launch with `nvse_loader.exe` for all NVSE-dependent testing.

## Develop

- Keep sources in `mods/<mod-name>/Data/`.
- GECK for records, dialogue, cells; FNVEdit for surgical record work and patches.
- Scripts: GECK compiles into the plugin; NVSE/UDFs may use additional script patterns — document NVSE dependencies in `mod.json` / the mod README.
- Meshes / textures under `Meshes/` / `Textures/`; never overwrite `FalloutNV.esm`.

## Test

1. Enable masters + your plugin; launch via `nvse_loader.exe` (xNVSE) through MO2.
2. Console: `coc Goodsprings`, `player.additem <formid> 1`, `player.placeatme <formid>`.
3. GECK is unstable — save often; reopen and verify records after crashes.
4. FNVEdit for conflicts; check NVSE plugin logs under `Data\NVSE\` / MO2 overwrite when using script extender features.

## Run

1. Load order: `FalloutNV.esm` → DLC → your plugins (and any patch ESPs last).
2. Always launch with xNVSE when your mod or dependencies require it.
3. Confirm the plugin is active and content works in-game.
