# Idle Terrarium

3D idle co-op game. A hero auto-fights monsters that come out of warp gates on a
floating terrarium island. Up to 4 players per party. The island grows and the
camera zooms out as party members join. Full design is in `GAME_DESIGN.md`.

## Stack
- Vite + React + TypeScript
- Three.js via React Three Fiber (`@react-three/fiber`) and `@react-three/drei`
- Later: Colyseus (multiplayer server), Supabase (accounts and saves)

## Folder structure
```
src/
  game/     pure logic: combat, XP, loot, offline rewards. NO Three.js or React imports.
  view/     3D rendering: island, hero, monsters, gates, camera
  ui/       HUD, menus, inventory, party panel
  shared/   types and constants the future server will also import
```

## Rules
1. Game logic lives in `src/game` as plain TypeScript functions. Never import Three.js or React there. The server will reuse this code.
2. Rendering lives in `src/view`. UI lives in `src/ui`. Do not mix them.
3. Use placeholder art (capsules, spheres, boxes) until the gameplay is fun.
4. One feature at a time. Do not build things I did not ask for.
5. Keep files under 300 lines. Split them if they grow.
6. Use instanced meshes for monsters. Keep polygon counts low (phones must run it).
7. Never use random numbers directly in game logic. Pass in a seeded random function so results can be tested and replayed.
8. Write short unit tests for damage, XP, and offline-reward math.
9. After every change: run `npm run build`, fix all errors, then explain what you changed in plain language (I am not a programmer).
10. Ask before adding a new dependency.
11. Suggest a git commit message when a feature works. Do not push unless I ask.

## Battlefield layout
Heroes spawn at a fixed spot at the bottom-right of the screen. Gates sit in 6 fixed
slots along the island edge, in an arc on the top-left side, each facing the center
of the terrarium, like a classic turn-based RPG face-off. With the default isometric camera that means: heroes on +X, gates on -X.
Each wave opens a random NUMBER of gates, but always in fixed slot order. Left to right
the slots read 4 2 1 3 5 6, so 1 gate = [1], 2 = [2 1], 3 = [2 1 3], 4 = [4 2 1 3], and so on.
Gate 1 is the top-left center.

## Commands
- `npm run dev`: start the game locally
- `npm run build`: type-check and build
- `npm test`: run unit tests (add Vitest when first needed)

## Reference prototype
`prototype/terrarium-idle.html` is a single-file demo of the target look and
behavior: floating island in a glass dome, warp gates, auto-combat, damage
numbers, and party size 1-4 growing the island. Rebuild it properly in the
folders above. Do not copy it as one big file.

## Current status
- [ ] M0 Foundation: Vite project, floating island scene, camera
- [ ] M1 Solo prototype: hero, gate, monsters, auto-combat
- [ ] M2 Idle systems: XP, gold, gear, gate ranks, offline progress, saves
- [ ] M3 Island scaling: setPartySize(n) with bot heroes
- [ ] M4 Multiplayer: Colyseus party room, server-authoritative combat
- [ ] M5 Depth: classes, skills, boss gates, polish

Update this checklist when a milestone is finished.
