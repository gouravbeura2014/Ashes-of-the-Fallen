# Ashes of the Fallen

A browser-based medieval tactical first-person battle prototype built with Three.js and WebGL.

## Run locally

Use Node.js only if you want to run the optional development server. The standalone game itself is an HTML module and uses Three.js from jsDelivr.

1. Clone this repository.
2. Start a local static server in the repository root:

   ```bash
   python -m http.server 8000
   ```

3. Open http://localhost:8000 in a modern desktop browser with WebGL enabled.

Do not open `index.html` directly as a `file://` URL; browsers commonly block ES-module imports in that context.

## Included

- First-person movement and mouse look with Pointer Lock.
- Melee strikes, charged attacks, blocking/parrying, kicks, thrown weapons, and loadout switching.
- Individual soldier agents with role-aware target selection and AI-vs-AI combat.
- Swordsmen, shield-bearers, pikemen, and archers.
- Commander wheel: Follow, Charge, Hold, and Volley.
- Surface fortress and underground catacomb battlefields.
- Capture beacons, minimap, scoreboard, match setup, and HUD.
- Procedural fallbacks for assets that fail to load.

## Controls

| Action | Input |
|---|---|
| Move | WASD |
| Look | Mouse (click to lock pointer) |
| Sprint | Shift |
| Jump | Space |
| Crouch | C or Z |
| Attack / charged attack | Left mouse / hold |
| Block / timed parry | Right mouse |
| Kick | F |
| Throw weapon | G |
| Interact / mount / scavenge | E |
| Change loadout | 1–5 |
| War cry | R |
| Commander wheel | Q |
| Scoreboard | Tab |

## Assets and licensing

The game loads selected open-license 3D models and textures from their upstream CDN/repository URLs. See [THIRD_PARTY_ASSETS.md](./THIRD_PARTY_ASSETS.md) for the source registry and license notes. Third-party assets retain their own licenses; the MIT license in this repository applies to the original game code only.

## Scope and performance

This is an actively developed prototype, not a finished AAA game. Army size is selectable, but larger battles depend on browser, GPU, and device performance. A 100v100 battle has not been benchmarked. Browser-level testing is required on the target device.
