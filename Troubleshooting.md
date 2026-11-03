# Troubleshooting

*Practical checks for common problems.*

## Aurelia does not start

1. Confirm that you are using Windows 10 or 11, 64-bit.
2. Re-extract the portable archive or rerun the installer.
3. Check that the executable has not been quarantined by security software.
4. Try launching from PowerShell to capture any console output.
5. Confirm that the downloaded release matches its published SHA-256 hash.

## A project does not open

- Confirm that the file is a supported image or project.
- Keep the original file unchanged and try opening a copy.
- Legacy `.hcv` v2–v5 files are documented as readable, but a damaged archive may still fail.
- Do not manually rename extensions to force compatibility.

## A save does not appear where expected

- Use **Save As** (`Ctrl+Shift+S`) to confirm the destination.
- Check the title bar for the active project path and unsaved marker.
- Confirm that the destination directory is writable.
- Avoid closing the application while a save is in progress.

## Recovered work appears after launch

Aurelia maintains autosave recovery snapshots for dirty documents. Review the recovery prompt carefully and save recovered work to a deliberate project path.

## Stylus pressure or tilt is unavailable

- Confirm that Windows recognizes the pen.
- Check that the device supplies pressure or tilt data.
- Test with another supported pen application to isolate device-level problems.
- Remember that mouse input remains supported.

## Performance is lower than expected

- Reduce the number of visible layers and expensive effects.
- Check canvas dimensions.
- Compare performance using a release build.
- Run the renderer benchmark described in [Performance](Performance).

## The application asks for an update

Aurelia does not perform automatic background update checks. Obtain releases manually from the official [GitHub Releases](https://github.com/LeTrollologist/Aurelia/releases) page.

## Still stuck?

Open a [GitHub issue](https://github.com/LeTrollologist/Aurelia/issues). Include:

- Aurelia version.
- Windows version.
- Steps to reproduce.
- Expected and actual behaviour.
- Relevant error text or screenshots.
- Whether the issue occurs with a new project.

Do not attach private artwork unless you intend to share it publicly.
