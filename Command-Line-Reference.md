# Command-Line Reference

*Aurelia can open, inspect, and export documents from the command line.*

The packaged executable is `aurelia.exe`. A Cargo source build may produce `aurelia-app.exe`.

## Launch the studio

```powershell
.\aurelia.exe
```

Open a file directly:

```powershell
.\aurelia.exe "C:\Artwork\study.aur"
```

## Shell integration

Register the Explorer context-menu entry:

```powershell
.\aurelia.exe --register-shell
```

Remove the entry:

```powershell
.\aurelia.exe --unregister-shell
```

## Headless export

Export a project or image without starting the UI:

```powershell
.\aurelia.exe export "C:\Artwork\study.aur" -o "C:\Artwork\study.png" --format png
```

Supported format arguments documented by the README:

- `png`
- `jpg`
- `webp`

## Inspect a document

```powershell
.\aurelia.exe inspect "C:\Artwork\study.aur"
```

The inspect command prints canvas dimensions, active layer, theme, and the layer stack.

## Help

```powershell
.\aurelia.exe --help
```

## Notes

- Quote paths containing spaces.
- Use absolute paths in scripts when the working directory may vary.
- Keep the original `.aur` file when using headless export.
- Confirm output paths and formats before running batch operations.
