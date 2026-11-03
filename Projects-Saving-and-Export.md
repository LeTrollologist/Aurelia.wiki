# Projects, Saving, and Export

*Keep the editable source. Deliver the image you need.*

## Native projects

Aurelia's native project extension is `.aur`. The project format is a binary compressed archive with a versioned signature. The current repository describes AUR v2 persistence for layer raster masks; see [Project File Format](Project-File-Format).

Legacy `.hcv` v2–v5 projects remain readable according to the repository roadmap.

## Save commands

| Action | Shortcut |
|:--|:--|
| Open project or image | `Ctrl+O` |
| Save project | `Ctrl+S` |
| Save project as | `Ctrl+Shift+S` |
| Export image | `Ctrl+E` |

Aurelia tracks the active project path and displays a dirty marker when there are unsaved changes.

## Save safety

The application includes:

- An unsaved-changes prompt on close: Save, Discard, or Cancel.
- Atomic temporary-file-then-rename writes.
- Recent-project tracking.
- Autosave snapshots for dirty documents.
- A recovery prompt on the next launch when a recoverable snapshot exists.

The documented default autosave interval is 120 seconds. Autosave is not a substitute for saving important work deliberately.

## Image export

The current README lists:

- PNG
- JPEG
- WebP

JPEG export flattens transparency against white. JPEG quality is configurable in the export workflow.

## Animation and sprite output

The repository also documents animated GIF, PNG sequence, and sprite-sheet export. Sprite-sheet export supports configurable grid columns.

## File associations

The Windows shell integration can register "Open with Aurelia" for supported image formats and project files. `.aur` and legacy `.hcv` associations are available.

## Good practice

- Keep the `.aur` source file.
- Export a copy for sharing or publishing.
- Use descriptive filenames and separate working files from final exports.
- Keep a second copy of important project files outside the active working directory.

## Related pages

- [Project File Format](Project-File-Format)
- [Installation](Installation)
- [Release Integrity](Release-Integrity)
