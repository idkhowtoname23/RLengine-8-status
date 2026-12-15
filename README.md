# RLengine 8.0 — Status Report

> **Visibility:** Private Development Status  
> **Updated:** December 15, 2026  
> **Release Plan:** Full Release Only (No Alpha / Beta Pre-Releases Planned)

---

## Current State

**RLengine 8.0** is now **fairly usable** for building 3D scenes, testing physics/AI, writing Lua 5.4 gameplay scripts, and driving the live editor through MCP. However, **only the full 8.0 release will be published** — there will be no separate alpha builds.

---

## What Is Ready Right Now

### 1. Core Engine & Multi-Backend RHI
- **C++23 Sparse-Set ECS** with JSON and Binary (v5) scene serialization, Prefab System (`.rlprefab`), and Undo/Redo (`CommandHistory`).
- **3 Graphics Backends:** DirectX 12 (primary), DirectX 11 (fallback/legacy/Wine), and Vulkan 1.3 RHI (verified in automated smoke tests).
- **Physics & Audio:** RigidBody (`Static` / `Dynamic` / `Kinematic`), Box/Sphere/Capsule colliders, Distance/Hinge/Fixed joints, Ragdoll chains, Raycast, 3rd-person Player Controller, and 3D Spatial Audio (`miniaudio`).

### 2. Rendering, Ray/Path Tracing & GPU Compute
- **Procedural Atmospheric Skybox (`skybox.hlsl`):** Horizon-to-zenith scattering, sun disc, sunset glow, and night stars synced with `WorldEnvironment`.
- **Gerstner Waves Water (`water.hlsl`):** 4-wave Gerstner displacement on `64×64` `WaterGrid`, procedural micro-ripples, Fresnel reflection, sun specular, and crest foam.
- **GPU Compute Particles (up to 500,000):** Compute shader + `ExecuteIndirect` (`DrawInstancedIndirect`) weather simulation (`Snow`, `Cyber Rain`, `Sparks`).
- **Path Tracer 8.0 (CPU):** Progressive multi-threaded path tracer with **Two-Level BVH (TLAS + BLAS)**, diffuse/glossy/metallic bounces, shadow rays, ACES tone mapping, PPM export, and `rl_raytrace_scene_ray` C-ABI.
- **Cascaded Shadow Maps (4 cascades)** and distance-based LOD proxy switching for distant spherical props.

### 3. Editor, Studios & Tooling
- **Obsidian Blue AAA UI:** FontAwesome 6 vector icons, dark DWM Windows titlebar, 2-column Inspector with RGB transform bars, Content Browser, Output Log, and Command Palette (`Ctrl+P`).
- **6 Workspaces:** `Layout`, `Modeling` (primitive builders, Array modifier, **Mesh Slicer / Plane Cut**), `Shading` (side-docked studio with **Material Node Graph** + cursor-centered mouse wheel zoom `45%–180%`, PBR presets, BSDF controls), `Animation` (keyframe track editor + IK), `Scripting` (Lua 5.4 IDE), and `Diagnostics` (120-frame profiler, memory stats, SubEngine manager).
- **VFX & Particle Studio 8.0**, **Physics/Light Debug Wireframes**, **Scene Templates Gallery**, and **Standalone Game Exporter**.
- **AI Boids 10k:** `BoidsSolver` accelerated via a 3D Spatial Hash Grid.

### 4. Scripting, Rust FFI & Live MCP
- **Lua 5.4** (`ScriptComponent` + global `Update(dt)`).
- **C-ABI & Rust SDK (`rlengine_rs`):** Manual `#[repr(C)]` FFI with `catch_unwind` panic guards, compile-time ABI size assertions, and hot-reloadable Rust `cdylib` sub-engines.
- **RLengine 8.0 MCP:** Embedded `127.0.0.1:7842` WinSock JSON bridge + standalone Python `stdio` MCP server (`17` live editor tools).

---

## Known Limitations & What Needs Work

- **Bugs Still Remain:** Despite being usable for prototyping and demos, there are still bugs across edge cases in the editor, rendering, and gameplay workflows that need fixing before release.
- **Procedural World Generation Needs Improvement:** While the FBM World Synthesizer (`Alpine Mountains`, `Cyber City`, `Alien Archipelago`, `Floating Islands`) with a 2D noise minimap and Live Preview works, **procedural world generation still needs significant improvements** in biome detail, terrain/prop placement quality, and overall polish.
- **Release Readiness:** Polishing stability, fixing remaining bugs, and upgrading procedural world generation are the main focus areas on the road to the final RLengine 8.0 release.
