<div align="center">
  <img src="./tactil/logo.svg" alt="TACTIL M75 Logo" width="260" />

  <h1>TACTIL M75 — Interactive 3D CNC Mechanical Keyboard Showcase</h1>

  <p>
    <strong>An interactive 3D WebGL flagship for a CNC-milled 6063 aluminum 75% mechanical keyboard, featuring real-time switch acoustics, six studio PBT finishes, and a reservation configurator powered by Next.js 15, React 19, Three.js, and GSAP.</strong>
  </p>

  <p>
    <a href="https://annorisfdez.github.io/tactil/">
      <img src="https://img.shields.io/badge/Live%20Demo-annorisfdez.github.io%2Ftactil-FF4D1C?style=for-the-badge&labelColor=0C0D0F" alt="Live Demo" />
    </a>
    &nbsp;
    <a href="https://github.com/annorisfdez/tactil">
      <img src="https://img.shields.io/badge/GitHub-annorisfdez%2Ftactil-F2F0EB?style=for-the-badge&labelColor=0C0D0F" alt="GitHub Repository" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Next.js-15.4-0C0D0F?style=for-the-badge&logo=nextdotjs&logoColor=F2F0EB" alt="Next.js 15.4" />
    <img src="https://img.shields.io/badge/React-19-0C0D0F?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19" />
    <img src="https://img.shields.io/badge/Three.js-R3F%20%2B%20Drei-1D2028?style=for-the-badge&logo=threedotjs&logoColor=FFFFFF" alt="Three.js & R3F" />
    <img src="https://img.shields.io/badge/GSAP-3.13-0C0D0F?style=for-the-badge&logo=greensock&logoColor=88CE02" alt="GSAP 3.13" />
    <img src="https://img.shields.io/badge/Playwright%20QA-1440px%20%26%20390px-22D3EE?style=for-the-badge&labelColor=0C0D0F" alt="Playwright QA" />
  </p>
</div>

---

<div align="center">
  <a href="https://annorisfdez.github.io/tactil/">
    <img src="./tactil/tactil-demo.gif" alt="TACTIL M75 interactive 3D mechanical keyboard walkthrough" width="100%" />
  </a>
  <br />
  <sub><em>Live 3D WebGL walkthrough — <a href="https://annorisfdez.github.io/tactil/">explore TACTIL M75 interactively</a>.</em></sub>
</div>

---

## What It Does

**TACTIL M75** is an interactive 3D product flagship for a custom CNC-milled 6063 aluminum 75% mechanical keyboard with Poron acoustic dampening and a knurled solid brass rotary encoder. Visitors can inspect floating 3D keycaps under HDRI studio lighting, press four distinct animated mechanical switch modules with real multi-sample audio, swap six double-shot PBT finishes live on the chassis, and configure a serialized Batch 01 reservation.

---

## What Problem It Solves

Most hardware landing pages present industrial design like a flat brochure — static renders stacked over copy that claims a keyboard feels great and sounds crisp without ever letting visitors hear a switch or rotate a finish. **TACTIL M75** solves this by placing real-time WebGL hardware, tactile spring-actuated switch audio, and instant colorway switching directly inside the browser with zero backend servers.

---

## Who It's For

- **Hardware brands and industrial designers** launching tactile products that benefit from interactive 3D inspection and audio demos.
- **Mechanical keyboard enthusiasts** exploring switch sound profiles (**Linear**, **Tactile**, **Clicky**, **Heavy**) and curated PBT colorways.
- **Frontend and 3D engineers** studying **Next.js 15 static exports**, **React Three Fiber** HDRI staging, UV texture swapping, and **GSAP** hardware choreography.

---

## Key Features

- **Real-Time 3D WebGL Hero Stage:** Custom `keyboard.gltf` chassis rig plus 9 floating `keycap.gltf` meshes lit with `blue-studio.hdr` IBL reflections, warm/cool rim lighting, and pointer-driven parallax.
- **Hardware Architecture Bento Grid:** Six-column editorial layout detailing CNC 6063 Unibody machining, custom acoustic switches, hot-swap gasket mounting, and the knurled brass encoder & OLED display.
- **Acoustic Switch Playground:** Four independent 3D `switch.gltf` canvases (**Vermilion Linear**, **Obsidian Tactile**, **Titanium Clicky**, **Graphite Heavy**) with spring-actuated GSAP stem compression and randomized 3-sample recorded audio playback.
- **Six Studio Finishes 3D Switcher:** Live UV texture swapping across **Signal 01**, **Braun 68**, **Tokyo Red**, **Kyoto Dusk**, **Quartz 75**, and **Studio Matte** with synchronized anodized rotary knob materials.
- **Reservation Configurator Modal:** Accessible Radix Dialog flow for selecting finish, switch profile, quantity, and confirmation email with local routing to `/success`.
- **Variable Industrial Typography:** Uses `Roboto Flex` (`wdth`, `slnt`, `opsz` axes) paired with crisp monospace eyebrow marks on Warm Industrial Stone (`#F2F0EB`), Anodized Obsidian (`#0C0D0F`), and Signal Vermilion (`#FF4D1C`).

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Framework** | Next.js 15.4 (Static Export), React 19 |
| **3D Graphics & Lighting** | Three.js, React Three Fiber, Drei, HDRI (`blue-studio.hdr`), `.gltf` Rigs |
| **Motion & Physics** | GSAP 3.13 (scroll, pointer parallax, spring stem travel) |
| **UI & Components** | Tailwind CSS, Radix UI Dialog, Variable `Roboto Flex` |
| **Audio** | Multi-sample recorded keystroke playback (4 switch profiles × 3 samples) |
| **Hosting & QA** | GitHub Pages (`gh-pages` subpath `/tactil/`), Playwright (`1440px` & `390px`) |

---

## Live Demo

Explore the live 3D keyboard flagship here: **[https://annorisfdez.github.io/tactil/](https://annorisfdez.github.io/tactil/)**

**What to try:**
1. Sweep across the **3D hero stage** to inspect the floating keycaps and anodized aluminum chassis under HDRI reflections.
2. Click each of the **four 3D switch modules** in the Acoustic Switch Playground to hear randomized multi-sample keystroke audio and see spring-actuated stem travel.
3. Swap between all **six studio PBT finishes** and open the **Batch 01 Configurator** to reserve your custom build.

---

## How to Install & Run Locally

The `main` branch hosts this showcase and documentation, while `gh-pages` contains the compiled static Next.js production bundle.

```bash
git clone --branch gh-pages https://github.com/annorisfdez/tactil.git
cd tactil
npx serve .
```

Open `http://localhost:3000` in your browser to run the interactive 3D keyboard experience locally. For detailed architecture notes, see [`ARCHITECTURE.md`](./ARCHITECTURE.md).

---

## Key Screenshots

| 3D WebGL Hero Stage (`1440×900`) | Hardware Architecture Bento Grid |
| :---: | :---: |
| <img src="./tactil/01-hero-3d-keyboard.png" alt="TACTIL M75 3D WebGL Hero Stage" width="420" /> | <img src="./tactil/02-bento-architecture.png" alt="TACTIL M75 Hardware Architecture Bento Grid" width="420" /> |

| Acoustic Switch Playground | Six Studio Finishes 3D Switcher |
| :---: | :---: |
| <img src="./tactil/03-switch-playground.png" alt="TACTIL M75 Acoustic Switch Playground" width="420" /> | <img src="./tactil/04-color-changer-3d.png" alt="TACTIL M75 Six Studio Finishes 3D Configurator" width="420" /> |

| Order Configurator Modal | Mobile Responsive View (`390×844`) |
| :---: | :---: |
| <img src="./tactil/05-order-configurator.png" alt="TACTIL M75 Order Configurator Modal" width="420" /> | <img src="./tactil/06-mobile-responsive.png" alt="TACTIL M75 Mobile Responsive View" width="220" /> |

---

## What I Learned Building It

- **Realistic multi-canvas lighting on the web:** Pairing `blue-studio.hdr` IBL maps with directional warm/cool rim lights gives matte PBT and machined 6063 aluminum convincing physical depth.
- **Tactile sound-to-motion synchronization:** Randomizing across three real audio recordings per switch type alongside immediate GSAP stem travel prevents robotic repetition.
- **Dynamic UV texture swapping without geometry reload:** Updating keycap textures and knob material finishes in-place keeps all six colorways instantaneous inside React Three Fiber.
- **Deterministic GitHub Pages subpath builds:** Configuring static Next.js export prefixing so `.gltf`, `.hdr`, audio, and route chunks resolve cleanly under `/tactil/`.

---

## Project Status & Future Improvements

**Current status:** Live and Playwright-verified on GitHub Pages across desktop (`1440×900`) and mobile (`390×844`) viewports with zero backend dependencies.

**Planned improvements:**
- Free-orbit inspect mode with exploded-view gasket assembly animation.
- Custom typing-test strip that triggers live 3D keycap presses and synchronized audio.
- Additional anodized chassis case colors alongside the six PBT keycap sets.
- Web Audio EQ preset toggle to compare desk mats and acoustic foam stacks.
