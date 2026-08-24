# VibeMap Studio Project Documentation — Report 05: Extensibility

> **Project:** VibeMap Studio | **Generated:** 2026-06-16 | **Version:** 3ca7552

## Executive Summary

VibeMap Studio's single-file architecture concentrates all extension points in one place, which simplifies modification but requires care when adding features that would benefit from modularization. The most approachable extension paths are: adding themes, adding connector styles, adding layout algorithms, and extending the vibe import format. The hardest is refactoring toward a module-based architecture without breaking the zero-dependency deployment model.

---

## 1. Adding Visual Themes

**Effort:** Low — ~15 lines of CSS + ~2 lines of JS

### CSS Side

Add a new `[data-theme="name"]` block to the `<style>` section following the pattern of the four existing themes. All theme variables:

```css
[data-theme="name"] {
  --bg: ;
  --panel: ;
  --panel-solid: ;
  --text: ;
  --muted: ;
  --line: ;
  --accent: ;
  --accent-2: ;
  --node: ;
  --node-text: ;
  --root-text: ;
  --shadow: ;
  --soft-shadow: ;
  --canvas-grid: ;
  --canvas-grid-strong: ;
  /* --radius and --node-radius are shared defaults */
}
```

### JS Side

Add `<option value="name">Name</option>` to `#themePicker` and `#ms-themePicker`, and add a `menu-radio` button to the View menu dropdown. The existing `render()` call handles application; no other JS changes needed.

---

## 2. Adding Connector Styles

**Effort:** Low-Medium — add a branch to `connectorPathFromPoints()`

The connector system is fully contained in one function:

```javascript
function connectorPathFromPoints(sx, sy, ex, ey, style = state.connector) {
  // add new case here
  if (style === "myStyle") {
    return `M ${sx} ${sy} …`;
  }
  // existing cases…
}
```

Then add `<option value="myStyle">My Style</option>` to `#connectorPicker` and `#ms-connectorPicker`, and a `menu-radio` button to the View menu. The render pipeline calls `connectorPathFromPoints()` for both tree edges and extra links — the new style applies everywhere automatically.

**Extension ideas:**
- `"tapered"` — stroke-width tapering from parent to child
- `"arc"` — quarter-circle arcs instead of cubic Bézier
- `"animated"` — SVG `<animateMotion>` for data flow visualization

---

## 3. Adding Layout Algorithms

**Effort:** Medium — implement a new layout function following the existing contract

The layout engine calls `runLayout(rootId?)`. Each algorithm is responsible for writing `node.x` and `node.y` for all visible nodes in its subtree. The contract:

```javascript
function runMyLayout(rootIds) {
  // rootIds = state.nodes.filter(n => n.parent === null).map(n => n.id)
  // for each node, compute and assign: n.x, n.y
  // use estimateNodeWidth(n), estimateNodeHeight(n) for pre-DOM sizing
}
```

Add the new mode to `LAYOUT_LABELS`, the layout picker `<select>` elements, and the View menu radio buttons. Add a dispatch case in `runLayout()`.

**Extension ideas:**
- `"timeline"` — chronological left-to-right with date-aware spacing
- `"kanban"` — column-based layout grouping by tag/property
- `"force"` — physics-based force-directed (requires a simulation loop)

---

## 4. Extending the Vibe Import Format

**Effort:** Low — add a detection branch in `isVibePayload()` and a normalization branch in `normalizeVibePayload()`

The importer is designed for extension. To support a new AI agent output format:

```javascript
function isVibePayload(data) {
  // existing checks …
  if (data.myAgentFormat) return true;  // ← add detection
  return false;
}

function normalizeVibePayload(data) {
  // existing normalizations …
  if (data.myAgentFormat) {
    return {
      format: "mindmap-vibe",
      version: 1,
      title: data.myAgentFormat.centralTopic,
      branches: data.myAgentFormat.nodes
    };
  }
}
```

No changes to the node-building or layout pipeline required.

---

## 5. Adding Node Properties

**Effort:** Medium-High — touches state model, render, save/load, and undo snapshots

Currently nodes carry: `id, text, x, y, parent, side, order, parentFromSide, parentToSide, collapsed`.

To add a new property (e.g., `color`, `icon`, `tags`, `notes`):

1. **State:** Add to the node object wherever nodes are created (`addNode()`, `importVibeMindmap()`, `applyCanvasPayload()`)
2. **Render:** Update the node `innerHTML` template in `render()` to display the property
3. **Edit UI:** Add a property editor (inline or panel) with appropriate event wiring
4. **Persistence:** The `canvasPayload()` function spreads `{ ...n }` — new properties are automatically included if present
5. **Undo:** The `snapshot()` function serializes `state.nodes` — new properties are included automatically
6. **Vibe format:** Optionally extend `buildVibeNodes()` to read the new property from vibe JSON

**Note:** The main risk is the render loop. Adding per-node DOM complexity slows the full-redraw cycle. At >200 nodes, consider targeted DOM updates instead of full rebuild.

---

## 6. Adding Export Formats

**Effort:** Low-Medium — add a function and wire a button

Export functions are self-contained. Existing patterns to follow:

| Export | Mechanism |
|---|---|
| JSON | `JSON.stringify(canvasPayload())` + `downloadBlob()` |
| SVG | `XMLSerializer + canvas transform math` |
| PNG | `HTMLCanvasElement.drawImage(img from SVG blob)` |

**Extension ideas:**
- **Markdown outline:** Walk the node tree depth-first, indent with spaces/tabs
- **OPML:** Standard outline XML for import into outlining tools
- **Mermaid diagram:** Emit `graph LR` syntax from the tree structure
- **PDF:** Via `window.print()` to PDF or a PDF library loaded on demand

---

## 7. Backend / Collaboration Extension

**Effort:** High — architectural addition

VibeMap Studio is intentionally serverless. Adding real-time collaboration (multi-user editing) would require:

1. A WebSocket server or CRDT-over-broadcast channel (e.g., Y.js + WebRTC or a server relay)
2. Replacing the full-redraw render model with targeted DOM mutations driven by operation deltas
3. User identity (at minimum ephemeral session IDs)

**Lower-effort path:** Server-side canvas storage with URL-based load (no real-time sync). The `applyCanvasPayload()` function already accepts any v4 JSON — a server that stores and serves canvas records by ID could be added without changing the client substantially.

---

## 8. Modularization

**Effort:** High — architectural refactor

The single-file constraint is a deliberate choice for deployability. If the project grows to require modularization:

- **ES Modules:** Modern browsers support `<script type="module">`. The JS could be split into `state.js`, `render.js`, `layout.js`, `persistence.js`, `vibe.js` etc., bundled with `esbuild` (zero-config, extremely fast) back into a single file for deployment.
- **Separation of concerns:** The current file has logical sections that map cleanly to modules; the refactor is mechanical.
- **Build step:** Adding `esbuild` or `rollup` without a framework preserves the zero-dependency runtime while adding a development-time build.

---

## Key Takeaways

- Themes, connector styles, and vibe format extensions are genuinely low-effort due to the modular CSS variable and dispatch-table patterns
- Layout algorithm addition requires implementing one function following a clear contract
- Node property extensions are medium effort with risk in the render loop at high node counts
- Backend/collaboration is an architectural addition that requires rethinking the render model
- The single-file constraint is extensible to module-based development via a lightweight build step, without changing the deployment artifact

## Cross-References

- [01b-technical-specification.md](01b-technical-specification.md) — Current architecture reference
- [03-innovation-themes.md](03-innovation-themes.md) — Design intent behind architectural choices
- [08-technical-readiness.md](08-technical-readiness.md) — Current gaps that extensions could address
