# Initialize a Skyrim SE / AE mod

## 1. Copy the template

```powershell
$Name = "my-skyrim-se-mod"
Copy-Item -Recurse "games\skyrim-se\templates\basic-plugin" "games\skyrim-se\mods\$Name"
```

## 2. Fill metadata

Edit `mods/<mod-name>/mod.json`. Note whether you target SE only or AE (CC masters).

## 3. Create the plugin

**Creation Kit (SE)**

1. Open Creation Kit (SE).
2. File → Data → select `Skyrim.esm` / `Update.esm` / DLC / CC as needed. Masters are not Active.
3. File → Save → `MySkyrimSEMod.esp` into `mods/<mod-name>/Data/`.
4. Optional: mark as light plugin / ESL in CK or via SSEEdit when appropriate.
5. Scripts: `.psc` → `Data/Scripts/Source`, compile so `.pex` → `Data/Scripts`.

**SSEEdit**

1. Launch with `-sse` (or the SSEEdit shortcut).
2. Create a new plugin or copy-as-override into a new file.
3. Save under `mods/<mod-name>/Data/`.

## 4. Assets

```text
Data/
  MySkyrimSEMod.esp
  Meshes/
  Textures/
  Scripts/
    Source/
  SKSE/Plugins/     # only if you ship SKSE plugins
```

## 5. Optional: SKSE64

If you need SKSE natives or a native plugin, follow [script-extender.md](script-extender.md). Require SKSE64 (and Address Library when shipping/requiring DLLs) in `mod.json`.

## 6. Deploy and verify

MO2/Vortex → enable → `skse64_loader.exe` → console checks. See [../README.md](../README.md).
