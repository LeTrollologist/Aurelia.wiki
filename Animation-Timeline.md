# Animation Timeline

Aurelia includes a frame-based animation timeline for creating and previewing short raster animations.

## Timeline operations

The timeline supports:

- Add frames.
- Duplicate frames.
- Delete frames.
- Reorder frames.
- Play and pause preview.
- Adjust playback FPS.
- Loop playback.
- Onion skinning with configurable previous/next frame counts and opacity.

## Frame navigation

| Action | Shortcut |
|---|---|
| Previous frame | `[` |
| Next frame | `]` |
| Toggle onion skinning | `O` |

## Onion skinning

Onion skinning displays neighboring frames as translucent references while editing the current frame. It helps maintain continuity between poses and drawings.

## Export

The repository documents animated GIF and PNG-sequence workflows, as well as configurable-grid sprite-sheet export. The standard image export path also supports PNG, JPEG, and WebP.

MP4, APNG, and animated WebP export are listed as deferred work in the current roadmap, not as shipped export formats.
