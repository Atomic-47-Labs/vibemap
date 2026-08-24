> # ⚠️ Archived — VibeMap Studio is now the Vibe Studio suite's `/mindmap/`
>
> This repo is **read-only**. VibeMap Studio was merged into the Vibe Studio suite and
> continues there as the `/mindmap/` studio; development moved with it on 2026-08-24.
>
> | Looking for | Go to |
> |---|---|
> | The studio | **<https://vibe-studio.atomic47.co/mindmap/>** |
> | The `mindmap-vibe` skill | the `vibe-studio` plugin: `/plugin marketplace add Atomic-47-Labs/vibe-studio-public`, then `/plugin install vibe-studio@vibe-studio` |
> | An old `#vibe=` link | paste it at the studio above — the fragment format is unchanged |
>
> **Old links keep working.** `vibemap-studio.netlify.app` still resolves; it now `301`s to
> the studio. That site is kept alive on purpose — deleting it would break every link to it
> already in the wild. Fragments survive the redirect, so shared mind maps still open.
>
> The design history and decision record for the merge live in the Vibe Studio repo, which is
> private; this README and `docs/` were copied there and are preserved as they stand here.
>
> ---
>
> **Everything below is the pre-merge README, frozen — read it as history.** Two claims in it
> are no longer true: `simple-minds-115.netlify.app` returns **404**, and the ~4,100-line /
> 153,833 B single-file build it describes has been superseded by the 196,330 B suite studio,
> which adds the universal Share UI, clean view, and LLM bundle export.

---

# VibeMap Studio

[![Status](https://img.shields.io/badge/status-production-brightgreen?style=flat-square)](https://simple-minds-115.netlify.app)
[![Netlify](https://img.shields.io/badge/deployed-Netlify-00C7B7?style=flat-square&logo=netlify)](https://simple-minds-115.netlify.app)
[![Language](https://img.shields.io/badge/language-Vanilla%20JS-F7DF1E?style=flat-square&logo=javascript)](index.html)
[![License](https://img.shields.io/badge/license-Proprietary-lightgrey?style=flat-square)](.)
[![By](https://img.shields.io/badge/by-Atomic%2047%20Labs-2563eb?style=flat-square)](https://atomic47.co)

> **Last Updated:** 2026-06-16

A zero-dependency, single-file mind-mapping canvas with AI skill integration, five layout algorithms, serverless URL sharing, and full mobile support. Drop it on a CDN and it works — no build step, no npm, no account required.

---

## State of Development

| Area | Status | Notes |
|---|---|---|
| Core canvas engine | 🟢 Stable | Rendering, pan/zoom, drag — production-ready |
| Layout algorithms | 🟢 Stable | All 5 modes (Packed, Flow, Portrait, Landscape, Radial) |
| IndexedDB persistence | 🟢 Stable | Multi-canvas save/load, session restore |
| URL sharing | 🟢 Stable | Hash-based, serverless, no login |
| Export (JSON/SVG/PNG) | 🟢 Stable | Full fidelity |
| AI Skill (mindmap-vibe) | 🟢 Stable | Works with Claude Code & Cursor |
| Mobile UX | 🟢 Stable | Bottom bar, side drawer, pinch/pan |
| Connector styles | 🟢 Stable | 5 styles: Curve, Elbow, Straight, Dashed, Organic |
| Themes | 🟢 Stable | Blueprint, Midnight, Forest, Sunset |
| Backend / auth | ⚪ N/A | Intentionally serverless — not planned |

---

## Tech Stack

| Layer | Technology | Notes |
|---|---|---|
| Language | Vanilla JavaScript (ES2020+) | No framework, no transpile |
| Markup | HTML5 | Single `index.html`, ~4 100 lines |
| Styling | CSS Custom Properties | 4 themes via `data-theme` attribute |
| Persistence | IndexedDB (idbPromise wrapper) | Multi-canvas, session restore |
| Rendering | DOM + SVG | Nodes as `div`, connectors as SVG paths |
| Export | Canvas API + DOM serialization | PNG, SVG, JSON |
| Deployment | Netlify (static) | `netlify.toml` with security headers |
| AI Integration | `.vibe.json` file format | Claude Code / Cursor skill |

---

## User Experience

VibeMap Studio opens directly in the browser — no install, no signup. A welcome map greets first-time users explaining the interface. From there:

- **Creating content:** Click any node to edit its text. Press `Tab` to branch a child, `Enter` to add a sibling, `Backspace` to delete. Drag nodes to reposition; the connector updates live.
- **Navigating:** Drag empty canvas space to pan, scroll to zoom, or use `⌘0` to fit the whole map in view. `⌘L` re-runs the layout algorithm on demand.
- **Multiple roots:** VibeMap supports multi-root maps — each independent tree floats freely on the shared canvas.
- **Cross-links:** Select a node to expose port handles (+) on each side; drag between ports to draw non-hierarchical connectors.
- **Collapse/expand:** Double-click any node to collapse its subtree. A badge shows the hidden descendant count.
- **Sharing:** Hit **Share** to copy a URL. The entire map is base64-encoded in the URL hash — paste it anywhere, no server needed.
- **AI workflow:** Install the bundled `mindmap-vibe` skill (see below), then ask Claude or Cursor to "vibe a mind map of…". The agent writes a `.vibe.json` file; drag it onto the canvas or use File → Load Vibe / JSON to open it instantly.
- **Mobile:** A bottom action bar replaces the desktop keyboard shortcuts; pinch to zoom, two-finger drag to pan.

---

## Getting Started

**Live app:**
```
https://simple-minds-115.netlify.app
```

**Run locally:** No build step needed.
```bash
# Clone and open — any static server works
git clone <repo-url>
cd vibemap
npx serve .        # or: python -m http.server 8080
# Open http://localhost:3000 (or 8080)
```

**Install the AI Skill (Claude Code):**
```bash
# Download the bundled skill zip from the app's Skill button, then:
unzip mindmap-vibe-skill.zip -d ~/.claude/skills/

# In your AI chat, type:
# "vibe a mind map of our Q3 product roadmap"
# The agent writes a .vibe.json and opens it in VibeMap Studio automatically.
```

**Cursor users:**
```bash
unzip mindmap-vibe-skill.zip -d ~/.cursor/skills/
```

**Load a vibe file manually:**
- Drag a `.vibe.json` onto the canvas, or
- Use **File → Load Vibe / JSON**

---

## Light Spec

### Canvas State Model
```
state {
  nodes[]         – flat array of {id, text, x, y, parent, side, order, collapsed}
  extraLinks[]    – non-hierarchical cross-links between any two nodes
  pan {x, y}      – viewport offset
  zoom            – viewport scale
  theme           – one of: blueprint | midnight | forest | sunset
  connector       – one of: curve | elbow | straight | dashed | organic
  layoutMode      – one of: packed | flow | portrait | landscape | radial
  undo[]          – snapshot stack (max 5)
  redo[]          – snapshot stack (max 5)
}
```

### Share / Vibe URL Format
- **Share:** `#mm=<base64url(JSON)>` — full canvas payload (v4 schema)
- **Vibe import:** `#vibe=<base64url(JSON)>` — mindmap-vibe schema

### Vibe JSON Schema (AI Skill Output)
```json
{
  "format": "mindmap-vibe",
  "version": 1,
  "title": "Root node text",
  "branches": [
    { "text": "Branch label", "side": "left|right",
      "children": [ { "text": "Leaf" } ] }
  ]
}
```

### Connector Path Algorithms
| Style | Path |
|---|---|
| `curve` | Cubic Bézier — horizontal tangents |
| `elbow` | Orthogonal (H → V → H) |
| `straight` | Direct line |
| `dashed` | Direct line with `stroke-dasharray` |
| `organic` | Cubic Bézier with sinusoidal wobble |

---

## Resources & Links

| Resource | URL |
|---|---|
| Live App | https://simple-minds-115.netlify.app |
| Atomic 47 Labs | https://atomic47.co |
| Project Docs | [docs/](docs/) |
| Project Overview | [docs/01-project-documentation/01-project-overview.md](docs/01-project-documentation/01-project-overview.md) |
| Technical Specification | [docs/01-project-documentation/01b-technical-specification.md](docs/01-project-documentation/01b-technical-specification.md) |
| Features & Capabilities | [docs/01-project-documentation/04-features-capabilities.md](docs/01-project-documentation/04-features-capabilities.md) |
| Technical Readiness | [docs/01-project-documentation/08-technical-readiness.md](docs/01-project-documentation/08-technical-readiness.md) |
