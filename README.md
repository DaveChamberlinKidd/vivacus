# Abacus

A browser-based abacus built with HTML, CSS, and minimal JavaScript. No build step or dependencies required — just open `index.html` in any modern browser.

## Features

- Touch and mouse controlled
- Beads start at the top and slide down when counted
- Click a bead to move it and all beads below/above as a group
- Smooth FLIP animation on bead movement
- Reset button appears when all beads on a rod are counted
- Split layout with main and memory sections
- Column labels showing place values (1s, 10s, 100s, etc.)
- Two colour modes: Primary (bold green/blue/red) and Calm (muted teal/red/amber)
- Optional colour bands (3 shades per rod)
- Configurable bead dimensions with proportional rod height
- Responsive scaling to fit any viewport
- Squash beads option for a flatter look with more gap between groups
- Live digit display showing counted values per rod
- Number annotation: type digits aligned to columns, drag to reposition
- Full keyboard accessibility with roving tabindex navigation
- ARIA labels on beads, rods, and sections for screen reader support

## Settings

Interactive controls below the abacus to customise without editing code:

| Setting | Options |
|---------|---------|
| Colour bands | On / Off |
| Split | On / Off (shows/hides memory section) |
| Main columns | 2-10 |
| Memory columns | 2-10 (visible when split is on) |
| Units | Top / Bottom |
| Beads per rod | 9 / 10 |
| Show digits | On / Off |
| Digits | Top / Bottom |
| Squash beads | On / Off |
| Colour mode | Primary / Calm |

## Keyboard Navigation

| Key | Context | Action |
|-----|---------|--------|
| Tab / Shift+Tab | Anywhere | Move between main section, memory section, annotation, and settings |
| Arrow Up/Down | Abacus | Move between beads on the current rod |
| Arrow Left/Right | Abacus | Move between rods |
| Arrow Left/Right | Annotation | Reposition annotation to higher/lower column |
| Home/End | Abacus | Jump to first/last bead on the current rod |
| Enter/Space | Abacus | Activate the focused bead |
| 0-9 | Annotation | Type a digit |
| Backspace | Annotation | Remove last digit |
| Delete | Annotation | Clear all digits |

Tab order starts at the bottom bead of the 1s column — the most natural starting point for counting.
