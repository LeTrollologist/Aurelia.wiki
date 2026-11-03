# Animation Timeline

*Give still artwork a sense of time.*

Aurelia includes a multi-frame timeline for frame-based animation and sprite workflows.

## Timeline capabilities

The timeline supports:

- Play and pause preview.
- Adjustable playback FPS.
- Loop playback.
- Add frames.
- Duplicate frames.
- Delete frames.
- Reorder frames.
- Onion skinning.
- Configurable previous/next ghost-frame counts and opacity.

## Frame navigation

| Action | Shortcut |
|:--|:--|
| Toggle onion skinning | `O` |
| Previous frame | `[` |
| Next frame | `]` |

## Onion skinning

Onion skinning displays neighbouring frames as translucent references. It helps maintain continuity in position, shape, and timing.

Adjust the number of previous and next frames and their opacity to avoid visual clutter.

## A simple animation pass

1. Create the first frame.
2. Establish the key pose.
3. Add or duplicate a frame.
4. Change the artwork for the next pose.
5. Enable onion skinning.
6. Continue through the sequence.
7. Preview playback and adjust FPS.
8. Save the native project.

## Export

The repository documents animated GIF and PNG sequence workflows, along with configurable sprite-sheet export. Check the current release UI and notes for exact export controls and supported settings.

## Related pages

- [Projects, Saving, and Export](Projects-Saving-and-Export)
- [Keyboard Shortcuts](Keyboard-Shortcuts)
