# Technology Stack

Sprite Stack Studio is a **zero-dependency, single-file client-side web application** implemented in [Sprite Stacking.html](./Sprite%20Stacking.html). It uses no build tools, package managers, frameworks, backend servers, or external AI services.

---

## Programming Languages

| Language | Role |
| :--- | :--- |
| **HTML5** | Application shell, floating toolbars, docked right sidebar (`<aside>`), panel configuration modal, and `<canvas id="view">` stage. |
| **CSS3** | Design tokens (`:root` custom properties), responsive stage/sidebar layout, custom range slider styling, segmented controls, and dark/light stage theme transitions. |
| **JavaScript (ES6+ / Strict Mode)** | Complete voxel engine, image-to-3D carving algorithms, 360° software rasterizer, lighting/post-processing, papercraft layout engine, and binary/text 3D exporters. |

---

## Frameworks & Libraries

- **Frameworks:** None (100% vanilla HTML/CSS/JS).
- **JavaScript Libraries:** None. All matrix/projection math, color quantization, flood-fill, Sobel 3D normal estimation, and binary file serialization (`.glb`, `.vox`) are implemented natively.
- **Typography (CDN):**
  - `IBM Plex Sans` and `IBM Plex Mono` loaded via Google Fonts (`https://fonts.googleapis.com`), with local system font fallbacks (`ui-sans-serif`, `ui-monospace`).
- **Icons:** Inline vector `<svg>` icons embedded directly in the HTML markup.

---

## Browser Web APIs Used

| Web API | Purpose in Sprite Stack Studio |
| :--- | :--- |
| **HTML5 Canvas 2D (`CanvasRenderingContext2D`)** | Main stage rendering (`#view`), offscreen scratch compositing, reference orthographic/strip canvas generation, papercraft sheet rendering, and PNG upscaling (`imageSmoothingEnabled = false`). |
| **Typed Arrays (`Uint8Array`, `Uint16Array`, `Uint32Array`, `Int32Array`, `Float32Array`)** | High-throughput voxel volume storage (`occ`, `rgb`, `rgb32`, `normX/Y/Z`, `ao`, `spec`, `bakedTex`, `bakedAO`), 3-band `shadeLUT`, scratch depth/alpha/specular buffers, and binary mesh buffers. |
| **ImageData & Pixel Buffers** | Direct 32-bit (`Uint32Array` ABGR) pixel writes in the software rasterizer and image rasterization/background removal. |
| **File API & Drag-and-Drop (`FileReader` / `URL.createObjectURL` / `dragover` / `drop`)** | Loading user-uploaded PNG, JPEG, WebP, and GIF images into the carving pipeline. |
| **Blob, `DataView`, `ArrayBuffer`, `TextEncoder`** | Constructing binary `.glb` (glTF 2.0) and `.vox` (MagicaVoxel v150) files as well as `.bbmodel`, `.obj`, and `.json` downloads in-browser. |
| **`requestAnimationFrame`** | Driving the main render/animation loop (`tick`) for turntable rotation, scan mode, explode mode, and keyboard camera pan/orbit. |
| **Pointer Events & Wheel Events** | Unified mouse/touch drag-to-orbit, drag-to-reposition models, Shift+drag model rotation and sun azimuth, pan, and wheel zoom. |
| **Keyboard Events (`keydown` / `keyup`)** | Global shortcuts (`Space`, `H`, `R`, `WASD`/Arrows, `Q`/`E`, `Z`/`X`, `+`/`-`). |

---

## Backend, Database & External Services

- **Backend / Database:** None. All computation and file exports execute locally in the user's browser.
- **AI Models / APIs:** None. Image-to-3D carving uses deterministic computer-vision and geometric algorithms (chroma-key background removal, connected-component panel detection, orthographic hull intersection, 2D distance-field sculpting, and 3D morphological gap filling).
