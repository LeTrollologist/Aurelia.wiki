# Projects, Saving, and Export

## Aurelia project files

Aurelia v2.0.0 saves projects in the binary `.aur` format, identified by the `AUR\x01` signature and stored using Deflate compression.

The current release can also read legacy Hollow Canvas `.hcv` project versions 2 through 5. New projects are saved as `.aur`.

## Save commands

| Action | Shortcut |
|---|---|
| Open project or image | `Ctrl+O` |
| Save project | `Ctrl+S` |
| Save project as | `Ctrl+Shift+S` |
| Export image | `Ctrl+E` |
| New canvas | `Ctrl+N` |

Aurelia tracks the current project path and marks unsaved changes in the title bar. Closing a modified project prompts the user to Save, Discard, or Cancel.

## Save safety and recovery

The v2.0.0 release documents:

- Atomic project writes using a temporary file followed by rename.
- Autosave recovery snapshots, by default every 120 seconds while there are dirty edits.
- A recovery prompt on the next launch when a snapshot is available.
- Recent-project persistence.
- A bounded undo history.

The undo system is limited to 50 steps and a 512 MiB memory budget by default. When the budget is reached, older snapshots are evicted first.

Preferences and autosave data are stored under:

```text
%LOCALAPPDATA%\Aurelia
```

## Image export

The image export dialog supports:

- PNG
- JPEG
- WebP

JPEG export flattens transparency against a white background. JPEG quality is configurable.

## Additional output workflows

The project also documents animated GIF, PNG-sequence, and sprite-sheet export. Sprite-sheet export supports configurable grid columns.

## Windows Explorer integration

Aurelia can register an **Open with Aurelia** context-menu entry for supported image formats and `.aur` projects. Use **File → Windows Context Menu Integration…**, or run:

```powershell
aurelia.exe --register-shell
aurelia.exe --unregister-shell
```

The integration is optional.
