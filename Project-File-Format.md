# Project File Format

## AUR v1

Aurelia v2.0.0 uses `.aur` as its native project extension.

The format is identified by the four-byte signature:

```text
AUR\x01
```

The project data is Deflate-compressed. The `.aur` format is the canonical save format for current releases.

## Legacy Hollow Canvas files

The v2.0.0 release retains read compatibility for legacy `.hcv` project versions 2 through 5. This is a migration path for existing projects from the former product name.

New saves use `.aur`; the application does not need to keep the old extension for new work.

## File safety

Project writes use a temporary file and rename operation to reduce the risk of leaving a partially written project after an interrupted save.

## Format evolution

The current roadmap identifies layer raster masks as a future feature that would require an AUR v2 format revision while retaining AUR v1 fallback support. Until that work ships, AUR v1 is the current documented format.

For implementation-level details, inspect the `aurelia-io` crate in the [repository](https://github.com/LeTrollologist/Aurelia/tree/main/crates/aurelia-io).
