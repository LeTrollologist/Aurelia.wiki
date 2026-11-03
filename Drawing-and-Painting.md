# Drawing and Painting

*The tools of the atelier.*

Aurelia is a raster illustration workspace. Its toolset ranges from direct pixel placement to simulated pigment behaviour and shape-based operations.

## Core tools

| Tool | Shortcut | Purpose |
|:--|:--:|:--|
| Brush | `B` | Freehand painting with brush dynamics |
| Pencil | `P` | Direct, crisp mark-making |
| Eraser | `E` | Remove or reduce painted content |
| Gradient | `G` | Linear and radial colour transitions |
| Eyedropper | `I` or `Alt` + click | Sample a colour |
| Move Layer | `V` | Move the active layer |
| Magic Wand | `W` | Fuzzy colour selection |

## Brush family

The available toolset includes:

- **Brush:** general-purpose freehand painting.
- **Watercolor:** wet-edge and falloff simulation.
- **Chalk:** grain dispersion.
- **Spray:** stochastic particle scatter.
- **Smudge:** directional velocity-based colour smear.
- **Pencil:** crisp mark-making.
- **Eraser:** soft, hard 1-bit, and colour-target modes.

Dual-colour vector shapes and reference-layer flood fill are also part of the toolset.

## Stroke quality

Aurelia's stroke engine uses subpixel antialiasing and Catmull-Rom spline tangent curvature. Global stroke stabilization is available through S-level settings, from S-0 through S-7 Lazy Rope.

Use lower stabilization for responsive, immediate marks. Increase it when smoother curves matter more than direct cursor tracking.

## Stylus input

On Windows, pen input is sampled through `WM_POINTER` and `GetPointerPenInfo`.

- Pressure can drive brush size.
- Tilt-aware stroke width is implemented in the current codebase.
- Mouse input remains available and is not replaced by the stylus path.

Actual behaviour depends on the pen hardware and Windows pointer data it supplies.

## Colour mixing

The floating mixing scratchpad opens with `F4`. It provides an off-canvas place to scribble, smudge pigments, and sample colours without modifying the main document or undo history.

## Gradients and fills

Linear and radial gradients are available. Reference-layer flood fill allows filling based on a reference layer rather than requiring the active paint layer to contain the boundary.

## Tips

- Separate linework and colour onto different layers.
- Use a selection before applying broad edits.
- Save a project before committing a complex transform.
- Use the horizontal viewport flip (`H`) to review composition without altering pixel data.

See [Layers and Compositing](Layers-and-Compositing), [Selections](Selections), and [Keyboard Shortcuts](Keyboard-Shortcuts).
