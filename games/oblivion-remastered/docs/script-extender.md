# Script extenders and Oblivion Remastered

**Classic OBSE does not apply** to Oblivion Remastered. The remaster uses an Unreal Engine 5 presentation layer; `obse_loader.exe`, OBSE script opcodes, and `Data/OBSE/Plugins` from classic Oblivion are not a drop-in path.

Treat remaster “extender-like” work as **patch- and community-specific**. Re-check tooling for your exact game build before starting.

## What exists instead

Depending on the current remaster patch and community ecosystem, you may see:

| Approach | Role |
|----------|------|
| Official / Bethesda mod support | Plugins or content packs in formats the remaster documents |
| UE pak / content overrides | Asset and logic packaging in Unreal-oriented layouts |
| Community injectors / ASI / UE mods | Third-party runtime hooks — version-fragile; not OBSE |
| Ports of classic ideas | Often **rewritten** for remaster APIs rather than reused OBSE scripts |

There is no stable, universal “OBSE for Remastered” equivalent to document as a single installer. Prefer whatever the current remaster modding guides name for your build, and record it in the mod’s `mod.json` (`gameVersion`, `modType`, `requires`).

## Creating runtime-enhanced mods (practical path)

1. Read [initialize-mod.md](initialize-mod.md) and pick `modType` (`plugin`, `asset-replacer`, `ue-pak`, `other`).
2. If you need behavior beyond data/assets:
   - Prefer remaster-supported scripting / blueprint / packaged logic if available for your patch.
   - Only use community injectors when you accept update breakage and can document exact DLL/ASI versions.
3. Keep classic Oblivion OBSE projects under [`games/oblivion`](../../oblivion) — do not mix OBSE DLLs into remaster profiles.
4. In the mod README, write:
   - Remaster build number
   - Runtime dependency name + version (if any)
   - Exact deploy path (Paks vs Data vs manager-specific)
5. Test on a **remaster-only** MO2/Vortex profile after every game update.

## Test and run

1. Deploy to the remaster profile (never classic Oblivion).
2. Launch the remaster via the executable your runtime dependency expects (Stock Steam launch vs a community loader, if any).
3. Verify boot, then feature behavior; on failure, check remaster logs under install / `%LOCALAPPDATA%` for that build.
4. If a community injector fails after a patch, disable it first — bisect before rewriting your content.

## When to use classic Oblivion instead

If your design depends on OBSE script functions or existing OBSE plugin APIs, implement it under [games/oblivion](../../oblivion/docs/script-extender.md) for classic, or plan a full remaster-native rewrite.

## References

- Current Oblivion Remastered modding guides for your patch
- [Game README](../README.md) · [Initialize a mod](initialize-mod.md) · [Classic OBSE](../../oblivion/docs/script-extender.md)
