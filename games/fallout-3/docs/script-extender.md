# FOSE (Fallout Script Extender)

FOSE extends Fallout 3’s scripting and loads native plugins. Launch with **`fose_loader.exe`** when testing FOSE-dependent mods.

## What it enables

- Additional script functions beyond vanilla GECK scripting
- **FOSE plugins** (`.dll`) under `Data/FOSE/Plugins`
- Runtime features used by many older FO3 gameplay/UI mods

Vanilla GECK scripts run without FOSE. Scripts that call FOSE commands require FOSE at runtime.

## Install

1. Install Fallout 3 (GOTY recommended). Note Steam vs retail — FOSE builds differ historically.
2. Download FOSE for your executable version.
3. Extract `fose_loader.exe` and FOSE DLLs into the Fallout 3 install folder.
4. MO2: set executable to `fose_loader.exe`.
5. Confirm via `fose.log` in the game directory after launch.

FO3 + FOSE setups are older and brittle on modern Windows; pin working versions in your mod docs once you have a stable stack.

## Creating mods that use FOSE

### Script-level

1. Create a plugin in the **GECK** ([initialize-mod.md](initialize-mod.md)).
2. Write object/quest scripts that use FOSE functions from the FOSE command documentation.
3. Compile in GECK with FOSE available as required by your workflow; test exclusively through `fose_loader.exe`.
4. Require FOSE in `mod.json` / README.

### Layout in this repo

```text
mods/my-fose-mod/
  mod.json
  README.md
  Data/
    MyFoseMod.esp
    Meshes/
    Textures/
    FOSE/
      Plugins/
        my_fose_plugin.dll
```

### Native FOSE plugins

1. Use the FOSE plugin SDK matching your FOSE version.
2. Build a DLL exporting the FOSE plugin interface.
3. Place it in `Data/FOSE/Plugins/`.
4. Keep sources under `src/`; document FOSE + game EXE version.
5. Verify load lines in `fose.log`.

Prefer script-level FOSE for new work unless you need hooks.

## Test and run

1. MO2 profile: FO3 + FOSE + your mod.
2. Launch `fose_loader.exe`.
3. Check `fose.log` for plugin errors.
4. Exercise scripts in-game (`coc Megaton`, quest stages, item adds).
5. Instruct users to install FOSE and launch via FOSE/MO2.

## References

- FOSE documentation / command list for your build
- FOSE plugin SDK
- [Game README](../README.md) · [Initialize a mod](initialize-mod.md)
