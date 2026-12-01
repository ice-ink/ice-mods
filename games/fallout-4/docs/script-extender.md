# F4SE (Fallout 4 Script Extender)

F4SE extends Fallout 4 with Papyrus natives and a native plugin loader. Launch with **`f4se_loader.exe`**. After Bethesda updates Fallout 4, you must update F4SE (and often Address Library–style dependencies for plugins) before native DLLs will load.

## What it enables

- Extra Papyrus functions beyond vanilla FO4
- **F4SE plugins** (`.dll`) in `Data/F4SE/Plugins`
- Engine hooks for UI, input, papyrus extensions from community libraries
- Soft/hard dependency patterns similar to SKSE64

Vanilla Papyrus runs without F4SE. Scripts calling `F4SE.*` or plugin natives require F4SE at runtime.

## Install

1. Install Fallout 4 (PC). Note the Steam runtime version.
2. Download **F4SE** matching that build; extract into the Fallout 4 folder (`f4se_loader.exe`, `f4se_*.dll`, …).
3. For native plugins, install whatever address database / “Address Library” equivalent your plugin build requires (follow the plugin author’s instructions for the current FO4 branch).
4. MO2: executable = `f4se_loader.exe`.
5. Confirm via `Documents\My Games\Fallout4\F4SE\f4se.log`.

Never mix F4SE builds across game updates.

## Creating mods that use F4SE

### Papyrus-level (most common)

1. Create a plugin in the Fallout 4 Creation Kit ([initialize-mod.md](initialize-mod.md)).
2. Put F4SE Papyrus stubs on the compiler source path.
3. Author `.psc` under `Data/Scripts/Source/User` using F4SE natives where needed.
4. Compile to `Data/Scripts/*.pex`.
5. Require F4SE in `mod.json` / README.
6. Test only through `f4se_loader.exe`.

```papyrus
Event OnInit()
  If F4SE.GetVersion() == 0
    Debug.MessageBox("This mod requires F4SE.")
    Return
  EndIf
EndEvent
```

### Layout in this repo

```text
mods/my-f4se-mod/
  mod.json
  README.md
  Data/
    MyF4seMod.esp
    Scripts/
      Source/
        User/
      *.pex
    Materials/
    Meshes/
    Textures/
    F4SE/
      Plugins/
        my_plugin.dll
        my_plugin.ini
```

### Native F4SE plugins

1. Use a current community SDK (e.g. CommonLibF4 / project templates matching your FO4 + F4SE version).
2. Build the DLL; deploy to `Data/F4SE/Plugins/`.
3. Keep sources in `src/`; document F4SE + game build + address dependency versions.
4. Verify load in `f4se.log`. Update failures after a game patch usually mean F4SE/plugin mismatch, not your Papyrus.

Register Papyrus natives from C++ when you want script-friendly APIs on top of hooks.

### Depending on other F4SE plugins

List each required DLL in the README. Prefer version checks / soft depends when the feature is optional. Do not bundle third-party F4SE plugins unless licensing allows.

## Test and run

1. Profile: FO4 + F4SE + address deps + your mod.
2. Launch `f4se_loader.exe`.
3. Check `f4se.log` and Papyrus logs under `Documents\My Games\Fallout4\Logs\Script\`.
4. After FO4 updates: upgrade F4SE first, then retest plugins, then debug your content.
5. Users: install matching F4SE, launch via F4SE/MO2, enable your plugin.

## References

- F4SE readme for your FO4 runtime
- Community F4SE plugin / CommonLibF4 docs
- [Game README](../README.md) · [Initialize a mod](initialize-mod.md)
