# Selections

Aurelia includes several ways to isolate parts of a canvas.

## Selection tools

| Tool | Shortcut |
|---|---:|
| Magic Wand / fuzzy selection | `W` |
| Marquee selection | `M` |
| Lasso selection | `L` |
| Selection Brush | `Q` |
| Selection Eraser | `Shift+Q` |

The Selection Brush paints directly into an 8-bit alpha selection mask. Its overlay is displayed as a live ruby quick mask.

## Selection commands

- Select all: `Ctrl+A`
- Deselect: `Ctrl+D` or `Esc`
- Fill active selection: `Shift+F5` or `Alt+Backspace`
- Invert colors: `Ctrl+I`

Aurelia also supports selection intersection and selecting from a layer's alpha.

## Selection behavior

Selections constrain applicable painting and editing operations. The exact set of operations affected depends on the active tool or command.

## Planned work

The roadmap lists selection combine modes (Replace, Union, Subtract, Intersect) for new selections as planned. Do not confuse that planned selection-creation workflow with the already-shipped ability to intersect a selection with layer alpha.
