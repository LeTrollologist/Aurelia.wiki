# Roadmap

This page summarizes the status documented in the repository's `ROADMAP.md` for the v2.0.0 release. The repository roadmap is authoritative and may change independently of this wiki.

## Shipped in v2.0.0

- Rebrand from Hollow Canvas to Aurelia across product, docs, crates, binary, and window class.
- `.aur` AUR v1 project format, with legacy `.hcv` v2–v5 read compatibility.
- Windows Explorer file associations for `.aur` and `.hcv`.
- Local settings and autosave relocation to `%LOCALAPPDATA%\Aurelia`.
- Dawn, Dusk, and Ember themes.
- Unsaved-changes guard, quick save, Save As, recent projects, atomic writes, autosave recovery.
- Stylus pressure and tilt sampling.
- Selection intersection and select-from-layer-alpha operations.
- Levels, Colorize, Pixelate, Motion Blur, and image export improvements.
- TIFF, TGA, and ICO decoding.
- Sprite-sheet export and existing animated GIF / PNG sequence workflows.
- Per-monitor V2 DPI awareness and a 512 MiB default undo memory budget.
- Local-only verification and release packaging.

## Next, in the repository's listed order

1. Layer raster masks.
2. Layer styles: stroke, glow, and drop shadow.
3. Tilt-aware brush dynamics.
4. Selection combine modes: Replace, Union, Subtract, Intersect.
5. Preferences UI for autosave interval, undo budget, JPEG quality, and theme.
6. Multi-document tabs.
7. History panel with memory readout.

These are planned items, not promises about a release date.

## Deferred pending design work

- Cross-platform desktop host. The current host is Win32 + GDI; replacing it with an eframe / winit / wgpu path is a host-layer rewrite.
- ICC color management and 16-bit pipelines.
- PSD import/export.
- APNG, animated WebP, and MP4 export.
- Further extraction of the large UI rendering function into smaller components.

## Status meanings

- **Shipped:** included in the current release.
- **In progress:** actively being implemented.
- **Planned:** intended work, not yet shipped.
- **Deferred:** requires a design or architecture decision.

For the latest details, see [ROADMAP.md](https://github.com/LeTrollologist/Aurelia/blob/main/ROADMAP.md).
