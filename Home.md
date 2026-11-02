# Aurelia Wiki

**Aurelia** is a local-first digital illustration and frame-animation studio built in Rust.

This wiki is the user and technical documentation companion to the [Aurelia repository](https://github.com/LeTrollologist/Aurelia). It expands on the README with focused guides and reference pages.

> **Current release:** v2.0.0  
> **Validated platform:** Windows 10 / 11, x86-64  
> **Project format:** AUR v1 (`.aur`)  
> **License:** GNU GPL-3.0

## Start here

### Using Aurelia
- [Installation](Installation)
- [Quick Start](Quick-Start)
- [Workspace Overview](Workspace-Overview)
- [Drawing and Painting](Drawing-and-Painting)
- [Layers and Compositing](Layers-and-Compositing)
- [Selections](Selections)
- [Transform Studio](Transform-Studio)
- [Animation Timeline](Animation-Timeline)
- [Projects, Saving, and Export](Projects-Saving-and-Export)
- [Keyboard Shortcuts](Keyboard-Shortcuts)
- [Command-Line Reference](Command-Line-Reference)

### Technical reference
- [Architecture](Architecture)
- [Project File Format](Project-File-Format)
- [Privacy and Data Handling](Privacy-and-Data-Handling)
- [Release Integrity](Release-Integrity)
- [Troubleshooting](Troubleshooting)
- [Roadmap](Roadmap)

## What Aurelia provides

- Raster illustration tools, including brush, pencil, watercolor, chalk, spray, smudge, gradients, and erasers.
- Layered documents with nested groups, alpha lock, clipping masks, and non-destructive adjustment layers.
- Selection tools, perspective guides, symmetry, grids, and rulers.
- Affine, perspective-quad, bicubic-mesh, and thin-plate-spline transforms.
- Text layers and imported system or user-provided fonts.
- A frame-animation timeline with playback, frame management, and onion skinning.
- PNG, JPEG, and WebP image export, plus animation and sprite-sheet workflows.
- Offline project storage and local recovery features.

## Important platform note

The current desktop application host uses Win32 and GDI. Windows 10/11 x86-64 is the validated runtime target. Several internal crates are platform-agnostic, but that does **not** mean the current desktop application is already available on Linux or macOS.

## Documentation policy

The wiki describes behavior documented for the current release. Planned or deferred capabilities are labelled as such. For the authoritative release notes and implementation status, consult the repository's [README](https://github.com/LeTrollologist/Aurelia#readme) and [roadmap](https://github.com/LeTrollologist/Aurelia/blob/main/ROADMAP.md).
