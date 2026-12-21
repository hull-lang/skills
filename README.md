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
| **`hull-dev`** | [skills/hull-dev/SKILL.md](skills/hull-dev/SKILL.md) | Locked `.hull` SoA syntax, `@budget`/`@unit` proofs, `@hull-lang/vite` query imports (`.hull?wasm\|gpu\|sim\|structs`, `// @hull-structs`), zero-copy `prog.simd`, and `@hull-lang/sdk` primitives (`createGpuContext`, `createGpuGraph`, `createViewportHost`, `dispatchChainedCompute`, `createHullStage`, `useHullStage`) with fixed-timestep and TBDR MSAA rules. |
| **`hull-verify-gpu`** | [skills/hull-verify-gpu/SKILL.md](skills/hull-verify-gpu/SKILL.md) | Ordered fail-closed verification (`Tier 0`: `<5 ms` `hull check --budget` & `hull check --wgsl --json` -> `Tier 1`: `hull vqa` pixel/SSIM/seam/tiling oracles + contact-sheet inspection -> `Tier 2`: `hull-vite perf` 120 Hz Retina soak & GPU leak gate) plus concrete anti-pattern triage. |

## Related Repositories

- [`hull-lang/hull`](https://github.com/hull-lang/hull) — Zig 0.16 compiler, prover, offline WGSL checker, `hull vqa`, 8 targets
- [`hull-lang/hull-sdk`](https://github.com/hull-lang/hull-sdk) — `@hull-lang/sdk` zero-dep WebGPU graph, viewport host, timers, leak guard, Solid 2 / React hooks
- [`hull-lang/hull-vite`](https://github.com/hull-lang/hull-vite) — `@hull-lang/vite` Vite 8 plugin & `hull-vite init|types|perf|deploy` CLI
- [`hull-lang/hull-site`](https://github.com/hull-lang/hull-site) — [`hull-lang.org`](https://hull-lang.org) live WebGPU demos & visual `/docs`
- [`hull-lang/hull-3d`](https://github.com/hull-lang/hull-3d) — Parametric 3D solids, watertight CSG, rigid mates, GLB & STL in pure `.hull`
- [`hull-lang/hull-physics`](https://github.com/hull-lang/hull-physics) — Deterministic 6-DOF XPBD rigid-body & cloth physics in pure `.hull`
- [`hull-lang/hull-charts`](https://github.com/hull-lang/hull-charts) — High-Hz SDF anti-aliased WebGPU charts in pure `.hull`

## License

MIT — see [LICENSE](LICENSE).
