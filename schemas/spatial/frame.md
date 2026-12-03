---
id: "rig.spatial.frame"
maturity: "stable"
summary: "Coordinate frame, length unit, and front-face winding for a spatial root. Format when present."
topJson: "{\"allOf\":[{\"if\":{\"properties\":{\"space\":{\"const\":\"2d\"}}},\"then\":{\"required\":[\"right\"],\"properties\":{\"up\":{\"enum\":[\"+x\",\"-x\",\"+y\",\"-y\"]},\"forward\":false,\"handedness\":false}}},{\"if\":{\"properties\":{\"space\":{\"const\":\"3d\"}}},\"then\":{\"required\":[\"forward\",\"handedness\"],\"properties\":{\"right\":false}}}]}"
fields:
  - name: "space"
    type: "string"
    enum: ["2d","3d"]
    required: true
    meaning: "Dimensionality of this spatial root (2d or 3d)"
  - name: "unit"
    type: "string"
    enum: ["m","cm","mm","in","pt","ft","px","upm"]
    required: true
    meaning: "Length unit for transforms, geometry, and scene lengths under this root (upm = font units per em on rig.font.face)"
  - name: "up"
    type: "string"
    enum: ["+x","-x","+y","-y","+z","-z"]
    required: true
    meaning: "Semantic up axis. 2d allows +x, -x, +y, -y; 3d allows all six"
  - name: "right"
    type: "string"
    enum: ["+x","-x","+y","-y"]
    meaning: "Optional. Required when space is 2d (orthogonal to up); forbidden when space is 3d"
  - name: "forward"
    type: "string"
    enum: ["+x","-x","+y","-y","+z","-z"]
    meaning: "Optional. Required when space is 3d (orthogonal to up); forbidden when space is 2d"
  - name: "handedness"
    type: "string"
    enum: ["right","left"]
    meaning: "Optional. Required when space is 3d (right = forward x up for right, up x forward for left); forbidden when space is 2d"
  - name: "frontFace"
    type: "string"
    enum: ["ccw","cw"]
    required: true
    meaning: "Visual front-face or outer-contour winding when viewed from the front (ccw or cw)"
---
# `rig.spatial.frame`

Coordinate frame, length unit, and front-face winding for a spatial root. Format when present.

Compose on an unparented root entity — typically a scene root [`rig.spatial.vertex`](vertex.md), or a standalone spatial root such as [`rig.layout.page`](../layout/page.md), [`rig.pcb.board`](../pcb/board.md), or [`rig.bim.site`](../bim/site.md). **No silent defaults.** Every spatial document declares its own axes, unit, and winding on its root frame; non-spatial documents omit this component entirely.

| Field | Type | Meaning |
|-------|------|---------|
| `space` | enum | Dimensionality of this spatial root (`2d` or `3d`) |
| `unit` | enum | Length unit for transforms, geometry, and scene lengths under this root (`m`, `cm`, `mm`, `in`, `pt`, `ft`, `px`, `upm`) |
| `up` | enum | Semantic up axis. `2d` allows `+x`, `-x`, `+y`, `-y`; `3d` allows all six |
| `right` | enum | Optional. Required when `space` is `2d` (orthogonal to `up`); forbidden when `space` is `3d` |
| `forward` | enum | Optional. Required when `space` is `3d` (orthogonal to `up`); forbidden when `space` is `2d` |
| `handedness` | enum | Optional. Required when `space` is `3d` (`right = forward x up` for `right`, `up x forward` for `left`); forbidden when `space` is `2d` |
| `frontFace` | enum | Visual front-face or outer-contour winding when viewed from the front (`ccw` or `cw`) |

## Rules

- **Root only.** `rig.spatial.frame` must not appear on an entity with a non-null [`rig.spatial.relationship`](relationship.md) `parent`. Do not nest coordinate frames mid-tree.
- **Orthogonal axes.** In `2d`, `right` and `up` must lie on different axes (not equal, not opposite). In `3d`, `up` and `forward` must lie on different axes.
- **Required for spatial documents.** Every entity carrying spatial, geometry, layout, CAD, simulation, VR, PCB, lighting, or spatial sensor components must resolve to a root with `rig.spatial.frame`. When a document has exactly one `rig.spatial.frame` root, unparented spatial siblings also resolve to that root. When a document has more than one `rig.spatial.frame` root (for example, a 2D spread beside a 3D scene), every spatial entity must parent under one of them.
- **Separate from origin corner.** This component names axis directions and units for an infinite space. Which corner of a bounded box (such as a page or rectangle) coincides with local `(0, 0)` is [`rig.spatial.anchor`](anchor.md) — never invert axes to fake an anchor.

## Common frames

| Convention | `space` | `unit` | `handedness` | `right` | `up` | `forward` | `frontFace` |
|------------|---------|--------|--------------|---------|------|-----------|-------------|
| OpenGL / glTF / RigKit 3D | `3d` | `m` | `right` | — | `+y` | `-z` | `ccw` |
| Unreal Engine | `3d` | `cm` | `left` | — | `+z` | `+x` | `cw` |
| Blender / OpenBIM / CAD | `3d` | `m` | `right` | — | `+z` | `+y` | `ccw` |
| ROS 2 (REP-103) | `3d` | `m` | `right` | — | `+z` | `+x` | `ccw` |
| Unity | `3d` | `m` | `left` | — | `+y` | `+z` | `cw` |
| Screen / SVG / IDML | `2d` | `px` or `mm` | — | `+x` | `-y` | — | `cw` |
| PDF / PostScript / 2D CAD | `2d` | `pt` or `mm` | — | `+x` | `+y` | — | `ccw` |
| CFF / PostScript UFO font | `2d` | `upm` | — | `+x` | `+y` | — | `ccw` |
| TrueType UFO font | `2d` | `upm` | — | `+x` | `+y` | — | `cw` |

## Host conversion

Any 3D frame \(F\) defines an orthogonal column basis \(B_F = [r_F, u_F, f_F]\), where \(r_F = f_F \times u_F\) for `right` and \(r_F = u_F \times f_F\) for `left`. Converting from source frame \(A\) to host native frame \(B\) uses one signed permutation matrix \(C = B_B B_A^T\) (`det(C)` is `+1` or `-1`) and physical length scale \(s\):

- Positions / offsets / velocities / gravity: `vB = s * (C * vA)`
- Normals / unit directions: `nB = C * nA`
- Scale vectors: permute axes by `|C|`
- Unit quaternions `(vA, wA)`: `qB = (det(C) * (C * vA), wA)`
- 4x4 matrices (`rig.anim.skin` `inverseBind`): conjugate the 3x3 block by `C` and scale the translation column by `s`
- Triangle / loop winding (`rig.geometry.mesh` `indices` / `loops`, or 2D contours): reverse winding if and only if `A.frontFace != B.frontFace` (because `C` preserves `(right, up, forward)` visually from every viewpoint).
