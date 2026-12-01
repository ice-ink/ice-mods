# Initialize a classic Oblivion mod

## 1. Copy the template

```powershell
$Name = "my-oblivion-mod"
Copy-Item -Recurse "games\oblivion\templates\basic-plugin" "games\oblivion\mods\$Name"
```

## 2. Fill metadata

Edit `mods/<mod-name>/mod.json`.

## 3. Create the plugin

**TES Construction Set**

1. Open the Construction Set.
2. File → Data… → check `Oblivion.esm` (and DLC ESMs if required). Set **your new file** as Active when creating it, or create via Save As.
3. File → Save → choose e.g. `MyOblivionMod.esp` under `mods/<mod-name>/Data/`.
4. Add/edit records, save often.

**TES4Edit**

1. Start TES4Edit, load masters.
2. Create a new plugin or copy-as-override into a new `.esp`.
3. Save into `mods/<mod-name>/Data/`.

## 4. Assets

```text
Data/
  MyOblivionMod.esp
  Meshes/
  Textures/
  Sounds/
  Scripts/          # compiled / OBSE-related as needed
```

Reference asset paths exactly as records expect (usually under `meshes\...` / `textures\...` relative to Data).

## 5. Optional: OBSE

If scripts need OBSE functions or you ship an OBSE DLL, follow [script-extender.md](script-extender.md). Record OBSE (and any OBSE plugin deps) in `mod.json`.

## 6. Deploy and verify

Deploy via MO2/Vortex, enable the plugin, launch through `obse_loader.exe` when required, and console-check. See [../README.md](../README.md).
