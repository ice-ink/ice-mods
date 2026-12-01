# Initialize a Skyrim LE mod

## 1. Copy the template

```powershell
$Name = "my-skyrim-le-mod"
Copy-Item -Recurse "games\skyrim-le\templates\basic-plugin" "games\skyrim-le\mods\$Name"
```

## 2. Fill metadata

Edit `mods/<mod-name>/mod.json`.

## 3. Create the plugin

**Creation Kit (LE)**

1. Open Creation Kit.
2. File → Data → check `Skyrim.esm` (and DLC as needed). Do not set masters Active.
3. Create records, then File → Save → `MySkyrimLEMod.esp` into `mods/<mod-name>/Data/`.
4. For scripts: place `.psc` in `Data/Scripts/Source`, compile in CK (Gameplay → Compile Papyrus Scripts) so `.pex` lands in `Data/Scripts`.

**TES5Edit**

1. Load Skyrim LE masters.
2. Add a new file / copy-as-override into a new `.esp`.
3. Save under `mods/<mod-name>/Data/`.

## 4. Assets

```text
Data/
  MySkyrimLEMod.esp
  Meshes/
  Textures/
  Scripts/
    Source/          # .psc
```

## 5. Optional: SKSE

If Papyrus needs SKSE natives or you ship a SKSE DLL, follow [script-extender.md](script-extender.md). Put SKSE script stubs on the compiler path; list SKSE in `mod.json`.

## 6. Deploy and verify

Deploy via MO2, enable plugin, launch with `skse_loader.exe` if required. See [../README.md](../README.md).
