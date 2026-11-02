# Architecture

Aurelia is organized as a modular Rust workspace. The application is split into platform-independent editing and rendering crates, with the current Windows host isolated in `aurelia-app`.

## Workspace layout

```text
Aurelia/
├── assets/
└── crates/
    ├── aurelia-core/
    ├── aurelia-render/
    ├── aurelia-io/
    ├── aurelia-ui/
    └── aurelia-app/
```

## Crate responsibilities

| Crate | Responsibility |
|---|---|
| `aurelia-core` | Document/domain models, geometry, transforms, filters, layers, rasterizers |
| `aurelia-render` | Software renderer, texture caching, guides, grid/ruler overlays, UI primitives |
| `aurelia-io` | AUR project serialization, parsing, image import/export |
| `aurelia-ui` | egui panels, viewport, tool shelf, transform and perspective docks |
| `aurelia-app` | Win32 + GDI host, message loop, stylus input, autosave ticker, CLI |

## Desktop host

The current host uses a hand-rolled Win32 `GetMessageW` message loop and GDI `SetDIBitsToDevice` blitting to present a software framebuffer. egui 0.28 supplies widgets and layout.

This design avoids a C++ runtime and a GPU-driver dependency in the current application path.

## Rendering

The software renderer uses reusable composite buffers and texture caching. The README describes zero-allocation rendering goals and 60+ FPS viewport interaction. Performance depends on the document, canvas dimensions, hardware, and workload; the badge is not a universal frame-rate guarantee.

## Platform boundary

Windowing is isolated in `aurelia-app`. The core, renderer, I/O, and UI crates are described as platform-agnostic. However, the existing app host is Win32 + GDI. A cross-platform desktop port would require replacing that host layer; it is deferred in the roadmap.

## Testing

Run the workspace tests:

```powershell
cargo test --workspace
```

The v2.0.0 README reports 50 passing tests. Use the current test run as the authoritative result for a local checkout.
