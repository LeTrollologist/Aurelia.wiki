# Troubleshooting

## Aurelia does not launch

1. Confirm that you are using the Windows x86-64 release.
2. Extract the full ZIP or VPack archive before launching the executable.
3. If using VPack, run `vpack test` to verify the package.
4. Download a fresh copy from the official [Releases page](https://github.com/LeTrollologist/Aurelia/releases).

## A project appears to have unsaved changes

Aurelia marks modified documents in the title bar. Use `Ctrl+S` to save to the current path or `Ctrl+Shift+S` to save elsewhere. Closing a modified document presents Save, Discard, and Cancel choices.

## Recover work after an unexpected exit

Aurelia creates autosave recovery snapshots for dirty edits, with a default interval of 120 seconds. On the next launch, it offers recovery when a snapshot is available. The autosave data is stored under `%LOCALAPPDATA%\Aurelia`.

Autosave is a recovery aid, not a replacement for saving important work.

## Pen pressure is not responding

Aurelia reads pen data through the Windows pointer API. Confirm that Windows recognizes the device as a pen and that pressure is available to other Windows applications. Mouse input remains supported.

Pen tilt is sampled, but tilt-aware brush dynamics are not listed as shipped in v2.0.0.

## Keyboard shortcuts type into a text field

This is expected while editing text. Global hotkeys are suspended during text-box editing so that shortcut letters are entered as text.

## A feature is missing

Check the [Roadmap](Roadmap) and the release notes. In particular, cross-platform desktop support, ICC / 16-bit color management, PSD interchange, APNG, animated WebP, and MP4 export are not part of the documented v2.0.0 feature set.
