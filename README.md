<p align="center">
  <img src="tactil/logo.svg" alt="TACTIL — Precision CNC Mechanical Keyboard" width="280" />
</p>

<h1 align="center">TACTIL M75</h1>

<p align="center">
  <strong>Interactive 3D WebGL CNC Mechanical Keyboard Flagship &amp; Real-Time Acoustic Switch Studio — Built with Next.js 15, React 19, Three.js &amp; GSAP</strong>
</p>

<p align="center">
  <a href="https://annorisfdez.github.io/tactil/">
    <img src="https://img.shields.io/badge/%F0%9F%9A%80%20Launch%20Live%20Interactive%203D%20Experience-%E2%86%92%20annorisfdez.github.io%2Ftactil-FF4D1C?style=for-the-badge&labelColor=0C0D0F" alt="Launch Live Interactive 3D Experience" />
  </a>
</p>

<p align="center">
  <a href="https://annorisfdez.github.io/tactil/"><img src="https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-FF4D1C?style=flat-square&logo=githubpages&logoColor=white" alt="Live Demo" /></a>
  <img src="https://img.shields.io/badge/Next.js-15.4-0C0D0F?style=flat-square&logo=nextdotjs&logoColor=F2F0EB" alt="Next.js 15" />
  <img src="https://img.shields.io/badge/React-19-0C0D0F?style=flat-square&logo=react&logoColor=61DAFB" alt="React 19" />
  <img src="https://img.shields.io/badge/WebGL-Three.js%20%2B%20R3F%20%2B%20Drei-1D2028?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js & R3F" />
  <img src="https://img.shields.io/badge/Motion-GSAP%203.13-0C0D0F?style=flat-square&logo=greensock&logoColor=88CE02" alt="GSAP 3.13" />
  <img src="https://img.shields.io/badge/QA%20Verified-Playwright%201440px%20%26%20390px-22D3EE?style=flat-square" alt="Playwright Verified" />
</p>

<p align="center">
  <a href="https://annorisfdez.github.io/tactil/"><strong>🚀 Launch Live Interactive 3D Experience → https://annorisfdez.github.io/tactil/</strong></a>
</p>

---

## Live Motion Preview

<p align="center">
  <img src="tactil/tactil-demo.gif" alt="TACTIL M75 Interactive 3D Keyboard Walkthrough — Hero, Bento Architecture, Acoustic Switch Playground, Six Studio Finishes & Order Configurator" width="100%" />
</p>

---

## Why I Built This

Most hardware product pages treat industrial design like a flat lookbook—static studio renders stacked above bullet points that tell you a keyboard sounds "thocky" without ever letting you press a switch or inspect the chassis from an angle.

When designing the digital flagship for **TACTIL M75** — a CNC-milled 6063 aluminum 75% mechanical keyboard with multi-layer Poron acoustic dampening and a knurled solid brass rotary encoder — I wanted visitors to *interact* with the hardware directly in the browser:

1. **Real-Time 3D WebGL Product Stage.** Powered by Three.js, React Three Fiber, and Drei with HDRI studio lighting (`blue-studio.hdr`), custom `.gltf` keyboard/switch/keycap rigs, UV-mapped double-shot PBT textures, and pointer-driven parallax choreography.
2. **Live Acoustic Switch Playground.** Four interactive 3D mechanical switch modules (**Vermilion Linear**, **Obsidian Tactile**, **Titanium Clicky**, **Graphite Heavy**) with animated stem travel and multi-sample recorded keystroke audio on every press.
3. **Instant Six-Finish PBT Configurator.** Swap all six studio keycap colorways (**Signal 01**, **Braun 68**, **Tokyo Red**, **Kyoto Dusk**, **Quartz 75**, **Studio Matte**) and synchronized rotary encoder anodized finishes directly on the live 3D keyboard canvas—then reserve a serialized Batch 01 unit via the interactive configurator modal.

Everything ships as a **zero-backend static Next.js export** on GitHub Pages under `/tactil/` with deterministic asset prefixing and Playwright-verified rendering across desktop (`1440×900`) and mobile (`390×844`) viewports.

---

## Visual Walkthrough (Live Screenshots)

All six screenshots below were captured directly from the verified `/tactil/` production export via Playwright with hardware-accelerated WebGL.

### 1. 3D WebGL Hero Stage — Floating Keycaps & Machined 6063 Aluminum
<p align="center">
  <img src="tactil/01-hero-3d-keyboard.png" alt="TACTIL M75 3D WebGL Hero Stage" width="100%" />
</p>

### 2. Engineered to the Micron — Hardware Architecture Bento Grid
<p align="center">
  <img src="tactil/02-bento-architecture.png" alt="TACTIL M75 Hardware Architecture Bento Grid" width="100%" />
</p>

### 3. Acoustic Switch Playground — 4 Interactive 3D Switch Modules with Real Audio
<p align="center">
  <img src="tactil/03-switch-playground.png" alt="TACTIL M75 Acoustic Switch Playground" width="100%" />
</p>

### 4. Six Studio Finishes — Live 3D Double-Shot PBT Keycap & Encoder Switcher
<p align="center">
  <img src="tactil/04-color-changer-3d.png" alt="TACTIL M75 Six Studio Finishes 3D Configurator" width="100%" />
</p>

### 5. Serialized Batch 01 — Interactive Reservation & Order Configurator Modal
<p align="center">
  <img src="tactil/05-order-configurator.png" alt="TACTIL M75 Configure and Reserve Modal" width="100%" />
</p>

### 6. Mobile Responsive Experience (`390×844`)
<p align="center">
  <img src="tactil/06-mobile-responsive.png" alt="TACTIL M75 Mobile Responsive Experience" width="380" />
</p>

---

## Feature Breakdown

| Module | Engineering Highlights |
| :--- | :--- |
| **Hero 3D Stage** | Custom `keyboard.gltf` rig + 9 floating `keycap.gltf` meshes with individual UV textures, `blue-studio.hdr` IBL environment, warm/cool rim lighting, and GSAP scroll + pointer choreography. |
| **Architecture Bento** | Editorial 6-column responsive bento grid highlighting CNC 6063 Unibody, Custom Acoustic Switches, Hot-Swap Gasket Mount, and Knurled Brass Encoder & OLED telemetry. |
| **Acoustic Switch Lab** | 4 independent 3D `switch.gltf` canvases with spring-actuated GSAP stem compression and randomized 3-sample audio playback (`red`, `brown`, `blue`, `black` profiles). |
| **Studio Finishes Switcher** | Live UV texture swapping across 6 PBT colorways (`Signal 01`, `Braun 68`, `Tokyo Red`, `Kyoto Dusk`, `Quartz 75`, `Studio Matte`) plus synchronized anodized rotary knob materials and animated GSAP keyboard entrance. |
| **Reservation Configurator** | Accessible Radix Dialog modal (`@radix-ui/react-dialog`) for selecting finish, switch profile, quantity, and dispatch email with instant reservation confirmation routing (`/success`). |

---

## Design System

- **Surface & Canvas**: Warm Industrial Stone (`#F2F0EB`) paired with Anodized Obsidian (`#0C0D0F` → `#1D2028`) and CNC grid micro-overlays.
- **Signature Accent**: Signal Vermilion (`#FF4D1C`) across hardware index marks, actuation stems, active finish borders, and primary CTAs.
- **Typography**: Variable `Roboto Flex` (`wdth`, `slnt`, `opsz` axes) for kinetic slanted industrial display headlines paired with crisp technical monospace eyebrow labels.

---

## Architecture & Deployment

See [`ARCHITECTURE.md`](./ARCHITECTURE.md) for the full breakdown of the two-branch GitHub showcase topology (`main` + `gh-pages`), static subpath `/tactil/` asset prefixing, 3D WebGL scene structure, and Playwright verification gates.

---

<p align="center">
  Crafted with precision · <a href="https://annorisfdez.github.io/tactil/">Explore TACTIL M75 Live</a>
</p>
