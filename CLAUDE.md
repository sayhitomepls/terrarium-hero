# Idle Terrarium

3D idle co-op game built in Unity. A hero auto-fights monsters that come out of
warp gates on a floating terrarium island. Up to 4 players per party. The island
grows and the camera zooms out as party members join. Full design is in
`GAME_DESIGN.md`.

## Stack
- Unity 6 (LTS), Universal Render Pipeline (URP), C#
- Unity Test Framework (NUnit) for unit tests
- Targets: Android first, Windows desktop for development and playtests. iOS and WebGL later.
- Later: multiplayer framework and save backend (decide at M4, see `GAME_DESIGN.md` section 8)

## Folder structure
```
Assets/
  _Project/
    Scripts/
      Game/     pure logic: combat, XP, loot, offline rewards. NO UnityEngine.
                Own assembly (IdleTerrarium.Game.asmdef, "No Engine References" on).
      Shared/   types and constants the future server will also use. NO UnityEngine.
      View/     MonoBehaviours that render: island, hero, monsters, gates, camera
      UI/       HUD, menus, inventory, party panel
    Tests/
      EditMode/ NUnit tests for Game and Shared
    Scenes/
    Prefabs/
    Materials/
    Art/
```

## Rules
1. Game logic lives in `Scripts/Game` as plain C#. Never use `UnityEngine` there (no `Vector3`, `Mathf`, `Random`, `Debug.Log`, `MonoBehaviour`). The server will reuse this code.
2. Rendering lives in `Scripts/View`. UI lives in `Scripts/UI`. Do not mix them. MonoBehaviours read state from `Game` and draw it; they never decide combat rules.
3. Use placeholder art (Unity primitives: capsules, spheres, cubes) until the gameplay is fun.
4. One feature at a time. Do not build things I did not ask for.
5. Keep files under 300 lines. One class per file, file name matches class name.
6. Keep phones fast: GPU instancing / SRP Batcher for monsters, low polygon counts, and object pooling for monsters and damage numbers (no `Instantiate`/`Destroy` per spawn).
7. Never use random numbers directly in game logic. Pass in a seeded random (an `IRandom` interface) so results can be tested and replayed. Never `UnityEngine.Random` in `Game`.
8. Write short EditMode unit tests for damage, XP, and offline-reward math.
9. After every change: make sure the project compiles with zero errors in the Unity Console, run the EditMode tests, then explain what you changed in plain language (I am not a programmer).
10. Ask before adding a new package (Package Manager or Asset Store).
11. Do not hand-edit `.unity`, `.prefab` or `.meta` files unless I ask. For scene or prefab changes, tell me the editor steps instead.
12. Always commit `.meta` files together with their asset. Never commit `Library/`, `Temp/`, `Logs/`, `obj/`, `Build/`, `UserSettings/`.
13. Suggest a git commit message when a feature works. Do not push unless I ask.

## Commands
Open the project with Unity Hub. From a terminal (replace `<version>`):
```
UNITY="C:/Program Files/Unity/Hub/Editor/<version>/Editor/Unity.exe"

# compile check (errors appear in the log)
"$UNITY" -batchmode -quit -projectPath . -logFile -

# run EditMode tests (do not add -quit)
"$UNITY" -batchmode -projectPath . -runTests -testPlatform EditMode -testResults TestResults.xml
```
Close the Unity editor before running batchmode on the same project.

## Reference prototype
`prototype/terrarium-idle.html` is a single-file web demo of the target look and
behavior: floating island in a glass dome, warp gates, auto-combat, damage
numbers, and party size 1-4 growing the island. Rebuild it properly in Unity
using the folders above. Use it as a reference only; do not port it line by line.

## Current status
- [ ] M0 Foundation: Unity project (URP), floating island scene, camera
- [ ] M1 Solo prototype: hero, gate, monsters, auto-combat
- [ ] M2 Idle systems: XP, gold, gear, gate ranks, offline progress, saves
- [ ] M3 Island scaling: SetPartySize(n) with bot heroes
- [ ] M4 Multiplayer: party room, server-authoritative combat
- [ ] M5 Depth: classes, skills, boss gates, polish

Update this checklist when a milestone is finished.
