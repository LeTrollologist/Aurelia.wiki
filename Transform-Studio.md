# Transform Studio

Open Free Transform Studio with `Ctrl+T`.

Aurelia provides four transform modes.

## Affine 2D

Supports translation, scaling, rotation, skew, horizontal and vertical flipping, and a custom pivot. The viewport displays an interactive bounding box and rotation stalk.

## Perspective Quad

Uses a four-corner projective transform. The implementation uses a homography and analytical Direct Linear Transformation (DLT) matrix inversion for planar alignment.

## Bicubic Mesh

A configurable control grid deforms the image through draggable pins. Documented grid sizes include 3×3, 4×4, 5×5, 6×6, and 8×8.

## Thin Plate Splines

Multi-pin landmark warping uses radial-basis-function kernels to create organic deformations.

## Sampling filters

The transform system documents three interpolation options:

- Nearest-neighbor
- Bilinear
- Bicubic, using 16-sample Catmull–Rom interpolation

## Commit or cancel

Press `Enter` to commit an active transform. Press `Esc` to cancel it.
