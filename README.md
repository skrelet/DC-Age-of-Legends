![Project Logo](https://via.placeholder.com/150)

# 🌟 DC: Age of Legends - Crisis Frontier

A DC themed isometric action-RPG

[![Contributors](https://img.shields.io/github/contributors/username/project.svg?style=flat-square) ](https://github.com/username/project/graphs/contributors)[![Stars](https://img.shields.io/github/stars/username/project.svg?style=flat-square) ](https://github.com/username/project/stargazers)[![Issues](https://img.shields.io/github/issues/username/project.svg?style=flat-square) ](https://github.com/username/project/issues)[![License](https://img.shields.io/github/license/username/project.svg?style=flat-square) ](https://github.com/username/project/blob/master/LICENSE)[![CI](https://img.shields.io/github/actions/workflow/status/username/project/ci.yml?style=flat-square)](https://github.com/username/project/actions)

[View Demo](#-demo) · [Report Bug](https://github.com/username/project/issues/new?labels=bug) · [Request Feature](https://github.com/username/project/issues/new?labels=enhancement)



## 🚀 About DC: Age of Legends
> **Action RPG developed in Unity**

Write 2–3 sentences explaining:
- An isometric action-RPG themed in DC universe. Pick a hero and fight through crisis in locations such as Gotham and Metropolis.
Collect loot and gear to level up and take down enemies like Darkseid and Brainiac to name a few.



## 🎮 Controls

| Input | Action |
|---|---|
| `W A S D` | Move (camera-relative) |
| Mouse | Aim |
| Left Mouse (hold) | Basic attack (rate = hero attack speed) |
| `1` / `2` / `3` | Abilities (see hero card for what each does) |
| `Q` | Quick-use ability #2 (often the dash/shield) |
| `R` | **Ultimate** |
| `Space` | Dodge dash toward cursor |
| Walk over glowing loot | Pick it up |
| Click item in bag (right panel) | Equip it |
| `Esc` | Pause |



## 🦸 Heroes

| Hero | Role | Signature | Ultimate |
|---|---|---|---|
| **Superman** | Tank | Heat Vision pierce, Super Leap slam, Freeze Breath slow | Solar Rage nova |
| **Batman** | Crit melee | Batarang fan, Smoke Bomb heal/shield, Grapnel dash | Detective Fury |
| **Wonder Woman** | Balanced warrior | Lasso pull, Shield Bash, Whirlwind | Godwave |
| **The Flash** | Speed / AoE | Lightning Dash, Cyclone, Speed Force Rain | Multiverse Rush |
| **Green Lantern** | Ranged constructs | Guardian Shield heal, pierce Railgun, Light Bombs | Emerald Cataclysm |
| **Harley Quinn** | Chaos brawler | Exploding Pies, Hammer Smash, Laughing Gas slow | Mad Love Party |

Each hero has unique stats, a passive (e.g. Flash +25% speed, GL −20% ability costs,
Superman faster energy regen at full HP), 5 abilities, and procedural model colours/cape.



## ⚔️ Systems

- **Waves & bosses** — 10 hand-paced waves (scaling HP/damage, mixed Thugs, Henchmen,
  LexBots, Parademons, Brutes), boss every 5th wave, victory screen + endless mode.
- **Loot & gear** — Common→Legendary drops (22% base, guaranteed on bosses) across
  Weapon/Armor/Trinket/Boots slots; walk-over pickup, click-to-equip bag UI, auto-equip
  into empty slots, stats folded into damage/defense/HP/speed/crit.
- **Progression** — XP & levels (+HP/damage per level, heal burst + shield on level-up),
  energy resource with cooldowns, shields, slows, piercing & exploding projectiles, dash attacks.
- **Presentation** — Isometric follow camera with shake, procedural Gotham arena with
  skyline & glowing monument ring, floating damage numbers, synthesized SFX, full HUD
  (HP/energy/XP/shield bars, boss bar, wave counter, hotbar with cooldown sweep, loot bag).



## 📝 Notes

- Built-in Render Pipeline & legacy UI text are used deliberately so the project opens
  with zero package downloads. Swapping in TextMeshPro / URP is drop-in.
- FX are pooled primitives (transparent emissive spheres/rings) — replace
  `VisualFactory.CreateEffect` with particle systems/VFX Graph when art is available.
- Ideas to extend: co-op (Mirror/Netcode, one `PlayerController` per client), hero
  talent trees & skill points, crafting, raids on Apokolips, voice barks, save system.




## 📂 Project Structure

```
Assets/
  Scripts/Core/      Pure C# game data & math (no UnityEngine) — heroes, abilities,
                     items/loot generator, enemies/waves, combat formulas.
  Scripts/Game/      Unity layer — GameManager (waves/camera/state), PlayerController
                     (movement, abilities, gear, threat), EnemyController (AI),
                     Projectile, LootPickup, VisualFactory (procedural models/arena),
                     HUD, HeroSelectUI, Bootstrap (auto-start).
  Editor/            Tools > DC_AoL > Build Main Scene menu.
Tests/CoreTests/     Standalone .NET console tests for the Core logic (see below).
```



### Prerequisites
- Unity **2022.3 LTS** or newer (developed against 2022.3; Unity 6 works too)

