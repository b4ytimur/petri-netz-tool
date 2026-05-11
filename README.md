# Petri-Netz Tool

A single-file, browser-based editor and simulator for **elementary Petri nets**, with reachability-graph generation, analysis, and multi-format export.

Open [`petri-netz-tool.html`](petri-netz-tool.html) in any modern browser — no install, no build, no server, no npm. Auto-saves to `localStorage`.

## Features

### Editor
- Inline-SVG editor with **drag-to-connect** for arcs (or click source → target)
- **Double-click** any node to rename inline
- Configurable **ID prefix** per kind (e.g. switch places from `p1, p2…` to `s1, s2…`)
- New IDs fill the **lowest available number** (deleting `p3` from `{p1,p2,p3,p4}` makes the next `p3` again)
- Auto-layout via [dagre](https://github.com/dagrejs/dagre)
- **Undo/redo** (`⌘Z` / `Ctrl+Z`, `⌘⇧Z` / `Ctrl+Y`)
- Pan (shift-drag / right-drag), wheel zoom, fit (`F`), reset view (`0`)

### Simulation
- Strict **elementary semantics**: transition is enabled iff all input places hold a token AND all output places are empty
- Enabled transitions glow green with a `▶` glyph and a `1`–`9` keyboard hint
- Click a transition or press its number to fire; `Z` steps back, `R` resets
- Self-loop detection (such transitions can never fire in elementary semantics — flagged at edit time)
- Step-back history per simulation run

### Reachability graph
- BFS from the initial marking, capped at 10 000 states
- **Top-down**, **left-right**, or **force-directed** layout (dagre handles cycles and crossings)
- **Deadlock detection** (color + `⊘` glyph for color-blind safety)
- **1-safe / boundedness** verification
- **Reachability search**: pick a target marking, get the shortest firing sequence
- Click any marking in the graph to jump the simulation there

### Exports
| Format | What you get |
|---|---|
| **JSON** | Net + reachability graph + stats, fully round-trippable via Import |
| **Graphviz DOT** | `dot -Tpng file.dot -o rg.png` |
| **TikZ** | Drop-in `\begin{tikzpicture}…\end{tikzpicture}` block; needs `\usepackage{tikz}` + `\usetikzlibrary{arrows.meta, positioning}` |
| **PNG** | Rendered reachability graph from the on-screen canvas |
| **SVG** | Self-contained vector SVG using dagre's routed edge geometry |

## Keyboard shortcuts

Press `?` inside the tool for the full table. Highlights:

| key | action |
|---|---|
| `S` `P` `T` `A` `M` `D` | Select / Place / Transition / Arc / Token / Delete tools |
| `Space` | Toggle Edit ⇄ Simulate |
| `1`–`9` | Fire the *n*<sup>th</sup> enabled transition (Simulate) |
| `Z` / `R` | Step back / reset (Simulate) |
| `G` | Compute reachability graph |
| `F` / `0` | Fit / reset view |
| `⌘Z` `Ctrl+Z` | Undo |
| `⌘⇧Z` `Ctrl+Y` | Redo |
| `?` | Open shortcuts dialog |
| double-click | Rename node inline |
| shift-drag / right-drag | Pan canvas |

## Data model

```
Net {
  places:      [{ id, name, x, y }]
  transitions: [{ id, label, x, y }]
  arcs:        [{ id, from, to }]   // direction implied by node kinds
  initial:     Set<placeId>
}
```

Markings are exported as **tuples of place names** (e.g. `(ready, busy)`), with a parallel bit-vector form for hashing.

## Tech

- Plain HTML + inline CSS + inline JS (no framework, no build step)
- [`vis-network`](https://visjs.github.io/vis-network/) for the reachability-graph canvas (UNPKG CDN)
- [`dagre`](https://github.com/dagrejs/dagre) for hierarchical layout (UNPKG CDN)
- All state persists to `localStorage`

## Background

Built as a study/working tool for an elementary Petri-net course. The "elementary" qualifier means 1-safe (each place holds at most one token) and unit arc weights — the standard textbook variant used for teaching basic concurrency and the reachability problem.

## License

[MIT](LICENSE)
