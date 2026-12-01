# Initialize a Fallout 3 mod

## 1. Copy the template

```powershell
$Name = "my-fallout-3-mod"
Copy-Item -Recurse "games\fallout-3\templates\basic-plugin" "games\fallout-3\mods\$Name"
```

## 2. Fill metadata

Edit `mods/<mod-name>/mod.json`.

## 3. Create the plugin

**GECK**

1. Open the Fallout 3 GECK.
2. File → Data → check `Fallout3.esm` (and DLC ESMs if needed). Set your plugin Active when creating/saving.
3. File → Save → `MyFallout3Mod.esp` into `mods/<mod-name>/Data/`.
4. Add records / cells / dialogue; save frequently (GECK is crash-prone — save often).

**FO3Edit**

1. Load Fallout 3 masters.
2. Create a new plugin or copy-as-override into a new `.esp`.
3. Save under `mods/<mod-name>/Data/`.

## 4. Assets

```text
Data/
  MyFallout3Mod.esp
  Meshes/
  Textures/
  Sound/
  Scripts/
```

## 5. Optional: FOSE

If you need FOSE functions or a FOSE DLL, follow [script-extender.md](script-extender.md) and list FOSE in `mod.json`.

## 6. Deploy and verify

Deploy with MO2/Vortex, enable the plugin, launch with `fose_loader.exe` if needed. See [../README.md](../README.md).
