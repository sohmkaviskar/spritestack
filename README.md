# Sprite Stack Studio

**Sprite Stack Studio** is a zero-dependency, browser-based 3D voxel and sprite-stacking studio contained in a single HTML file ([Sprite Stacking.html](./Sprite%20Stacking.html)). It lets pixel artists, game developers, and 3D hobbyists inspect procedural voxel models, carve 2D images or multi-view sprite sheets into 3D voxel volumes, preview them with a real-time 360° software rasterizer, and export game-ready sprite sheets, 3D meshes, voxel files, or printable papercraft nets.

![Sprite Stack Studio — 3D Viewport](./Sprite%20Stack.jpg)

---

## Problem It Solves

Traditional sprite-stacking workflows typically require:
- Manually authoring dozens of horizontal slice layers in a pixel editor before seeing how the 3D object reads in motion.
- Switching between separate tools to preview 360° rotation, inspect orthographic projections, generate normal maps, or convert voxel stacks into standard 3D meshes (`.glb`, `.obj`, `.bbmodel`, `.vox`).
- Dealing with hollow interior cavities or paper-thin vertical gaps between stacked slices when viewing models from steep or inverted angles.

## Solution

Sprite Stack Studio unifies carving, real-time 360° inspection, lighting/post-processing, and multi-format export inside a single self-contained client-side application:
- **Image-to-3D Carving:** Converts 4-view orthographic sheets (Top, Side, Front, Back), single-image silhouettes (distance-field sculpting), or horizontal slice strips into 3D voxel volumes.
- **Solid Packing & Correspondence Gap Filling:** Flood-fills enclosed interior cavities and bridges slice/symmetry gaps so models remain watertight and solid from any angle.
- **360° Horizontal & Vertical Software Rasterizer:** Renders voxel stacks with Sobel 3D normals, ambient occlusion, 3-band directional shading, depth of field, specular bloom, ground-plane reflections, and a Blender-style 3D reference grid.
- **One-Click Multi-Format Export:** Outputs PNG turntable sheets, slice strips, normal map strips, 4-view blueprints, printable papercraft nets, `.glb`, `.bbmodel`, `.obj`, `.vox`, and `.json`.

---

## Main Features

- **4 Built-In Procedural Models:** News Box, Drink Pouch, Cash Stack, and Template (plus an "All models" multi-model stage view).
- **4-Mode Viewport:** `3D` (turntable), `Scan` (slice-by-slice Z reveal), `Explode` (animated slice separation), and `4-views` (Top, Side, Front, Back + slice strip).
- **Image-to-3D Carving Pipeline:** Drag-and-drop or upload PNG, JPEG, WebP, or GIF files with automatic or manual mode selection (`Auto`, `4-view`, `Sculpt`, `Strip`), background removal, template frame stripping, and manual panel assignment.
- **Camera, Lighting & Post-FX:** Full 360° yaw and pitch orbit, per-model H/V rotation, FOV control, time-of-day and sun azimuth lighting, depth of field, specular bloom, floor reflection, surface micro-texture, projected shadows, and 1px pixel outlines.
- **Adjustable Papercraft Net Generator:** Live-previewed 6-face Box Net, Stacked Slice Layers, or Hybrid layouts with per-part scaling, glue tabs, fold/cut guides, and labels.
- **2D & 3D Exports:** 1x/4x/8x PNGs, 16- and 32-direction turntable sheets, slice/normal strips, `.glb` (glTF 2.0 binary), `.bbmodel` (Blockbench), `.obj` (Wavefront), `.vox` (MagicaVoxel), and `.json`.

For a complete breakdown of every implemented capability and workflow, see [FEATURES.md](./FEATURES.md).

---

## How the Application Works

1. **Volume Construction:** Models are stored as flat typed-array 3D voxel grids (`occ`, `rgb`, `rgb32`) either generated procedurally at startup or carved from an uploaded image.
2. **Volume Finalization:** `finalizeVolume()` computes per-voxel 3D Sobel gradients for surface normals, upper-neighbor ambient occlusion (`ao`), specular masks (`spec`), and per-slice bounding boxes (`bounds`).
3. **Baking & Rasterization:** `ensureVolumeBaked()` applies optional material micro-textures, and `rasterizeStackIntoScratch()` traverses slices front-to-back relative to the 360° camera pitch, projecting each slice onto a scratch `ImageData` buffer with 3-band `shadeLUT` lighting, optional outline, depth of field, and specular bloom.
4. **Stage Compositing & Caching:** `getCachedModelFrame()` caches rendered frames in an LRU `Map` (up to 32 entries), and `drawFrame()` composites the ground plane, floor reflections, and active models onto the main `<canvas id="view">`.

For technical details, see [ARCHITECTURE.md](./ARCHITECTURE.md) and [TECH-STACK.md](./TECH-STACK.md).

---

## Installation and Setup

No build step, package manager, or backend server is required.

1. Clone or download this repository:
   ```bash
   git clone https://github.com/sohmkaviskar/spritestack.git
   ```
2. Open [Sprite Stacking.html](./Sprite%20Stacking.html) directly in any modern desktop browser (Chrome, Edge, Firefox, or Safari).
3. *(Optional)* Serve the folder over HTTP if you prefer a local dev server:
   ```bash
   npx serve .
   ```

> **Note:** The UI loads `IBM Plex Sans` and `IBM Plex Mono` from Google Fonts when online, and falls back to system sans-serif/monospace fonts when offline.

---

## Current Development Status

**Status:** Complete, self-contained functional prototype / studio tool.

All UI controls, carving modes, 360° rendering passes, papercraft layout controls, and 2D/3D exporters present in [Sprite Stacking.html](./Sprite%20Stacking.html) are implemented and wired up. No external backend, automated test suite, or build pipeline is included in this repository.
