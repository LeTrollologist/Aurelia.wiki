# Typography and Text

*Bring type into the composition.*

Aurelia includes a custom text-layer workflow for placing and editing typography directly on the canvas.

## Font sources

The text engine uses `ab_glyph` and supports:

- Fonts available in the system font list.
- Direct import of `.ttf` and `.otf` font files.

## Text controls

The documented text controls include:

- Font size
- Line spacing
- Letter tracking
- Left, centre, and right alignment

Text is rasterized with subpixel antialiasing.

## Editing on canvas

Text placement and editing happen on the canvas. Each edit creates an undo snapshot, allowing text changes to participate in the document's editing history.

## Practical workflow

1. Create or select a text layer.
2. Choose a system font or import a font file.
3. Set size, line spacing, and tracking.
4. Choose alignment.
5. Place and edit the text on the canvas.
6. Save the project before exporting.

## Notes

Text layers are part of the raster illustration workflow. Do not assume the project behaves like a desktop publishing document with fully reflowable typography after export.

For current behaviour, see the repository README and release notes.
