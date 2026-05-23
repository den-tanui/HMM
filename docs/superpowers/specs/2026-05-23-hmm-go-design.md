# HMM-go Design Spec
**Date:** 2026-05-23  
**Status:** Approved

---

## Overview

HMM-go is a terminal-based, keyboard-driven mind map editor written in Go. It is a full rewrite of the original [h-m-m](https://github.com/nadrad/h-m-m) (written in PHP), with full feature parity plus a set of enhancements:

- Keybinding footer
- Colored lines (depth-based)
- Nerd Font icons per node
- Active node shown in footer
- Templates (built-in + user-defined)
- Mouse support (click, double-click, scroll, drag-to-reparent)
- Sidebar with quick settings (auto-width)
- Per-project config (`.hmmrc`) + global config (`~/.config/hmm/config.toml`)
- Dynamic autosave with crash recovery
- Visual relationship arrows (tree + overlay, labeled)
- Direction arrows with `Alt+Click` or explicit `ArrowDraw` mode
- Undo/Redo (snapshot stack, 50 deep)

---

## Technology Choices

| Concern | Choice |
|---|---|
| Language | Go |
| TUI framework | [Bubble Tea](https://github.com/charmbracelet/bubbletea) |
| Styling | [Lip Gloss](https://github.com/charmbracelet/lipgloss) |
| Unicode width | `go-runewidth` |
| Config format | TOML |
| Icons | Nerd Fonts (Unicode Private Use Area glyphs) |

---

## Data Model

### Node

```go
type Node struct {
    ID        int
    Title     string  // may include inline markers: "✓ ", "★★☆", "1. ", "[HIDDEN] "
    Parent    int
    Children  []int
    Collapsed bool
    // Computed each layout pass — not persisted:
    X, Y, W, H, LH int
}
```

- Node 0 is a hidden virtual root (parent = -1). The user-visible root is node 1.
- The flat `map[int]*Node` is keyed by integer ID.
- `is_leaf` is derived (`len(Children) == 0`), not stored.

### Relationship Arrow

```go
type Arrow struct {
    ID    int
    From  int    // source node ID
    To    int    // target node ID
    Label string // optional display label
    Color string // optional hex color; defaults to theme accent
}
```

Arrows are a separate slice alongside the tree — they do **not** alter the tree structure. They are rendered as a visual overlay after the tree is drawn.

### TreeState

```go
type TreeState struct {
    Nodes    map[int]*Node
    NextID   int
    RootID   int
    Arrows   []Arrow
    NextArrowID int
    ActiveID int
}
```

### UndoStack

```go
type Snapshot struct {
    Nodes    map[int]*Node
    Arrows   []Arrow
    ActiveID int
}

type UndoStack struct {
    History []Snapshot
    Index   int      // current position; new actions truncate forward history
    MaxSize int      // default 50
}
```

Every mutating operation pushes a snapshot before applying. Redo is supported by moving `Index` forward.

---

## File Format

Files use the `.hmm` extension. Format is backward-compatible with the original h-m-m.

### Part 1 — Tab-indented tree (unchanged from original)

```
Root
	Child A
	Child B
		Grandchild
	Child C
```

- One line per node. Indentation level = depth (one tab per level).
- Inline markers stored in title text:
  - Check/cross: `✓ title` / `✗ title`
  - Hidden: `[HIDDEN] title`
  - Stars: `★★☆☆☆ title`
  - Rank: `(2+,1-) title`
  - Number: `1. title`
  - Nerd Font icon: stored as a Unicode glyph prefix, e.g., ` title`

### Part 2 — Arrows section (optional, ignored by original h-m-m)

```
---arrows---
2:3:relates to:#7aa2f7
4:1:depends on:
```

Format per line: `fromID:toID:label:color` — label and color may be empty.

### Swap file

During a session, autosave writes to `<filename>.hmm~`. On clean exit the swap is deleted. On next open, if a swap file is newer than the main file, a recovery prompt is shown in the footer.

---

## Configuration

### Loading order (later overrides earlier)

1. Built-in defaults (hardcoded in binary)
2. `~/.config/hmm/config.toml` — global user config
3. `.hmmrc` in the directory of the opened `.hmm` file — project config

Both files use TOML with the same schema.

### Example config

```toml
[display]
colored_lines = true
icon_style = "nerdfonts"   # "nerdfonts" | "emoji" | "ascii"
autosave_interval = 30     # seconds; 0 = disabled

[theme]
active = "tokyonight"      # built-in: "tokyonight" | "gruvbox" | "catppuccin" | "nord"

[icons]
# User-added glyphs appended to the built-in palette (~60 icons)
custom = []
```

### `.hmmrc` (project-level)

Same schema. Stores: last opened file path (for resume), and any display overrides for that project.

---

## Package Layout

```
hmm/
├── main.go
├── go.mod
├── internal/
│   ├── model/
│   │   ├── model.go       # Model struct, Init, Update, View
│   │   ├── tree.go        # Node ops: add, delete, move, reparent, edit
│   │   ├── arrows.go      # Arrow ops: add, delete, edit label
│   │   └── undo.go        # UndoStack: push, undo, redo
│   ├── layout/
│   │   └── layout.go      # Coordinate calculation (X/Y/W/H) for all nodes
│   ├── render/
│   │   ├── canvas.go      # Tree + arrow overlay → lipgloss string
│   │   ├── sidebar.go     # Sidebar panel (auto-width 18–30 cols)
│   │   └── footer.go      # Footer: active node path + keybinding strip
│   ├── input/
│   │   └── keys.go        # Keybinding map, mode dispatch
│   ├── file/
│   │   ├── parse.go       # Load .hmm: tab-indent parser + arrows section
│   │   └── save.go        # Write .hmm, autosave ticker, swap file
│   ├── config/
│   │   └── config.go      # Load + merge global config and .hmmrc
│   └── templates/
│       ├── templates.go   # List, load, save templates
│       └── builtin/       # Embedded via embed.FS
│           ├── blank.hmm
│           ├── project.hmm
│           ├── meeting.hmm
│           └── research.hmm
```

---

## Application Architecture

### Model struct

```go
type Model struct {
    Tree   TreeState
    View   ViewState   // viewport offset, center-lock, sidebar open/closed
    UI     UIState     // current mode, search query, edit buffer, icon picker state
    Config config.Config
    Dirty  bool        // unsaved changes flag
}
```

### Mode system

| Mode | Trigger | Returns to Normal via |
|---|---|---|
| `Normal` | default | — |
| `Edit` | `e/i/a/E/I/A` | `Esc` or `Enter` |
| `Search` | `/` or `Ctrl+F` | `Esc` |
| `ArrowDraw` | `ra` (toggle) or `Alt` held | `Esc` or `Alt` released before completing |
| `TemplatePicker` | `Ctrl+T` | `Esc` or selection |
| `Help` | `?` | `Esc` or `?` |
| `IconPicker` | `I` | `Esc` or selection |

`Alt` held during mouse events acts as a transient `ArrowDraw` mode: the mode is set to `ArrowDraw` on `Alt+MouseDown` and returns to the previous mode on `Alt` release or `Esc`.

### Update dispatch

`Update(msg)` switches first on current mode, then on message type. Each mode consumes only the keys relevant to it.

---

## Rendering Pipeline

Executed on every Bubble Tea `View()` call:

1. `layout.Compute(tree)` — fills `Node.X/Y/W/H/LH` for all visible nodes
2. Allocate `[][]rune` grid sized to terminal dimensions minus footer and header heights
3. Draw tree connectors (`─ │ ╭ ╰ ╯ ├ ╮`) into the grid
4. Draw relationship arrows as curved overlays; place label at midpoint
5. Write node content: `[icon] [title]` with collapsed marker `[+]` if collapsed
6. Apply Lip Gloss styles: depth-based line colors, active node highlight (green border), dimmed collapsed nodes, search match highlight
7. Apply viewport offset (clip grid to visible terminal area)
8. Assemble final output:
   - `lipgloss.JoinHorizontal(canvas, sidebar)` if sidebar is open
   - `lipgloss.JoinVertical(above, footer)`

### Sidebar

- Toggled with `Tab`
- Auto-width: `max(content width) + 2` padding, clamped to 18–30 columns
- Sections: Active Node info, Display toggles, Layout settings, Template list

### Footer

- Row 1: `Active: [icon] Title  │  Path: Root → Parent → Active  │  Children: N  │  Depth: N`
- Row 2: Contextual keybinding strip — changes based on current mode

---

## Keybindings

All original h-m-m keybindings are preserved. New bindings:

| Key | Action |
|---|---|
| `I` | Open icon picker overlay |
| `Tab` | Toggle sidebar |
| `ra` | Enter ArrowDraw mode (toggle) |
| `rd` | Delete relationship arrow nearest to active node |
| `Alt+Click` node | ArrowDraw: set source (first click) or target (second click) |
| `Alt+Click` arrow label | Edit that arrow's label inline |
| `Ctrl+T` | Open template picker |
| `Ctrl+R` | Redo |
| `Ctrl+S` | Force save |

### In-editor keybindings (Edit mode)

All original h-m-m in-editor bindings preserved (cursor movement, word jump, kill-line, paste, etc.).

---

## Mouse Support

| Interaction | Action |
|---|---|
| Click node | Set as active node |
| Double-click node | Enter Edit mode |
| Click `[+]` | Toggle collapse/expand |
| Scroll wheel | Scroll viewport |
| Click sidebar item | Toggle setting or select template |
| Drag node → node | Reparent: drop onto target = last child of target |
| Drag node → between siblings | Reorder among siblings |
| `Alt+Click` source node | Begin arrow draw (ArrowDraw mode) |
| `Alt+Click` target node | Complete arrow, prompt for label |
| `Alt+Click` arrow label | Edit label inline |

**Drag-to-reparent detail:**
- Mouse-down on node → record `dragNodeID`, enter drag state
- Mouse-move → render ghost (dimmed node following cursor)
- Valid drop target highlighted green; invalid (own descendant) highlighted red
- Mouse-up → apply reparent, push undo snapshot

---

## Templates

Built-in templates (embedded via `embed.FS`):

| Name | Root branches |
|---|---|
| `blank` | Single root node |
| `project` | Goals, Tasks, Resources, Notes |
| `meeting` | Date, Attendees, Agenda, Action Items |
| `research` | Topic, Sources, Key Findings, Questions |

User templates stored in `~/.config/hmm/templates/<name>.hmm`.

Template picker (`Ctrl+T`): lists built-ins first, then user templates. Options: open as new file, or "Save current as template" → prompts for name.

---

## Icon System

- **Style:** Nerd Fonts (Unicode Private Use Area glyphs)
- **Fallbacks:** `icon_style = "emoji"` or `"ascii"` in config
- **Built-in palette:** ~60 icons across categories:
  - Network/Servers: `󰒍 󰒋 󰛳 󰖟 󰈀` (server, network, cloud, globe, ethernet)
  - Dev/Tools: `󰊢 󰡨 󰆍 󰒓 󰈸` (git, docker, terminal, cog, wrench)
  - Files: `󰉋 󰉖 󰈙 󰈮 󰆼` (folder, folder-open, file, file-code, database)
  - Status: `󰄬 󰅙 󰀦 󰋼 󰟸` (check, cross, warning, info, circle)
  - Ideas/Misc: `󰛨 󰂺 󰠫 󰂚 󰈲` (lightbulb, book, bullhorn, bell, flag)
- **User extension:** add glyphs to `[icons] custom = [...]` in config
- **Storage:** icon stored as Unicode glyph prefix in node title (e.g., `󰒍 My Server`) — fully backward-compatible with `.hmm` format
- **Picker UX:** `I` opens overlay; arrow keys navigate palette; `Enter` assigns; `Esc` cancels; picking on a node with an existing icon offers replace or clear

---

## Autosave & Crash Recovery

- `tea.Tick` fires every `autosave_interval` seconds (default 30)
- Writes to `<filename>.hmm~` (swap file)
- On clean exit: swap file is deleted
- On next open: if `<filename>.hmm~` exists and is newer than `<filename>.hmm`, footer shows: `"Unsaved recovery file found. Restore? (y/n)"`

---

## Out of Scope

The following items from NOTES.md are **not** in this spec and will be addressed in future iterations:

- Export to formats other than `.hmm` (HTML export exists in original and will be ported as-is)
- Collaborative/multi-user editing
- Plugin system
