# Script extenders

Script extenders inject into the game process and expose APIs beyond the vanilla scripting language. Most advanced mods for these titles depend on one.

| Game folder | Extender | Typical launch | Mod authoring surface |
|-------------|----------|----------------|------------------------|
| [morrowind](../games/morrowind/docs/script-extender.md) | **MWSE-Lua** | Morrowind via MGE XE / MWSE | Lua under `Data Files/MWSE/mods/` |
| [oblivion](../games/oblivion/docs/script-extender.md) | **OBSE** | `obse_loader.exe` | Extended CS scripts + `Data/OBSE/Plugins` DLLs |
| [oblivion-remastered](../games/oblivion-remastered/docs/script-extender.md) | *(no classic OBSE)* | Remaster executable | Remaster-specific tooling; see game doc |
| [skyrim-le](../games/skyrim-le/docs/script-extender.md) | **SKSE** | `skse_loader.exe` | Papyrus SKSE natives + `Data/SKSE/Plugins` |
| [skyrim-se](../games/skyrim-se/docs/script-extender.md) | **SKSE64** | `skse64_loader.exe` | Papyrus + SKSE plugins (Address Library) |
| [fallout-3](../games/fallout-3/docs/script-extender.md) | **FOSE** | `fose_loader.exe` | Extended scripts + `Data/FOSE/Plugins` |
| [fallout-new-vegas](../games/fallout-new-vegas/docs/script-extender.md) | **xNVSE** | `nvse_loader.exe` | Extended scripts + `Data/NVSE/Plugins` |
| [fallout-4](../games/fallout-4/docs/script-extender.md) | **F4SE** | `f4se_loader.exe` | Papyrus F4SE natives + `Data/F4SE/Plugins` |

## Shared rules for this repo

1. **Always launch through the extender** (or MO2 configured to use its loader) when testing SE-dependent mods.
2. **Pin versions** in the mod README / `mod.json` (`requires`): game build, extender version, and any extender plugins (JIP, Address Library, etc.).
3. **Ship only what you own**: your scripts, Papyrus/Lua, and your DLLs. Do not vend the extender redistributable unless its license explicitly allows it — document “install SKSE64 / xNVSE yourself” instead.
4. **Two authoring modes** (most games):
   - *Script-level* — use extender-added script/Papyrus/Lua APIs from a normal plugin or loose script pack.
   - *Native plugin* — C/C++ DLL loaded by the extender for engine hooks. Harder; treat as advanced.

See each game’s `docs/script-extender.md` for install, project layout, and a create/test workflow.
