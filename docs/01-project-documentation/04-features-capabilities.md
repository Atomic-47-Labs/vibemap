# VibeMap Studio Project Documentation — Report 04: Features & Capabilities

> **Project:** VibeMap Studio | **Generated:** 2026-06-16 | **Version:** 3ca7552

## Executive Summary

VibeMap Studio ships a complete mind-mapping feature set across five capability areas: canvas editing, layout and visualization, persistence and sharing, AI integration, and export. All features are implemented in a single HTML file with no dependencies.

---

## 1. Canvas Editing

### 1.1 Node Creation

| Action | Method |
|---|---|
| Add child node | Select node → press `Tab` (keyboard), or Edit menu → Add Child |
| Add sibling node | Select node → press `Enter` (keyboard), or Edit menu → Add Sibling |
| Add new root | Edit menu → New Root |
| Import from AI | Drag `.vibe.json` onto canvas, or File → Load Vibe / JSON |

New child nodes are assigned a side (left/right) based on the parent's existing child balance. New root nodes spawn at the last pointer world position.

### 1.2 Node Editing

- **Click to edit:** Single click on a node selects it; a second click activates `contenteditable` mode. The caret is placed at the exact click coordinates using `caretPositionFromPoint` / `caretRangeFromPoint`.
- **Live text width:** Node elements auto-size as text is typed (CSS `min-width`/`max-width` on the node div + `white-space: pre-wrap`).
- **Finish editing:** Click elsewhere, press `Escape`, or navigate away. Text is trimmed on commit.
- **Shift+Enter:** Inserts a literal newline within the node text.

### 1.3 Node Deletion

- **Keyboard:** `Backspace` or `Delete` while a node is selected
- **Menu:** Edit → Delete
- **Behavior:** Deletes the node and its entire subtree. The last remaining root node cannot be deleted.

### 1.4 Drag and Reposition

- **Drag a node:** Entire subtree moves with it. Position is written to `node.x, node.y`.
- **Drag on empty canvas:** Pans the viewport.
- **Drop onto another node:** Drag-and-drop reparenting — drop a node onto the left or right half of a target to reparent it as a child on that side. A visual highlight shows the target zone.
- **Threshold:** A drag is distinguished from a click by a 4px movement threshold.

### 1.5 Collapse / Expand

- **Double-click** any node to collapse its entire subtree. A badge appears on the node: `▸N` where N is the number of hidden descendants.
- **Double-click again** to expand.
- **Effect:** Collapsed nodes' children are excluded from `render()` and `renderLinks()`; layout treats the collapsed node as a leaf.

### 1.6 Cross-Links (Extra Links)

- Select a node to reveal port handles (`+`) on both sides.
- Click a port to arm the connector tool; click a port on another node (or click the target node directly) to complete the link.
- An extra link is drawn as a visual connector with independently chosen anchor sides.
- Extra links are stored in `state.extraLinks[]` separately from tree edges.
- Selecting an extra link connector enables Edit → Delete to remove it.

### 1.7 Undo / Redo

- **Depth:** 5 steps in each direction.
- **Mechanism:** `commit()` serializes `{theme, connector, selectedId, nodes[], extraLinks[]}` to a JSON string and pushes to `state.undo[]`. Undo/redo swap between the stacks.
- **Keyboard:** `⌘Z` / `⌘⇧Z` (Mac). `Ctrl+Z` / `Ctrl+Y` (Windows/Linux).

---

## 2. Layout & Visualization

### 2.1 Layout Algorithms (5 modes)

| Mode | Description | Best For |
|---|---|---|
| **Packed** | Hierarchical, depth-aware horizontal spacing with branch gap compression | General mind mapping (default) |
| **Flow** | Left-to-right columns by depth level | Linear reasoning, process flows |
| **Portrait** | Top-down tree | Org charts, hierarchies |
| **Landscape** | Left-to-right tree | Wide hierarchical structures |
| **Radial** | Concentric/spoke layout | Topic exploration, equal-weight ideas |

- Switch via **View menu** (desktop) or the side panel Layout selector (mobile).
- Press **`⌘L`** or Edit → Reflow to re-run the layout algorithm and fit to view.

### 2.2 Themes (4 options)

| Theme | Background | Accent | Use |
|---|---|---|---|
| **Blueprint** | White | Blue `#2563eb` / Sky `#38bdf8` | Default — professional, high-contrast |
| **Midnight** | Dark navy `#07111f` | Blue `#60a5fa` / Cyan `#22d3ee` | Low-light / dark mode |
| **Forest** | Off-white green | Green `#16a34a` / Lime `#84cc16` | Nature, sustainability topics |
| **Sunset** | Warm cream | Orange `#f97316` / Pink `#ec4899` | Creative, energetic sessions |

All themes use CSS Custom Properties (`--bg`, `--panel`, `--text`, `--accent`, `--accent-2`, etc.) with `color-mix()` for intermediate tones.

### 2.3 Connector Styles (5 options)

| Style | Path Type | Character |
|---|---|---|
| **Curved** | Cubic Bézier (horizontal tangents) | Organic, professional |
| **Elbow** | Orthogonal H→V→H | Technical, structured |
| **Straight** | Direct line | Minimal |
| **Dashed** | Direct line with dash array | Weak / tentative relationships |
| **Organic** | Cubic Bézier with sinusoidal wobble | Hand-drawn feel |

### 2.4 Viewport Controls

| Action | Keyboard | Other |
|---|---|---|
| Pan | Drag empty canvas | — |
| Zoom in/out | Scroll wheel | Pinch gesture (mobile) |
| Fit view | `⌘0` | Edit → Fit View |
| Reflow + fit | `⌘L` | Edit → Reflow |

Zoom range: ~0.1×–4×. Pan is unconstrained.

### 2.5 Grid Background

The canvas displays a two-tier grid:
- **Major grid:** 96px spacing with stronger line opacity
- **Minor grid:** 16px spacing with lighter opacity

Grid colors adapt per theme using `--canvas-grid` and `--canvas-grid-strong` custom properties.

---

## 3. Persistence & Sharing

### 3.1 Multi-Canvas Save / Load

- **Save (`⌘S`):** Prompts for a name on first save; subsequent saves are silent.
- **Save As:** Always prompts for a new name; creates a new canvas record.
- **Canvas picker:** `<select>` in the header lists all saved canvases sorted by most-recently-updated.
- **Delete:** File → Delete Saved — removes the active canvas from IndexedDB.
- **Session restore:** On load, the app reopens the last active canvas (including pan/zoom).

### 3.2 URL Sharing

- **Copy share link** (File → Share Link or the Share popover): encodes the full canvas into a base64url URL hash `#mm=…`.
- **Loading:** Any URL with `#mm=…` is decoded and loaded on startup, before IndexedDB session restore.
- **Privacy:** Hash fragments are not included in HTTP requests — Netlify servers never see map content.
- **Size limit:** Warning dialog at >16 KB encoded payload.

### 3.3 Vibe Link

- URL hash `#vibe=…` loads a vibe JSON payload directly, bypassing the canvas payload format.
- Used by the AI skill to auto-open generated maps.

---

## 4. AI Integration (mindmap-vibe Skill)

### 4.1 Skill Distribution

- Bundled as `mindmap-vibe-skill.zip` in the project root, served as a static asset.
- Downloadable via the **↓ Skill** button in the header or the help modal.
- Install command: `unzip mindmap-vibe-skill.zip -d ~/.claude/skills/`

### 4.2 Skill Workflow

1. User types: *"vibe a mind map of our Q3 product roadmap"* in Claude Code or Cursor.
2. Agent generates a `.vibe.json` file using the skill's output schema.
3. Agent opens the file in VibeMap Studio via the `#vibe=…` URL or by writing the file locally.
4. User drag-drops the file onto the canvas (or uses File → Load Vibe / JSON) if not auto-opened.

### 4.3 Vibe Format Compatibility

The importer accepts four envelope shapes to maximize compatibility with agent output variations:

```json
{ "format": "mindmap-vibe", "version": 1, "title": "…", "branches": [ … ] }
{ "vibeMindmap": { "title": "…", "branches": [ … ] } }
{ "root": { "text": "…", "children": [ … ] } }
{ "title": "…", "branches": [ … ] }
```

Each branch / child can include `"side": "left"|"right"` to control placement; if omitted, the importer alternates left/right from the root level and inherits parent side for deeper levels.

### 4.4 Supported Agents

- Claude Code (primary)
- Cursor
- Any agent that supports skill-based file generation

---

## 5. Export

| Format | Access | Behavior |
|---|---|---|
| **Export JSON** | File → Export JSON | Downloads `<slug>-mindmap.json` — full canvas payload v4 |
| **Save JSON Copy** | File → Save JSON Copy | Same as Export JSON but with a different menu label |
| **Export SVG** | File → Export SVG | Serializes the SVG connector layer; nodes as HTML |
| **Export PNG** | File → Export PNG | Rasterizes the canvas at current zoom |
| **Print** | File → Print | Invokes `window.print()`; header and status bar hidden |

---

## 6. Mobile Support

### 6.1 Responsive Breakpoint

Below **860px viewport width**, the interface switches to a mobile layout:
- Desktop menubar hidden
- Mobile header: canvas picker + Share button + ☰ menu button
- **Bottom action bar:** 5 buttons — `+ Child`, `↵ Sibling`, `↶ Undo`, `⊙ Fit`, `✕ Delete`
- **Side drawer:** Slides in from the right on ☰ tap — contains all menus (File, Edit, View, Export) as flat button lists with dropdown-equivalent selectors

### 6.2 Touch Gestures

| Gesture | Action |
|---|---|
| One-finger drag on empty canvas | Pan |
| Two-finger pinch | Zoom |
| Two-finger drag | Pan (alternate) |
| Tap node | Select |
| Tap again | Begin edit |
| Double-tap node | Collapse / expand |

Node port handles are enlarged to 22px on mobile (vs 14px desktop) for tap targets.

---

## Key Takeaways

- All five layout algorithms, four themes, and five connector styles are fully orthogonal — any combination works
- The multi-canvas persistence with session restore means the app behaves like a native app despite being a static web page
- The AI skill integration is a full round-trip: prompt → `.vibe.json` → URL or drag-drop → rendered canvas
- Mobile support is a first-class concern, not an afterthought — the bottom action bar maps all critical operations to touch targets

## Cross-References

- [01b-technical-specification.md](01b-technical-specification.md) — Technical implementation of each feature
- [05-extensibility.md](05-extensibility.md) — Adding new themes, layouts, and connector styles
- [08-technical-readiness.md](08-technical-readiness.md) — Feature completeness assessment
