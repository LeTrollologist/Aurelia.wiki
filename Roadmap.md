# Roadmap

*Direction, not a promise of delivery dates.*

This page summarizes the roadmap currently documented in the repository and calls out an important documentation mismatch.

## Shipped capabilities reflected in the current README

The current repository README describes a substantial studio feature set, including:

- Layer raster masks with AUR v2 persistence.
- Tilt-aware stroke width.
- Transform Studio with affine, perspective quad, bicubic mesh, and TPS modes.
- Non-destructive adjustment layers.
- Nested layer groups.
- Text layers.
- Frame animation and onion skinning.
- PNG, JPEG, and WebP export.
- Animated GIF, PNG sequence, and sprite-sheet workflows.
- Local autosave and crash recovery.
- Windows shell integration and CLI operations.

## Roadmap items listed as next

The repository's `ROADMAP.md` currently lists the following next items:

1. Layer raster masks.
2. Layer styles.
3. Tilt-aware brush dynamics.
4. Selection combine modes.
5. Preferences UI.
6. Multi-document tabs.
7. History panel.

**Documentation reconciliation required:** the current README already describes layer raster masks and tilt-aware stroke width, while the roadmap still lists related work as planned. Treat the README and implementation as the more current description of shipped behaviour, and verify the roadmap before relying on its status labels.

## Deferred architecture work

The roadmap identifies these areas as deferred or requiring an architecture decision:

- Cross-platform desktop host port.
- ICC colour management and 16-bit pipelines.
- PSD import/export.
- APNG, animated WebP, and MP4 export.
- Refactoring the large UI rendering function.
- Reconsidering VPack and Ed25519 signing.
- Code-signing certificate.

These are not current-release promises.

## Platform direction

The current application host is Windows-native (Win32 + GDI). Portability-ready internal crates do not mean Linux or macOS desktop support is already shipped.

## How to read this page

- **Shipped:** described in the current README or confirmed in the current implementation.
- **Planned:** explicitly tracked but not yet shipped.
- **Deferred:** needs design or architecture work.
- **Unclear:** repository documentation conflicts; verify source and release notes before making a claim.

The repository's [ROADMAP.md](https://github.com/LeTrollologist/Aurelia/blob/main/ROADMAP.md), [README](https://github.com/LeTrollologist/Aurelia), and release notes remain authoritative.
