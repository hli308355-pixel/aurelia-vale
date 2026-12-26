# Aurelia Vale — An Open World Adventure

A complete open-world game in **one self-contained `index.html`** (48.7 KB).
No external assets, no build step, no network: every sprite is drawn with
Canvas 2D and every sound is synthesized with WebAudio. Just open the file
in a desktop browser — it works fully offline.

## How to play

| Key | Action |
|---|---|
| **W A S D** / arrows | Move |
| **Shift** | Sprint (drains energy) |
| **Space** / mouse click | Sword attack |
| **E** | Talk to NPCs / accept & turn in quests |
| **M** | Toggle full map |
| **P** | Pause |

## The world

- **One big map (4200 × 3000)** with five biomes: flower meadows, a pine
  forest, a mirror lake you can wade through, golden desert dunes with
  palms and cacti, and snow-capped northern peaks — connected by dirt paths.
- **Emberbrook village**: 8 houses with lit windows, a fountain plaza
  (heals you nearby), and street lamps that glow at night.
- **Day/night cycle** (4 minutes per day): sun and moon arc across the sky,
  dawn/dusk warmth, stars, fireflies, and warm window light after dark.
- **Dynamic weather**: rain showers sweep in with streaks and a blue wash.
- **3 NPC quests** with dialogue: gather 5 star crystals for Elder Mira,
  squash 6 lake slimes for Finn the Fisher, drive off 4 wolves for Bram
  the Guard — each pays gold and restores health.
- **Combat**: 26 slimes and 12 wolves wander, chase, and fight back.
  Sword swings have knockback, hit particles, floating damage numbers,
  screen shake, XP and levels, and coin drops that magnetise to you.
- **24 hidden star crystals** scattered across every biome to collect.
- **Procedural audio**: a generative pentatonic harp + pad soundtrack and
  synthesized effects (swing, hit, coin, crystal chime, quest fanfare,
  level-up, splashes).
- HUD with health/energy/XP bars, gold & crystal counters, a live clock,
  quest tracker, toasts, dialogue boxes, a minimap (and full map on **M**),
  pause, death screen with run stats, and respawn in the village.
- The title screen plays over a slow cinematic pan of the living world.

## Tech notes

Vanilla JS, ~1,100 lines, organised in commented sections: seeded RNG →
world generation → audio engine → input → combat/quests → pre-rendered
ground → update/AI → painter-sorted rendering → HUD → main loop.
Deterministic world generation means every player explores the same vale.
