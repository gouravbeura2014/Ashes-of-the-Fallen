# Third-party asset register

This project references third-party art assets at runtime. Assets are not copied into this repository; the URLs below point to their publisher-controlled repositories/CDNs. Check the upstream repository before changing versions or redistributing files.

## KayKit — Character Pack: Adventures 1.0

- Upstream: https://github.com/KayKit-Game-Assets/KayKit-Character-Pack-Adventures-1.0
- Runtime base: `https://cdn.jsdelivr.net/gh/KayKit-Game-Assets/KayKit-Character-Pack-Adventures-1.0@main/addons/kaykit_character_pack_adventures`
- Characters used: Knight, Barbarian, Rogue Hooded, Rogue, Mage.
- Weapon/accessory models referenced: one-handed/two-handed sword, two-handed crossbow, square shield. The one-handed sword, crossbow and shield replace the procedural first-person viewmodels when loaded.
- License: CC0 according to the publisher's pack repository.

## KayKit — Dungeon Remastered 1.0

- Upstream: https://github.com/KayKit-Game-Assets/KayKit-Dungeon-Remastered-1.0
- Runtime base: `https://cdn.jsdelivr.net/gh/KayKit-Game-Assets/KayKit-Dungeon-Remastered-1.0@main/addons/kaykit_dungeon_remastered/Assets/gltf`
- Environment models used: modular wall, arched wall, gated wall, decorated pillar, wide stairs, lit torch, banners, barrels, crates, rubble. The fortress and catacomb architecture prefer the authored modular GLBs; procedural geometry is retained as a load-failure fallback.
- License: CC0 according to the publisher's pack repository.

## Quaternius — Ultimate Animated Animal Pack (Horse)

- Original pack: https://quaternius.com/packs/ultimateanimatedanimals.html
- Poly Pizza preview: https://poly.pizza/m/qvTrSG9pZF
- Runtime GLB mirror: https://github.com/Kan-O435/okarina/tree/b93bf15731d7f720c4b738795c39e84ec9f45dd9/docs/assets/horse
- Runtime file: `docs/assets/horse/horse.glb` at the pinned mirror commit shown in `AssetManager.js`.
- Model: Horse, with Idle, Walk and Gallop clips used for mounted movement. The rider is attached by transform; this pack does not include a rider-specific saddle animation.
- License: CC0 according to the source pack and the mirror's asset note. The runtime mirror documents the conversion from the original Quaternius glTF.

## Poly Haven

- Upstream: https://polyhaven.com/license
- Runtime base: `https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k`
- Textures referenced: grassy cobblestone, cobblestone floor, mossy stone wall.
- License: CC0 according to Poly Haven.

## Quaternius / Poly Pizza — optional expansion targets

The original brief also calls for Quaternius and Poly Pizza content. These are listed as optional integration targets rather than misrepresented as currently loaded runtime assets:

- Quaternius Modular Medieval Building Pack: https://quaternius.com/packs/medievalbuildings.html
- Quaternius Ultimate Modular Ruins: https://quaternius.com/packs/ultimatemodularruins.html
- Quaternius Animated Animal Pack: https://quaternius.com/packs/animatedanimalspack.html
- Poly Pizza Castle Kit: https://poly.pizza/m/ (search "Castle Kit" by Quaternius; verify the individual model's current license and download URL before adding it).

**Important:** CC0 status is pack-specific. Always verify the license of the exact pack/model being added, especially for marketplace content. Mixamo-specific clips are not integrated yet; the current character animation mappings use animation clips included with the KayKit character GLBs where available. The Quaternius horse GLB is integrated from the pinned mirror above, with a procedural fallback retained for load failures.