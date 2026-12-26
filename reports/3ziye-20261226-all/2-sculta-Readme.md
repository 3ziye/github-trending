# Sculta

**A compact pure-Rust headless 3D polyhedral modeling engine built for AI agents — native CLI, ~2.96 MB WASM, and 4-tool MCP server.**

<p align="center">
  <img src="assets/readme_hero.png" alt="Sculta — Pure-Rust Rewrite of Headless Blender for AI Agents" width="100%" />
</p>

Sculta replaces headless Blender's 3D mesh modeling, boolean, and studio-preview workflow for AI agents with a single pure-Rust binary—trading the 953 MB desktop stack and brittle `bpy` scripting for a compact declarative pipe language (`Sculta-Pipe`), semantic edge/face selectors, strict-by-default manifold CSG booleans, transactional snapshots, and a built-in zero-GPU studio renderer.

| Metric | Stock Headless Blender 5.3 (`bpy`) | **Sculta** | Improvement |
|---|---:|---:|---:|
| **Cold-Start Eval + GLB Export** | 1,306.8 ms | **15.3 ms** 8-model suite (`3.9 ms` batch flange) | **~77×–89× faster** |
| **Completion Tokens (12-model avg)** | 294,661 total | **84,551 total** | **3.49× fewer** (up to **15.5×**) |
| **Pass Rate (12 models / 9 labs)** | 79.1% (`bpy`) | **95.5% – 100%** | **+16.4 pp** |
| **Binary / Install Footprint** | 953 MB | **~5.7–7.2 MB** native (**2.96 MB** `wasm-opt -Oz` WASM) | **~130×–320× smaller** |
| **Peak Memory RSS** | 223 MB | **~6–14 MB** (`6.1 MB` macOS / `13.5 MB` Linux) | **~16×–36× less RAM** |
| **MCP Tool Schema Budget** | — | **4 tools / 3,842 B** (~1,265 `o200k` tokens, Native = WASM) | Fused 1-turn `eval+out[]` |

---

## Features

- **Declarative `Sculta-Pipe` Language:** Chain primitives and ops cleanly (`box | bevel | shell | cut`) with semantic selectors (`vertical`, `top_rim`, `bottom_rim`, `outer_rim`, `top`, `sides`), comparisons, conditionals, comprehension filters, `deform` shear, transform hints, and compiled macro/expression fast paths—zero fragile integer vertex indices.
- **Fast, Watertight Pure-Rust Kernel:** Double-precision polyhedral mesh kernel (watertight manifold polygons/triangles), BVH4-accelerated localized booleans with reusable split buffers, compact triangle welding, certified operand invariants, and automatic batch chunking & fallback for multi-hole patterns, **2D parametric sketch primitives & planar-arrangement 2D booleans** (`rect2d`, `circle2d`, `ellipse2d`, `slot2d`, `regpoly2d`, `fillet2d`, `chamfer2d`, `offset2d`, `union2d`, `cut2d`, `intersect2d` → `extrude2d`), **C¹ smooth SDF boolean blending** (`smooth_add`, `smooth_cut`, `smooth_intersect` — "fillet any boolean" with guaranteed `WT=ok NM=0 B=0` and material preservation), **topology-preserving mesh healing** (`| repair()` & `sculta convert --repair` welding, T-junction splitting, non-manifold pruning, winding fix & hole capping without destroying sharp CAD edges), Link-Condition coplanar mesh simplification, ring-preserving bevels, shell/solidify, crease-aware Catmull-Clark subsurf, `pipe`, `loft` (`segs` 8..128), helical `thread`, `sweep`, `text3d`, and `pattern_linear`/`pattern_radial`.
- **Declarative `assert` Spatial & Kinematic Contracts, Feature Queries & Deterministic Lint:** Relational placement (`| on(base)`, `| align(axis, min|center|max, val)`), inline **`assert <expr> [, "msg"]`** contracts (`== != < <= > >=`, auto-rolling back with exact delta diagnostics and CLI exit code `3`), BVH-accelerated 3D `clearance(a, b)`, stateless articulation sweeps (**`swing_clear`**, **`slide_clear`**), **`grounded(part, z=0)`**, **`connected([part])`**, 2D `section(part, z)` / `section_loops` / `section_area`, `volume` / `size_x/y/z`, deterministic `features(part)` geometric fact extraction (planes, bores/bosses, symmetry, `min`/`p01`/`med` wall thickness — cached lazily per part and available via `sculta inspect <mesh>` or MCP `inspect(part=...)`), Euler genus (`g`) diagnostics, and `sculta lint` / `--critique` / MCP `inspect({ lint: true })` (zero-ML-weight craftsmanship checks + pairwise assembly contact graph: `INTERSECTING`, `CONTACT`, `NEAR_GAP`, `DISJOINT`; emits 0 extra tokens on clean builds).
- **Zero-GPU Rendering & Blueprints:** Built-in 4-view (`quad`) or single-view (`front|back|right|left|top|iso`) studio PNG renderer with incremental scene/preview invalidation, cached per-part normals/topology/draw commands, fast 64-bit integer triangle rasterization (with exact 128-bit fallback), span-level shading & early depth rejection, branchless SSAO-lite + depth silhouettes, fast fixed-Huffman pure-Rust PNG compression (`1024px` quad preview in ~4.9 ms on Apple Silicon), optional native `fastlibjpeg` previews (`--features jpeg`), **diagnostic render modes** (`--mode shaded|section|wire|scale` — mid-plane hatched cutaway, matte clay wireframe overlay, and orthographic ruler ticks + scale bar), plus dimensioned 1200×900 vector SVG & PDF technical blueprints (`sculta draw`).
- **Universal 3D & 2D↔3D Format Converter, Import & Export:** Pure-Rust, zero-new-dependency import and conversion across **20 formats**: `.glb`, `.gltf` (embedded data URIs & external `.bin`), `.obj` (multi-part `o`/`g`), `