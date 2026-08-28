# Pear.No Clone

**Live Preview: [Live](pear-five.vercel.app)**

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 6" />
  <img src="https://img.shields.io/badge/WebGL-GLSL-990000?style=flat-square&logo=webgl&logoColor=white" alt="WebGL GLSL" />
  <img src="https://img.shields.io/badge/License-Research%20Only-555555?style=flat-square" alt="Research only" />
</p>

<p align="center">
  <strong>Scroll-driven creative web experience recreation</strong><br />
  WebGL shaders · Canvas sequences · Responsive storytelling · Resource-safe transitions
</p>

![Pear No Clone banner](docs/assets/readme-banner.png)

A React + Vite recreation of the pear.no website experience, focusing on scroll-driven narrative, WebGL backgrounds, sequence-frame animation, mask compositing, and responsive layout.

Original site: [https://pear.no/](https://pear.no/)

## Project Preview

<video src="https://github.com/user-attachments/assets/21d93997-d0d2-472b-a3f0-2891058f6577" controls muted loop playsinline width="100%"></video>

[Download preview video](docs/assets/preview.mp4)

## Table of Contents

- [Project Overview](#project-overview)
- [Tech Stack](#tech-stack)
- [Quick Start](#quick-start)
- [Interaction & Loading](#interaction--loading)
- [System Architecture](#system-architecture)
- [Asset Structure](#asset-structure)
- [Replication Notes](#replication-notes)

## Project Overview

| Module | Status | Description |
| --- | :---: | --- |
| Hero WebGL | `READY` | GLSL hero shader with shared hero video clock |
| Scroll Road | `READY` | Unified logical timeline for desktop and mobile |
| Mask Calibration | `READY` | Open via double-click; supports position, zoom, and sensitivity |
| Fly / Transition | `READY` | Sequence-frame preheat with nearest-available frame fallback |
| Footer Shader | `READY` | Displays only after texture is ready to avoid black screen |
| Application | `READY` | Form scene, hover depth, and apply modal |

## Toolchain

| Phase | Tools | Purpose |
| --- | --- | --- |
| Original project | ChatGPT · Seedance · Claude | Image prompts and asset generation, slow-motion visuals, production code |
| Recreation | ChatGPT · Gemini | Runtime analysis, visual comparison, code recreation and troubleshooting |

The original project creation pipeline is based on public technical descriptions; the recreation tools are used to understand the original site behavior and rebuild the experience locally — the two serve different purposes.


## Project Features

- Custom GLSL WebGL hero background and character visuals
- Canvas 2D sequence frames, transitions, and chroma-key masking
- Consistent scroll-driven road timeline for desktop and mobile
- Navigation, section rail, FAQ rotating content, and footer transition
- Application form scene and modal interaction
- Adjustable hero mask calibration control panel
- Resource loading with fallback for hero, fly, transition, and footer

![Model sequence](docs/assets/readme-scene-model.png)

## Tech Stack

| Layer | Technology |
| --- | --- |
| Application | React 19 · Vite 6 · pnpm |
| Graphics | WebGL · GLSL · HTML Canvas 2D |
| Animation | Scroll timeline · requestAnimationFrame · CSS motion |
| Visual | SVG overlays · Chroma-key masking · Responsive layout |

## Animation Asset Inventory

| Animation Segment | Asset Type | Count | Asset Links |
| --- | --- | ---: | --- |
| Hero / Signal | MP4 + poster | 1 MP4 | [`signal.mp4`](public/films/signal.mp4) · [`poster`](public/films/signal-poster.jpg) |
| Hero / Colossus | MP4 + poster | 1 MP4 | [`colossus.mp4`](public/films/colossus.mp4) · [`poster`](public/films/colossus-poster.jpg) |
| Hero / Reveal | MP4 + poster | 1 MP4 | [`reveal.mp4`](public/films/reveal.mp4) · [`poster`](public/films/reveal-poster.jpg) |
| Model / Bridge v28 | WebP sequence | 121 / tier | [`v28`](public/films/model/v28/) |
| Model / Bridge v51 | WebP sequence | 121 / tier | [`v51`](public/films/model/v51/) |
| Model / Bridge v61 | WebP sequence | 121 / tier | [`v61`](public/films/model/v61/) |
| Model / Renaissance | WebP sequence | 362 / tier | [`renaissance`](public/films/model/renaissance/) |
| Coda | WebP sequence | 89 / tier | [`coda`](public/films/coda/) |
| Plan | WebP sequence | 121 / tier | [`plan`](public/films/plan/) |
| Tree | WebP sequence | 121 / tier | [`tree`](public/films/tree/) |
| Flysky | WebP sequence | 121 / tier | [`flysky`](public/films/flysky/) |
| Transition | WebP sequence | 121 / tier | [`trans`](public/films/trans/) |
| Footer loop | MP4 | 1 MP4 | [`footer-loop.mp4`](public/films/footer-loop.mp4) |

> ` / tier` means there is one set of assets each for desktop and mobile. Each Model bridge segment is 121 frames and Renaissance is 362 frames, making a single logical Model sequence 483 frames.

```text
Browser
  ├─ React App
  │   ├─ Scroll Road / Navigation / Narrative
  │   ├─ HeroCanvas ─────── GLSL + shared hero video
  │   ├─ SequenceCanvas ─── 2D frames + mask compositing
  │   ├─ ApplicationScene ─ form scene + orbit geometry
  │   └─ FooterTransition ─ WebGL texture transition
  └─ public/films ───────── local video, poster and frame assets
```

## Quick Start

```bash
pnpm install
pnpm dev
```

Default dev server address:

`http://localhost:3000/`

Production build and preview:

```bash
pnpm build
pnpm preview
```

## Interaction & Loading

### Hero Loading

Hero loading is driven by actual resource state. Once the poster or hero video can be drawn, the loading state disappears automatically — no fixed delay causes a premature blank canvas.

If hero resources fail to load for 10 consecutive seconds, the page shows an error message with a `Retry` button.

The fly, transition, and footer phases use non-blocking loading. While resources are not yet ready, the most recent available frame continues to display, and a status indicator at the bottom shows the current loading phase to avoid black screens during fast scrolling.

![Terms sequence](docs/assets/readme-scene-terms.png)

### Mask Calibration Panel

> [!IMPORTANT]
> **The calibration panel is hidden by default. Double-click any blank area on the page to open or close it.**

The panel provides the following controls:

- `Zoom / Overscan`
- `Object Position X`
- `Sky Sensitivity`
- Mask debug toggle
- Reset and preset
- Road position readout and drag positioning

Calibration parameters are saved to the browser's `localStorage`.

### Application Scene

The Application area contains three dashed ellipses, glowing particles, form fields, and a send button. The ellipses maintain a static orientation consistent with the original site, avoiding unexpected rapid rotation.

## 系统架构

```mermaid
flowchart LR
  A[Scroll Position] --> B[Road Timeline]
  B --> C[React Scene State]
  C --> D[Hero WebGL]
  C --> E[Canvas Sequences]
  C --> F[Application Scene]
  C --> G[Footer Transition]
  H[Media Readiness] --> I[Loading State]
  I --> D
  I --> E
  I --> G
```

## Screenshot Gallery

| Hero | Model | Terms |
| --- | --- | --- |
| ![Hero scene](docs/assets/readme-scene-blue.png) | ![Model scene](docs/assets/readme-scene-model.png) | ![Terms scene](docs/assets/readme-scene-terms.png) |

## Asset Structure

- `src/App.jsx`: Page composition, scroll state, and global interaction
- `src/components/`: Page sections, Canvas, modal, and loading state components
- `src/glsl/`: Hero and footer transition shaders
- `public/films/`: Video, poster, and sequence frame assets
- `docs/assets/`: README showcase images

## Common Commands

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Start dev server |
| `pnpm build` | Generate production build |
| `pnpm preview` | Preview production build |
| Double-click page | Open / close mask calibration panel |

## Replication Notes

This project is for local research and technical learning only. Visual assets, branding, and original site content remain the property of their respective owners. Do not use without authorization for commercial release.

For technical analysis, animation breakdown, resource loading troubleshooting, and implementation lessons from the recreation process, see [REPLICATION_LESSONS.md](REPLICATION_LESSONS.md).

### REPLICATION_LESSONS Summary

- Treat the site as a scroll-driven narrative system, not a collection of static blocks.
- Define a unified Road logical timeline first, then map each scene's start, hold, and exit intervals.
- Treat videos and sequence frames as time-related visual assets; define cover rules, anchor points, mobile branches, and cross-fades.
- Drive grid lines, text, ink-wash effects, mask, and hover depth from scene state, not from fixed decoration or layout changes.
- Ink-wash effects require real alpha compositing; form hover should use compositor-layer transforms to avoid layout jitter.
- Verify scene boundaries, loading fallbacks, computed styles, and production builds on both desktop and mobile.

## Credits

Recreated by Artgineer

- [GitHub](https://github.com/amasun?tab=repositories)
- [Xiaohongshu](https://www.xiaohongshu.com/user/profile/5c094b50f7e8b948da476607)
