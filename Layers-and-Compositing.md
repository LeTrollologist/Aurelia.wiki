# Layers and Compositing

Aurelia uses a layered raster document model.

## Layer organization

The layer system supports:

- Nested layer groups.
- Collapsible group trees.
- Visibility and opacity inheritance from parent groups.
- Group duplication and ungrouping.
- Layer alpha lock.
- Clipping masks.
- Non-destructive adjustment layers.

## Alpha lock

Alpha Lock protects the existing transparency of a layer. Painting is constrained by the layer's current alpha coverage.

## Clipping masks

A clipping mask constrains a layer to the visible bounds of the underlying artwork. This is useful for adding shading, color, or texture without painting outside the base shape.

## Adjustment layers

Adjustment layers affect layers beneath them during compositing without rewriting the underlying pixel data. Documented adjustments include:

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
- Blur, sharpen, grain, vignette, and lens effects

Some filters provide live previews and selection awareness.

## Current limitations

The current raster representation is 8-bit sRGB. Per-layer raster masks and ICC / 16-bit color pipelines are not part of the shipped v2.0.0 feature set; consult the [Roadmap](Roadmap) for status.
