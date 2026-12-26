# TACTIL M75 — Architecture & Deployment Engineering

## 1. Deployment Topology

TACTIL M75 uses a **two-branch GitHub showcase architecture**:

- **`main` branch** — Curated portfolio presentation (`README.md`, `ARCHITECTURE.md`, `tactil/logo.svg`, 6 Playwright-verified screenshots, and `tactil/tactil-demo.gif`).
- **`gh-pages` branch** — Self-contained static Next.js 15 production export deployed at `https://annoris.github.io/tactil/` with `.nojekyll` and `404.html`.

```mermaid
flowchart TD
    A["Next.js 15 + R3F + GSAP Source"] --> B["Static Export (output: 'export')"]
    B --> C["Deterministic Subpath Prefixing (/tactil)"]
    C --> D["3D glTF, HDRI, UV Textures & MP3 Bundling"]
    D --> E["Playwright WebGL QA (1440x900 & 390x844)"]
    E --> F["gh-pages Branch (Live Production)"]
```

## 2. Static Subpath (`/tactil`) Asset Engineering

Because GitHub Pages project sites serve from `/tactil/` rather than `/`, every runtime asset and route is deterministically scoped via `NEXT_PUBLIC_BASE_PATH="/tactil"`:

| Layer | Configuration / Implementation |
| :--- | :--- |
| **Next.js Config (`next.config.ts`)** | `output: "export"`, `basePath: "/tactil"`, `assetPrefix: "/tactil"`, and `images: { unoptimized: true }`. |
| **3D Models (`glTF` + `.bin`)** | `keyboard.gltf`, `keycap.gltf`, and `switch.gltf` resolved via `assetPath()`; relative `.bin` buffers resolve automatically against the `/tactil/` base URL. |
| **HDRI & PBR Textures** | `blue-studio.hdr`, `Knurl.jpg`, `screen_uv.png`, 9 floating keycap UVs, and 6 studio finish UV maps prefixed with `/tactil/`. |
| **Acoustic Audio Samples** | 12 recorded mechanical switch MP3 samples (`red`, `brown`, `blue`, `black` × 3 takes) loaded via `assetPath()` in `SOUND_MAP`. |
| **GitHub Pages Static Serving** | `.nojekyll` included at the root of `gh-pages` so `_next/static/` chunks and CSS bundles are served directly without Jekyll filtering. |

## 3. 3D WebGL & Motion Stack

- **Renderer**: Three.js `0.179` + `@react-three/fiber` `9.3` + `@react-three/drei` `10.6` running inside React 19.
- **Choreography**: GSAP `3.13` + `@gsap/react` driving hero entrance sequences, floating keycap parallax, switch stem compression physics, and keyboard colorway transitions.
- **UI & Accessibility**: Tailwind CSS 4 + `@radix-ui/react-dialog` for the Batch 01 reservation configurator modal with full keyboard/Escape dismissal and reduced-motion awareness.

## 4. Quality & Verification Gates

The exported `out/` bundle is verified against a strict local subpath HTTP server that returns `404` for any request outside `/tactil/`:

- **3D WebGL Rendering**: Verified across desktop (`1440×900`) and mobile (`390×844`) viewports in Chromium with hardware-accelerated WebGL.
- **Interactive Flows**: Verified hero parallax, architecture bento grid, 4-switch acoustic playground, live 3D keycap texture switching (`Signal 01` → `Tokyo Red` → `Kyoto Dusk` → `Braun 68` → `Quartz 75`), and Batch 01 Order Configurator modal.
