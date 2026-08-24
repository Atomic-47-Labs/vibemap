# VibeMap Studio Project Documentation — Report 01: Project Overview

> **Project:** VibeMap Studio | **Generated:** 2026-06-16 | **Version:** 3ca7552

## Executive Summary

VibeMap Studio is a zero-dependency, single-file mind-mapping canvas application deployed as a static web app on Netlify. Built entirely in vanilla HTML, CSS, and JavaScript (~4 100 lines), it provides a fully-featured visual brainstorming environment with multi-root canvas support, five layout algorithms, five connector styles, four visual themes, IndexedDB persistence, serverless URL-based sharing, and a companion AI skill (`mindmap-vibe`) that lets Claude Code and Cursor agents generate and directly open structured mind maps.

## What the Project Is

VibeMap Studio is a **client-side-only** interactive mind map editor. There is no backend, no database server, no authentication layer — the entire application lives in `index.html`. This architectural decision is intentional: the app is designed to be deployed on any static file host, shared as a single file, or run locally with no setup.

The product serves two audiences simultaneously:
1. **Human users** who want a fast, beautiful mind-mapping tool in their browser
2. **AI agents** (Claude Code, Cursor) that use the bundled skill to generate structured `.vibe.json` maps programmatically and open them directly in the studio

This dual-persona design is a distinguishing feature: the AI skill creates a tight loop where agents produce structured output that the browser app consumes, eliminating the copy-paste friction typical of AI-generated visual content.

## Project Structure

```
vibemap/
├── index.html               # The entire application (~4 082 lines)
│   ├── <style>              # CSS custom properties, 4 themes, responsive layout (~940 lines)
│   ├── <body>               # DOM structure: header, canvas shell, menus, help modal (~400 lines)
│   └── <script>             # All application logic (~2 740 lines)
│       ├── State model       # Global `state` object
│       ├── IndexedDB layer   # idbGet/idbPut/idbDelete/idbGetAll wrappers
│       ├── Canvas persistence # saveCanvas, loadCanvas, restoreLastSession
│       ├── Share/vibe URL    # toBase64Url, fromBase64Url, buildShareUrl
│       ├── Vibe import       # normalizeVibePayload, buildVibeNodes, importVibeMindmap
│       ├── Rendering engine  # render(), renderLinks(), observeNodeSizes()
│       ├── Layout engine     # runLayout(), packed/flow/portrait/landscape/radial
│       ├── Connector paths   # connectorPathFromPoints() — 5 styles
│       ├── Node editing      # beginEdit, finishEdit, placeCaretAtPoint
│       ├── Drag/drop/pan     # nodePointerDown, canvasPointerDown, pinch gesture
│       ├── Undo/redo         # commit(), snapshot(), restore()
│       ├── Export            # exportSvg(), exportPng(), exportJson()
│       └── Event wiring      # all button/keyboard/pointer event bindings
├── mindmap-vibe-skill.zip   # Downloadable AI skill for Claude Code / Cursor
├── netlify.toml             # Build & security header config
└── deploy-log/
    ├── deploy-receipt.md    # Deployment metadata
    └── deploy-history.md    # Deploy history log
```

## Tech Stack

| Dimension | Choice | Rationale |
|---|---|---|
| JavaScript | Vanilla ES2020+ | Zero bundle overhead; deployable as a file |
| CSS | Custom properties + `color-mix()` | Theming without SCSS; single-pass browser support |
| Persistence | IndexedDB | Structured, async, multi-record browser storage |
| SVG | Inline SVG layer | Hardware-accelerated path rendering for connectors |
| Export | Canvas API + XMLSerializer | PNG via `<canvas>` drawImage; SVG via DOM serialization |
| Deployment | Netlify static | One-command deploy, edge CDN, custom security headers |
| Skill format | `.vibe.json` | JSON schema understood by both AI agents and the app |

## Architecture Overview

VibeMap Studio uses a **single-state, full-redraw rendering model** — conceptually similar to early React, but implemented without any framework:

1. **Mutation:** Any user action (add node, edit text, drag, change theme) mutates the `state` object.
2. **Snapshot:** Before mutating, a serialized snapshot of relevant state is pushed onto `state.undo[]` (max 5 entries).
3. **Render:** `render()` is called, which clears all `.node` DOM elements and rebuilds them from scratch. The SVG link layer is also fully rebuilt via `renderLinks()`.
4. **Layout:** `runLayout()` computes `x, y` positions for all nodes using the active algorithm and writes them back to `state.nodes[]` before rendering.

This stateless render approach avoids diffing complexity but requires three `requestAnimationFrame` passes to let the browser measure DOM dimensions before final link routing.

## Key Entry Points

| Function | Location | Purpose |
|---|---|---|
| `render()` | `index.html:2341` | Full DOM redraw — called after every mutation |
| `renderLinks()` | `index.html:2430` | SVG connector layer rebuild |
| `runLayout()` | `index.html:~2810` | Executes active layout algorithm |
| `commit()` | `index.html:2000` | Snapshot-based undo commit |
| `importVibeMindmap()` | `index.html:1721` | Parses and loads a `.vibe.json` payload |
| `applyCanvasPayload()` | `index.html:1773` | Loads a saved canvas (v4 JSON schema) |
| `restoreLastSession()` | `index.html:1932` | On-load session recovery from IndexedDB |

## How to Get Started

No build step. Open locally:
```bash
npx serve .
# or
python -m http.server 8080
```

Or access the deployed app at: `https://simple-minds-115.netlify.app`

---

## Key Takeaways

- VibeMap Studio is a self-contained, zero-dependency web app in a single `index.html`
- The architecture prioritizes deployability and portability over build-time optimization
- A stateless full-redraw rendering model keeps the code simple at the cost of some frame overhead
- The AI skill integration (`mindmap-vibe`) closes the loop between agent output and visual canvas without any server component
- All persistence (multi-canvas, session restore) runs entirely in the browser via IndexedDB

## Cross-References

- [01b-technical-specification.md](01b-technical-specification.md) — Deep technical spec
- [04-features-capabilities.md](04-features-capabilities.md) — Full feature inventory
- [05-extensibility.md](05-extensibility.md) — Extension points
- [08-technical-readiness.md](08-technical-readiness.md) — Production readiness
