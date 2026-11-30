# Features

This document lists the implemented features, user workflows, and known scope boundaries verified directly from [Sprite Stacking.html](./Sprite%20Stacking.html).

---

## 1. Built-In Procedural Voxel Models

At startup, Sprite Stack Studio generates four procedural 3D voxel volumes:

| Model | ID | Material | Description |
| :--- | :--- | :--- | :--- |
| **News Box** | `newsbox` | `smooth` | Blue newspaper vending box with window frame, coin mechanism, and side details. |
| **Drink Pouch** | `pouch` | `foil` | Green/lime beverage pouch with straw and foil sheen micro-texture. |
| **Cash Stack** | `cash` | `engraved` | Bundled currency stack with engraved hatching micro-texture. |
| **Template** | `template` | `smooth` | 24×24×24 reference guide cube; its 24-slice strip can be downloaded as `template-24slices-24x24.png`. |

- **All Models Mode:** Selecting `All models` displays all loaded models together on the stage, sorted back-to-front by screen Y coordinate, with individual selection and dragging.

---

## 2. Viewport & Inspection Modes

Four view modes are accessible from the top toolbar:
- **`3D` (Turntable):** Interactive 360° horizontal and vertical orbit with optional auto-rotation (`Space` to play/pause) and optional vertical auto-spin.
- **`Scan`:** Animates or scrubs through the voxel stack slice-by-slice along the Z axis (`scanZ`).
- **`Explode`:** Smoothly oscillates slice spacing (`explodePhase`) to inspect internal cross-sections and slice layering.
- **`4-views`:** Displays the orthographic **Top**, **Side**, **Front**, and **Back** reference canvases alongside the full horizontal **Slice strip** with pixel dimensions.

---

## 3. Image-to-3D Carving & Gap Filling

Users can click **Upload** or drag-and-drop a `.png`, `.jpg`, `.webp`, or `.gif` image anywhere onto the stage.

### Carving Modes (`Carve` Tab)
- **`Auto`:** Automatically selects **Slice Strip** if image width ≥ 6× height, **4-View Hull** if 4 orthographic panels are detected, or **3D Sculpt** for single-view images.
- **`4-view`:** Carves a 3D volume by intersecting Top, Side, Front, and Back silhouettes, mapping surface colors from the closest visible face.
- **`Sculpt`:** Computes a 2D distance field from a single sprite silhouette and inflates it into a symmetric 3D volume.
- **`Strip`:** Directly slices a horizontal sprite strip into stacked Z layers.

### Carving Parameters & Post-Carve Repair
- **Slices (`16–1024`), Palette (`8–64` colors), BG tolerance (`4–72`), Round lathe:** Controls voxel resolution, color quantization (`onePalette`), chroma-key tolerance, and elliptical lathe trimming.
- **Solid 3D packing (`packSolidVolume`):** Flood-fills from all 6 bounding faces to distinguish exterior air from enclosed interior cavities, filling hollow pockets with nearest-neighbor surface colors.
- **Fill extra gaps (`fillVoxelCorrespondenceGaps`):** Runs 1–6 iterative 3D morphological closing passes (6-connected neighborhood consensus and opposite-axis bridging) with optional bilateral X-axis symmetry correspondence. Can also be re-run on demand via **Fill Gaps Now**.

### Panels and Background Modal
- **Background Removal:** Toggleable background removal with live color swatch, interactive **Pick colour** eyedropper on the sheet canvas, tolerance slider (`4–90`), **Auto-remove template frames**, and **Also remove enclosed gaps (handles, loops)**.
- **Face Assignment:** Displays the 4 detected numbered panels and lets the user reassign or horizontally flip which panel feeds **Top**, **Side**, **Front**, and **Back**, swap Front/Back, choose proportions (`Top + Side view` or `Front + Side view`), and re-carve.

---

## 4. 360° Camera, Lighting & Post-Processing (`Camera & FX` Tab)

- **360° Camera & Model Rotation:**
  - Horizontal orbit (`0–360°`), Vertical tilt (`0–360°`, supporting top-down, side-on, and inverted bottom-up views via dynamic slice traversal reversal), and **Auto-spin vertical**.
  - Per-model **H-Rot** and **V-Rot** sliders with `+90°` step buttons.
  - **Camera FOV** (`0–100`) applying perspective foreshortening across slice depth.
- **Lighting & Post-Processing:**
  - **Time of day (`0–100`)** & **Sun azimuth (`0–360°`)** driving directional sun elevation, sky/stage background color (day → sunset → night), shadow length, and a 3-band `shadeLUT`.
  - **Depth of field** (distance-from-focus-plane 3×3 blur), **Specular bloom** (multi-radius halo around bright/specular voxels), **Surface micro-texture** (`smooth`, `metal`, `foil`, `engraved`), **3D ground plane** (Blender-style grid with X/Y axes), **Floor reflection**, **Directional shading**, **Projected shadow**, and **1px Pixel outline**.

---

## 5. Adjustable Papercraft Net (`Export` Tab)

- **Live Preview Canvas:** Updates in real time as parameters change.
- **Layout Modes:**
  - `3D Box Net (6 Faces)` — Unfolded Top, Left, Front, Right, Back, and Bottom orthographic faces.
  - `Stacked Slice Layers` — Grid of individual Z-slice tiles sampled by `Slice step`.
  - `Box Net + Core Slices` — Hybrid sheet combining both.
- **Customization:** Global or per-face part scaling (`50%–200%`), slice step (`1–12`), trapezoidal glue tabs (`0–24 px`), part gap (`4–36 px`), fold & cut guides, and part labels. Exports as `.png`.

---

## 6. Sprite, Image & 3D Mesh Exports (`Export` Tab)

- **2D Sprite & Image Exports** (at `1x`, `4x`, or `8x` nearest-neighbor scale; turntable sheets capped at `4x`):
  - Current frame with reflection & bloom (`.png`)
  - Full stage scene (`.png`)
  - 16-direction and 32-direction turntable sheets (`.png`)
  - Horizontal slice strip (`.png`)
  - 3D Sobel normal map strip (`.png`)
  - 4-view orthographic blueprint (`.png`)
- **3D Mesh & Voxel Exports:**
  - **glTF 2.0 Binary (`.glb`):** Face-culled voxel mesh with `POSITION`, `NORMAL`, linear-space `COLOR_0`, and `UNSIGNED_INT` indices.
  - **Blockbench Project (`.bbmodel`):** Format v4.10 JSON with greedy X-merged surface cubes and embedded base64 PNG palette texture.
  - **Wavefront OBJ (`.obj`):** Face-culled mesh with vertex colors and normals.
  - **MagicaVoxel (`.vox`):** Binary v150 format (`SIZE`, `XYZI`, `RGBA` chunks).
  - **Voxel Data (`.json`):** Raw `{ x, y, z, r, g, b }` voxel array with dimensions and voxel count.

---

## 7. Keyboard & Pointer Interactions

- **Drag on empty stage:** 360° horizontal/vertical camera orbit (pauses auto-spin).
- **Drag on a model:** Reposition model on the stage.
- **Shift + Drag on a model:** Rotate the selected model horizontally and vertically.
- **Shift + Drag on empty stage:** Adjust sun azimuth angle.
- **Middle / Right / Alt + Drag:** Pan the camera.
- **Mouse Wheel / `+` / `-`:** Zoom (`1x–100x`).
- **`Space`:** Play / Pause turntable animation.
- **`W A S D` / Arrow keys:** Pan camera.
- **`Q` / `E`:** Orbit horizontal yaw; **`Z` / `X`:** Orbit vertical pitch.
- **`H`:** Toggle chromeless HUD mode (hides toolbars and sidebar).
- **`R`:** Reset camera, pan, and model positions.

---

## Implementation Status & Known Boundaries

- **Completed:** All features listed above are fully implemented in [Sprite Stacking.html](./Sprite%20Stacking.html).
- **Known Boundaries (by design in current code):**
  - **No persistent project storage:** Uploaded custom models and settings live in memory only and reset on page reload (no `localStorage` or file save/load for studio sessions).
  - **VOX export limits:** MagicaVoxel `.vox` export clamps volume dimensions to `255×255×255` and palette size to 254 colors (per `.vox` format constraints).
  - **Single custom slot:** Uploading a new image replaces the single `MODELS.custom` slot rather than appending multiple custom model tabs.
- **Planned Features:** No separate roadmap or planned-features document exists in the repository.
