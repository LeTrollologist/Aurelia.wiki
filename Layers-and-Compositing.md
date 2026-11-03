# Layers and Compositing

*Build an image in deliberate passes.*

Layers separate the parts of an image so they can be edited, reordered, hidden, or adjusted independently.

## Layer fundamentals

A layer contributes to the final composite according to its visibility, opacity, blend/composite behaviour, and position in the stack.

Useful habits:

- Give layers descriptive names.
- Keep linework, base colour, shadows, and highlights separate when useful.
- Group related layers once the stack becomes difficult to scan.
- Save before destructive or complex edits.

## Nested groups

Aurelia supports hierarchical layer groups with collapsible trees. Group visibility and opacity inherit through ancestors. Groups can be duplicated or ungrouped.

## Alpha lock

Alpha Lock protects the existing transparency of a layer. Painting changes the content of existing pixels without expanding the layer's opaque footprint.

## Clipping masks

A clipping mask constrains a layer to the visible bounds of the underlying art. It is useful for shading or texture that should remain within a base shape.

## Adjustment layers

Adjustment layers apply non-destructive changes during compositing. The current toolset includes:

- Brightness / Contrast
- HSL
- Color Balance
- Invert
- Posterize
- Threshold
- Sepia
- Levels
- Colorize
- Pixelate
- Motion Blur
- Additional blur, sharpen, grain, vignette, and lens effects

Adjustments affect the composite without rewriting the underlying base pixel data.

## Layer raster masks

Aurelia supports per-layer 8-bit raster masks. Masks can be created from a selection and then enabled, inverted, or removed. During compositing, the mask scales layer alpha rather than erasing the underlying pixels.

The current project README identifies AUR v2 persistence for raster masks. This is a non-destructive workflow: changing or removing the mask does not require reconstructing erased pixels.

## Compositing performance

The renderer reuses composite buffers and applies effects during the composite process. The repository README reports measured throughput using the renderer benchmark; actual results depend on canvas dimensions, layer count, effects, and hardware.

See [Performance](Performance) and [Project File Format](Project-File-Format).
