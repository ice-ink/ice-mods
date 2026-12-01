# Oblivion Remastered

Modding The Elder Scrolls IV: Oblivion Remastered in this repo.

This edition uses an **Unreal Engine 5** presentation layer on top of Oblivion data. It is **not** the same pipeline as classic Oblivion’s Construction Set. Classic `.esp` workflows and OBSE do not transfer 1:1. Community tooling and official support continue to evolve — treat this folder as the home for remaster-specific projects and notes.

For classic Gamebryo Oblivion, see [oblivion](../oblivion).

## Prerequisites

| Tool | Role |
|------|------|
| Oblivion Remastered (PC) | Base game |
| Official / community mod tooling for the remaster | As published by Bethesda or the community for the current patch |
| Mod manager with Remastered support (MO2/Vortex when available) | Deploy and enable content |
| xEdit / remaster-compatible plugin tools | Only if your patch’s format is supported |

Confirm current install paths and supported mod types for your game build before investing in a large project. Remaster updates can change load locations and supported formats.

## Initialize a mod

See [docs/initialize-mod.md](docs/initialize-mod.md). Start from `templates/basic-plugin`, document the target patch/version in `mod.json`, and use the remaster’s supported packaging layout (plugin + assets, or UE content packs — whichever applies to your mod type).

## Script extenders

Classic **OBSE does not apply**. See [docs/script-extender.md](docs/script-extender.md) for remaster runtime options and how to document community injectors / UE-oriented approaches. Keep OBSE projects under [oblivion](../oblivion).

## Develop

- Keep remaster projects under `mods/<mod-name>/` separate from classic Oblivion mods.
- Prefer loose files / plugin layouts documented for the remaster’s current patch; put deployable content under `Data/` when following Gamebryo-style packaging, or under a clearly named `Content/` / pak-oriented tree when following UE packaging.
- Record the game version and tools used in the mod’s README so future you can reproduce the setup.
- Do not assume classic Construction Set plugins will load; re-validate after every game update.

## Test

1. Deploy only this mod (plus required remaster masters/DLC) into a clean MO2/Vortex profile when possible.
2. Launch Oblivion Remastered through the manager.
3. Verify: plugin/content enabled, no boot failures, target cells/items/UI appear.
4. After crashes, check game logs under the remaster’s install / `%LOCALAPPDATA%` paths for your build; note the build number in your test notes.
5. Re-test after game patches — remasters break mods more often than classic.

## Run

1. Enable the mod in your manager for Oblivion Remastered (not classic Oblivion).
2. Launch the remaster executable / Steam shortcut your manager is configured to use.
3. Confirm content in-game; if nothing loads, double-check you deployed to the remaster profile and paths, not classic Oblivion.
