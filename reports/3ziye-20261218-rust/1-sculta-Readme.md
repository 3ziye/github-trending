# Sculta

**A ~1.7 MB native / ~0.8 MB WASM pure-Rust headless 3D polyhedral modeling engine built for AI agents — CLI, WASM, and MCP server.**

<p align="center">
  <img src="assets/readme_hero.png" alt="Sculta — Pure-Rust Rewrite of Headless Blender for AI Agents" width="100%" />
</p>

Sculta replaces headless Blender's 3D mesh modeling, boolean, and studio-preview workflow for AI agents with a single pure-Rust binary—trading the 953 MB desktop stack and brittle `bpy` scripting for a compact declarative pipe language (`Sculta-Pipe`), semantic edge/face selectors, strict-by-default manifold CSG booleans, transactional snapshots, and a built-in zero-GPU studio renderer.

| Metric | Stock Headless Blender 5.3 (`bpy`) | **Sculta** | Improvement |
|---|---:|---:|---:|
| **Cold-Start Eval + GLB Export** | 1,306.8 ms | **15.3 ms** 8-model suite (`3.9 ms` batch flange) | **~77×–89× faster** |
| **Completion Tokens (12-model avg)** | 294,661 total | **84,551 total** | **3.49× fewer** (up to **15.5×**) |
| **Pass Rate (12 models / 9 labs)** | 79.1% (`bpy`) | **95.5% – 100%** | **+16.4 pp** |
| **Binary / Install Footprint** | 953 MB | **~1.7–1.8 MB** native (**~0.8–0.99 MB** WASM) | **~530× smaller** |
| **Peak Memory RSS** | 223 MB | **~6–14 MB** (`6.1 MB` macOS / `13.5 MB` Linux) | **~16×–36× less RAM** |
| **MCP Tool Schema Budget** | — | **900 `o200k` tokens** (4 tools, Native = WASM) | Fused 1-turn `eval+out[]` |

---

## Features

- **Declarative `Sculta-Pipe` Language:** Chain primitives and ops cleanly (`box | bevel | shell | cut`) with semantic selectors (`vertical`, `top_rim`, `bottom_rim`, `outer_rim`, `top`, `sides`)—zero fragile integer vertex indices.
- **Fast, Watertight Pure-Rust Kernel:** Double-precision polyhedral mesh kernel (watertight manifold polygons/triangles), BVH-localized booleans with automatic batch chunking & fallback for multi-hole patterns, Link-Condition coplanar mesh simplification, ring-preserving bevels, shell/solidify, crease-aware Catmull-Clark subsurf, `pipe`, `loft` (`segs` 8..128), helical `thread`, `sweep`, `text3d`, and `pattern_linear`/`pattern_radial`.
- **Spatial Constraints, Feature Queries & Deterministic Craftsmanship Lint:** Relational placement (`| on(base)`, `| align(axis, min|center|max, val)`), BVH-accelerated 3D `clearance(a, b)`, 2D `section(part, z)` loop/area queries, deterministic `features(part)` geometric fact extraction (planes, bores/bosses, symmetry, `min`/`p01`/`med` wall thickness — cached lazily per part and available via `sculta inspect <mesh>` or MCP `inspect(part=...)`), Euler genus (`g`) diagnostics, and `sculta lint` / `--critique` / MCP `inspect({ lint: true })` (zero-ML-weight craftsmanship checks + pairwise assembly contact graph: `INTERSECTING`, `CONTACT`, `NEAR_GAP`, `DISJOINT`; emits 0 extra tokens on clean builds).
- **Zero-GPU Rendering & Blueprints:** Built-in 4-view (`quad`) or single-view (`front|back|right|left|top|iso`) studio PNG renderer with branchless SSAO-lite + depth silhouettes + L1-streaming pure-Rust Deflate compression (`~20–75 KB` PNG in ~2.8 ms), plus dimensioned 1200×900 vector SVG technical blueprints (`sculta draw`).
- **Geometry Import, Decimation & Export:** Pure-Rust `.glb` (glTF 2.0 Y-up geometry, node transforms, and PBR factors — see [what survives a `.glb` round trip](docs/reference/language-and-formats.md#what-survives-a-glb-import--export-round-trip)), `.obj`, and `.stl` importers (`load("item.glb")`), topology-preserving QEM mesh decimation (`| decimate(0.5)`), native `.glb` (PBR factors + generated LSCM UVs via `unwrap()`), analytic B-Rep ISO 10303-21 `.step` AP214 (lifts `PLANE`, `CYLINDRICAL_SURFACE`, `CONICAL_SURFACE`, `SPHERICAL_SURFACE`, and `TOROIDAL_SURFACE` with exact `LINE`/`CIRCLE`/`ELLIPSE`/C¹ `B_SPLINE_CURVE` edges, verified against OpenCASCADE 8.0, with automatic watertight planar-facet fallback for deformed/imported meshes), `.3mf`, `.stl`, `.obj`, `.svg`, `.png`, and export-only `.blend` (via optional local Blender bridge; see the [format matrix](docs/reference/language-and-formats.md#export-and-import-formats)). Declare your model unit with `units("mm")` (or `sculta eval --unit mm`; default metres) and `.3mf`/`.step` carry it, `.glb` is scaled to metres.
- **Optional Headless Server (`sculta-server`):** Separate opt-in HTTP/1.1 worker crate (`cargo build --release -p sculta-server`, compact static binary, `< 5 MB` scratch `Dockerfile`) with zero impact on the core `sculta` CLI, `sculta-mcp`, or `sculta` npm/WASM bundle.

---

## Quickstart

### Option 1 — Zero-Install via npm (Cross-Platform WASM)

```bash
npx -y sculta-3d eval --strict --out flange.glb --render flange.png --draw flange.svg <<'EOF'
flange = box(4, 2, 0.4)
  | mat("brushed_steel", color=(0.55, 0.68, 0.85), metallic=0.9, roughness=0.25)
  | cut(cyl(0.5, 1))
  | cut(cyl(0.25, 1), at=[(-1.4,-0.5,0), (-1.4,0.5,0), (1.4,-0.5,0), (1.4,0.5,0)])
section(flange, 0.0)
EOF
```

### Option 2 — Build Native Rust Binary (~1.7–1.8 MB)

``