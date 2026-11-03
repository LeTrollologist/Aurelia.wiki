# Project File Format

*The native document is designed to remain on your machine.*

## Native extension

Aurelia's native project extension is `.aur`.

The repository roadmap records the format signature as:

```text
AUR\x01
```

The project is a compressed binary archive. The current README identifies AUR v2 persistence for layer raster masks. Treat the exact version and field layout as implementation details that may evolve.

## Version compatibility

The repository records the following compatibility direction:

| Format | Status |
|:--|:--|
| AUR v1 | Earlier Aurelia project format |
| AUR v2 | Current README references v2 persistence for layer raster masks |
| HCV v2–v5 | Legacy Hollow Canvas projects remain readable |

The format should be treated as versioned. Do not edit archive internals manually unless you are deliberately working on the serializer.

## Serialization ownership

The `aurelia-io` crate owns binary project serialization and parsing. Core document structures live in `aurelia-core`.

## Save behaviour

The application writes to a temporary project file before renaming it over the target. This reduces the chance of leaving a partially written project when a save is interrupted.

## Migration guidance

- Keep an untouched copy of valuable legacy `.hcv` projects before opening them in a newer release.
- Save migrated work as `.aur`.
- Do not rename an `.hcv` extension to `.aur` manually. Let Aurelia read and save the document.
- Keep the original until the converted project has been reopened and checked.

## Important distinction

An exported PNG, JPEG, or WebP is not a replacement for the editable `.aur` project. Exports flatten the document into a delivery image.

## Source of truth

The repository implementation and release notes are authoritative for the exact schema. This wiki intentionally avoids inventing undocumented binary field layouts.
