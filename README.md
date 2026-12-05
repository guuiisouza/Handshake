<div align="center">

# HANDSHAKE

**An interactive, scroll-driven storytelling experience delivered as an installable Progressive Web App on Cloudflare's edge.**

[![Live Site](https://img.shields.io/badge/Live_Site-handshake.gui4lemos.workers.dev-b44cff?style=for-the-badge&logo=cloudflare&logoColor=white)](https://handshake.gui4lemos.workers.dev)

![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Motion](https://img.shields.io/badge/Motion-000000?style=flat-square&logo=framer&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL_/_GLSL-990000?style=flat-square&logo=webgl&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white)
<br>
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white)
![Cloudflare KV](https://img.shields.io/badge/Workers_KV-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Resend](https://img.shields.io/badge/Resend-000000?style=flat-square&logo=resend&logoColor=white)
![D3](https://img.shields.io/badge/d3--geo-F9A03C?style=flat-square&logo=d3dotjs&logoColor=white)
![Oxlint](https://img.shields.io/badge/Oxlint-1E1E1E?style=flat-square&logo=oxc&logoColor=white)

</div>

---

## Overview

Handshake is a personal web project built as a gift: a single-page, mobile-first experience that tells a story through a sequence of full-screen scenes, each one driven by scrolling, swiping or the keyboard. It is designed primarily for iPhone, installed to the Home Screen and opened as a standalone app, while still working in any modern desktop or mobile browser.

The name comes from the TCP **three-way handshake** (`SYN → SYN-ACK → ACK`), which the final scene animates as a metaphor for two endpoints establishing a connection.

Technically, the project combines a hand-written **WebGL shader**, procedural **pixel-art rendering**, a **real cartographic projection** of the globe, a custom **gesture-based page navigator**, and a small **serverless API** running on Cloudflare Workers with KV storage and transactional email.

**Live:** <https://handshake.gui4lemos.workers.dev> — best viewed on a phone, or installed to the iOS Home Screen.

> [!NOTE]
> The content (photos, text) is personal. This README documents the engineering behind it.

---

## Features

### Experience

| Scene | What it does |
| --- | --- |
| **Install guide** | On iOS Safari, when not running in standalone mode, shows a step-by-step guide to "Add to Home Screen", with an option to continue in the browser. |
| **Opening** | A 3D CSS cube whose six faces are textured with procedurally generated 16×16 pixel-art "obsidian" (seeded PRNG, so it renders identically every time). On scroll, the camera approaches and the block dissolves into a fog from which the opening phrase emerges. |
| **Flight map** | A full-screen map with real continent outlines and a great-circle route between two airports. A virtual camera (`viewBox`) flies along the route as the user scrolls. The plane's position is **estimated from the scheduled timetable** (not live tracking); after landing, the map switches to a "same time zone" counter. |
| **Gallery** | Polaroid-style photos laid out on a "table" on desktop and in pairs on iPhone, with shared-layout zoom animations, a light-sweep reflection, and a parallax mountain whose summit snow is rendered by the same fog shader. |
| **Reveal** | Two pixel-art retro computers exchange `SYN`, `SYN-ACK` and `ACK` packets; when the ACK arrives the connection lights up. A second scene closes the story by recreating the obsidian block from the opening. |
| **Café vote** *(closed)* | A three-option vote backed by a Cloudflare Worker. The voting window was time-boxed and **ended on 28 Nov 2026**: the section is no longer rendered and the API rejects new votes. The code remains as part of the project. |

### Engineering highlights

- **WebGL fog shader:** raw WebGL 1 with GLSL (no 3D library). It uses fractal noise with *domain warping* to create ink-in-water swirls that react to scroll, touch and pointer. It renders at reduced resolution, is capped at about 30 fps, and pauses when off-screen, when the app is in the background, or while a photo is open. If WebGL is unavailable, a canvas-generated texture is used instead.
- **Apple-style page navigator:** turns wheel, trackpad, touch and keyboard input into discrete "page" transitions with a cubic-bezier easing. Gesture thresholds are calibrated per input device, and trackpad inertia is filtered. It leaves pinch-zoom, Ctrl+wheel, VoiceOver scrolling and the scrollbar alone, and switches to a short fade when *Reduce Motion* is on.
- **Build-time cartography:** a Node script projects Natural Earth 1:50m land data with a Mercator projection (`d3-geo` + `topojson-client`), simplifies the paths and samples 241 equidistant points along the great-circle arc. The output is a static TypeScript module, so **no mapping library ships to the browser**.
- **Clock-driven state:** flight state (`before / during / after`) is computed purely from the device clock, refreshed on visibility change, every 15 s and on minute boundaries.
- **Dev-only test switches:** URL parameters such as `?voo=durante`, `?voo=0.8` and `?votacao=erro` simulate any state locally. They are guarded by `import.meta.env.DEV` and ignored in production builds.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| UI | React 19, TypeScript (strict project references) |
| Animation | Motion (`motion/react`): scroll-linked transforms, layout animations, `AnimatePresence` |
| Graphics | WebGL / GLSL fragment shader, Canvas 2D, inline SVG, CSS 3D transforms |
| Build | Vite 8, `@vitejs/plugin-react` |
| PWA | `vite-plugin-pwa` (auto-updating service worker, web manifest, iOS meta tags) |
| Map data | `d3-geo`, `topojson-client`, `world-atlas` (build-time only) |
| Backend | Cloudflare Workers (TypeScript), Workers Static Assets |
| Storage | Cloudflare Workers KV |
| Email | Resend REST API |
| Quality | Oxlint (React, TypeScript, Oxc plugins), `tsc -b` type checking |

---

## Architecture

```mermaid
flowchart LR
    U["📱 Browser / installed PWA"] -->|"/*"| A["Cloudflare Static Assets<br/>(dist/: HTML, JS, CSS, images)"]
    U -->|"/api/*"| W["Cloudflare Worker<br/>worker/index.ts"]
    W -->|"vote + rate-limit counters"| KV[("Workers KV<br/>binding: VOTOS")]
    W -->|"HTTPS + API key"| R["Resend API"]
    R --> E["✉️ Notification email"]
```

Static files are served directly by Cloudflare's asset layer. The Worker runs **only** for `/api/*` (`run_worker_first`), so the site keeps working even if the API fails.

### Vote request flow (`POST /api/voto`)

```mermaid
sequenceDiagram
    participant B as Browser
    participant W as Worker
    participant K as KV
    participant R as Resend
    B->>W: POST /api/voto { "opcao": "a" | "b" | "c" }
    W->>W: Check Origin, deadline
    W->>K: Read/increment per-IP counter (TTL 1h)
    W->>W: Validate payload (allow-list)
    W->>K: Read current vote
    W->>R: Send notification email
    R-->>W: 2xx
    W->>K: Persist vote (only after email succeeded)
    W-->>B: { ok, escolha, trocasRestantes }
```

### Project structure

```
Handshake/
├── index.html              # Entry HTML, PWA / iOS meta tags
├── vite.config.ts          # Vite + React + PWA manifest
├── wrangler.jsonc          # Worker, static assets and KV bindings
├── worker/
│   └── index.ts            # Serverless API (/api/voto)
├── scripts/
│   └── gerar-mapa.mjs      # Build-time map generator → src/mapa.ts
├── public/                 # Icons, PWA images, gallery photos (.webp)
└── src/
    ├── main.tsx / App.tsx  # Bootstrap and scene composition
    ├── Paginas.ts          # Gesture-based page navigator
    ├── Instalacao.tsx      # iOS "Add to Home Screen" guide
    ├── Abertura.tsx        # Opening scene (procedural obsidian cube)
    ├── Nevoa.tsx           # Fog component (WebGL + fallback)
    ├── NevoaShader.ts      # GLSL shader and render loop
    ├── Voo.tsx             # Flight map scene
    ├── vooCamera.ts        # Map camera math (framing, interpolation)
    ├── vooTempo.ts         # Timetable-based flight state
    ├── mapa.ts             # Generated map data (do not edit)
    ├── Galeria.tsx         # Photo gallery and modal viewer
    ├── Montanha.tsx        # Parallax mountain
    ├── Revelacao.tsx       # TCP handshake and closing scenes
    ├── Obsidiana.tsx       # Reusable obsidian block
    ├── Cafeterias.tsx      # Vote UI (closed)
    ├── CenasCafe.tsx       # Pixel-art illustrations for the vote
    ├── votacao.ts          # Vote API client (+ dev simulation)
    └── prazoVotacao.ts     # Rules shared by client AND Worker
```

`src/prazoVotacao.ts` is compiled into both the front end and the Worker (see `tsconfig.worker.json`), so the deadline, the valid options and the change limit live in a **single source of truth**.

---

## Getting Started

### Prerequisites

- Node.js (a version supported by Vite 8) and npm

### Install and run

```bash
git clone https://github.com/guuiisouza/Handshake.git
cd Handshake
npm install
npm run dev        # Vite dev server with HMR
```

| Script | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Type-check all projects (`tsc -b`) and build to `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run Oxlint |

### Simulating states in development

Available only on the dev server:

| URL parameter | Effect |
| --- | --- |
| `?voo=antes` / `durante` / `depois` / `juntos` | Before departure, mid-flight, after landing, counter view |
| `?voo=0.8` | Any progress between `0` and `1` |
| `?votacao=aberta` / `votado` / `encerrada` / `erro` | Vote states (responses are simulated; nothing is sent) |

### Regenerating the map

```bash
node scripts/gerar-mapa.mjs   # rewrites src/mapa.ts
```

### Testing on a real iPhone

`vite.config.ts` allows `*.trycloudflare.com` hosts, so the dev server can be exposed to a phone through a temporary Cloudflare Tunnel (`cloudflared`).

---

## Deployment

The app is live at **<https://handshake.gui4lemos.workers.dev>**, deployed to **Cloudflare Workers** with **Static Assets**, configured in `wrangler.jsonc`:

- `assets.directory: ./dist` serves the Vite build output.
- `run_worker_first: ["/api/*"]` invokes the Worker only for API routes.
- `kv_namespaces` binds the `VOTOS` namespace, with a separate `preview_id` so that remote dev sessions never touch production data.

```bash
npm run build
npx wrangler deploy
```

Secrets are stored in Cloudflare and never committed:

```bash
npx wrangler secret put RESEND_API_KEY
npx wrangler secret put EMAIL_DESTINO
npx wrangler secret put CAFETERIAS
```

For local Worker testing, `ENVIO_SIMULADO=1` in a git-ignored `.dev.vars` file logs emails instead of sending them.

---

## Security

The API surface is small, and it is hardened in layers:

| Control | Implementation |
| --- | --- |
| **Minimal attack surface** | The Worker runs only for `/api/*`; everything else is served by the static asset layer. Unknown routes return `404` and unsupported methods return `405`. |
| **Server-side enforcement** | Deadline, valid options and change limit are enforced in the Worker. The client only mirrors them for UX. |
| **Input validation** | The JSON body is parsed defensively, and `opcao` must match a strict allow-list (`a`, `b`, `c`). Invalid input returns `400`. |
| **Origin check** | `POST` requests whose `Origin` host differs from the Worker's host are rejected with `403` (CSRF mitigation). |
| **Rate limiting** | At most 10 attempts per hour per client IP (`CF-Connecting-IP`), using KV counters with a 1-hour TTL. Excess requests get `429`. |
| **Abuse limits** | A maximum of 10 vote changes, and repeated identical votes don't trigger email. |
| **Data minimization** | The browser only knows neutral letters. Real option names live in a server-side secret. |
| **Secret management** | API key, recipient and option names are Worker secrets. Local secrets (`.dev.vars*`) and `.wrangler/` are git-ignored. |
| **Consistency** | A vote is persisted **only after** the email is accepted, so a failed send can be retried without losing state. |
| **Safe responses** | JSON with `Cache-Control: no-store`. Errors are caught and return a generic `500` without leaking internals. |
| **Isolated environments** | Separate KV namespaces for production and preview. Dev-only URL simulations are disabled in production builds. |

---

## Accessibility & Performance

- Respects `prefers-reduced-motion` across every scene: nothing travels or scales, and page changes become a short fade.
- The photo viewer is a native modal `<dialog>` with focus management, `Esc` to close and arrow-key navigation.
- Decorative layers are `aria-hidden`. Pixel-art illustrations have screen-reader descriptions, and the post-landing counter is exposed as a single readable sentence instead of being re-announced every minute.
- The shader runs at reduced resolution and is frame-capped. WebGL contexts are created only when a scene is near the viewport and are released when it leaves.
- Photos are served as WebP, and map data is precomputed at build time.

---

## Skills Demonstrated

| Area | Skills |
| --- | --- |
| **Front-end engineering** | React 19 hooks architecture, TypeScript, scroll-linked animation, custom input handling across wheel, trackpad, touch and keyboard, responsive mobile-first layouts |
| **Graphics & creative coding** | GLSL shaders, procedural noise and domain warping, procedural pixel-art textures, CSS 3D, SVG |
| **Applied math & GIS** | Map projections, great-circle interpolation, camera framing and zoom interpolation, Bézier easing |
| **Cloud / serverless** | Cloudflare Workers, Static Assets routing, Workers KV with TTLs, secrets management, environment separation, Wrangler |
| **Cybersecurity** | Attack-surface reduction, input validation, origin checks, IP rate limiting, data minimization, secure secret handling |
| **Networking** | TCP three-way handshake, visualized as the project's central concept |
| **Product & UX** | PWA installation flow for iOS, accessibility (reduced motion, ARIA, focus management), performance budgeting on mobile devices |
| **Tooling** | Vite, Oxlint, TypeScript project references, build-time code generation, Cloudflare Tunnel for on-device testing |

---

## License

Copyright (c) 2026 Guilherme Lemos de Souza. **All rights reserved.**
This repository is published for portfolio viewing only. See [LICENSE](LICENSE).
