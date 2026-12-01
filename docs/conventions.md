# Repo conventions

## Layout

Each supported game/edition lives under `games/<game-id>/` with the same shape:

| Path | Role |
|------|------|
| `README.md` | Prerequisites, develop, test, and run overview |
| `docs/initialize-mod.md` | Step-by-step for creating a new mod project |
| `docs/script-extender.md` | Script extender install + how to author SE/Lua/native mods |
| `templates/basic-plugin/` | Copy-paste starter skeleton |
| `mods/` | Your actual mod projects |

Root `README.md` is the index. Shared rules live here in `docs/`. Script extender index: [script-extenders.md](script-extenders.md).

## Naming

- **Game folders:** kebab-case (`skyrim-se`, `fallout-new-vegas`).
- **Mod folders:** kebab-case preferred (`my-quest-mod`). Match the plugin basename when practical (`MyQuestMod.esp` → `mods/my-quest-mod/`).
- **Plugins:** PascalCase or CamelCase without spaces (`MyQuestMod.esp`). Avoid starting names with numbers.

## What belongs in git

Commit:

- Docs and templates
- Loose assets you author (`meshes/`, `textures/`, `scripts/` source, etc.)
- Plugin files (`.esp` / `.esm` / `.esl`) once created in the official editor or xEdit, if you want version history

Do not commit:

- Full game installs or extracted vanilla BSA/BA2 dumps
- Editor backup files (`*.bak`, autosaves)
- Accidental copies of the whole game `Data` folder

Plugin files are binary. Create them with Construction Set / GECK / Creation Kit / xEdit — never invent an empty placeholder `.esp` in git.

## Develop vs deploy

1. Author and version your mod under `games/<game>/mods/<mod-name>/`.
2. For testing, deploy that folder into your mod manager’s staging area (Mod Organizer 2 or Vortex) or copy loose files into the game `Data` directory.
3. Prefer MO2: map or sync the repo mod folder as an MO2 mod so you do not duplicate sources.

Typical in-repo layout for a plugin mod:

```text
mods/my-mod/
  mod.json
  README.md
  Data/
    MyMod.esp          # created by the editor
    Meshes/
    Textures/
    Scripts/
    SKSE/Plugins/      # or NVSE/FOSE/OBSE/F4SE/MWSE — only if needed
```

When deploying, the contents of `Data/` (plugin + assets) should land where the game expects them — usually as the root of an MO2 mod or inside `<Game>\Data\`.

## Script extenders

- Document extender requirements in `mod.json` / the mod README (`requires`: extender name + version, plus ecosystem plugins such as Address Library or JIP LN).
- Test by launching the extender loader through MO2 (`skse64_loader.exe`, `nvse_loader.exe`, etc.), not the vanilla game exe.
- Do not vendor extender redistributables unless their license allows it; tell users to install the matching extender themselves.
- Per-game authoring steps: each `games/<game>/docs/script-extender.md`.

## Plugin types (quick reference)

| Extension | Typical use |
|-----------|-------------|
| `.esm` | Master file; other plugins depend on it |
| `.esp` | Standard plugin (most mods) |
| `.esl` | Light plugin (Skyrim SE / Fallout 4 family; FormID limits apply) |

Masters must load before dependents. Sort and enable plugins in your mod manager.

## Testing habit

- Change one thing, deploy, launch, verify, then iterate.
- Keep a clean profile/save for mod testing when possible.
- Use the game-specific console / logging guidance in each game’s `README.md`.
