# Workspace Overview

*Know the room before you begin.*

Aurelia's interface is organized around a central drawing viewport and supporting docks. The UI is built with `egui`, hosted by a native Windows application layer.

## Central viewport

The viewport is where drawing, brushing, erasing, selection work, and visual review happen. Navigation and overlays are designed to keep the artwork visible while providing precision controls.

Useful viewport controls:

| Action | Shortcut |
|:--|:--|
| Pan | `Space` + drag or middle-mouse drag |
| Zoom | Mouse wheel |
| Fit to screen | `Ctrl+0` |
| Actual size | `Ctrl+1` |
| Flip view horizontally | `H` |
| Toggle Zen mode | `Tab` |
| Toggle grid | `Ctrl+'` |
| Toggle rulers | `Ctrl+R` |
| Toggle tracing paper | `T` |

## Tool shelf

The tool shelf exposes painting, erasing, selection, gradient, and movement tools. Many tools also have keyboard shortcuts. See [Keyboard Shortcuts](Keyboard-Shortcuts).

## Layer dock

The layer dock manages the document's layer stack, visibility, opacity, groups, and layer-specific operations. Nested groups allow complex artwork to remain organized.

## Timeline

The animation timeline manages frames and playback. It supports adding, duplicating, deleting, and reordering frames, adjustable playback FPS, loop playback, and onion skinning.

See [Animation Timeline](Animation-Timeline).

## Reference viewer

The reference viewer can be detached or used as an on-canvas tracing reference. It supports zoom, pan, tracing-paper mode, and Dark, Pure White Lightbox, and Checkerboard backlights.

## Perspective studio

Perspective guides support one-, two-, and three-point vanishing point rays. `Ctrl+Shift+P` toggles perspective snapping; `F5` opens the perspective studio dock.

## Mixing scratchpad

Press `F4` to open the floating mixing scratchpad. It is intended for colour experiments and sampling without changing the main document or its history.

## Zen mode

Press `Tab` to hide docks and toolbars for a full-canvas view. Floating controls allow the interface to be restored.

## Themes

Aurelia includes Dawn, Dusk, and Ember themes. Theme preference is persisted locally.
