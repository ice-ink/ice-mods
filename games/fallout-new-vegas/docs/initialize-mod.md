# Initialize a Fallout: New Vegas mod

## 1. Copy the template

```powershell
$Name = "my-fnv-mod"
Copy-Item -Recurse "games\fallout-new-vegas\templates\basic-plugin" "games\fallout-new-vegas\mods\$Name"
```

## 2. Fill metadata

Edit `mods/<mod-name>/mod.json`. List NVSE plugin dependencies under `description` or add a `requires` note in the mod README.

## 3. Create the plugin

**GECK (New Vegas)**

1. Open the New Vegas GECK.
2. File → Data → check `FalloutNV.esm` (and DLC). Set your file Active when saving.
3. File → Save → `MyFNVMod.esp` into `mods/<mod-name>/Data/`.
4. Edit content; save frequently.

**FNVEdit**

1. Load New Vegas masters.
2. Create a new plugin or copy-as-override into a new `.esp`.
3. Save under `mods/<mod-name>/Data/`.

## 4. Assets

```text
Data/
  MyFNVMod.esp
  Meshes/
  Textures/
  Sound/
  Scripts/
  NVSE/Plugins/     # only if shipping NVSE plugins
```

## 5. Optional: xNVSE

If you need NVSE/JIP/etc. APIs or ship an NVSE DLL, follow [script-extender.md](script-extender.md). Put extender plugin names in `mod.json` `requires`.

## 6. Deploy and verify

MO2 → enable → `nvse_loader.exe` → console checks. See [../README.md](../README.md).
