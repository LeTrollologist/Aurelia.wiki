# Command-Line Reference

The packaged executable (`aurelia.exe`) and Cargo-built application (`aurelia-app.exe`) expose command-line operations.

## Launch

```powershell
aurelia.exe
```

Open a file immediately:

```powershell
aurelia.exe "C:\Artwork\piece.aur"
```

## Shell integration

Register the Windows Explorer **Open with Aurelia** entry:

```powershell
aurelia.exe --register-shell
```

Remove the entry:

```powershell
aurelia.exe --unregister-shell
```

## Export without opening the studio

```powershell
aurelia.exe export "input.aur" -o "output.png" --format png
```

Supported CLI format values are `png`, `jpg`, and `webp`.

## Inspect a project or image

```powershell
aurelia.exe inspect "input.aur"
```

The inspection command prints canvas dimensions, active layer, theme, and the full layer stack.

## Help

```powershell
aurelia.exe --help
```

Use the help output from the exact binary you are running as the final authority if command options change in a later release.
