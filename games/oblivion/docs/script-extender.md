# OBSE (Oblivion Script Extender)

OBSE extends classic Oblivion’s scripting language and loads native plugins. Many major Oblivion mods require it. Launch the game with **`obse_loader.exe`** (via MO2), not the vanilla Oblivion exe, when testing OBSE mods.

This applies to **classic** Oblivion only. See [oblivion-remastered](../../oblivion-remastered/docs/script-extender.md) for the remaster.

## What it enables

- Hundreds of extra script functions (arrays, strings, input, inventory, UI helpers, etc.)
- Event-like patterns via OBSE and companion plugins
- Native **OBSE plugins** (`.dll`) under `Data/OBSE/Plugins`
- Mods that simply will not run on vanilla Oblivion

Vanilla Construction Set scripts run without OBSE. Any script that calls OBSE functions **requires** OBSE at runtime.

## Install

1. Install classic Oblivion (+ DLC as needed).
2. Download OBSE matching your game build (Steam / GOG / retail differ — use the build OBSE docs specify).
3. Extract so `obse_loader.exe`, `obse_*.dll`, etc. sit in the Oblivion install folder.
4. In MO2, add `obse_loader.exe` as the executable and use it for all OBSE testing.
5. Confirm: launch once; `obse.log` appears in the Oblivion directory (or MO2-visible log path).

Steam updates and different distributors historically needed different OBSE packages — pin the version you use in your mod docs.

## Creating mods that use OBSE

### Script-level (most common)

1. Create a normal plugin with the **TES Construction Set** (see [initialize-mod.md](initialize-mod.md)).
2. In scripts, call OBSE functions as documented (arrays, `GetKeyPress`, inventory iterators, etc.).
3. The CS may not understand every OBSE opcode when compiling — community practice is:
   - Use a CS setup that recognizes OBSE, **or**
   - Compile with tools/workflows documented for OBSE (some functions are added by OBSE plugins and need those plugins present while compiling/testing).
4. Mark the mod as requiring OBSE in `mod.json` / README.
5. Test only by launching through `obse_loader.exe`.

Example pattern (illustrative — check current OBSE function names):

```text
; In an object/quest script compiled with OBSE available
scn MyObseQuestScript

begin GameMode
    if GetGameLoaded
        ; OBSE-only logic here
    endif
end
```

### Layout in this repo

```text
mods/my-obse-mod/
  mod.json
  README.md
  Data/
    MyObseMod.esp
    Meshes/
    Textures/
    OBSE/
      Plugins/          # only if you ship a native OBSE plugin
        my_obse_plugin.dll
```

### Native OBSE plugins

1. Use the OBSE plugin SDK / examples for your OBSE version.
2. Build a DLL that exports the OBSE plugin interface.
3. Place the DLL in `Data/OBSE/Plugins/`.
4. Keep C++ sources under `src/` in the mod folder; document the exact OBSE version the DLL was built against.
5. Test by confirming the plugin loads in `obse.log` (load / query failures show there).

Native plugins are advanced: engine hooks, version fragility, and crash risk. Prefer script-level OBSE unless you need hooks scripts cannot do.

### Depending on other OBSE plugins

Some functions come from community OBSE plugins (not core OBSE). If you call those APIs:

- List each DLL / plugin as a hard requirement.
- Test with only those dependencies enabled.
- Fail gracefully or document “will not load without X”.

## Test and run

1. Clean MO2 profile: Oblivion + OBSE + your mod (+ required OBSE plugins).
2. Launch `obse_loader.exe`.
3. Read `obse.log` for plugin load lines and errors.
4. Exercise scripts in-game; use console and quest stages as usual.
5. End-user instructions: install OBSE, launch via OBSE/MO2, then enable your `.esp`.

## References

- OBSE documentation and command list for your OBSE version
- OBSE plugin SDK (for native DLLs)
- [Game README](../README.md) · [Initialize a mod](initialize-mod.md)
