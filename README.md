# ice-mods

Personal workspace for containing and developing Bethesda game mods.

## Layout

```text
docs/                 Shared conventions
games/<game>/
  README.md           Setup, test, and run overview
  docs/               Init guides
  templates/          Starter skeletons
  mods/               Your mod projects
```

See [docs/conventions.md](docs/conventions.md) for naming, git rules, and develop-vs-deploy workflow.

Script extenders (MWSE, OBSE, SKSE/SKSE64, FOSE, xNVSE, F4SE): [docs/script-extenders.md](docs/script-extenders.md).

## Games

| Folder | Game |
|--------|------|
| [games/morrowind](games/morrowind) | The Elder Scrolls III: Morrowind |
| [games/oblivion](games/oblivion) | The Elder Scrolls IV: Oblivion (classic) |
| [games/oblivion-remastered](games/oblivion-remastered) | The Elder Scrolls IV: Oblivion Remastered |
| [games/skyrim-le](games/skyrim-le) | The Elder Scrolls V: Skyrim (Legendary Edition, 2011) |
| [games/skyrim-se](games/skyrim-se) | The Elder Scrolls V: Skyrim Special / Anniversary Edition |
| [games/fallout-3](games/fallout-3) | Fallout 3 |
| [games/fallout-new-vegas](games/fallout-new-vegas) | Fallout: New Vegas |
| [games/fallout-4](games/fallout-4) | Fallout 4 |

## Quick start

1. Open the game folder for the title you are modding.
2. Follow that folder’s `README.md` for tools and prerequisites.
3. Create a project with `docs/initialize-mod.md` (copy from `templates/basic-plugin`).
4. If you need runtime APIs beyond vanilla scripting, follow that game’s `docs/script-extender.md`.
5. Build the plugin in the official editor or xEdit, deploy via MO2/Vortex, launch through the script extender when required, and test in-game.
