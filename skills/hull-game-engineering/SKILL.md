---
name: hull-game-engineering
description: Architect, organize, split, and conformance-review Hull (@hull-lang/engine) game codebases using data-oriented SoA systems-over-features ideology, strict layer and state-ownership boundaries, deterministic tick schedules, bounded overflow contracts, and a blocking pre-plan + post-diff conformance review gate. Use when structuring a Hull game project, adding a new game system, breaking up growing .hull/.ts files, or reviewing game diffs for architecture and determinism conformance.
---

# Hull Game Engineering — SoA Systems, Structure & Conformance Review

Game-engineering architecture and conformance-review skill for **[Hull](https://hull-lang.org)** (`@hull-lang/engine`). Owns *which systems own state, how they compose, where code lives, and whether a diff conforms* — leaving language/SDK mechanics to [hull-dev](../hull-dev/SKILL.md), engine APIs to [hull-engine](../hull-engine/SKILL.md), game direction to [hull-game-design](../hull-game-design/SKILL.md), and GPU/VQA checks to [hull-verify-gpu](../hull-verify-gpu/SKILL.md).

---

## 1. Eight Non-Negotiable Hull Game-Engineering Laws

### 1. Build Systems (Properties + Rules), Not Bespoke Feature Branches
Model behavior through reusable SoA data properties and general rules — ECS-adjacent data-oriented thinking, **without** inventing a speculative generic ECS framework, component registry, or dynamic dispatch table:
- **Do:** Add a `flammable: [N]u32` / `heat: [N]f32` column (or sparse sidecar table) and one `step_fire_system(dt)` pass that operates on any entity with heat.
- **Do not:** Write `burn_tree()`, `burn_crate()`, `burn_door()` feature branches scattered across `step.hull`.
- **Rule of three:** Keep single-use logic inline; extract a shared system only when 2–3 distinct gameplay nouns share the same state transition or invariant.

### 2. One Authoritative Writer Per State Domain
Every authoritative table/column has **exactly one** owning system that mutates it per tick:
- Movement owns `CharState` / actor `pos_*`/`vel_*`, then projects to `Transforms`/`Colliders`.
- Combat owns `hp`, `iframe_ticks`, `hitstop_ticks`, and `AttackSlots`.
- Rendering (`src/render/`) and host (`src/host/`) are strictly **read-only consumers** of sim projections.
- Never run two competing writers (e.g., `step_character_controller` AND a manual `Actors` position integrator updating the same entity).

### 3. Explicit Deterministic Tick Schedule & Deferred Structural Mutations
Keep `src/sim/step.hull` as a readable, linear phase orchestrator with explicit order:
1. `core_snapshot_transforms()` + `snapshot_camera()` + `core_clear_frame_events()`
2. Input edge consumption & command validation (`Input`)
3. Movement & physics integration -> `resolve_solid_collisions()`
4. Combat / interaction / AI systems (stable index iteration; explicit simultaneous-hit policy; dedicated RNG draws)
5. Deferred structural commit (apply queued spawns, despawns, slot releases, and phase transitions at one boundary — never mutate active iteration order mid-loop)
6. Projection sync (`sync_scene_transforms()`, `Camera`, HUD data) + `Clock.tick` advance

### 4. Generational Identity & Complete Row Lifecycle
- Use checked generational `Handle(T)` (or explicit `gen: [N]u32` + `alive` enum) for every cross-table reference (`target`, `owner`, `parent`, `projectile_source`). Dense row indices are valid only for documented 1-to-1 aligned slabs (e.g., `Actors[i] -> Transforms[1 + i]`).
- Every table must define **all five lifecycle operations** explicitly: `spawn` (full row initialization — zero uninitialized leftover columns from reused slots), `despawn` (release owned resources like `AttackSlots` and `Colliders`), `stale-handle read` (safe no-op), `reset` (clears full `0..Table.cap` tail for `--reset-leak-check`), and `sync` (hides inactive rows in `Transforms`).

### 5. Classify Every State Field by Lifecycle
Every piece of game state belongs to exactly one class — never mix classes in one table:

| Class | Hull Declaration | Rollback | Checkpoint Retry | Reset |
| :--- | :--- | :--- | :--- | :--- |
| **Authoritative** | `hull ...` | Exact restore | Restore + deterministic respawn normalize | Full zero-to-`cap` init |
| **Derived** | Recomputed per tick or `derived` | Recomputed | Recomputed | Recomputed |
| **Ephemeral** | `@ephemeral hull ...` | Excluded from hash; skip/dedup host drain during resim | Cleared | Cleared |
| **Persistent Meta** | Outside rewound encounter snapshot (host/meta record) | N/A | Preserved (re-applied post-restore) | Explicit new-run reset only |

### 6. Split by System Ownership (Kill God Files Early)
Follow the 5-layer layout (`content -> sim -> render`, plus TS `assets` and `host`) and split files by **domain ownership**, never arbitrary line-count slicing:

```text
src/
  content/       (data_only: true)  defs.hull, waves.hull, moves.hull (pure tables + populate_defs_*)
  sim/
    schema.hull  (< 200 lines)      @budget, core enums, shared actor/run tables (zero logic)
    movement.hull                   CharState/Actors integration, collision, dash/traversal rules
    combat.hull                     damage, hitstop, i-frames, attack slots, hit ledger
    world.hull                      triggers, checkpoints, spawns, pickups, level hydration bridge
    step.hull    (thin orchestrator) reset_game, normalize_respawn, linear tick schedule
  assets/        (< 350 lines/file) catalog.ts, cook.ts, meshes (.h3d/.glb/procedural)
  render/        (zero .wgsl)       scene.hull?render, renderer.ts, hud_view.ts
  host/          (< 350 lines/file) main.ts (input edges, fixed loop, per-tick audio/VFX drain, retry)
```

**Hard size guardrails:** `schema.hull < 200` lines; every `.hull` module `< 500` lines (`.config.hull` `lint { max_file_lines: 500 }`, split around `350–400`); every `.ts` file `< 350` lines; zero barrel files (`foo.ts` beside `foo/*`); zero `as any` / `as unknown` / `as never` / `!` / `@ts-ignore`.

### 7. Explicit Overflow & Saturation Contracts
Every fixed-capacity table (`Actors`, `Projectiles`, `Contacts`, `SpatialHits`, `SoundEvents`, `VfxSpawns`) must state its overflow policy:
- **Gameplay-critical tables** (`Actors`, `Colliders`, `Contacts`, `SpatialHits`, `Triggers`): never silently corrupt gameplay. Check `resolve_solid_collisions() <= i32(Contacts.cap)`, check `spatial_query_radius(...)` against `SpatialHits.cap`, increment an observable `overflow_count` counter, and size `.config.hull` `capacities` with headroom.
- **Cosmetic rings** (`SoundEvents`, `VfxSpawns`, `DebugDraws`): explicit priority/eviction policy (drop low-priority ambient particles before player-impact cues; cap audio voices via `maxVoices`).

### 8. Clean Hard Cuts & Zero Unverified Claims
- Pre-release / branch-local code: make clean hard cuts (no backwards-compat shims, dead flags, dual schemas, or unused helpers).
- **Important compiler-boundary reality:** `.config.hull` `[layers]` enforces `.hull` imports only (`content`, `sim`, `render`); TypeScript `src/assets/` and `src/host/` boundaries are enforced only by `tsconfig.json` and manual review. Conformance review MUST audit both.

---

## 2. Pre-Implementation Ownership Map (Required for New Systems / Multi-File Changes)

Skip for single-parameter tuning. Before adding a new system, table, or multi-file feature, write this 1-table contract and keep it in sync with the diff:

| System / Module | Reads | Writes (Sole Owner) | Tick Phase | Key Invariant | Scenario + Negative Control |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `sim/combat.hull` | `Actors`, `Input`, `MoveDefs` | `Combatants`, `AttackSlots`, `SoundEvents` | Phase 4 (post-move) | 1 hit per `atk_id`; slot released on death | Hitstop multi-tick test; breaks if `last_hit_atk_id` removed |

---

## 3. Blocking Conformance Review Gate (Post-Diff Audit)

Run before declaring any non-trivial game engineering change ready (non-mutating inspection of the full diff + live files, inspired by `review-work-right`):

### Three Unmerged Audit Axes
1. **Correctness, Determinism & Lifecycle:**
   - Single authoritative writer per column? Zero competing integrators?
   - Complete row init on slot reuse? Owned slots/colliders released on despawn?
   - Per-tick `SoundEvents`/`VfxSpawns` drain (not per-render) + rollback resim guard?
   - Overflow contracts checked (`resolve_solid_collisions() <= Contacts.cap`, `SpatialHits` truncation)?
   - Any non-deterministic host leakage (`Date.now`, `Math.random`, viewport aspect ratio, local camera shake) feeding sim decisions?
2. **Architecture, Boundaries & Anti-Slop:**
   - `.config.hull` `[layers]` green (`content` strictly `data_only: true`)?
   - TS `src/assets/` and `src/host/` clean (`host` never embeds game rules; `render` never mutates sim state; zero hand-written `.wgsl`)?
   - File sizes within guardrails (`schema.hull < 200L`, `.hull < 500L`, `.ts < 350L`)?
   - Zero `W_BOOL_STATE_SOUP`, zero `as any` / `!` / `@ts-ignore`, zero single-use wrapper bloat, zero dead debug code or speculative ECS abstractions?
3. **Verification Evidence (No Fake Green Checks):**
   - `hull fmt --check`, `hull check --budget src/sim/step.hull`, `hull check src/render/scene.hull` (reserve `hull check --wgsl` for actual `.wgsl` files), `hull-vite types --check && tsc -b --force`.
   - `hull run --rollback-check` AND `--reset-leak-check` exercising the actual changed state.
   - Real scenario runner asserting `Clock.tick` advanced + at least one negative control proving the test catches regressions.

### Conformance Verdict Format

```markdown
## Conformance Review: <scope / HEAD SHA>
Verdict: PASS | BLOCKED
Ownership Map vs. Changed Files: <exact match | drift noted>

### Blockers (file:line)
1. [Correctness|Architecture|Verification] `path:line` — <causal defect + concrete fix>

### Verified / Not Verified
- Verified: <exact commands + scenario probes executed>
- Not verified: <exact untested paths, browsers, or runtime surfaces>
```
