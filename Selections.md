# Selections and Masks

*Isolate an area without losing control of the whole image.*

Selections define where an operation is allowed to affect the canvas. Masks preserve that boundary as editable document data.

## Selection tools

| Tool | Shortcut | Description |
|:--|:--:|:--|
| Marquee | `M` | Rectangular selection |
| Lasso | `L` | Freeform selection |
| Magic Wand | `W` | Fuzzy selection based on sampled colour |
| Selection Brush | `Q` | Paint selection coverage |
| Selection Eraser | `Shift+Q` | Erase selection coverage |

## Selection operations

Aurelia's selection system includes operations such as selecting all, deselecting, inverting, and intersecting with layer alpha.

| Action | Shortcut |
|:--|:--|
| Select all | `Ctrl+A` |
| Deselect | `Ctrl+D` or `Esc` |
| Intersect with layer alpha | Select menu |

## Selection brush

The selection brush paints directly into an 8-bit alpha mask. Brush dynamics and hardness falloff control the selection edge. A ruby quick-mask overlay provides visual feedback.

## Layer raster masks

A selection can be turned into a per-layer raster mask. The mask can be enabled, inverted, or removed. It modifies compositing alpha without deleting the original pixel data.

This is useful when you want to:

- Restrict paint to a shape.
- Preserve a selection for later revisions.
- Hide part of a layer without erasing it.
- Refine a cutout while keeping the source artwork intact.

## Selection versus mask

A selection is an active editing boundary. A layer mask is document state attached to a layer. Use a selection for a temporary operation; use a mask when the boundary should remain editable.

## Related pages

- [Layers and Compositing](Layers-and-Compositing)
- [Drawing and Painting](Drawing-and-Painting)
- [Keyboard Shortcuts](Keyboard-Shortcuts)
