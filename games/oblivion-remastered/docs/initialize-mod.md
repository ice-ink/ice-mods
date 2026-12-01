# Initialize an Oblivion Remastered mod

Remaster modding differs from classic Oblivion. Use this checklist, then fill in tool-specific steps for the current patch.

## 1. Copy the template

```powershell
$Name = "my-oblivion-remastered-mod"
Copy-Item -Recurse "games\oblivion-remastered\templates\basic-plugin" "games\oblivion-remastered\mods\$Name"
```

## 2. Record target version

Edit `mods/<mod-name>/mod.json`:

- Set `name`, `author`, `version`, `description`
- Set `gameVersion` to the remaster build you are developing against
- Note `modType` (`plugin`, `asset-replacer`, `ue-pak`, or `other`)

## 3. Choose a mod type and create content

**Plugin / Gamebryo-style (if supported on your build)**

1. Use remaster-compatible editors or xEdit variants that list Oblivion Remastered.
2. Create the plugin under `mods/<mod-name>/Data/`.
3. Add meshes/textures only in formats the remaster accepts for that patch.

**Asset replacer**

1. Mirror the remaster’s expected relative paths under `Data/` (or the documented content root).
2. No plugin required if you are only overriding assets.

**UE / pak-oriented**

1. Follow current community or official packaging guidance for pak/chunk mods.
2. Keep sources in-repo under `Content/` (or similar); treat built `.pak` files as build outputs you may or may not commit.

## 4. Document the deploy path

In the mod’s `README.md`, write exactly where files must land for your manager and game version (example: MO2 mod root → remaster `Paks` or `Data`). Update this when patches change paths.

## 5. Runtime / extender-like deps

If you need behavior beyond data/assets, read [script-extender.md](script-extender.md). Do not copy classic OBSE into remaster profiles. Record any injector/UE runtime dependency versions in `mod.json`.

## 6. Deploy and verify

Enable in a remaster-only profile, launch, and verify. See [../README.md](../README.md). Re-run this init checklist after major game updates.
