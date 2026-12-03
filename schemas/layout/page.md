---
id: "rig.layout.page"
maturity: "stable"
summary: "A page or artboard - a bounded region content is composed against. Format when present."
fields:
  - name: "index"
    ref: "int"
    meaning: "Optional. Position in the page sequence, ascending; absent = 0. Ties break by document order"
    absent: "0"
  - name: "width"
    ref: "float"
    required: true
    meaning: "Page width in unit"
  - name: "height"
    ref: "float"
    required: true
    meaning: "Page height in unit"
  - name: "unit"
    type: "string"
    enum: ["m","cm","mm","in","pt","ft","px"]
    meaning: "Optional. Overrides the root rig.spatial.frame unit for this page"
  - name: "margins"
    ref: "faceInsets"
    meaning: "number[1..6]"
  - name: "bleed"
    ref: "faceInsets"
    meaning: "number[1..6]"
  - name: "slug"
    ref: "faceInsets"
    meaning: "number[1..6]"
  - name: "keepWithNext"
    ref: "bool"
    meaning: "Optional. When true with facing on, this page and the next stay in the same spread (chains make three or more leaves). Absent = false"
    absent: "false"
---
# `rig.layout.page`

A page or artboard - a bounded region content is composed against. Format when present.

A text frame on the page is [`rig.layout.frame`](frame.md), not this schema.

| Field | Type | Meaning |
|-------|------|---------|
| `index` | int | Optional. Position in the page sequence, ascending; absent = 0. Ties break by document order |
| `width` | float | Page width in `unit` |
| `height` | float | Page height in `unit` |
| `unit` | enum | Optional. Overrides the root [`rig.spatial.frame`](../spatial/frame.md) `unit` for this page (`m`, `cm`, `mm`, `in`, `pt`, `ft`, `px`) |
| `margins` | number \| number[1..6] | Optional. Face insets **inward** from the local AABB (see below). Absent = no margins |
| `bleed` | number \| number[1..6] | Optional. Face extents **outward** past trim. Same channel order |
| `slug` | number \| number[1..6] | Optional. Face extents **outward** past bleed. Same channel order |
| `keepWithNext` | bool | Optional. When true with facing on, this page and the next stay in the same spread (chains make three or more leaves). Absent = `false` |

`width` and `height` describe the trim size (XY). Bleed and slug extend outward from it; margins inset inward. The three fields address the **same local AABB cuboid** as [`rig.spatial.anchor`](../spatial/anchor.md): the anchor picks which cell is local (0,0,0); inset channels are face offsets on that cuboid and do **not** remap when the origin cell moves (no axis invert).

### Face channels (relative to root `rig.spatial.frame`)

| Index | Channel | Face | Margin (inward) | Bleed / slug (outward) |
|------:|---------|------|-----------------|-------------------------|
| 0 | top | max `+up` | `-up` | `+up` |
| 1 | right | max `+right` | `-right` | `+right` |
| 2 | bottom | min `+up` | `+up` | `-up` |
| 3 | left | min `+right` | `+right` | `-right` |
| 4 | floor | min Z | `+Z` | `-Z` |
| 5 | ceiling | max Z | `-Z` | `+Z` |

Each channel is an inset/extent **from that face**, not a span between faces. Z always has **both** sides when present: length 5 sets `floor` = `ceiling`; length 6 sets them independently. Lengths 1-4 leave Z unset (planar hosts).

### Shorthand (CSS-like, then Z)

| Wire | Expands to |
|------|------------|
| `10` or `[10]` | T=R=B=L=10; Z unset |
| `[12, 8]` | T=B=12, L=R=8; Z unset |
| `[12, 8, 4]` | T=12, L=R=8, B=4; Z unset |
| `[T, R, B, L]` | four XY faces (legacy) |
| `[T, R, B, L, z]` | XY + both Z faces = z |
| `[T, R, B, L, floor, ceiling]` | all six faces |

Catalog channel names for Z are `floor` / `ceiling` (face labels on the volume; not a civic address field). Emit the shortest equivalent form.

Name the page by composing [`rig.meta.named`](../meta/named.md). Content belongs to a page via [`rig.spatial.relationship`](../spatial/relationship.md), the same as any other parent. Compose [`rig.spatial.anchor`](../spatial/anchor.md) on every page entity to state explicitly which point of the trim is local `(0, 0)` (for example `top-left` for SVG / IDML pages, `bottom-left` for PDF / PostScript pages, or `center`) — there is no silent anchor default.

Which page is currently open in an editor is host state, not a field here.
