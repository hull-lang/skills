![Hull Skills](docs/assets/banner.png)

# `hull-lang/skills`

> [!WARNING]
> **Early beta — very unstable.** Hull is under active, rapid development. Skills, syntax, CLI flags, and APIs will change or break without notice. This repository is **not accepting external contributors or pull requests** yet.

Portable agent skills for **[Hull](https://hull-lang.org)** — giving coding agents the exact syntax, WebGPU/Wasm engine laws, and fail-closed 3-tier verification gates needed to ship 120 Hz simulations, 3D/CAD, physics, charts, and WebGPU apps without shader bugs, CPU/GPU layout drift, or GPU resource leaks.

```sh
npx skills add hull-lang/skills
```

## Included Skills

| Skill | Path | What It Gives Coding Agents |
| :--- | :--- | :--- |
| **`hull-dev`** | [skills/hull-dev/SKILL.md](skills/hull-dev/SKILL.md) | Locked `.hull` SoA syntax, `@budget`/`@unit` proofs, `[layers]`, `@compute`/`@vertex`/`@fragment`, `@hull-lang/vite` query imports (`.hull?wasm\|canvas\|sim\|structs\|compute\|render`, `// @hull-structs`, `GPU_TABLES` column offsets), zero-copy `prog.simd`, and `@hull-lang/sdk` primitives (`createGpuContext`, `createGpuGraph`, `createViewportHost`, `dispatchChainedCompute`, `dispatchCoalescedCompute`, `createHullStage`, `useHullStage`) with fixed-timestep and TBDR MSAA rules. |
| **`hull-engine`** *(opt-in)* | [skills/hull-engine/SKILL.md](skills/hull-engine/SKILL.md) | Opt-in game engine layer (`@hull-lang/engine@0.8.0` on Hull `0.15.0`): canonical `core/slab.hull`, 3D `core/physics.hull`, $O(1)$ `core/spatial.hull`, CSR `core/fact_graph.hull`, 5-mode `CameraRig`, 3-pass GPU frustum culling, First-Principles PBR + pluggable shader hooks + `hull-ntc`, dynamic lighting & shadows, GPU-instanced 2D/2.5D sprites & LDtk tilemaps, kinematic character controller, spatial WebAudio SFX, SDF 2D HUD, depth-aware post-process, `sky`/`ocean`/`particles`, neural primitives (`mlp_infer`/`online_adapt`/`ortho_cell`), `net` rollback, `SlabRuntime`, and `inspect.ts` glass-box CLI. |
| **`hull-verify-gpu`** | [skills/hull-verify-gpu/SKILL.md](skills/hull-verify-gpu/SKILL.md) | Ordered fail-closed verification (`Tier 0`: `<5 ms` `hull check --budget` & `hull check --wgsl --json` -> `Tier 1`: `hull vqa` pixel/SSIM/seam/tiling oracles + contact-sheet inspection -> `Tier 2`: `hull-vite perf` 120 Hz Retina soak & GPU leak gate) plus concrete anti-pattern triage. |
| **`hull-game-design`** *(opt-in)* | [skills/hull-game-design/SKILL.md](skills/hull-game-design/SKILL.md) | Genre-agnostic game direction & router: 1-page MDA/SDT brief, verb × world interaction matrix, 5-stage prototype-first vertical slice protocol, figure-ground readability laws, 2-second failure-attribution test, and cross-skill routing. |
| **`hull-game-engineering`** *(opt-in)* | [skills/hull-game-engineering/SKILL.md](skills/hull-game-engineering/SKILL.md) | Hull-flavored data-oriented SoA game architecture: systems-over-features (ECS-adjacent without speculative frameworks), single authoritative writer, explicit linear tick schedule, generational `Handle(T)` lifecycle, domain file splitting (`<200L` schema / `<500L` `.hull` / `<350L` TS), bounded overflow contracts, and blocking pre-plan + post-diff conformance review. |
| **`hull-game-feel`** *(opt-in)* | [skills/hull-game-feel/SKILL.md](skills/hull-game-feel/SKILL.md) | Genre-conditional tactile feel & feedback: movement response curves, zero-lost-tap input edges, camera look-ahead/hysteresis, per-tick 3-layer spatial audio, platformer traversal/forgiveness (coyote time, input buffer, faster falling, variable jump, dash resets, corner correction), complete rollback-safe combat transaction (hitstop, hurtboxes, cancels, telegraphs, i-frames, attack slots, last-chance health, delayed HUD bars, sim-space offscreen rules), and shooter/loot magnetism. |
| **`hull-game-loops`** *(opt-in)* | [skills/hull-game-loops/SKILL.md](skills/hull-game-loops/SKILL.md) | Core loop decision density, Kishōtenketsu Teach-Test-Twist level pacing + `core/level/` game hydration bridge, strict separation of netcode rollback (`SnapshotRing`) vs pinned `<500 ms` instant retries (`SlabRuntime.snapshotInto` + respawn normalization) vs persistent meta, reachability envelopes, and multi-policy dominance sweeps. |
| **`hull-3d-assets`** *(opt-in)* | [skills/hull-3d-assets/SKILL.md](skills/hull-3d-assets/SKILL.md) | Lightweight 3D asset & material pipeline: built-in `hull-3d` Sculta-Pipe `.h3d` (4-tool MCP) vs procedural `MegaBuf` vs `sculta`/glTF 2.0 `.glb` (skinned/organic) + `hull-ntc` neural material compression, Valve silhouette/value readability, real `@hull-lang/engine` MegaBuf/material/NTC traps, `cookAssets`, `renderAssetSheet` turntable/pose QA, and gameplay-camera proof. |

## Related Repositories

- [`hull-lang/hull`](https://github.com/hull-lang/hull) — Monorepo: Zig 0.16 compiler (`packages/`), `@hull-lang/sdk` (`js/hull-sdk`), `@hull-lang/vite` (`js/hull-vite`), and pure-`.hull` `hull-3d`, `hull-physics`, `hull-charts` (`libs/`)
- [`hull-lang/hull-engine`](https://github.com/hull-lang/hull-engine) — Opt-in deterministic SoA game engine layer (`@hull-lang/engine`)
- [`hull-lang/hull-site`](https://github.com/hull-lang/hull-site) — [`hull-lang.org`](https://hull-lang.org) live WebGPU lander & visual `/docs`

## License

MIT — see [LICENSE](LICENSE).
