# Skyrim Special / Anniversary Edition

Modding Skyrim SE / AE in this repo.

For Legendary Edition (2011), see [skyrim-le](../skyrim-le). SE/AE plugins are **not** compatible with LE.

## Prerequisites

| Tool | Role |
|------|------|
| Skyrim Special Edition or Anniversary Edition | Base game |
| **Creation Kit** (SE, Steam: “Skyrim Special Edition: Creation Kit”) | Official editor |
| **SSEEdit** | Inspect / edit / clean plugins (xEdit `-sse`) |
| **SKSE64** | Script extender for SE/AE |
| Mod Organizer 2 or Vortex | Deploy and manage load order |
| Optional: NifSkope, Bethesda Archive Extractor, Cathedral Assets Optimizer | Assets / BA2 / packaging |

After installing the CK, extract scripts (CK often needs `Scripts.zip` unpacked into `Data`) so Papyrus compilation works. Prefer MO2 for CK and game launches.

## Initialize a mod

See [docs/initialize-mod.md](docs/initialize-mod.md). Copy the template; create `.esp` / `.esl` in the Creation Kit or SSEEdit.

## Script extender (SKSE64)

For SKSE64 Papyrus natives, Address Library, and `Data/SKSE/Plugins` DLLs, see [docs/script-extender.md](docs/script-extender.md). Launch with `skse64_loader.exe`; update SKSE64 after every game patch.

## Develop

- Keep project files under `mods/<mod-name>/Data/`.
- Papyrus: `.psc` in `Data/Scripts/Source`, compiled `.pex` in `Data/Scripts` (`.pex` gitignored by default).
- Use FormIDs / light plugins (`.esl` or ESP-FE) carefully — light plugins have FormID budget limits.
- Address Library / SKSE plugin DLLs (if any) go under `Data/SKSE/Plugins` — advanced; keep source elsewhere if you build native plugins.

## Test

1. Enable masters + your plugin; launch via `skse64_loader.exe` through MO2 when SKSE is needed.
2. Console: `coc Riverwood`, `player.additem <formid> 1`, `player.placeatme <formid>`.
3. Papyrus logs: `Documents\My Games\Skyrim Special Edition\Logs\Script\`.
4. SSEEdit for conflicts and cleaning; watch for AE/CC masters if you depend on Creation Club content.

## Run

1. Load order: `Skyrim.esm` → `Update.esm` → DLC / CC masters you need → your plugins.
2. Launch with SKSE64 through your manager when required.
3. Confirm plugin enabled and content loads. After AE/Steam updates, re-check SKSE and Address Library versions.
