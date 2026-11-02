# Drawing and Painting

Aurelia provides a raster painting toolset with pressure-aware input and stroke stabilization.

## Core tools

| Tool | Shortcut | Purpose |
|---|---:|---|
| Brush | `B` | General painting |
| Pencil | `P` | Hard-edged drawing |
| Eraser | `E` | Remove pixels |
| Watercolor | — | Wet-edge and falloff simulation |
| Chalk | — | Grain dispersion |
| Spray | — | Stochastic scatter |
| Smudge | — | Directional velocity smear |
| Linear Gradient | `G` | Linear color transition |
| Radial Gradient | `G` | Radial color transition |
| Dual-Color Vector Shapes | — | Shape drawing with primary and secondary colors |
| Reference-layer Flood Fill | — | Fill using a reference layer |
| Soft / Hard / Color-Target Eraser | — | Different erasing behaviors |

Tool-specific controls may vary by selected tool. This page intentionally avoids inventing parameter names that are not specified in the public reference.

## Stylus input

Aurelia samples pen input through Windows `WM_POINTER` and `GetPointerPenInfo`. Pressure affects brush size. Mouse drawing and velocity dynamics continue to work independently.

Pen tilt is sampled, but tilt-aware brush dynamics are listed as planned work in the current roadmap. Do not assume tilt currently changes brush behavior.

## Stroke stabilization

The engine includes global stroke stabilization levels S-0 through S-7, described as Lazy Rope stabilization. The README also documents velocity dynamics and subpixel antialiasing.

## Color picking

Press `I`, or hold `Alt` and click, to pick a color. Press `X` to swap primary and secondary colors.

## Mixing scratchpad

Press `F4` to open the floating mixing scratchpad. It is intended for off-canvas color mixing, smudging, and eyedropper sampling without changing the main document or its history.
