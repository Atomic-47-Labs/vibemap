# VibeMap Studio Project Documentation — Report 01b: Technical Specification

> **Project:** VibeMap Studio | **Generated:** 2026-06-16 | **Version:** 3ca7552

## Executive Summary

VibeMap Studio is a production static web application implemented entirely in a single `index.html` file (~4 082 lines). This document specifies the complete technical architecture: the state model, persistence layer, rendering pipeline, layout engine, connector path system, URL encoding scheme, vibe import format, export mechanisms, and deployment topology.

---

## 1. Component Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         index.html                              │
│                                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐  ┌───────────┐  │
│  │   CSS    │  │   DOM    │  │  JavaScript  │  │   SVG     │  │
│  │ (940 ln) │  │ (400 ln) │  │  (2740 ln)   │  │ (runtime) │  │
│  └──────────┘  └──────────┘  └──────────────┘  └───────────┘  │
│                                     │                           │
│              ┌──────────────────────┼──────────────────┐        │
│              ▼                      ▼                  ▼        │
│        ┌──────────┐         ┌────────────┐    ┌──────────────┐ │
│        │  State   │         │ Layout     │    │  IndexedDB   │ │
│        │  Object  │         │ Engine     │    │  Layer       │ │
│        └──────────┘         └────────────┘    └──────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              ▲            ▲
                              │            │
                    ┌─────────┘    ┌───────┘
                    │              │
             Browser DOM    URL Hash / File
             (render loop)  (share / vibe import)
```

### Subsystem Responsibilities

| Subsystem | Responsibility |
|---|---|
| **State Object** | Single source of truth for all canvas data |
| **Render Engine** | Full DOM redraw on every mutation |
| **Layout Engine** | Computes `x,y` for every node |
| **Link Renderer** | SVG path generation for connectors |
| **IndexedDB Layer** | Multi-canvas persistence + session restore |
| **URL Codec** | base64url encode/decode for share and vibe links |
| **Vibe Importer** | Multi-format `.vibe.json` normalization and graph build |
| **Export System** | JSON payload v4, SVG serialization, PNG via Canvas API |
| **Event System** | Keyboard, pointer, touch, resize event wiring |

---

## 2. Data Models

### 2.1 Node

```typescript
interface Node {
  id: string;             // e.g. "n1a2b3c" or "root"
  text: string;           // display label
  x: number;              // left position in canvas coordinates
  y: number;              // top position in canvas coordinates
  parent: string | null;  // parent node id, or null for roots
  side: "left" | "right" | null;  // which side of parent
  order: number;          // sibling sort position within parent+side
  parentFromSide: "left" | "right" | null; // connector anchor on parent
  parentToSide: "left" | "right" | null;   // connector anchor on self
  collapsed: boolean;     // whether subtree is hidden
}
```

### 2.2 ExtraLink

```typescript
interface ExtraLink {
  id: string;           // unique link id ("xl" prefix)
  from: string;         // source node id
  to: string;           // target node id
  fromSide: "left" | "right";
  toSide: "left" | "right";
}
```

### 2.3 Global State Object

```typescript
interface AppState {
  theme: "blueprint" | "midnight" | "forest" | "sunset";
  connector: "curve" | "elbow" | "straight" | "dashed" | "organic";
  layoutMode: "packed" | "flow" | "portrait" | "landscape" | "radial";
  selectedId: string | null;
  selectedLinkId: string | null;     // selected tree-edge (child id)
  selectedExtraLinkId: string | null;
  extraLinks: ExtraLink[];
  linkDraft: LinkDraft | null;       // in-progress connector drag
  zoom: number;
  pan: { x: number; y: number };
  editingId: string | null;
  editCaretPoint: { x: number; y: number } | null;
  justDragged: boolean;
  justLinked: boolean;
  pendingNodeClickTimer: number | null;
  clipboard: unknown;                // reserved
  lastPointerWorld: { x: number; y: number };
  undo: string[];   // JSON snapshots, max 5
  redo: string[];
  canvasId: string | null;           // active IndexedDB canvas id
  canvasName: string;
  canvasCreatedAt: number | null;    // unix ms
  dirty: boolean;
  nodes: Node[];
}
```

### 2.4 Canvas Payload (Saved / Exported JSON) — Schema v4

```json
{
  "app": "VibeMap Studio",
  "version": 4,
  "name": "string",
  "theme": "blueprint|midnight|forest|sunset",
  "connector": "curve|elbow|straight|dashed|organic",
  "layoutMode": "packed|flow|portrait|landscape|radial",
  "selectedId": "string|null",
  "selectedLinkId": "string|null",
  "selectedExtraLinkId": "string|null",
  "extraLinks": [ { "id": "xl…", "from": "…", "to": "…", "fromSide": "left|right", "toSide": "left|right" } ],
  "pan": { "x": 0, "y": 0 },
  "zoom": 1,
  "nodes": [ { "id": "…", "text": "…", "x": 0, "y": 0, "parent": null, "side": null, "order": 0 } ]
}
```

### 2.5 Vibe Mindmap Schema (AI Skill Output)

```json
{
  "format": "mindmap-vibe",
  "version": 1,
  "title": "Root node label",
  "branches": [
    {
      "text": "Branch label",
      "side": "left|right",
      "children": [
        { "text": "Leaf label" }
      ]
    }
  ]
}
```

The importer also accepts these alternative envelope formats (all normalized before processing):
- `{ "vibeMindmap": { …vibe… } }` — wrapper envelope
- `{ "root": { "text": "…", "children": […] } }` — root-object style
- `{ "title": "…", "branches": […] }` — minimal branches style

---

## 3. Rendering Pipeline

```
User Action
    │
    ▼
commit("label")           ← push snapshot to undo[], clear redo[]
    │
    ▼
[mutate state.nodes / state.extraLinks / state.theme / etc.]
    │
    ▼
render()
  ├─ Set data-theme attribute on <html>
  ├─ Apply CSS transform: translate(pan.x, pan.y) scale(zoom)
  ├─ Remove all .node elements
  ├─ For each visible node: create <div class="node">, wire events
  ├─ renderLinks()          ← rebuild SVG path elements
  ├─ observeNodeSizes()     ← ResizeObserver for reactive link reflow
  └─ redrawLinksSoon()      ← 3× rAF passes for DOM-measured sizes
```

### Why Three rAF Passes?

DOM measurement (`el.offsetWidth`, `el.offsetHeight`) returns 0 immediately after element insertion. The layout engine estimates node sizes using character-count heuristics for the initial layout pass; the three `requestAnimationFrame` chain re-runs `renderLinks()` after the browser has committed actual pixel dimensions, eliminating connector offset errors on first render.

---

## 4. Layout Engine

### 4.1 Layout Mode Summary

| Mode | Algorithm | Use Case |
|---|---|---|
| `packed` | Hierarchical, depth-aware gap compression | Default — balanced mind map |
| `flow` | Left-to-right, depth-based columns | Linear reasoning, workflows |
| `portrait` | Top-down tree | Org charts, hierarchies |
| `landscape` | Left-to-right tree | Wide hierarchies |
| `radial` | Circular / spoke layout | Topic exploration, equal-weight branches |

### 4.2 Packed Layout Constants

```javascript
PACKED_X_GAP   = [320, 290, 265, 245]  // horizontal gap by depth level
PACKED_BRANCH_GAP = [56, 44, 36, 30]  // vertical gap between siblings by depth
NODE_MAX_CHARS  = 32                   // chars before line-wrap estimate
NODE_LINE_HEIGHT = 23                  // px per estimated text line
NODE_VPAD       = 26                   // vertical padding in height estimate
```

### 4.3 Node Size Estimation

Before DOM elements exist, the layout engine estimates dimensions:

```
estimateNodeHeight(n):
  split text into words
  simulate line-wrap at NODE_MAX_CHARS
  height = max(52, ceil(lines × NODE_LINE_HEIGHT + NODE_VPAD + 6))

estimateNodeWidth(n):
  find longest wrapped line
  width = clamp(maxLineChars × 7.2 + 28, 110, 280)
  if DOM element exists: take max(estimated, measured)
```

### 4.4 Layout: Multi-Root Support

Each canvas can contain multiple independent root nodes (`parent === null`). The layout engine runs independently for each root's subtree. Root positions are managed by the user (drag) or spread automatically when new roots are created.

---

## 5. Connector Path System

All connectors are generated by `connectorPathFromPoints(sx, sy, ex, ey, style)`:

### 5.1 Path Algorithms

```
curve:   M sx sy C (sx + sign(dx)×c) sy, (ex - sign(dx)×c) ey, ex ey
         where c = max(80, |dx| × 0.48)

elbow:   M sx sy L midX sy L midX ey L ex ey
         where midX = sx + (ex-sx)/2

straight: M sx sy L ex ey

dashed:  M sx sy L ex ey  [+ stroke-dasharray="10 10"]

organic: M sx sy C (sx + sign(dx)×bend) (sy+wobble),
                   (ex - sign(dx)×bend) (ey-wobble), ex ey
         where bend = clamp(|dx|×0.35, 70, 160)
               wobble = sin((sx+ey)/80) × 45
```

### 5.2 SVG Layer

- Fixed coordinate space: **12 000 × 12 000 px** (`LINK_PLANE`)
- Two path elements per connection: `path.link-hit` (transparent, 22px stroke for click target) and `path.link` (visible)
- Gradient fill via inline `<linearGradient id="edgeGradient">` using `--accent` and `--accent-2` CSS vars
- ResizeObserver on node elements triggers `renderLinks()` with 20ms debounce

---

## 6. Persistence Layer

### 6.1 IndexedDB Schema

```
Database: "vibemap-studio"  (version 1)
│
├── Object Store: "canvases"
│   ├── keyPath: "id"
│   ├── index: "updatedAt"
│   └── index: "name"  (non-unique)
│
└── Object Store: "meta"
    └── keyPath: "key"
        └── "session" → { activeCanvasId, pan, zoom, updatedAt }
```

### 6.2 Canvas Record

```json
{
  "id": "c<timestamp36><random5>",
  "name": "My Map",
  "createdAt": 1718500000000,
  "updatedAt": 1718500000000,
  "data": { /* Canvas Payload v4 */ }
}
```

### 6.3 Session Restore Flow

```
restoreLastSession()
  1. Read "session" from meta store
  2. Read all canvas records
  3. If session.activeCanvasId found → loadCanvas(id)
     + restore pan/zoom from session record
  4. Else if any saved canvases → load most recent
  5. Else (first-time user) → applySharePayload(WELCOME_MAP)
     + runLayout() + fitViewToMap()
```

---

## 7. URL Encoding

### 7.1 Share URL (`#mm=`)

```
sharePayload = { v:4, name, theme, connector, layoutMode, pan, zoom, nodes[], extraLinks[] }
encoded = btoa(utf8(JSON.stringify(sharePayload)))
          .replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/, "")
url = origin + pathname + "#mm=" + encoded
```

Warning threshold: 16 KB — user prompted before copying.

### 7.2 Vibe URL (`#vibe=`)

Same encoding; payload is a raw vibe JSON object. Used by the AI skill to open generated maps automatically via the URL.

---

## 8. Vibe Import Pipeline

```
drop / File picker / URL hash (#vibe=)
    │
    ▼
isVibePayload(data)        ← detect format
    │
    ▼
normalizeVibePayload(data) ← unwrap vibeMindmap, root, or branches envelope
    │
    ▼
buildVibeNodes(vibe)
  ├─ Create root node at canvas center (screenToWorld)
  ├─ walk(branches, parentIsRoot=true) → assign sides alternately left/right
  ├─ Recursively walk children → inherit parent's side
  └─ Return flat nodes[] array + rootId
    │
    ▼
state.nodes = nodes
runLayout(rootId)          ← reflow from scratch
fitViewToMap()             ← zoom-to-fit
```

---

## 9. Export System

| Format | Mechanism | Notes |
|---|---|---|
| **JSON** | `JSON.stringify(canvasPayload())` | Schema v4; includes all state |
| **JSON (copy)** | Same as above | Saves to download as `<slug>-mindmap.json` |
| **SVG** | `XMLSerializer.serializeToString(svg)` + node divs serialized | Exports the SVG link layer; nodes as `<foreignObject>` (where supported) |
| **PNG** | `<canvas>` element; `ctx.drawImage(img, …)` from SVG blob URL | Respects current zoom level |
| **Print** | `window.print()` | CSS print rules hide header and status bar |

---

## 10. Security Architecture

### 10.1 Deployment Headers (`netlify.toml`)

```toml
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
```

### 10.2 Client-Side Security

- No `eval()`, no `Function()` constructor, no dynamic script loading
- JSON parsed with `JSON.parse()` (no `eval`)
- HTML escaping via `escapeHtml()` for any user-supplied strings rendered into the DOM
- URL length warning prevents accidental exposure of oversized payloads in share links
- No external network requests at runtime (fully offline-capable)
- `contenteditable` editing is confined to `.node-title` elements; no raw HTML injection path

---

## 11. Deployment Topology

```
Developer machine
    │ git push  (or manual file copy)
    ▼
Netlify Edge CDN
    ├── Serves index.html globally
    ├── Security headers applied via netlify.toml
    └── HTTPS enforced by Netlify

Production URL: https://simple-minds-115.netlify.app
Build command: (none — static file)
Publish directory: "."
```

---

## Key Takeaways

- The entire application is a single `index.html` file; deployment is trivial
- The state model is flat and serializable — undo/redo and persistence are both JSON snapshots
- Layout algorithms use character-count heuristics for pre-DOM estimation, then correct after browser layout
- The vibe import format is deliberately permissive, accepting four different JSON envelope shapes
- All security is achieved at the CDN header layer and via `escapeHtml()` at user-content boundaries
- Zero external runtime dependencies — the app works fully offline after first load

## Cross-References

- [01-project-overview.md](01-project-overview.md) — Architecture overview
- [04-features-capabilities.md](04-features-capabilities.md) — Feature inventory
- [05-extensibility.md](05-extensibility.md) — Extension points
- [08-technical-readiness.md](08-technical-readiness.md) — Production readiness
