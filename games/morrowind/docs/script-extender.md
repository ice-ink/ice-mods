# MWSE-Lua (Morrowind Script Extender)

MWSE-Lua is the modern script extender for Morrowind. It runs **Lua** mods alongside (or instead of) heavy Construction Set scripting, and can also load native MWSE plugins.

MGE XE commonly bundles or pairs with MWSE. Prefer current MWSE-Lua releases from the MWSE project rather than legacy non-Lua MWSE alone.

## What it enables

- Lua event hooks (activate, keypress, combat, UI, timers, etc.)
- Reading/writing game data without packing everything into an `.esp`
- Interop between Lua mods
- Optional native DLLs for engine-level features

Vanilla Construction Set scripts still work without MWSE. Use MWSE when you need events, UI, or logic that CS scripting cannot express cleanly.

## Install

1. Install Morrowind (GOTY recommended) and **Morrowind Code Patch**.
2. Install **MGE XE** (graphics + often the path users take to MWSE).
3. Install **MWSE-Lua** per current project instructions (updater / package into the Morrowind directory).
4. In Mod Organizer 2, set the executable to launch through MGE XE / MWSE so the extender injects.
5. Confirm: launch once, then check for `mwse.log` in the Morrowind install (or MO2 overwrite / logs path). Errors and `mwse.log` lines mean MWSE loaded.

Version-match MWSE to your Morrowind + MCP + MGE XE stack after any update.

## Creating an MWSE Lua mod

### Layout in this repo

```text
mods/my-mwse-mod/
  mod.json
  README.md
  Data Files/                    # Morrowind's data root name
    MWSE/
      mods/
        myauthor/
          my-mwse-mod/
            main.lua             # required entry
            mcm/                 # optional MCM config
```

Some setups use `Data/` instead of `Data Files/` inside MO2 mods; MO2 maps the mod root so that `MWSE/` lands where Morrowind expects it. Keep the **in-game relative path** as `MWSE/mods/<author>/<mod>/main.lua`.

### Minimal `main.lua`

```lua
local function onInitialized()
    mwse.log("[my-mwse-mod] initialized")
end

event.register(tes3.event.initialized, onInitialized)
```

### Workflow

1. Copy `templates/basic-plugin` or start a new folder under `mods/`.
2. Add the `MWSE/mods/<author>/<mod>/` tree; create `main.lua`.
3. Register events (`activate`, `keyDown`, `loaded`, etc.) and use `tes3.*` / `mwscript.*` APIs from MWSE docs.
4. Optional: depend on an `.esp` for new objects, and drive behavior from Lua (hybrid mod).
5. List `"MWSE-Lua"` under requirements in `mod.json` / README.
6. Deploy via MO2, launch with MWSE, check `mwse.log` and in-game behavior.

### Hybrid ESP + Lua

1. Create items/cells/dialogue in the Construction Set → `.esp`.
2. In Lua, find those objects by ID and attach logic (e.g. customize activation).
3. Ship both the `.esp` and the `MWSE/mods/...` folder in one mod package.

### Native MWSE plugins

C/C++ DLLs go under `Data Files/MWSE/lib` or the path current MWSE docs specify. Only pursue this if Lua APIs are insufficient. Keep native source in a `src/` folder beside `Data Files/`; commit built DLLs only if you intend to.

## Test and run

1. MO2 profile with MWSE + your mod only (plus masters).
2. Launch via MGE XE / MWSE.
3. Confirm `[my-mwse-mod] initialized` (or your log line) in `mwse.log`.
4. Trigger the events you registered; fix nil refs and bad IDs from the log.
5. Players must install MWSE-Lua — document that clearly; do not assume vanilla Data Files alone will run your Lua.

## References

- MWSE / MWSE-Lua documentation and API (event list, `tes3` namespace)
- MGE XE documentation for launcher and MWSE pairing
- [Game README](../README.md) · [Initialize a mod](initialize-mod.md)
