# Architecture

*Five crates, one creative workspace.*

Aurelia is organized as a modular Rust workspace. The application host is separated from the document model, rendering, I/O, and UI layers.

## Workspace map

```text
Aurelia/
├── assets/
├── crates/
│   ├── aurelia-core/
│   ├── aurelia-render/
│   ├── aurelia-io/
│   ├── aurelia-ui/
│   └── aurelia-app/
├── installer/
├── release-notes/
├── releases/
└── scripts/
```

## Crate responsibilities

### `aurelia-core`

Owns core document models and drawing logic: layers, rasterizers, selection data, perspective geometry, affine and mesh deformation, adjustment filters, and related domain operations.

### `aurelia-render`

Owns software compositing, reusable buffers, texture caching, perspective guides, rulers, grids, overlays, and rendering primitives.

### `aurelia-io`

Owns project serialization, file parsing, and image export. Native project persistence is versioned through the AUR format.

### `aurelia-ui`

Owns the `egui`-based studio interface: dock panels, viewport, tool shelf, transform studio, perspective dock, and palettes.

### `aurelia-app`

Owns the Windows desktop host, message loop, GDI presentation, stylus sampling, autosave ticker, shell integration, and CLI.

## Desktop host

The current desktop application uses a hand-rolled Win32 message loop and GDI presentation. The software framebuffer is presented through Windows APIs. `egui` supplies widgets and layout.

The host is Windows-specific. The crate split reduces coupling, but a cross-platform desktop target still requires a deliberate host-layer port.

## Data flow, conceptually

```text
Input (mouse / stylus / keyboard)
              |
              v
        aurelia-app
              |
              v
         aurelia-ui
              |
              v
        aurelia-core
              |
              v
       aurelia-render
              |
              v
       Windows viewport

       aurelia-io <--> project / image files
```

This is a conceptual map, not a strict call graph. Individual features may cross crate boundaries through shared types and interfaces.

## Design priorities

- Keep document logic independent of the Windows host.
- Keep rendering work predictable and reuse buffers.
- Keep project I/O versioned and explicit.
- Keep user data local.
- Avoid presenting future portability work as already shipped.

## Related pages

- [Project File Format](Project-File-Format)
- [Performance](Performance)
- [Roadmap](Roadmap)
