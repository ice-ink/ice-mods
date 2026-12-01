# SKSE64 (Skyrim Script Extender — SE / AE)

SKSE64 is the script extender for Skyrim Special Edition and Anniversary Edition. Launch with **`skse64_loader.exe`**. Native plugins almost always need **Address Library for SKSE Plugins** so they survive game updates.

LE SKSE plugins do **not** work here. See [skyrim-le](../../skyrim-le/docs/script-extender.md) for Legendary Edition.

## What it enables

- Papyrus natives beyond vanilla SE
- **SKSE64 plugins** (`.dll`) in `Data/SKSE/Plugins`
- Integration with Address Library (all-in-one or matching AE build)
- Large ecosystem: UI frameworks, input, PapyrusUtil-style helpers (as separate plugins)

## Install

1. Install Skyrim SE or AE (note your Steam build).
2. Download **SKSE64** matching that build from the silverlock/SKSE site (version must match the game runtime).
3. Extract into the SE game folder (`skse64_loader.exe`, `skse64_*.dll`, etc.).
4. Install **Address Library for SKSE Plugins** if you use any native SKSE plugins (most do).
5. MO2: executable = `skse64_loader.exe`.
6. Confirm via `Documents\My Games\Skyrim Special Edition\SKSE\skse64.log`.

After every Skyrim update: upgrade SKSE64 + Address Library before testing native plugins.

## Creating mods that use SKSE64

### Papyrus-level (most common)

1. Create an SE plugin in the Creation Kit ([initialize-mod.md](initialize-mod.md)).
2. Ensure SKSE `.psc` stubs are on the compiler source path.
3. Author scripts under `Data/Scripts/Source` that call SKSE natives (`SKSE.GetVersion()`, input registration, etc.).
4. Compile to `.pex` in `Data/Scripts`.
5. Require SKSE64 in `mod.json` / README; note AE vs SE if you depend on CC masters separately.
6. Test via `skse64_loader.exe` only.

```papyrus
Event OnInit()
  If SKSE.GetVersion() == 0
    Debug.MessageBox("This mod requires SKSE64.")
    Return
  EndIf
  ; SKSE-backed setup...
EndEvent
```

### Layout in this repo

```text
mods/my-skse64-mod/
  mod.json
  README.md
  Data/
    MySkse64Mod.esp
    Scripts/
      Source/
      *.pex
    SKSE/
      Plugins/
        my_plugin.dll
        my_plugin.ini
```

### Native SKSE64 plugins

1. Prefer **CommonLibSSE-NG** (or current community SDK) targeting SKSE64 + Address Library.
2. Build with a matching MSVC toolchain; produce a DLL for AE/SE as your project defines.
3. Install DLL (+ optional `.ini` / `.toml`) to `Data/SKSE/Plugins/`.
4. Keep C++ in `src/`; list required Address Library + SKSE64 versions in the README.
5. Verify load in `skse64.log`. “Correct DLL” / address failures almost always mean SKSE/Address Library/game mismatch.

Optional: register Papyrus natives from the DLL so your `.psc` calls into your C++.

### Depending on other SKSE plugins

If you call Papyrus from PapyrusUtil, ConsoleUtilSSE, etc.:

- Soft-depend with version checks when possible.
- Hard-depend and document load order when APIs are mandatory.
- Never bundle those DLLs unless their licenses allow it; list them as requirements.

## Test and run

1. Profile: SE/AE + SKSE64 + Address Library + your mod (+ Papyrus deps).
2. Launch `skse64_loader.exe`.
3. Check `skse64.log` and Papyrus logs under `Documents\My Games\Skyrim Special Edition\Logs\Script\`.
4. After Steam updates, re-verify SKSE64 version before debugging your own code.
5. User-facing: install SKSE64 (and Address Library if you ship/require a DLL), launch through SKSE64.

## References

- SKSE64 readme for your runtime version
- Address Library for SKSE Plugins (Nexus)
- CommonLibSSE-NG docs (native plugins)
- [Game README](../README.md) · [Initialize a mod](initialize-mod.md)
