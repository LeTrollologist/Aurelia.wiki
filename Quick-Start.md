# Quick Start

This page walks through a basic illustration session. Menu names and shortcuts below follow the v2.0.0 README.

## 1. Launch Aurelia

Run `aurelia.exe`. To open an existing image or `.aur` project immediately, pass its path to the executable:

```powershell
.\aurelia.exe "C:\Artwork\study.aur"
```

## 2. Create a canvas

Choose **File → New** or press `Ctrl+N`. The New Canvas Studio includes presets for common square, display, print, social-media, and pixel-art dimensions. You can also enter custom dimensions and lock the aspect ratio.

## 3. Choose a tool

Common tools include:

| Tool | Shortcut |
|---|---|
| Brush | `B` |
| Pencil | `P` |
| Eraser | `E` |
| Gradient | `G` |
| Magic Wand | `W` |
| Marquee Select | `M` |
| Lasso Select | `L` |
| Eyedropper | `I` or `Alt` + click |

Draw directly in the canvas viewport. Pen pressure is sampled through the Windows pointer input path when supported hardware is used.

## 4. Work with layers

Use the layer panel to organize artwork. Aurelia supports nested layer groups, visibility and opacity inheritance, group duplication and ungrouping, alpha lock, clipping masks, and non-destructive adjustment layers.

## 5. Save your project

- `Ctrl+S`: save to the current project path.
- `Ctrl+Shift+S`: save as a new project.

Aurelia uses the `.aur` project format. Unsaved changes are tracked, writes use a temporary file followed by a rename, and autosave recovery snapshots are offered after a subsequent launch when available.

## 6. Export an image

Press `Ctrl+E` to open image export. PNG, JPEG, and WebP are supported. JPEG export flattens transparency against white.

## 7. Try animation

Use the frame timeline to add, duplicate, delete, and reorder frames. Playback, FPS adjustment, looping, and onion skinning are available. Use `[` and `]` to step between frames.

For the full key map, see [Keyboard Shortcuts](Keyboard-Shortcuts).
