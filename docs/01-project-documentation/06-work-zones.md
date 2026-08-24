# VibeMap Studio Project Documentation — Report 06: Work Zones

> **Project:** VibeMap Studio | **Generated:** 2026-06-16 | **Version:** 3ca7552

## Executive Summary

VibeMap Studio's ~4 100-line single file organizes naturally into seven thematic work zones. Understanding these zones helps orient future contributors and reveals where the project's technical investment is concentrated.

---

## Zone 1: State & History

**Files/Lines:** `index.html:1336–2007` (state object, commit/undo/redo, snapshot/restore)

**What it owns:**
- The global `state` object (single source of truth for all canvas data)
- `commit(label)` — pre-mutation snapshot
- `snapshot()` / `restore(s)` — JSON serialization of the minimal undo state
- `undo()` / `redo()` — 5-deep stack management
- `markDirty()` / `updateCanvasTitle()` — dirty tracking and UI title sync
- `updateHistoryUi()` / `updateDeleteUi()` — syncs button disabled states

**Stability:** High. The state shape is stable; the undo limit (5) is a deliberate memory constraint.

**Key invariant:** `commit()` must be called before any mutation that should be undoable. Mutations without a preceding `commit()` are irreversible.

---

## Zone 2: Persistence & Session

**Files/Lines:** `index.html:1430–1967` (IndexedDB layer, canvas save/load, session restore, URL share codec)

**What it owns:**
- `openDb()` / `idbGet()` / `idbPut()` / `idbDelete()` / `idbGetAll()` — IndexedDB promise wrappers
- `saveCanvas()` / `loadCanvas()` / `deleteSavedCanvas()` / `restoreLastSession()`
- `refreshCanvasPicker()` — syncs the `<select>` element with stored canvas records
- `toBase64Url()` / `fromBase64Url()` — URL encoding codec
- `buildShareUrl()` / `copyShareLink()` — share URL generation and clipboard write
- `loadFromShareUrl()` / `loadFromVibeUrl()` — startup URL parsing
- `canvasPayload()` / `sharePayload()` — serialization functions

**Stability:** High. IndexedDB schema is at version 1 with no migration logic — changes would require a schema upgrade handler.

**Key constraint:** `scheduleSessionSave()` debounces session writes by 800ms to avoid IndexedDB write contention during rapid pan/zoom.

---

## Zone 3: Vibe Import

**Files/Lines:** `index.html:1383–1765` (vibe format detection, normalization, node graph construction)

**What it owns:**
- `WELCOME_MAP` — hardcoded first-run experience map
- `isVibePayload()` — format detection
- `normalizeVibePayload()` — multi-envelope normalization
- `buildVibeNodes()` — recursive vibe branch → flat nodes array
- `importVibeMindmap()` — full import pipeline (normalize → build → layout → render → fit)
- `importAnyPayload()` — unified entry point for file drag-drop and file picker
- `importJsonFile()` — File API reader

**Stability:** Medium. Format detection is intentionally permissive. Extension points exist for new agent output formats.

**Key behavior:** `buildVibeNodes()` alternates left/right side assignment for root-level branches and inherits side for deeper levels. `importVibeMindmap()` always resets undo history — imported maps start with a clean slate.

---

## Zone 4: Rendering Engine

**Files/Lines:** `index.html:2177–2484` (node DOM render, SVG link render, viewport transform, link draft preview)

**What it owns:**
- `syncLinksLayerSize()` — sets the 12 000×12 000 SVG coordinate space
- `measureNode()` / `nodeBox()` / `centerOf()` — DOM dimension reading with fallbacks
- `connectorPathFromPoints()` — 5-style path generator
- `connectorPathAnchored()` — resolves node anchors before calling path generator
- `appendLinkPath()` — creates hit-target + visible path SVG element pair
- `applyCanvasTransform()` — writes CSS transform to canvas div
- `render()` — full DOM rebuild: clears nodes, recreates all `.node` divs, calls `renderLinks()`
- `renderLinks()` — rebuilds SVG link layer
- `observeNodeSizes()` — ResizeObserver wiring for reactive link reflow
- `redrawLinksSoon()` — 3× rAF chain for post-layout link correction

**Stability:** Medium. The full-redraw approach is correct and well-tested but may require optimization (targeted updates) if node counts grow beyond ~200.

**Key performance note:** Three `requestAnimationFrame` passes after each `render()` call are a correctness requirement, not a bug. Removing them causes connector offset errors on first render of new nodes.

---

## Zone 5: Interaction & Editing

**Files/Lines:** `index.html:2485–2900` (selection, editing, node creation, drag, connect, collapse, keyboard)

**What it owns:**
- `markSelected()` / `selectNode()` / `selectLink()` / `selectExtraLink()`
- `beginEdit()` / `finishEdit()` / `placeCaretEnd()` / `placeCaretAtPoint()` / `insertCharInEdit()`
- `editableKeydown()` — editor keyboard handler
- `portClick()` / `armConnector()` / `tryCompleteLink()` / `cancelLinkDraft()` / `connectNodes()`
- `nodePointerDown()` — unified pointer handler for select, drag, and link initiation
- `canvasPointerDown()` — canvas pan handler
- `toggleNodeCollapse()` — collapse/expand with descendant badge
- `addChild()` / `addSibling()` / `addRoot()` / `deleteSelected()`
- `handleKeydown()` — global keyboard shortcut dispatcher

**Stability:** High. Interaction patterns are stable and cover desktop + mobile paths.

**Key complexity:** The drag pipeline distinguishes between: (a) node drag with subtree move, (b) drag-to-reparent onto another node, and (c) canvas pan. The 4px threshold and `justDragged` flag prevent spurious click-after-drag events.

---

## Zone 6: Layout Engine

**Files/Lines:** `index.html:2720–~3100` (layout algorithms, node size estimation, subtree metrics)

**What it owns:**
- `subtreeMetrics(rootId)` — compute leaf count and tree height
- `estimateNodeHeight()` / `estimateNodeWidth()` — character-count-based size estimation
- `nodeLayoutHeight()` / `nodeLayoutRect()` — measured or estimated node dimensions
- `runLayout(rootId?)` — dispatcher to active layout algorithm
- `layoutPacked()` / `layoutFlow()` / `layoutPortrait()` / `layoutLandscape()` / `layoutRadial()` — five algorithm implementations
- Gap constants: `PACKED_X_GAP`, `PACKED_BRANCH_GAP`

**Stability:** Medium. Layout algorithms are correct and produce good results; the gap constants were tuned empirically and may need adjustment for edge cases (very deep trees, very long node text).

**Key constraint:** Layout operates on `state.nodes[]` in place, writing `x` and `y`. It does not affect `parent`, `side`, `order`, or any other properties.

---

## Zone 7: Export & Menus

**Files/Lines:** `index.html:~3100–4082` (export functions, menu wiring, mobile menu, event initialization)

**What it owns:**
- `exportJson()` / `exportSvg()` / `exportPng()` / `printMap()`
- `downloadBlob(blob, filename)` — universal download helper
- `slugify(name)` — filename sanitization
- `fitViewToMap()` / `screenToWorld()` / `worldToScreen()` — viewport math
- `css(varName)` — computed CSS custom property reader (used for SVG gradient colors)
- All `addEventListener` calls wiring buttons, menus, drag-drop, file picker, keyboard
- Mobile menu setup: backdrop toggle, side panel open/close, mobile bar mirroring
- Help modal open/close
- `updateViewMenuRadios()` — updates `aria-checked` on View menu radio items
- `init()` / app startup sequence

**Stability:** High for export; Medium for menu wiring (brittle if DOM structure changes).

**Key pattern:** Desktop menu buttons with `data-mirrors="buttonId"` automatically delegate to their desktop counterparts via a single event listener loop — avoiding duplicated handler logic.

---

## Zone Heat Map

| Zone | Lines (approx) | Complexity | Change Frequency |
|---|---|---|---|
| State & History | ~670 | Low | Rare |
| Persistence & Session | ~540 | Medium | Rare |
| Vibe Import | ~380 | Medium | Occasional (new formats) |
| Rendering Engine | ~310 | High | Occasional |
| Interaction & Editing | ~600 | High | Occasional |
| Layout Engine | ~380 | Medium-High | Occasional (tuning) |
| Export & Menus | ~1000 | Low-Medium | Frequent (new features) |

---

## Key Takeaways

- The Rendering Engine and Interaction & Editing zones carry the highest complexity and deserve the most care during modification
- The Vibe Import zone is the natural extension point for new AI agent format support
- The Layout Engine zone is the right place to add new arrangement algorithms
- Export & Menus is the lowest-risk zone for adding new features — it touches existing functionality minimally
- All zones share the global `state` object, which means changes to the state schema affect all zones

## Cross-References

- [01b-technical-specification.md](01b-technical-specification.md) — Precise function signatures and data contracts
- [05-extensibility.md](05-extensibility.md) — Per-zone extension guidance
- [08-technical-readiness.md](08-technical-readiness.md) — Zone-level maturity assessment
