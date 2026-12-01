# Initialize a Morrowind mod

## 1. Copy the template

From the repo root (PowerShell):

```powershell
$Name = "my-morrowind-mod"
Copy-Item -Recurse "games\morrowind\templates\basic-plugin" "games\morrowind\mods\$Name"
```

## 2. Fill metadata

Edit `mods/<mod-name>/mod.json`: set `name`, `author`, `version`, and `description`.

## 3. Create the plugin

**Construction Set**

1. Open TES Construction Set.
2. File → Data Files → check `Morrowind.esm` (and Tribunal/Bloodmoon if needed). Do **not** set them as Active.
3. Create / edit your records, then File → Save → name it e.g. `MyMorrowindMod.esp`.
4. Save the `.esp` into `mods/<mod-name>/Data/` (or save then move it there).

**TES3Edit (alternative for record-only work)**

1. Launch TES3Edit with Morrowind masters loaded.
2. Right-click → Add → File… to create a new plugin, or copy-as-override into a new file.
3. Save into `mods/<mod-name>/Data/`.

## 4. Assets

Put loose files under `Data/` using Morrowind paths (case-insensitive on Windows):

- `Meshes/` — `.nif`
- `Textures/` — `.dds` / `.tga` as used
- `Icons/` — inventory icons
- `Sounds/` — audio
- Script source is managed in the Construction Set and stored in the plugin

## 5. Optional: MWSE-Lua

If the mod needs Lua events or MWSE APIs, follow [script-extender.md](script-extender.md) and add `Data Files/MWSE/mods/<author>/<mod>/main.lua` (or the MO2-equivalent `MWSE/...` layout). List MWSE-Lua in `mod.json` requirements.

## 6. Deploy and verify

Point MO2 at this mod folder (or copy `Data/*` into an MO2 mod / game `Data`), enable the `.esp`, launch through MWSE when required, and spot-check with the console / `mwse.log`. See the [game README](../README.md).
