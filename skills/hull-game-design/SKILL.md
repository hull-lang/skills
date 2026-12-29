---
name: hull-game-design
description: Direct game design, concept-to-playable vertical slices, verb interaction matrices, visual readability, and failure-attribution audits for Hull (@hull-lang/engine) games. Use when defining a new game concept, scoping a 30-second vertical slice, diagnosing why a playable prototype feels flat or unfair, or routing work across hull-game-engineering, hull-game-feel, hull-game-loops, hull-3d-assets, hull-engine, and hull-verify-gpu.
---

# Hull Game Design — Concept, Readability & Vertical Slice Direction

Genre-agnostic game-direction skill for **[Hull](https://hull-lang.org)** (`@hull-lang/engine`). Owns *what experience the game should produce* and *which player-facing outcomes prove it*.

**Skill routing (zero overlap — load only what the current task touches):**
- System ownership, file splitting, SoA data-oriented architecture, conformance review -> [hull-game-engineering](../hull-game-engineering/SKILL.md)
- Controls, movement curves, combat frame data, forgiveness, camera, HUD/audio feedback -> [hull-game-feel](../hull-game-feel/SKILL.md)
- Core loops, pacing, Teach-Test-Twist levels, progression, instant retries -> [hull-game-loops](../hull-game-loops/SKILL.md)
- 3D modeling (`hull-3d` `.h3d` / procedural `MegaBuf` / `sculta` `.glb` / `hull-ntc`), silhouettes, turntable QA -> [hull-3d-assets](../hull-3d-assets/SKILL.md)
- Language/compiler/SDK mechanics -> [hull-dev](../hull-dev/SKILL.md) · Engine APIs -> [hull-engine](../hull-engine/SKILL.md) · Static/VQA/120 Hz gates -> [hull-verify-gpu](../hull-verify-gpu/SKILL.md)

---

## 1. One-Page Design Brief (Lock Before Building)

Before writing shaders, menus, or content tables, lock five concrete decisions grounded in **MDA** (Mechanics -> Dynamics -> Aesthetics) and **Self-Determination Theory** (*Competence, Autonomy, Relatedness*):

1. **Target Aesthetic (1–2 emotions max):** Name the intended feeling (e.g., *kinetic mastery*, *tactical tension*, *maritime momentum*, *spatial discovery*). Cut every mechanic that does not serve it.
2. **Core Play Cycle (10–30 s):** State the repeating `Perceive -> Decide -> Act -> Feedback -> Consequence` cycle that holds up on a greybox floor with zero story or meta-screens.
3. **3–5 Player Verbs:** Map each verb directly onto `core/slab.hull` `Input[32]` (`axis_x/y`, `look_x/y`, `trigger_l/r`, `buttons`). Depth comes from verb interactions, not button sprawl.
4. **Camera & Spatial Metrics:** Pick one `CameraRig` mode (`"perspective"`, `"ortho2d"`, `"isometric"`, `"first_person"`, `"third_person"`) and lock base play-space metrics (actor footprint `W/H`, top speed `Vmax`, stopping distance, jump/dash/turn envelope) in `src/content/defs.hull` before building geometry or levels.
5. **Failure & Recovery Contract:** State how failure occurs and how quickly the player returns to a real decision (`< 500 ms` target for high-retry genres; see [hull-game-loops](../hull-game-loops/SKILL.md)).

---

## 2. Verb × World Interaction Matrix (Before Adding Content)

Cross every player verb against every core world property before authoring levels or enemy variants:

| Verb \ World Property | Solid / Cover | Movable / Dynamic | Hazard / Damage | Resource / Trigger |
| :--- | :--- | :--- | :--- | :--- |
| *Move / Steer* | Slide / corner-correct / bank | Push / draft / wake | Avoid / cross safely | Auto-collect / activate |
| *Primary Action* | Ricochet / brace / climb | Impulse / redirect | Interrupt / parry / clear | Harvest / toggle |
| *Mobility / Special* | Phase / mantle / boost | Knockback / tow | Invuln / outrun | Risk-reward shortcut |

**Audit the matrix:**
- Empty rows = redundant verb (cut or merge it).
- High-value unexpected intersections = your game's signature depth (build Teach-Test-Twist beats around them).
- Contradictory cells = rule ambiguities to resolve *before* coding.

---

## 3. Prototype-First Vertical Slice Order

Never polish shaders, menus, or meta-progression before earlier stages pass their player-facing gate:

| Stage | Goal | Exit Proof |
| :--- | :--- | :--- |
| **1. Greybox Toy** | Movement + 1–2 primary verbs feel unmistakable in a simple space with 3 reference landmarks. | Response-curve & input-latency targets measured in simulation (`hull-game-feel`). |
| **2. Core Loop Beat** | Add 1 obstacle/threat, 1 win/loss condition, clean retry, and 1 Teach-Test-Twist progression beat. | Real scripted scenarios prove decisions, clearability, and clean retry (`hull-game-loops`). |
| **3. Readability & Assets** | Replace greybox blocks with `hull-3d` `.h3d`, procedural `MegaBuf`, `sculta` `.glb`, or sprites verified at gameplay camera size. | `cookAssets` clean; turntable + gameplay-camera silhouette proof inspected (`hull-3d-assets`). |
| **4. Feedback & Polish** | Layer game-appropriate amplification (audio, particles, HUD, camera response, hit/contact feedback). | Readable both muted and with audio; zero feedback obscures hazards or hurtboxes. |
| **5. Technical Ship Gate** | Conformance review + full Hull 3-tier verification. | `hull-game-engineering` `PASS` + `hull-verify-gpu` Tiers 0–2 green (`hull check src/render/scene.hull` on zero-`.wgsl` starters; `hull check --wgsl` only on actual `.wgsl` files). |

---

## 4. Visual Readability & Failure-Attribution Laws

1. **Value First, Hue Second (Figure-Ground Separation):**
   - Compress static terrain/background into a mid-low luminance and low-saturation band; reserve high luminance contrast and saturated accents for player, active threats, telegraphs, and interactive affordances.
   - Use `measureFrameReadability(rgba, w, h)` (`core/scene/readability.ts`) as advisory telemetry (clipping, global edge density), **not** as proof of player-vs-background separation — always verify figure-ground separation directly on rendered gameplay frames.
2. **Spatial Affordance Consistency:**
   - Solid barriers, climbable/traversable edges, hazards, and interactive triggers must be distinct in both silhouette and value (never hue alone).
   - Every architectural dimension (doorway, gap, cover height, lane width) must be derived from locked actor metrics in `src/content/defs.hull`.
3. **Dual-Channel Critical Cues:**
   - Pair urgent state changes (incoming threat, low health/fuel, ready charge, offscreen warning) across two channels: visual silhouette/HUD + spatial audio (`SoundEvents` -> `createSpatialAudioBank`).
4. **Juice Serves Legibility:**
   - Feedback that clarifies cause-and-effect increases enjoyment and curiosity (Kao et al., *CHI* 2024); shake, bloom, or particle spam that hides the player's collider or an enemy's windup is a defect.
5. **Failure-Attribution Test (Run on Every Playtest Failure):**
   - Replay the **last 2 seconds before failure** (from `RollingCommandTape` or captured frames) and answer three questions:
     1. *What could the player perceive* (visual + audio) at gameplay distance?
     2. *What valid counter-action remained available* after the cue appeared?
     3. *When did the failure become mathematically inevitable?*
   - If failure became inevitable before a reactable cue appeared, fix the telegraph, camera runway, or spacing — never blame "skill issue."
6. **Negative-Control Discipline:**
   - Every automated design/playtest check must be proven with a negative control (break the cue, close the route, disable the refill) confirming the check actually fails.
