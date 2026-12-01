# xNVSE (New Vegas Script Extender)

**xNVSE** is the maintained NVSE fork for Fallout: New Vegas. Launch with **`nvse_loader.exe`**. Most serious FNV mods require xNVSE; many also need **JIP LN NVSE Plugin**, JohnnyGuitar NVSE, or similar extender plugins.

Legacy “NVSE” and xNVSE are related — prefer current **xNVSE** releases.

## What it enables

- Large set of extra script functions, arrays, strings, events, inventory helpers
- **NVSE plugins** (`.dll`) in `Data/NVSE/Plugins`
- Script runners / event-driven gameplay without polling-only quest scripts
- Ecosystem plugins that add still more script commands (JIP LN, etc.)

## Install

1. Install Fallout: New Vegas (+ DLC you depend on).
2. Install **xNVSE** into the game folder (`nvse_loader.exe`, core DLLs).
3. Install common baselines your mod needs (often **JIP LN NVSE Plugin**; add JohnnyGuitar / ShowOff only if you call their APIs).
4. MO2: executable = `nvse_loader.exe`.
5. Confirm: `nvse_*.log` / NVSE log output under the game or `Data/NVSE` after launch; plugin load lines list each DLL.

Pin xNVSE + plugin versions; FNV is stable but plugin combos matter.

## Creating mods that use xNVSE

### Script-level (typical FNV mod)

1. Create a GECK plugin ([initialize-mod.md](initialize-mod.md)).
2. Use NVSE/xNVSE functions in scripts (and JIP/Johnny commands if required).
3. Patterns that become practical with xNVSE:
   - Event handlers instead of heavy `GameMode` polling
   - UDFs (user-defined functions) for shared logic
   - Array/string manipulation for complex state
4. Document required plugins (`xNVSE`, `JIP LN`, …) in `mod.json` (`requires`) and the README.
5. Always test through `nvse_loader.exe`.

Illustrative quest-script shape:

```text
scn MyXnvseQuestScript

begin GameMode
    if GetGameLoaded
        ; Register events / one-time NVSE setup (per current xNVSE docs)
    endif
end
```

Use the current xNVSE / JIP documentation for exact event registration syntax — it has evolved with plugin versions.

### Layout in this repo

```text
mods/my-xnvse-mod/
  mod.json
  README.md
  Data/
    MyXnvseMod.esp
    Meshes/
    Textures/
    NVSE/
      Plugins/
        my_nvse_plugin.dll
        my_nvse_plugin.ini
```

### Native NVSE plugins

1. Use the NVSE/xNVSE plugin SDK examples for your xNVSE version.
2. Build a DLL; deploy to `Data/NVSE/Plugins/`.
3. Keep C++ under `src/`; list the xNVSE version used to build.
4. Confirm the plugin appears in NVSE logs. Load-order of NVSE plugins can matter for conflicts.

Only write a native plugin when script APIs (core xNVSE + JIP/etc.) cannot do the job.

### Soft vs hard dependencies

| Dependency | When |
|------------|------|
| xNVSE | Any NVSE function / event |
| JIP LN | JIP commands / features you call |
| JohnnyGuitar / ShowOff / others | Only if you use their commands |

Check for plugin presence when soft-depending; refuse to start or disable features when hard-depending.

## Test and run

1. Profile: FNV + xNVSE + required NVSE plugins + your `.esp`.
2. Launch `nvse_loader.exe`.
3. Read NVSE logs for missing plugins and register failures.
4. In-game: `coc Goodsprings`, trigger events, watch for script spam / crashes.
5. Users need xNVSE (+ your listed plugins) and must launch via NVSE/MO2.

## References

- xNVSE project readme and API notes
- JIP LN NVSE Plugin docs (if used)
- NVSE plugin SDK
- [Game README](../README.md) · [Initialize a mod](initialize-mod.md)
