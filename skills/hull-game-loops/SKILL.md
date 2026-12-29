---
name: hull-game-loops
description: Design and verify core gameplay loops, Teach-Test-Twist (Kishotenketsu) level pacing, data-driven level bridges, sub-millisecond instant retries (distinct from netcode rollback and persistent meta), and scenario-based balance/reachability verification in Hull (@hull-lang/engine) games. Use when structuring micro/meso/macro loops, authoring level progression in src/content/defs.hull and core/level/, implementing checkpoint retries with SlabRuntime, or running multi-policy headless sweeps.
---

# Hull Game Loops — Core Loops, Pacing, Retries & Balance Sweeps

Loop-architecture, level-pacing, and headless balance verification playbook for **[Hull](https://hull-lang.org)** (`@hull-lang/engine`). Keeps progression structures **genre-conditional** — arcade, puzzle, racing, and sandbox games do not need roguelite macro-progression or combat TTK curves.

---

## 1. Core Loop & Decision-Density Design

1. **Micro Loop (`2–30 s`, mandatory in every genre):** `Perceive -> Decide -> Act -> Immediate Feedback -> Changed Situation`.
   - **Decision-Density Gate:** Before adding a second room, economy, or meta-screen, verify that 30 seconds of play on a single greybox space produces **>= 2 meaningful decisions every 10 seconds** (positioning, timing, resource tradeoff, or route choice). If not, fix the verb interaction — never hide a flat micro-loop behind unlock trees.
2. **Meso Loop (`1–15 min`, encounter / lap / stage):** Escalates tension and releases it via sawtooth pacing (high-intensity beat -> brief breath/choice beat -> twist beat).
3. **Macro Loop (optional — only when genre calls for it):** Meta-upgrades or campaign unlocks earn their keep **only when their outputs alter micro-loop decisions** (new verb interactions, route options, or build tradeoffs), never raw `+5% stat` treadmill padding.

---

## 2. Teach, Test, Twist (Kishōtenketsu Pacing)

Changing player controls/physics *and* obstacle timing in the same beat obscures why a player failed. Isolate **one new variable per beat** across four beats:

| Beat | Purpose | Design Rule |
| :--- | :--- | :--- |
| **1. Teach (Safe)** | Introduce mechanic with zero death penalty. | Safe floor under the first jump, wide lane for first drift, or 1 slow isolated enemy. Missing returns the player immediately to retry. |
| **2. Test (Standard)** | Require intentional mastery of the taught rule. | Add real consequence (height obstacle, gap, hazard, or pair of threats) with zero new controls. |
| **3. Twist (Mutate 1 Rule)** | Change **one** environmental/system variable. | Make the barricade move (height -> timing), add crumbling ground (dash-reset chain), or combine two already-taught mechanics in one space. |
| **4. Conclusion (Mastery)** | High-expression payoff. | Rapid chained use of the taught + twisted skill to reach the goal, shortcut, or boss resolution. |

### Bridging `core/level/` Hydration Into Authoritative Game Semantics
`parseLevelJson`, `parseLdtkLevel`, and `extractLevelFromGlb` (`core/level/`) parse `solids`, `spawns`, `triggers`, `hazards`, and `lights`, and `hydrateLevelToSlab` populates static solids/surfaces/spawn transforms — **it does not execute your game's trigger or spawn rules.** Every game must implement a thin, deterministic hydration bridge in `src/sim/` + `src/host/`:
1. Register static `solids` into `Colliders` (`layer = 2`, `prop_flags = 1`) and `Transforms`.
2. Materialize `spawns` (`spawn_player`, `spawn_enemy_*`, `spawn_pickup_*`) into authoritative sim tables (`Actors`, `Combatants`, `Pickups`) in deterministic sorted ID order.
3. Copy `triggers` (`trigger_checkpoint`, `trigger_goal`, `hazard_*`) into a compact authoritative `TriggerZones[64]` table with explicit `enum TriggerKind` and `fired_mask` (so one-shot rewards and checkpoints never double-fire on overlap).
4. Transition levels atomically through `SceneManager` (`core/scene/manager.ts`).

---

## 3. Rollback vs. Instant Retry vs. Persistent Meta (Never Conflate)

A rolling netcode `SnapshotRing` (`parts/net/snapshot_ring.ts`) uses modulo slots and silently overwrites old checkpoints (`restore` returns `false` on eviction). **Never store room checkpoints in `SnapshotRing`**, and never restore a full slab blindly without separating these three operations:

| Operation | Storage & Exact Contract | Hash / State Invariant |
| :--- | :--- | :--- |
| **Netcode Rollback** | `SnapshotRing` (bounded recent ticks) + `RollingCommandTape`. | Restores exact historical bytes and replays identical recorded inputs -> **bit-exact `hull_slab_hash()`** vs uninterrupted run. Never mutate authoritative fields post-restore. |
| **Instant Retry (`< 500 ms`)** | Dedicated pinned `Uint8Array` captured via `SlabRuntime.snapshotInto(checkpointBuf)` at the **real decision line** (cut empty runbacks). | Restores canonical checkpoint bytes, then runs deterministic `normalize_respawn()`: reset transient combat timers/shake, copy `Transforms -> prev_*` (`core_snapshot_transforms()`) and `Camera -> CameraPrev` (prevents 1-frame render smear back to checkpoint), re-apply persistent run counters (`attempt_count += 1`), and set `suppressed_buttons` so still-held keys require release before rearming. |
| **Persistent Meta / Progression** | Stored outside rewound encounter state (separate host/meta struct or re-hydrated post-checkpoint) and committed **once** on confirmed milestone. | Retrying an encounter never duplicates a claimed reward and never erases `attempt_count` or confirmed unlocks. |

**Audit retry dead time:** Fail 5 times in a row. Cut unskippable fades `> 250 ms`, repeated dialogue, and forced camera pans. Verify the spawn point is never inside an active hazard or immediate aggro swing.

```hull
enum RunPhase {
  Title
  Playing
  RewardDraft
  DeadWait
  Victory
}

hull RunState[1] {
  phase: RunPhase
  room_idx: u32
  checkpoint_id: u32
  attempt_count: u32
  dead_ticks: u32
}
```

---

## 4. Economy & Difficulty Levers (Conditional)

When a game has resources, builds, or escalating waves, keep all tuning tables in `src/content/defs.hull` (`data_only: true`):
- **Choice tension over linear sinks:** If a currency exists, give players competing tradeoffs (risk vs safety, immediate vs scaling) rather than one mandatory spend button.
- **Anti-snowball & mercy valves:** Bound runaway positive/negative spirals with explicit caps or deterministic pity counters stored in slab (never unseeded JS `Math.random()`).
- **No dominant-strategy collapse:** Every power spike should carry a positional, timing, or counter-archetype tradeoff so one policy does not trivialize every beat.

---

## 5. Scenario-Based Balance, Reachability & Overflow Verification

Repeating a static scripted input (like walking diagonally into a pillar for 3,600 ticks) proves **nothing** about reachability or balance, and `--reset-leak-check` does **not** exercise pinned-checkpoint retry. Build small, real scenario runners over `SlabRuntime` (calling the game's actual exported step/input functions and asserting `Clock.tick` advances):

1. **Reachability Envelopes (replaces static jump-ratio guesses):**
   - For every gap/ledge/hazard beat, sweep launch position, approach speed, jump hold duration, moving-platform phase, and dash state across real `step_*` execution.
   - Report the **width of the successful input window** (in ticks/meters) rather than a single magic ratio; flag beats with razor-thin (`<= 2 f`) unintended windows or zero solutions.
2. **Multi-Policy Strategy Dominance Sweep:**
   - Run identical seeds (`>= 10` seeds) under 3–4 simple scripted policies (or lightweight `parts/nn/` bots): *minimal-input*, *aggressive*, *defensive/kiting*, *greedy-loot*.
   - Compare completion rate, damage taken, elapsed ticks, and resource ratios. Retain any seed where a degenerate policy dominates or soft-locks (reporting `seed`, `input tape`, `first failed tick`, and key slab cells).
3. **Retry Normalization & Saturation Proof:**
   - Assert two consecutive checkpoint retries (`snapshot -> play 60t -> die -> retry -> step 10t`) produce **identical normalized `hull_slab_hash()`** (modulo `attempt_count`) and zero stray buffered jumps.
   - Check collision saturation using the **return value** of `resolve_solid_collisions() <= i32(Contacts.cap)` (not `Contacts.len < Contacts.cap`, which rejects valid exact-capacity ticks and hides dropped contacts).
4. **Negative Control:** Widen a gap past the envelope, remove checkpoint respawn normalization, or spike one weapon's DPS 5× and confirm the corresponding scenario test fails.
