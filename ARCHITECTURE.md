# Architecture

Sprite Stack Studio is structured as a single self-contained HTML document ([Sprite Stacking.html](./Sprite%20Stacking.html), 5,202 lines) organized into clear CSS, HTML, and 12 logical JavaScript sections.

---

## 1. Directory Structure

```text
SpriteStack3D/
├── Sprite Stacking.html             # Complete application (CSS + HTML + JS engine)
├── Sprite Stack.jpg                 # Studio viewport screenshot
├── README.md                        # Project overview & setup
├── FEATURES.md                      # Detailed feature & workflow reference
├── TECH-STACK.md                    # Languages, APIs & zero-dependency stack
└── ARCHITECTURE.md                  # Internal architecture & data flow
```

---

## 2. Logical Modules Inside `Sprite Stacking.html`

| Section | Approx. Lines | Responsibility |
| :--- | :--- | :--- |
| **Styles (`<style>`)** | 10–930 | Design tokens, `#stage` & `.stage-grid-overlay`, floating toolbars, docked right `.sidebar`, papercraft card, and `#pdlgBack` modal. |
| **DOM & UI Markup (`<body>`)** | 931–1378 | Stage canvas, Panel Assignment modal, top model/mode/action toolbars, 3-tab right sidebar (`Carve`, `Camera & FX`, `Export`), and bottom playback/camera toolbar. |
| **1. Voxel Volume Finalizer & Gap Fill** | 1500–1761 | `finalizeVolume()`, `packSolidVolume()`, and `fillVoxelCorrespondenceGaps()`. |
| **2. Procedural 3D Voxel Models** | 1763–2008 | `createVoxelGrid()` and procedural builders for `newsbox`, `pouch`, `cash`, and `template`. |
| **3. Image-to-3D Carving Pipeline** | 2009–2700 | Background removal, guide-line/frame stripping, panel detection (`findViews`), `onePalette()` quantization, `carve4Views()`, `carveSingleImageSculpt()`, `carveSliceStrip()`, and `carveImageToVolume()`. |
| **4. Lighting Environment & Shade LUT** | 2701–2806 | `getLightingEnv()`, `updateShadeLUT()` (3-band × 8-AO-level `Uint16Array` LUT), and `updateStageTheme()`. |
| **5. Model Registry & Reference Canvases** | 2807–2929 | `modelRenderCache` (LRU Map), `buildReferenceCanvases()` (Top/Side/Front/Back/Strip/Normal canvases), and `MODELS` registry. |
| **6. State & 360° Software Rasterizer** | 2930–3606 | Global `state`, `scratch` buffers, `ensureVolumeBaked()`, `rasterizeStackIntoScratch()`, `drawFloorReflection()`, `drawBlenderGroundPlane()`, `getCachedModelFrame()`, and `drawFrame()`. |
| **7. Animation, Camera & Pointer Controls** | 3607–3871 | `tick()` loop, keyboard camera controls, `setActiveModel()`, and stage pointer/wheel handlers. |
| **8. Image Upload & Re-Carve** | 3872–3960 | `applyCarvedImage()`, `loadUploadedFile()`, `recarveIfCustom()`, and on-demand gap fill. |
| **9–11. Modal, Sidebar & Papercraft Engine** | 3961–4666 | Panel assignment modal logic, `extractAllSixOrthoViews()`, `buildPapercraftCanvas()`, `renderPapercraftPreview()`, and UI event bindings. |
| **12. 2D/3D Mesh & Voxel Exporters** | 4667–5202 | `buildCulledMeshData()`, `exportGLB()`, `exportBBModel()`, `exportOBJ()`, `exportVOX()`, PNG/JSON export handlers, and initialization. |

---

## 3. Core Data Structures

### Voxel Volume (`vol`)
Each model's 3D volume is represented by flat typed arrays indexed by `idx = z * (w * h) + y * w + x`:
- `occ` (`Uint8Array`): Binary occupancy (`0` empty, `1` occupied).
- `rgb` (`Uint8Array`, length `3 * total`) & `rgb32` (`Uint32Array`, packed ABGR): Voxel base colors.
- `normX`, `normY`, `normZ` (`Float32Array`): Unit surface normals computed via 3D Sobel gradient kernels.
- `ao` (`Float32Array`): Upper-neighbor ambient occlusion factor.
- `spec` (`Uint8Array`): Specular/emissive mask (explicitly set or derived from luminance `> 224`).
- `bounds` (`Array<{minX, maxX, minY, maxY, empty}>`): Per-slice tight bounding boxes used to skip empty regions during rasterization.
- `bakedTex` (`Uint32Array`) & `bakedAO` (`Uint8Array`): Material micro-texture and quantized AO (`0–7`) cached by `bakedKey`.

### Application State (`state`) & Model Registry (`MODELS`)
- `MODELS` holds `{ id, label, vol, refs, x, y, rotOffset, pitchOffset, screenRect }` for each built-in model plus an optional `custom` slot created on image upload.
- `state` stores active selection, viewport mode, camera yaw/pitch/FOV/pan/zoom, lighting/FX flags, carving parameters, and papercraft layout settings.

---

## 4. Internal Data Flow

```text
  [Procedural Builders] ──┐
                          ├──► [Gap Fill & Solid Pack] ──► finalizeVolume()
  [Uploaded Image] ───────┘                                       │
   └─► prepareSheet ─► findViews / Sculpt / Strip                 ▼
                                                           vol (occ, rgb, normals, ao)
                                                                  │
                                                                  ├──► buildReferenceCanvases() (4-views, strip, normals)
                                                                  │
                                                                  ├──► ensureVolumeBaked() ─► rasterizeStackIntoScratch()
                                                                  │         │                    │
                                                                  │         │                    ▼
                                                                  │         │            getCachedModelFrame() (LRU Map ≤ 32)
                                                                  │         │                    │
                                                                  │         │                    ▼
                                                                  │         └──────────────► drawFrame() ─► <canvas id="view">
                                                                  │
                                                                  └──► Exporters (.png, papercraft, .glb, .bbmodel, .obj, .vox, .json)
```

---

## 5. Key Technical Decisions

1. **CPU Software Rasterizer over WebGL:**
   Sprite-stacking relies on exact nearest-neighbor slice projection, per-pixel depth/alpha masking, and discrete pixel outlines. Using a typed-array CPU rasterizer (`Uint32Array` `out32` + `alphaMask` + `depthBuf`) guarantees crisp pixel-art semantics and avoids WebGL context loss or shader/texture upload overhead for small-to-medium voxel grids.
2. **Front-to-Back Slice Traversal with Early-Out (`alphaMask`):**
   `rasterizeStackIntoScratch()` traverses slices from front to back relative to `cos(pitch)` (`vDir = cosP >= 0 ? 1 : -1`), skipping any screen pixel already written (`if (alphaMask[idx]) continue`). This eliminates overdraw and supports full 360° vertical rotation (including bottom-up and inverted views).
3. **Sub-Step Vertical Extrusion for `solidPack`:**
   When `solidPack` is enabled (and mode is not `exploded`), adjacent slices with `|liftDiff| > 1` are extruded across up to 8 sub-steps, preventing paper-thin horizontal gaps at steep viewing angles.
4. **Adaptive Spin Optimization:**
   When actively playing (`state.playing`) with high slice counts (`n > 180`), `zStep` skips intermediate slices during interactive rotation and renders full resolution when paused or exporting (`isExport: true`).
5. **Zero-Dependency Binary Serialization:**
   `.glb` (glTF 2.0) and `.vox` (MagicaVoxel v150) exporters construct binary chunks directly in `ArrayBuffer` via `DataView`, requiring no external 3D libraries.
6. **Single-File Distribution:**
   Keeping all CSS, markup, and JS in [Sprite Stacking.html](./Sprite%20Stacking.html) allows instant offline/local execution by opening the file directly in a browser.
