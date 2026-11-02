# Workspace Overview

Aurelia combines a central drawing viewport with docked studio controls.

## Canvas viewport

The viewport is the main interaction surface for drawing, brushing, erasing, selections, transforms, and visual guides. It supports:

- Zoom with the mouse wheel.
- Pan with Space + drag or middle-mouse drag.
- Fit to screen with `Ctrl+0`.
- Actual size with `Ctrl+1`.
- Horizontal view flip with `H`.
- Optional grid and rulers.
- Perspective and symmetry guides.

The horizontal flip changes the view only. It does not modify the document's pixel data.

## Docks and panels

The application includes docks for tools, layers, palettes, perspective controls, references, and the mixing scratchpad. `F4` opens the mixing scratchpad; `F5` opens the perspective studio dock.

The reference viewer can be detached or used as an on-canvas tracing reference. It supports zoom and pan, plus Dark, Pure-White Lightbox, and Checkerboard backlight modes.

## Zen / Full Canvas mode

Press `Tab` to hide the docks and toolbars for a less obstructed canvas view. Floating restore controls remain available.

## Themes

Aurelia v2.0.0 includes Dawn, Dusk, and Ember themes. Theme preference is persisted locally.

## DPI scaling

The Windows host uses Per-Monitor V2 DPI awareness. The UI is designed to remain crisp at common Windows display scaling levels rather than relying on a stretched bitmap.
