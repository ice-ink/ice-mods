# SKSE (Skyrim Script Extender — Legendary Edition)

SKSE extends Skyrim LE with new Papyrus natives and a native plugin loader. Launch with **`skse_loader.exe`**, not `TESV.exe`, when testing SKSE mods.

For Special / Anniversary Edition use [SKSE64](../../skyrim-se/docs/script-extender.md) — binaries and plugins are not interchangeable.

## What it enables

- Extra Papyrus functions (input, camera, UI hooks, form utilities, etc.)
- **SKSE plugins** (`.dll`) in `Data/SKSE/Plugins`
- Mods that register Papyrus events/functions from native code
- Soft dependencies via version checks in Papyrus

Vanilla Papyrus runs without SKSE. Any script that calls `SKSE.*` or plugin-added natives **requires** SKSE (and that plugin) at runtime.

## Install

1. Install Skyrim Legendary Edition.
2. Download SKSE for LE (the non-64 build matching LE).
3. Extract `skse_loader.exe`, `skse_*.dll`, and related files into the Skyrim LE folder.
4. MO2: set executable to `skse_loader.exe`.
5. Confirm: launch; check `Documents\My Games\Skyrim\SKSE\skse.log` (path may vary slightly) for load success.

Pin SKSE to your game executable version; LE is stable but still version-sensitive for native plugins.

## Creating mods that use SKSE

### Papyrus-level (most common)

1. Create a plugin in the LE Creation Kit ([initialize-mod.md](initialize-mod.md)).
2. Author `.psc` under `Data/Scripts/Source`.
3. Call SKSE natives, for example:

```papyrus
Function OnKeyDown(Int keyCode)
  ; requires SKSE
EndFunction

Event OnInit()
  ; RegisterForKey is an SKSE-extended pattern used by many mods
  RegisterForKey(42) ; example — use the API your SKSE version documents
EndEvent
```

4. Compile with the CK Papyrus compiler (SKSE’s `.psc` stubs must be on the compiler source path — SKSE packages include source that should sit with other `.psc` files).
5. Declare SKSE as required in `mod.json` / README.
6. Test only via `skse_loader.exe`.

### Detecting SKSE in Papyrus

```papyrus
Bool Function HasSkse()
  Return SKSE.GetVersion() > 0
EndFunction
```

Use detection to fail gracefully or show a message if you support a degraded non-SKSE mode (optional). Hard-required mods can assume SKSE and document it.

### Layout in this repo

```text
mods/my-skse-mod/
  mod.json
  README.md
  Data/
    MySkseMod.esp
    Scripts/
      Source/
        MySkseQuest.psc
      MySkseQuest.pex          # compiled; often gitignored
    SKSE/
      Plugins/                 # native plugins only
        my_plugin.dll
        my_plugin.ini          # optional config
```

### Native SKSE plugins

1. Use an SKSE plugin example / SDK matching **LE SKSE** (not SKSE64).
2. Implement the SKSE plugin API; optionally register Papyrus natives.
3. Output DLL → `Data/SKSE/Plugins/`.
4. Keep sources in `src/`; document exact SKSE + runtime version.
5. Confirm load lines in `skse.log`. Crashes on boot usually mean wrong SKSE edition or bad DLL.

Native LE plugins are rare for new projects; prefer Papyrus + SKSE natives unless you need engine hooks.

## Test and run

1. MO2 profile: LE + SKSE + your mod.
2. Launch `skse_loader.exe`.
3. Read `skse.log`; check Papyrus logs under `Documents\My Games\Skyrim\Logs\Script\`.
4. Bind a test key / quest stage to prove SKSE natives fire.
5. Tell users: install SKSE (LE), launch via SKSE/MO2, enable your `.esp`.

## References

- SKSE LE readme + Papyrus source stubs
- [Game README](../README.md) · [Initialize a mod](initialize-mod.md)
