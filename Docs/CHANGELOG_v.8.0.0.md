# Hyguns 8.0.0 Changelog

## Overview

Version `8.0.0` updates the HyGuns content pack for Hytale Update 8 (`0.8.x`) and HyGuns Plugin `8.0.0`. Tin, Lead and Titanium ore generation moved to Update 8's new WorldGen asset format, and a few content bugs are fixed (see Fixed). It also adds Prokop's AK-74M animations and the Scrap Pistol, makes gun parts move in first person, and gives the M4A1-S and AK-47 the AK-74M reload.

## Changed

### Ore Generation

Update 8 no longer reads `Server/World/Default` or `Server/WorldGenOverlays`. Its cave generator now loads cave types, cave nodes and block masks as assets, and each cave type adds itself to the zones' cave configurations. The Tin, Lead and Titanium ore files (ten ore-and-zone pairs, two old files each) were converted to that format, under `Server/WorldGen/CaveTypes`, `CaveNodes` and `BlockMasks` (each in `HyGuns/Ores`). No vanilla file is overridden.

- Same zones as before: Tin in Zones 0 (oceans) to 3, Lead in Zones 1 to 3, Titanium in Zones 1, 3 and 4.
- Every number is unchanged (density, vein sizes, heights and the rocks each ore may replace), except that the unused third Tin placement weight (0.1) is removed.
- In Update 7 nothing seems to have loaded these files. Each zone listed its ores in its own cave list, which the pack never changed, and the 0.7.5 and 0.7.7 servers have no reader for `WorldGenOverlays`. So new worlds may show these ores for the first time.
- Ore appears only in newly generated chunks. Chunks that already exist are not changed.

### Weapon Animations and Models (by Prokop)

- AK-74M: uses Prokop's animation set: his new first-person reload, updated shoot, aim-shoot and walk animations and a reworked model. These are early versions; Prokop is still refining them. For third person, see Third-Person Clips and Gun Parts.
- AK-47: shares the AK-74M animation set (`PlayerAnimationsId` is now `AK74M_Animations`), and its aim clips were repointed to the shared AK series files. Scale 1.2 -> 1.1, and the model is touched up.
- Scrap Pistol: new item with its own first- and third-person animation set (`Main_Handed/ScrapPistol`, `Scrap_Pistol_Animations`), an adjusted model and hold, Scale 0.6 and a generated item icon. Its reload animation runs 3 s to match the new reload clip.
- Removed the old `Dual_Handed/AK47` and `Dual_Handed/AK74M` aim clips. The AK-47 aim references now point at the shared AK series clips, and nothing references the old ones.

### Third-Person Clips and Gun Parts

A gun model's parts follow the third-person clip, in first person too, and an animation entry ends when its third-person clip ends.

- AK-74M and AK-47: the third-person reload, shoot and aim-shoot clips (`Reload_AK_ThirdPerson`, `Shoot_AK_ThirdPerson`, `AimShoot_AK_ThirdPerson`) carry the first-person gun tracks unchanged (bolt, magazine, magazine release, hammer and springs), so those parts move in first person. The reload clip holds the rifle Interact pose for 180 frames, as long as the first-person reload, so the reload plays to the end. Moving shots keep the shared rifle clips.
- Scrap Pistol: the third-person reload (`Reload_ScrapPistol_ThirdPerson`) is the shared pistol reload slowed from 131 to 176 frames, with Prokop's slide track. Shoot and aim-shoot use his third-person clips, with the first-person gun tracks. The crouch walks use his own crouch clips.
- Five-seveN and USP-S: `slide` -> `Slide`, `mag` -> `Magazine`. Barrett .50: `barrel` -> `Barrel`, `muzzle_brake` -> `MuzzleBrake`. Done in every model, so the shared clips move these parts.
- AK-47: plays the AK-74M reload. Its parts carry the names that reload moves (`BOLT`, `MAGAZINE` with the pivot moved as on the AK-74M, and a `MAGAZINE_HAND` copy for the fresh magazine) in all four models. On this model the magazine release is part of the trigger guard, so it stays still.
- M4A1-S: plays the AK-74M reload with the AK-47 reload sound and the AK-74M timing (reload time 2.5 s -> 2.43 s). New `MAGAZINE`, `MAGAZINE_HAND` and `BOLT` parts in all four models; the resting shape is unchanged.

### Scrap Pistol

- 5-round magazine and a 3 s reload, matching the reload interaction.
- Fire, reload and equip use the Glock 18 sounds instead of the USP-S ones.
- Crafted at the base Gunsmith tier; aim-shoot works like the other pistols.

### Names and Descriptions

- The seven HyGuns enemy roles have display names (for example Sandswept Skeleton Soldier, Feran Longtooth, Outlander Unsworn and Burnt Skeleton Knight).
- Ores, ingots, the repair kit and every attachment have descriptions.

### Cleanup

- Removed the duplicate Mac-10 sound events in `Server/Audio/SoundEvents/P90/Mac10` (the ones in `SoundEvents/Mac10` stay), two leftover `- Copy` Trench Gun clips, and the unused `BBT_T_I`, `BBT_T_II`, `BBT_T_III` and `Magazine_Test` icons.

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
- The AK-74M uses Prokop's animation set: a new reload, updated shoot, aim-shoot and walk animations and a reworked
  model. These are early versions: Prokop is still refining them.
- The AK-47 shares the AK-74M animations, with a smaller scale (1.2 -> 1.1) and a model touch-up by Prokop.
- Added the Scrap Pistol with its own first- and third-person animations, adjusted model and hold, and item icon by
  Prokop. It holds 5 rounds, reloads in 3 s and uses the Glock 18 sounds.
- Gun parts (bolts, magazines, slides) move in first person on the AK-74M, AK-47, M4A1-S, Scrap Pistol, Five-seveN,
  USP-S and Barrett .50, and reloads play to the end.
- The M4A1-S and AK-47 play the AK-74M reload.
- HyGuns enemies have names, and ores, ingots, the repair kit and attachments have descriptions.
- Removed duplicate Mac-10 sound events and leftover copy and test files.
- Tin ore placement lists one weight per vein type.
- Removed three unused Spray Can references.
- Frag grenades deal 50 explosion damage instead of 700.
- Trench Gun pellets deal 8 damage instead of 10.
- Fixed the Assault Rifle animation set pointing at a missing folder, which stopped the GunPvP Assault Rifle from loading
  (two SEVERE errors at every server start since 6.1.0).

[Full changelog](FULL_CHANGELOG_URL)
