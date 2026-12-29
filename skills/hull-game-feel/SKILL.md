---
name: hull-game-feel
description: Engineer responsive controls, movement curves, input edge capture, camera intent, combat frame data, forgiveness mechanics, delayed HUD bars, and layered spatial audio in Hull (@hull-lang/engine) games. Use when tuning movement feel, input latency/buffering, coyote time, faster falling, variable jump height, corner correction, dash resets, hitstop, forgiving hurtboxes, animation cancels, attack telegraphs, i-frames, attack slots, last-chance health, bullet/pickup magnetism, offscreen threat cues, camera look-ahead, or layered impact SFX.
---

# Hull Game Feel — Physicality, Forgiveness & Amplification

Genre-conditional game-feel engineering playbook for **[Hull](https://hull-lang.org)** (`@hull-lang/engine`). Apply **Section 1** to every interactive game; pull **Sections 2–4** only when your game's verbs actually use those mechanics (a sailing, racing, or puzzle game does not need coyote time or attack slots).

---

## 1. Universal Feel Foundations (Every Real-Time Game)

### 1.1 Derive Parameters From Movement Response Curves
Never guess raw `accel` / `friction` / `gravity` constants. Lock measurable feel targets first, then derive parameters and assert them in simulation:
- **Time to 90% top speed** (e.g., `0.08–0.15 s` snappy arcade; `0.35–0.80 s` heavy vehicle/vessel).
- **Stopping distance & reversal distance** (from full speed to `0`, and full `+V` to `-V`).
- **Apex height & apex time** (if jumping: `v0 = 2 * H / t_apex`, `g = 2 * H / t_apex^2`).
- **Landing / impact recovery** (ticks until full directional authority returns).

### 1.2 Input Edge Capture & Zero-Lost-Tap Contract
Sampling held buttons once per render drops fast taps between fixed ticks, and clearing slab `Input.buttons` on respawn manufactures a phantom press on the next tick if the host re-writes a still-held key:
- Capture press and release edges per host event (`KeyboardState.consumePressed` / dedicated edge ring), consume edges **once per sim tick**, and record exact per-tick inputs into `RollingCommandTape`.
- On respawn/state-lock, store a `suppressed_buttons: u32` mask and **require the player to release the bit before rearming it** — never just zero `Input.buttons`.
- **Input-to-visible-response audit:** Trace `hardware event -> sim tick acceptance -> first changed slab pose -> first rendered frame` (accounting for fixed-step interpolation alpha). Test zero-step frames, multi-substep frames, `window.blur`, held respawn, and press+release within one render interval.

### 1.3 Camera Look-Ahead & Shake Hygiene
- **Look-Ahead:** Offset `Camera.target_*` (`15–25%` viewport) only after sustained intent (`abs(v) > threshold` for `>= 8–12` ticks) to ignore micro-jitters; critically damp into offset and leave `>= 25%` runway behind the player for pursuers. Snapshot `CameraPrev` alongside `core_snapshot_transforms()` so `> 60 Hz` render interpolation stays lockstep with `Transforms`. Test sudden right -> stop -> left reversals.
- **Shake:** Decay `Camera.shake` exponentially via `Camera.shake_decay`; cap amplitude so shake never obscures hitboxes, projectiles, or telegraphs.

### 1.4 Layered Impact Audio & Per-Tick Drain Hygiene
- **3-Layer Stack (`SoundEvents[64, ring]` -> `createSpatialAudioBank`):** (1) **Crack** (bright transient on frame 0), (2) **Thump** (low weight mixed under crack), (3) **Room tail** (short outdoors, longer indoors, ducked on rapid multi-hits so tails never bury incoming threat cues). Use `pitchJitter: 0.04–0.08` and enforce `maxVoices` (default `16`).
- **Critical Hull Drain Law:** `core_clear_frame_events()` wipes `SoundEvents` and `VfxSpawns` every tick. Drain `SoundEvents`/`VfxSpawns` **at the end of every authoritative sim tick** (draining once per render drops intermediate substep events; draining during rollback resimulation duplicates sounds). Deduplicate or gate audio emission on confirmed ticks only.

---

## 2. Platformer & Traversal Feel (Conditional)

`parts/character/controller.hull` provides rollback-safe move-and-slide, `coyote_time`, `jump_buffer`, `step_height`, `max_slope_cos`, `accel`, `air_accel`, and `friction`. **Warning:** Do not run `step_character_controller` alongside a second position integrator (such as the starter's `Actors` loop) — pick **one** authoritative movement writer and sync `Transforms`/`Colliders` from it.

| Technique | Starter Range (`60 Hz`) | Exact Hull Behavior & Subtle Trap |
| :--- | :--- | :--- |
| **Coyote Time** | `80–120 ms` (`5–7 f`) | `CharParams.coyote_time[0]`. Starts on ledge exit; immediately zeroed on any jump (`controller.hull:429`) so double-taps cannot double-jump. `> 150 ms` allows mid-pit jumps. |
| **Input Buffering** | `80–120 ms` (`5–7 f`) | **Tick-order trap (`controller.hull:423–542`):** `step_character_controller` consumes `jump_buf_timer` *before* movement and ground detection, so a buffered jump triggers on the **next** tick after touchdown. Also track `buffered_jump_released` if you want pre-landing short taps to produce short hops instead of full-height jumps. |
| **Faster Falling** | `1.4×–1.8×` descent `g` | Apply `(fall_mult - 1.0) * gravity * dt` **before** integration (or via `CharParams.gravity` when `vy < 0.0` before stepping) so position responds on the same tick. Initialize `fall_mult` explicitly in `reset` (zero-init breaks physics!). Re-measure horizontal jump envelopes after tuning. |
| **Variable Jump** | Frame-1 launch; `0.45–0.55×` cut | Launch at full `jump_speed` on press frame 1. On release edge, cut `vy` **only while `vy > 0.0`**. Never cut after apex (`vy <= 0.0`). |
| **Dash Resets** | Instant floor-only refill | Refill strictly when `CharState.grounded[i] != u32(0)` (uses `ground_ny >= max_slope_cos`, ignoring wall brushes). Flip diegetic cue (color/HUD pip) on the exact tick charge changes. |
| **Collision Forgiveness** | `4–12 cm` corner/ledge nudge | Beyond timers: add ceiling corner nudges (slide around a `<= 25%` head-edge clip instead of dead-stopping a jump), ledge-top step-up (`CharParams.step_height`), moving-platform velocity inheritance, and bounded ground snapping on slopes. Test mirrored left/right symmetry. |

---

## 3. Action Combat Feel & Fairness (Conditional)

Use **empirical reaction floors** as sizing anchors, not rigid universal laws: simple auditory RT averages `~140–170 ms` (`9–10 f`), simple visual RT `~200–250 ms` (`12–15 f`), and choice RT under combat mental stack adds `~100–150 ms` (`6–9 f`) — so truly reactable visual enemy windups start around **`330–420 ms` (`20–25+ f`)** (or `~250 ms` with a distinct audio cue).

| Technique | Starter Range (`60 Hz`) | Exact Hull Contract & Trap Prevention |
| :--- | :--- | :--- |
| **Hit Stop** | Light `2–3 f`; Heavy `5–8 f` | Specify global vs per-actor freeze, which clocks pause, and **commit damage + `last_hit_attack_id` once per attack instance** so a frozen active hitbox never re-hits or perpetually renews hitstop. Coalesce multi-pellet hits with `max`, never `+=`. Queue `pending_kb_*` and release knockback when `hitstop_ticks` hits `0`. Keep input buffering active during freeze. |
| **Forgiving Hurtboxes** | Inset `15–25%` inside silhouette | Keep `Colliders.layer` bit `0` (`u32(1)`) = dynamic solid, bit `1` (`u32(2)`) = static solid (`prop_flags & u32(1)`). Put non-solid hurtboxes (`prop_flags = u32(0)`) on bit `2` (`u32(4)`) player / bit `3` (`u32(8)`) enemy. Audit close calls with `DebugDraws` (`createDebugLinePass`). |
| **Animation Cancels** | Hit-confirm cancel; whiff commits | `AttackPhase` (`Idle` / `Windup` / `Active` / `Recovery`). Allow dodge cancel only when `hit_confirmed != u32(0)` in late `Active`/`Recovery`, and **immediately clear active hitbox on cancel**. |
| **Attack Telegraphs** | `>= 20–25 f` distinct silhouette | Distinct pose per attack (verify muted at gameplay camera distance via `renderAssetSheet` poses + audio cue). Lock strike direction at commit — no late homing that lies about the telegraph. |
| **Invincibility Frames** | `8–14 f` starting frames `0–2` | Sync `iframe_ticks` to the visible tuck pose; enforce vulnerable recovery + cooldown gap; use `last_hit_attack_id` to define whether lingering waves can hit after i-frames end. |
| **Last-Chance Health** | Pre-hit `>= 20–25%` HP; `0.5–0.8 s` escape i-frames | Clamp lethal hit to `1 HP` once per encounter when `hp >= threshold` and `last_chance_ready == u32(1)`. Grant brief escape `iframe_ticks` against multi-hit bursts. Reset **only on encounter/checkpoint**, never on small heals. |
| **Delayed Health Bars** | `0.25–0.40 s` hold + smooth drain | Drop authoritative `hp` immediately; hold lagging `chip_hp` and extend `chip_hold` on chained combo hits. Draw in 1 pass via `createHudPass` (bg -> pale `chip_hp` -> solid `hp`). Drive death strictly from `hp`. |
| **Attack Slots** | `1–2` melee, `1–2` ranged | Store `SlotKind` (`None` / `Melee` / `Ranged`) per enemy (never a bare boolean flag!). Derive active counts or assert equivalence every tick. Release on `Idle`, interrupt, or death. Break simultaneous claims in deterministic order with dedicated arbitration RNG; give waiting enemies flanking/cover jobs. |
| **Offscreen Attacks** | Sim-space perception + local edge cue | **Multiplayer/determinism law:** Never gate authoritative AI on TS `projectAabb`, local aspect ratio, or camera shake. Compute visibility/cone + LOS in deterministic sim space (`Camera` pose + `raycast_collider_hit`); let local rendering draw screen-edge `HudPass` warnings and spatial audio. Let offscreen enemies reposition (never insta-cancel mid-windup on camera spin). |

### Complete Combat Transaction Contract (Rollback-Safe `.hull`)

```hull
enum AttackPhase {
  Idle
  Windup
  Active
  Recovery
}

enum SlotKind {
  None
  Melee
  Ranged
}

hull Combatants[64] {
  hp: [64]f32
  max_hp: [64]f32
  chip_hp: [64]f32
  chip_hold: [64]f32
  last_chance_ready: [64]u32
  iframe_ticks: [64]u32
  hitstop_ticks: [64]u32
  pending_kb_x: [64]f32
  pending_kb_z: [64]f32
  atk_phase: [64]AttackPhase
  atk_id: [64]u32
  last_hit_atk_id: [64]u32
  hit_confirmed: [64]u32
  slot_kind: [64]SlotKind
}

// One-hit-per-attack-instance commit with pellet coalescing & deferred knockback release
fn apply_combat_hit(
  attacker: u32,
  victim: u32,
  dmg: f32,
  kb_x: f32,
  kb_z: f32,
  freeze_ticks: u32,
) -> bool {
  if attacker >= Combatants.cap or victim >= Combatants.cap {
    return false
  }
  if Combatants.iframe_ticks[victim] > u32(0) or Combatants.hp[victim] <= 0.0 {
    return false
  }
  let aid = Combatants.atk_id[attacker]
  if aid == u32(0) or Combatants.last_hit_atk_id[victim] == aid {
    return false
  }
  Combatants.last_hit_atk_id[victim] = aid
  Combatants.hit_confirmed[attacker] = u32(1)

  let old_hp = Combatants.hp[victim]
  let mut next_hp = max(old_hp - dmg, 0.0)
  let threshold = Combatants.max_hp[victim] * 0.25
  if next_hp <= 0.0 and old_hp >= threshold and Combatants.last_chance_ready[victim] != u32(0) {
    next_hp = 1.0
    Combatants.last_chance_ready[victim] = u32(0)
    Combatants.iframe_ticks[victim] = u32(36)
  }
  Combatants.hp[victim] = next_hp
  if Combatants.chip_hp[victim] < old_hp {
    Combatants.chip_hp[victim] = old_hp
  }
  Combatants.chip_hold[victim] = 0.30

  // Coalesce hitstop via max (never +=) and hold knockback until freeze expires
  Combatants.hitstop_ticks[attacker] = max(Combatants.hitstop_ticks[attacker], freeze_ticks)
  Combatants.hitstop_ticks[victim] = max(Combatants.hitstop_ticks[victim], freeze_ticks)
  Combatants.pending_kb_x[victim] = kb_x
  Combatants.pending_kb_z[victim] = kb_z
  return true
}
```

---

## 4. Shooter & Loot Magnetism (Conditional)

- **Bullet Magnetism (`1.5°–3.5°` gamepad, `0°–1.0°` mouse):** Gather candidates via `spatial_query_radius` (**check `hits < SpatialHits.cap` or handle truncation** so crowded scenes never drop the closest target), reject cover-blocked targets via `raycast_collider_hit`, leave shot neutral if two targets tie within `0.5°`, render tracer along the **real corrected path**, and record assist settings in authoritative input/config when multiplayer or replayable.
- **Pickup Magnetism (`pull = 2.0–3.5 m`, `collect = 0.6 m`):** Gate pull with `raycast_collider_hit` wall LOS check so walls never leak loot across rooms; accelerate smoothly toward live actor position.

---

## 5. Scenario-Driven Feel Verification (With Negative Controls)

**Do not rely on `core/host/inspect.ts` blindly** — `inspect.ts` optionally calls `step_tick`/`set_input` and still reports `ticksStepped` even when a game exports `step_game` instead of `step_tick`. Always run a targeted scenario test (calling the game's actual exported actions via `SlabRuntime` or `hull run`) that **asserts `Clock.tick` advanced** and checks exact behavioral curves:

- **Movement curve test:** Step from rest to 90% speed, release to stop, reverse direction, and assert measured ticks/distances match Section 1.1 targets.
- **Input & respawn test:** Tap press+release within one frame, die with jump held, restore checkpoint, and assert zero phantom jump on frame 0 + rearm only after release.
- **Combat transaction test:** Step active hitbox across 5 ticks of hitstop -> assert damage applied **once**, knockback applied **only when `hitstop_ticks` reaches `0`**, and killing a slot holder immediately frees its `SlotKind`.
- **Negative control:** Temporarily disable `last_hit_atk_id`, coyote clear, or dash-refill guard and confirm the corresponding scenario test fails.
