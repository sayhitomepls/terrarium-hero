# Idle Terrarium: Game Design

## 1. Pitch
A cozy 3D idle RPG set on a tiny floating island inside a glass terrarium.
Warp gates open on the island's edge and monsters pour out. Your hero fights
them automatically. Grow stronger, open higher-rank gates, and invite up to 3
friends. Every friend who joins makes the island bigger.

**Feel:** cozy and calm, but satisfying numbers going up. Playable in short
check-ins, rewarding when you return.

## 2. Core loop
1. A warp gate opens and monsters spawn in waves.
2. Heroes auto-fight (walk to nearest monster, attack, use skills when ready).
3. Monsters drop gold, XP, and gear.
4. Spend rewards on upgrades, gear, and skills.
5. Unlock a higher-rank gate with tougher monsters and better rewards.
6. Come back later and collect offline progress.

## 3. Party and island scaling
The "dynamic screen size" is the **island and camera**, not the browser window.

| Party | Island radius | Gates per wave (random) | Camera distance |
|---|---|---|---|
| 1 | 4.0 | 1 to 3 | close |
| 2 | 5.5 | 2 to 4 | pulled back |
| 3 | 7.0 | 3 to 6 | wider |
| 4 | 8.5 | exactly 6 | widest |

- Monster HP does **not** change with party size. Same monsters at every party size.
- Spawn timing does not change with party size either (see section 5).
- **Battlefield layout (like the reference screenshot):** a classic turn-based RPG face-off along the island's diagonal. In the default camera view, heroes stand at the **bottom-right** and gates open at the **top-left**.
- **Fixed hero spawn:** heroes always spawn at the same spot on the bottom-right side, standing side by side in a row. They return there when no monsters are left.
- **Fixed gate slots:** 6 slots packed **close together** (almost touching) along the island's **edge**, in a tight cluster on the top-left side. Every gate faces the **center** of the terrarium. Gates always open in the same fixed order (no random slots). Gate 1 is the top-left center, then the others fan out around it. Left to right the gate numbers read `4 2 1 3 5 6`, so the layout grows like this: 1 gate = `1`, 2 gates = `2 1`, 3 gates = `2 1 3`, 4 gates = `4 2 1 3`, 5 gates = `4 2 1 3 5`, 6 gates = `4 2 1 3 5 6`. Monsters step out and walk across the island toward the heroes.
- More players means more gates per wave, so more monsters (1 per gate) to share. That is the only difficulty scaling from party size.
- Joining: a chunk of land floats in and the camera eases out. The next wave uses the new gate count.
- Leaving: the chunk floats away. The next wave uses the lower gate count.
- Each player's hero is always on screen. Loot and XP are per player, not shared.
- Island and camera values are starting points to tune in playtests.

## 4. Combat
- Heroes target the nearest monster, move into range, and attack on a cooldown.
- Monsters walk toward the nearest hero. (Prototype: they do no damage yet. Add monster attacks in M2.)
- Damage formula (start simple): `damage = attack * random(0.85..1.15) - monster defense`, minimum 1.
- Skills trigger automatically when off cooldown. The player chooses which skills are equipped.
- Floating damage numbers and an HP bar on every monster.

## 5. Warp gates and waves
Combat runs in waves.
1. A wave starts: a random number of gates open (range from the party table), in the fixed slot order from section 3 (gate 1 first).
2. Each open gate releases **1 monster**. So the monster count in a wave equals the gate count.
3. Heroes fight until **every monster is dead**.
4. **1 second after the last monster dies**, the gates close and the next wave starts with a new random gate count (same fixed slot order).
5. The 1 second delay is the same for every party size. There is no timer-based spawning.

Other gate rules:
- Gate ranks: E, D, C, B, A, S. A higher rank means tougher monsters and better loot.
- Boss gates appear every few ranks: one large monster with special attacks.
- Rank unlocks after clearing the previous rank.
- The random gate count is rolled on the server in multiplayer so all players see the same wave.

## 6. Progression
- **Level and XP:** raises base stats (HP, attack, defense).
- **Gear:** weapon, armor, trinket. Rarities: common, uncommon, rare, epic, legendary.
- **Skills:** unlocked by level, upgraded with gold.
- **Classes (M5):** warrior, mage, archer, healer. Healer becomes valuable in parties.
- **Terrarium cosmetics (later):** island themes, decorations, hero skins.

## 7. Idle and offline progress
- Save the timestamp when the player leaves.
- On return: `offline seconds = min(now - lastSeen, cap)` (start with a 12 hour cap).
- Rewards = simulated average kills per second for the current gate x time. Do not simulate every fight.
- Show a "Welcome back" summary: time away, kills, gold, XP, items.
- This math lives in `src/game` and has unit tests.

## 8. Multiplayer (M4)
- Party room with a shareable invite code or link. Max 4 players.
- **The server runs the combat simulation.** Clients only render it. This prevents cheating and desync.
- Server sends state: hero positions, monsters, HP, loot events, party size.
- Gate count is rolled on the server each wave. Gate positions are fixed by the slot order. Monster stats do not scale with party size.
- Plan: Colyseus for rooms, Supabase for login and saves.
- Not an open-world MMO. It is a co-op party game with a simple social lobby.

## 9. Art and audio
- Low-poly, soft pastel colors, glass terrarium dome, gentle floating bob.
- Free packs first (Kenney, Quaternius, Mixamo animations). Placeholder shapes until gameplay is fun.
- Warp gates: glowing purple ring with a swirling center and a particle burst on spawn.
- Soft ambient music, satisfying hit sounds.

## 10. Technical targets
- Runs in a browser on desktop and mobile. No install.
- 60 FPS on a mid-range phone with 4 players and about 25 monsters (use instanced meshes).
- Game logic separated from rendering so it can run on the server and in tests.

## 11. Milestones
| # | Goal | Done when |
|---|---|---|
| M0 | Foundation | Floating island scene runs in Vite project |
| M1 | Solo prototype | Hero auto-kills monsters from a gate |
| M2 | Idle systems | XP, gear, gate ranks, offline rewards, saves |
| M3 | Island scaling | `setPartySize(n)` grows island with bot heroes |
| M4 | Multiplayer | 4 friends play one party via invite link |
| M5 | Depth | Classes, skills, boss gates, polish |
| M6 | Launch | Deployed, analytics, 5-10 friend playtest |

## 12. Out of scope for now
Trading, guilds, open world, PvP, player housing, microtransactions.
Revisit only after M5 and real playtest feedback.

## 13. Open questions
- Should gold and loot be shared or per player? (Current plan: per player.)
- How strong should monster attacks be on heroes in solo play?
- Mobile app wrapper (Capacitor) or browser only?
