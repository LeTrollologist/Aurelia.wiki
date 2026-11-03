# Transform Studio

*Reshape the image while keeping the geometry understandable.*

Open Transform Studio with `Ctrl+T`. Aurelia provides four transformation modes.

## Affine 2D

The everyday transform mode:

- Translate
- Scale
- Rotate
- Skew
- Flip
- Set a custom pivot

An interactive bounding box and rotation stalk provide direct manipulation.

## Perspective Quad

Use four corner points to map a rectangular source into a perspective quadrilateral. Aurelia solves the planar mapping with a homography using direct linear transformation (DLT).

This is useful for aligning artwork to a photographed surface or correcting a flat element into a perspective plane.

## Bicubic Mesh

A configurable control grid deforms the image through draggable pins. Supported grid sizes include 3×3, 4×4, 5×5, 6×6, and 8×8.

Use mesh mode for controlled local deformation when a single affine transform is too rigid.

## Thin Plate Splines

Thin Plate Splines (TPS) use multiple landmark pins and radial-basis-function kernels to create organic deformation. The implementation uses a numerical solver with partial pivoting.

Use TPS when the transformation needs to respond to several local landmarks.

## Sampling filters

Transform sampling supports:

- Nearest neighbour
- Bilinear
- Bicubic Catmull-Rom

Nearest neighbour preserves hard pixel edges. Bilinear is smoother. Bicubic provides a higher-order interpolation option.

## Commit and cancel

- `Enter`: commit the active transform.
- `Esc`: cancel the active transform.

Review the result before committing. Keep a saved project checkpoint before major deformations.

## Perspective snapping

The separate perspective snapping engine supports one-, two-, and three-point vanishing point rays. Toggle it with `Ctrl+Shift+P`.

## Related pages

- [Selections](Selections)
- [Workspace Overview](Workspace-Overview)
- [Keyboard Shortcuts](Keyboard-Shortcuts)
