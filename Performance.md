# Performance

*Responsive drawing begins with predictable work.*

Aurelia's renderer is built around a software compositing pipeline with reusable buffers and a focus on avoiding unnecessary allocation during repeated viewport updates.

## Rendering approach

The current host presents a software framebuffer through Win32/GDI. The UI is built with `egui`. The README describes low-allocation composite work and texture streaming for the interactive viewport.

## What affects performance

- Canvas width and height.
- Number of visible layers.
- Nested groups and compositing operations.
- Adjustment layers and masks.
- Transform sampling mode.
- Brush size and stroke dynamics.
- Animation frame count and preview FPS.
- Available system memory and CPU performance.

## Benchmarking

The repository documents a composite benchmark:

```powershell
cargo run --release -p aurelia-render --example bench_composite
```

The README reports sample throughput figures of approximately 113 MPix/s for an unmasked composite and 92 MPix/s for a masked composite in the measured environment. These are benchmark observations, not universal guarantees.

## Undo memory

The documented undo history is bounded by both step count and memory budget. The README describes a 50-step history and a 512 MiB budget, evicting older full-layer snapshots first.

## Practical guidance

- Work at the resolution required for the final output.
- Hide layers that are not needed for the current task.
- Keep large compositions organized into groups.
- Use nearest-neighbour sampling when preserving hard pixel edges matters.
- Save before complex transforms or large filter operations.

## Reproducibility

For meaningful performance comparisons, record the build profile, compiler version, canvas dimensions, layer count, enabled effects, and hardware. A single throughput number without its test conditions is not a reliable comparison.
