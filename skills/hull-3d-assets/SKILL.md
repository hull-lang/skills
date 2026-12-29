---
name: hull-3d-assets
description: Author, calibrate, pack, cook, and visually verify 3D assets and materials for Hull (@hull-lang/engine@0.8.0 / Hull 0.15.0). Use when choosing between built-in hull-3d Sculta-Pipe (.h3d), procedural MegaBuf meshes, lightweight sculta/glTF 2.0 .glb assets (for skinned rigs or organic forms), and hull-ntc neural textures; enforcing silhouette and value readability; avoiding MegaBuf/material/NTC integration traps; cooking with cookAssets; or running studio turntable and gameplay-camera visual QA.
---

# Hull 3D Assets — `hull-3d`, Procedural `MegaBuf`, `.glb` & `hull-ntc`

Asset-authoring, readability, and runtime-integration playbook for **[Hull](https://hull-lang.org)** (`0.15.0`) and **`@hull-lang/engine`** (`0.8.0`). Keep asset toolchains lightweight and deterministic — **zero heavy DCC bloat**, zero hand-written `.wgsl`.

---

## 1. Choose the Right Asset Route (No Dogmatic `.glb`-Only Rule)

Pick the leanest representation that fits the asset's geometry and bundle budget:

| Route | Best Use | Hull Entry Point |
| :--- | :--- | :--- |
| **`hull-3d` Sculta-Pipe (`.h3d`, built-in)** | Default for parametric hard-surface props, stylized characters, vehicles, vessels, modular architecture, sockets & fitted colliders — **replaces external tools for rigid/assembled assets** with 52 KB pure-`.hull` Wasm32 manifold/clearance/connectivity proofs. | `libs/hull-3d/` (`pipe.mjs`, `game_export.mjs`, `tx.mjs`, 4-tool stdio MCP `mcp.mjs`: `eval`, `inspect`, `tx`, `export`). |
| **Procedural `MegaBuf`** | Terrain, roads, ribbons, foliage, water, shader-deformed geometry, or ultra-tiny zero-GLB web bundles driven directly by `.hull` or TS generators. | `defineAsset({ source: { kind: "procedural", mesh } })` + `packRgba8Safe` (`core/mesh/codec.ts`). |
| **`sculta` / Compact `.glb` (glTF 2.0)** | **Skinned skeletal animations (`JOINTS_0`/`WEIGHTS_0`/clips -> `BoneMats[256]`)**, organic/sculpted forms, complex authored UVs, or authored 3D level scenes (`extractLevelFromGlb`). | `defineAsset({ source: { kind: "glb", bytes } })` -> `parseGlbScene` (`core/mesh/glb.ts`). |
| **`hull-ntc` (Orthogonal Material Layer)** | Compressing 512×512×8 PBR material stacks (`2.0 MiB` raw) down to **`52,688 B` INT4 / `101,840 B` INT8** `HNTC` v1 blobs across *any* geometry route above (zero Python, pure `.hull` GPU trainer). | `libs/hull-ntc/cli.mjs` (`bake`, `inspect`) -> `createPbrMaterialBank` (`parts/pbr/ntc.hull`). |

---

## 2. Readability-First 3D Design Laws (Gameplay Camera First)

Design every asset for its **actual projected screen size and gameplay camera angle**, not a close-up turntable:

1. **Silhouette & Facing Clarity:** Every actor, prop, and pickup must read cleanly in solid silhouette at gameplay distance with unmistakable facing (visor, cape, prow, weapon stance) and distinct attack-telegraph silhouettes.
2. **Vertical Value Gradient (Valve *TF2* / *Dota 2* law):** Anchor lower bodies/bases darker and lighten upper torsos, shoulders, and heads to draw the eye automatically to faces, weapons, and hit-tells.
3. **Areas of Rest vs. Detail Density (60-30-10):** Concentrate fine shapes, sharp value contrast, and saturated accents (`10%`) on focal zones; keep `60%` primary forms and `30%` secondary panels clean to prevent high-frequency shimmer and `hull vqa --max-aliasing` failures.
4. **Physical Albedo & Roughness Bounds (GGX Energy Conservation):** Avoid pure `#000000` or `#FFFFFF` albedo (they clip shadows and highlights under `pbr_aces_tonemap`). Keep dielectric linear albedo roughly `[0.04, 0.82]` (`~sRGB 55..235`), keep `metallic` near binary (`0.0` or `1.0`), and vary `roughness` deliberately (`0.15–0.35` accents vs `0.55–0.88` matte stone/cloth/wood) so grazing light models form.
5. **Parametric Asset Families:** One `.h3d` recipe with `@param` knobs, shared connection metrics, and sockets can generate an entire prop/enemy family — always sweep `@param` min/max extremes to catch clipping and gameplay-clearance regressions.

---

## 3. Built-In `hull-3d` Sculta-Pipe Workflow (4-Tool MCP)

Use `libs/hull-3d/mcp.mjs`'s transactional 4-tool loop (far cleaner than legacy single-shot scene export):

1. **`eval`** the `.h3d` recipe with `strict: true` and `autoCheckpoint: true` (runs `GATE_MANIFOLD`, `GATE_MATE_CLEARANCE`, and `GATE_CONNECTIVITY` in Wasm32; auto-rolls back on any gate failure).
2. **`inspect`** gate receipts, part manifest, AABB, sockets, collider fit, and craftsmanship lint warnings.
3. **Sweep `@param` extremes:** Note that `pipe.mjs` silently clamps out-of-range overrides and `@budget` in `.h3d` emits lint warnings (`tx.mjs`) rather than hard-blocking export — **always validate resolved params and triangle/vertex counts explicitly**.
4. **`tx`** (`checkpoint` / `diff` / `rollback`) across up to 32 bounded full-slab checkpoints (~1.86 MB each) while iterating proportions.
5. **`export`** (`glb`, `manifest`, `blueprint`, `contact_sheet`) or call `exportMegaBufAsset(prog, evalResult, { groundToY0: true })` (`libs/hull-3d/game_export.mjs`) for direct zero-GLB `MegaBufMeshInput`.

---

## 4. Real `@hull-lang/engine` Integration Traps (Do Not Hit These)

1. **Flat-Shaded Vertex Expansion (`verts = tris * 3`):** `exportMegaBufAsset` expands every triangle into 3 unshared vertices (`game_export.mjs:86–93`). A `6,000`-vertex budget therefore caps flat-shaded `hull-3d` exports at **`2,000` triangles**, even if `maxTriangles` is higher. Size `maxVertices >= 3 * maxTriangles` for flat-shaded exports.
2. **Procedural `MegaBuf` Metadata Drop:** Passing only `exportMegaBufAsset(...).mesh` into `defineAsset({ source: { kind: "procedural", mesh } })` drops `colliders`, `materials`, and `sockets`. Explicitly forward `colliders` and `materials` onto `AssetDefinition`, and keep `sockets` in your game's attachment manifest.
3. **Multi-Material IDs vs. Stock `mesh_pbr.hull`:**
   - `exportMegaBufAsset` packs sparse global `MATERIALS` indices into `uvc.w` (e.g., `[12, 13, 14, 17, 20]`), whereas `cookAssets` expects local slot indices and stock `parts/pbr/mesh_pbr.hull` selects material from transform flags/draw overrides rather than `uvc.w`.
   - **Fix:** For multi-material `.h3d` models, either export the multi-primitive PBR `.glb` (`exportGameGlbBuffer`, which splits clean per-material primitives) **or** use a `CustomPbrShaderHook` that reads `uvc.w` against your aligned material table — and verify roughness/metallic/emissive visually in-game.
4. **`hull-ntc` Is Storage Compression, Not Resident VRAM Compression:**
   - `HNTC` shrinks payloads to `52,688 B` (INT4) / `101,840 B` (INT8) on disk/wire, then decodes on load into `PbrTexels` (3 layers: albedo, normal, ORM; defaults to `64×64` decode in `material_bank.ts`, with CPU fallback if `shader-f16` is absent).
   - Default `PbrTexels` capacity is `262,144` texels. One full `512×512` decoded material consumes `512 * 512 * 3 = 786,432` texels (`3×` default). Explicitly pick decode resolution, size `.config.hull` `capacities { PbrTexels: ... }`, measure load decode time, and compare relit output side-by-side against source maps.
5. **NaN / `±Inf` Vertex Color Packing (`packRgba8Safe`):** Never pack raw `alpha = 255` or `alpha = 127` with `blue >= 128` into `Float32Array` `uvsColors.z` — those bits form IEEE-754 `±Inf` (`0xff800000`/`0x7f800000`) and `NaN`. Always pack via `packRgba8Safe(r, g, b, a)` (`core/mesh/codec.ts`; `game_export.mjs` already matches it).
6. **Grounding, Normals, Skinning & Level Nodes:**
   - `cookAssets` grounding is **opt-in** (`groundingMinY` defaults to `null`); pass `groundingMinY: 0.0` explicitly on grounded actors/props.
   - Stock `mesh_pbr.hull` reconstructs tangent frames from screen-space derivatives, so missing authored `TANGENT` attributes do not break stock PBR (still include tangents when custom normal-map hooks need MikkTSpace parity).
   - `core/mesh/skin.hull` packs 4× `u8` joints (`0..255`) into one `u32` over `BoneMats[256]` (scalable via `capacities`). Keep per-character rigs `<= 32–64` bones.
   - `extractLevelFromGlbNodes` requires orthogonal yaw-only (or 90°-tilted) `UCX_*` / `col_solid_*` boxes — sheared matrices and arbitrary pitch/roll fail closed. `*_LOD*` submesh naming provides **import-time** selection (`glb_scene_adapter.ts`); runtime distance LOD switching must be wired in game render code.
7. **Stylized Looks Without `.wgsl`:** Use `shader: CustomPbrShaderHook` + `userParam` on `createPbrMeshPass` / `createLitPbrMeshPass` (`pbr_bayer4x4`, Fresnel rim, toon ramps) + `createPostPass` (Sobel depth/luma ink, bloom, pixel-grid quantization; call `clampPostResolution` on Retina/4K) + `createSpritePass` (`"upright"` normal-lit 2.5D sprites).

---

## 5. Three-Stage Fail-Closed Asset QA (With Negative Control)

```ts
import { createAssetCatalog, defineAsset } from "@hull-lang/engine/core/assets/catalog";
import { cookAssets } from "@hull-lang/engine/core/assets/cook";
import { renderAssetSheet } from "@hull-lang/engine/core/assets/turntable";

const catalog = createAssetCatalog([
  defineAsset({
    id: "artificer",
    source: { kind: "glb", bytes: artificerGlbBytes }, // or { kind: "procedural", mesh } + forwarded colliders/materials
    budget: { maxTriangles: 2500, maxVertices: 7500, maxBoundsExtent: 3.5, groundingMinY: 0.0, maxTextureDim: 512 },
  }),
]);

const cooked = cookAssets(catalog);
const sheet = await renderAssetSheet(device, catalog, { tileWidth: 256, tileHeight: 256 }); // static 4-view; pass poses + createPosePass for animated pose sheets
await Bun.write(".vqa/artificer-turntable.png", sheet.png());
```

1. **Cook gate (`cookAssets`):** Zero budget, normal, non-finite, NaN-color, collider, or grounding violations.
2. **Studio turntable & pose sheet (`renderAssetSheet`, `0/0/0` leaks):** Inspect `.vqa/*-turntable.png` directly — verify silhouette, facing, grounding (`minY == 0`), material response, and distinct animated poses (for skinned rigs, supply `poses` + `createPosePass`).
3. **Gameplay-camera proof:** Place the asset in the real scene under actual camera distance, fog, lighting, and VFX; inspect `hull vqa --contact-sheet` (and advisory `measureFrameReadability`) to confirm figure-ground separation and zero aliasing/tiling artifacts.
4. **Negative control:** Perturb a grounding offset (`+0.15 m`), inject an unguarded `alpha=255, blue=255` color, or disconnect a `.h3d` mate and confirm `cookAssets` / `hull-3d` fails closed.
