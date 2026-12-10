# Hyguns 8.0.0 Changelog

## Overview

Version `8.0.0` updates the HyGuns content pack for Hytale Update 8 (`0.8.x`) and HyGuns Plugin `8.0.0`. Tin, Lead and Titanium ore generation moved to Update 8's new WorldGen asset format, and a few content bugs are fixed (see Fixed).

## Changed

### Ore Generation

Update 8 no longer reads `Server/World/Default` or `Server/WorldGenOverlays`. Its cave generator now loads cave types, cave nodes and block masks as assets, and each cave type adds itself to the zones' cave configurations. The Tin, Lead and Titanium ore files (ten ore-and-zone pairs, two old files each) were converted to that format, under `Server/WorldGen/CaveTypes`, `CaveNodes` and `BlockMasks` (each in `HyGuns/Ores`). No vanilla file is overridden.

- Same zones as before: Tin in Zones 0 (oceans) to 3, Lead in Zones 1 to 3, Titanium in Zones 1, 3 and 4.
- Every number is unchanged (density, vein sizes, heights and the rocks each ore may replace), except that the unused third Tin placement weight (0.1) is removed.
- In Update 7 nothing seems to have loaded these files. Each zone listed its ores in its own cave list, which the pack never changed, and the 0.7.5 and 0.7.7 servers have no reader for `WorldGenOverlays`. So new worlds may show these ores for the first time.
- Ore appears only in newly generated chunks. Chunks that already exist are not changed.

### Weapon Animations and Models (by Prokop)

- AK-74M: uses Prokop's animation set as he delivered it: his new first-person reload, updated shoot, aim-shoot and walk animations and a reworked model. In third person the reload plays his clip, and shoot and aim-shoot play his clips while standing still; moving shots keep the shared rifle clips. These are early versions; Prokop is still refining them.
- AK-47: shares the AK-74M animation set (`PlayerAnimationsId` is now `AK74M_Animations`), and its aim clips were repointed to the shared AK series files. Scale 1.2 -> 1.1, and the model is touched up.
- Scrap Pistol: new item with its own first- and third-person animation set (`Main_Handed/ScrapPistol`, `Scrap_Pistol_Animations`), an adjusted model and hold, Scale 0.6 and a generated item icon. Its reload animation runs 3 s to match the new reload clip.
- Removed the old `Dual_Handed/AK47` and `Dual_Handed/AK74M` aim clips. The AK-47 aim references now point at the shared AK series clips, and nothing references the old ones.

## Fixed

- Fixed grenades never being used up. `Frag_Throw` removed an item called `Frag`, but the grenade is `Weapon_Frag`. It now removes one `Weapon_Frag` before the grenade spawns, as vanilla's bomb throw does, so a throw with no grenade left does nothing.
- Fixed the goblin flamethrower and the spray can burning targets through walls. Their shared flame selector skipped the line-of-sight test; it now runs it. The flame reach is unchanged.
- Fixed the Trench Gun's movement animations. Walking played at speed 0, so the walk pose froze. The third-person backward walk used the first-person clip, and the first-person crouched backward walk used the forward clip. Each now uses its own clip.
- Fixed guided bullets (scout ammo and guidance blocks) setting targets on fire. Their projectile config carried a burn branch copied from incendiary ammo, behind an effect check with an empty effect id. The branch is removed. Incendiary ammo still burns through its own hit interactions.

## Compatibility Notes

- Requires Hytale Server `>=0.8.0-pre.8 <0.9.0`. This version does not run on `0.7.x`; keep `7.1.0` for Update 7 servers.
- Requires HyGuns Plugin `>=8.0.0`.
- HyGuns Plugin also requires the separate WeaponCustomHUD plugin (`>=1.3.0`).

## Short Version

- Updated the pack for Hytale Update 8 (`0.8.x`) and HyGuns Plugin `8.0.0`.
- Moved Tin, Lead and Titanium ore generation to Update 8's WorldGen assets, with the same zones and numbers (except the unused third Tin placement weight, 0.1, which is removed).
- Grenades are used up when thrown.
- Flames no longer go through walls.
- Trench Gun walk animations play properly.
- Guided bullets no longer set targets on fire.
- Pistol reloads play their reload animation again.
- The Thompson plays its reload sound when reloading.
- The AK-74M uses Prokop's animation set as he delivered it: a new reload, updated shoot, aim-shoot and walk animations
  and a reworked model. In third person the reload plays his clip, and shoot and aim-shoot play his clips while standing
  still; moving shots keep the shared rifle clips. These are early versions: Prokop is still refining them.
- The AK-47 shares the AK-74M animations, with a smaller scale (1.2 -> 1.1) and a model touch-up by Prokop.
- Added the Scrap Pistol with its own first- and third-person animations, adjusted model and hold, and item icon by
  Prokop. Its reload animation runs 3 s to match his reload clip.
- Tin ore placement lists one weight per vein type.
- Removed three unused Spray Can references.
- Frag grenades deal 50 explosion damage instead of 700.
- Trench Gun pellets deal 8 damage instead of 10.
- Fixed the Assault Rifle animation set pointing at a missing folder, which stopped the GunPvP Assault Rifle from loading
  (two SEVERE errors at every server start since 6.1.0).

[Full changelog](FULL_CHANGELOG_URL)
