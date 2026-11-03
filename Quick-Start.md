# Quick Start

*From blank canvas to finished export.*

## Create a document

1. Press `Ctrl+N`.
2. Choose a canvas preset or enter custom dimensions.
3. Set the aspect ratio if you want width and height to remain linked.
4. Create the canvas.

## Draw

1. Press `B` to select Brush.
2. Choose a primary colour.
3. Set brush size and hardness.
4. Draw in the central viewport.
5. Press `P` to switch to Pencil or `E` for Eraser.

Stylus pressure is sampled through Windows pointer input. Pressure can drive brush size while mouse input remains supported. Tilt-aware stroke width is also implemented in the current codebase.

## Add structure

Open the layer dock and add a layer for a new visual element. Use separate layers for linework, colour, highlights, and background when that separation helps editing.

## Use a selection

- `M`: marquee selection
- `L`: lasso selection
- `W`: Magic Wand
- `Q`: selection brush
- `Shift+Q`: selection eraser

Selections constrain operations to the selected area. Layer raster masks provide a non-destructive way to preserve a selection as a layer mask.

## Save and export

- `Ctrl+S`: save the current `.aur` project.
- `Ctrl+Shift+S`: save as.
- `Ctrl+E`: export a flattened image.

Keep the `.aur` project as the editable source. Treat exported PNG/JPEG/WebP files as delivery copies.

## Try a transform

Select the artwork or layer and press `Ctrl+T`. Explore affine transforms first, then perspective quad, mesh, or thin-plate-spline modes when the shape calls for them.

## Try animation

Open the timeline, add or duplicate frames, and enable onion skinning with `O`. Use `[` and `]` to step between frames.

## Keep learning

- [Drawing and Painting](Drawing-and-Painting)
- [Selections and Masks](Selections)
- [Transform Studio](Transform-Studio)
- [Animation Timeline](Animation-Timeline)
