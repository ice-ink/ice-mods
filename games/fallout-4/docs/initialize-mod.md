# Initialize a Fallout 4 mod

## 1. Copy the template

```powershell
$Name = "my-fallout-4-mod"
Copy-Item -Recurse "games\fallout-4\templates\basic-plugin" "games\fallout-4\mods\$Name"
```

## 2. Fill metadata

Edit `mods/<mod-name>/mod.json`. Note DLC masters if you depend on them.

## 3. Create the plugin

**Creation Kit**

1. Open Fallout 4 Creation Kit (Steam).
2. File → Data → select `Fallout4.esm` and needed DLC. Masters are not Active.
3. File → Save → `MyFallout4Mod.esp` into `mods/<mod-name>/Data/`.
4. Optional: convert / flag as light plugin when appropriate.
5. Scripts: author Papyrus under `Data/Scripts/Source/User`, compile in CK to `Data/Scripts`.

**FO4Edit**

1. Launch with `-fo4` (or FO4Edit shortcut).
2. Create a new plugin or copy-as-override into a new file.
3. Save under `mods/<mod-name>/Data/`.

## 4. Assets

```text
Data/
  MyFallout4Mod.esp
  Meshes/
  Materials/
  Textures/
  Scripts/
    Source/
      User/
  F4SE/Plugins/     # only if shipping F4SE plugins
```

## 5. Optional: F4SE

If you need F4SE natives or a native plugin, follow [script-extender.md](script-extender.md). List F4SE (and address/plugin deps) in `mod.json`.

## 6. Deploy and verify

MO2/Vortex → enable → `f4se_loader.exe` → console checks. See [../README.md](../README.md).
