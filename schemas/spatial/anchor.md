---
id: "rig.spatial.anchor"
maturity: "stable"
summary: "Which cell of an entity's local bounds is the local origin. Format when present."
fields:
  - name: "point"
    type: "string"
    enum: ["top-left","top-center","top-right","middle-left","center","middle-right","bottom-left","bottom-center","bottom-right"]
    required: true
    meaning: "One of the nine 3×3 face cells (see below)"
  - name: "height"
    type: "string"
    enum: ["min","center","max"]
    meaning: "Optional Z slice of the cuboid: min / center / max. Absent = min."
    absent: "min"
  - name: "offset"
    ref: "vec2"
    meaning: "Optional. Nudge **after** the named cell, local XY. Absent = (0, 0)."
    absent: "(0, 0)"
---
# `rig.spatial.anchor`

Which cell of an entity's local bounds is the local origin. Format when present.
Axes stay +X +Y +Z - the host offsets to the named cell; it does not invert signs.

Not a locator you place - that is [`rig.spatial.vertex`](vertex.md). Not [`rig.font.anchor`](../font/anchor.md) (named glyph point).

| Field | Type | Meaning |
|-------|------|---------|
| `point` | string | One of the nine 3×3 face cells (see below) |
| `height` | string | Optional Z slice of the cuboid: `min` / `center` / `max`. Absent = `min`. |
| `offset` | vec2 | Optional. Nudge **after** the named cell, local XY. Absent = (0, 0). |

**XY (`point`):**

| | | |
|---|---|---|
| `top-left` | `top-center` | `top-right` |
| `middle-left` | `center` | `middle-right` |
| `bottom-left` | `bottom-center` | `bottom-right` |

Together with `height`, that is a **3×3×3** cuboid cell (27 corners / edge midpoints / centre) without twenty-seven string ids.

**Absent component:** do not remap. Local (0,0) stays where the entity's size schema already puts it - [`rig.geometry.rectangle`](../geometry/rectangle.md) keeps its authored `x`,`y` corner; centre-authored primitives ([`ellipse`](../geometry/ellipse.md), [`regular_polygon`](../geometry/regular-polygon.md), [`star`](../geometry/star.md), [`arc`](../geometry/arc.md), [`ring`](../geometry/ring.md)) keep their authored `centerX`/`centerY`. On [`rig.layout.page`](../layout/page.md), this component is **required** (no silent page-origin default).

**When present:** `point` (and optional `height`) names which cell of the local axis-aligned bounds coincides with local (0,0,0) (and with [`rig.spatial.transform`](transform.md) `position` when that is present). Then add `offset`. The host offsets from authored bounds to honour it - geometry field layouts do not change. Interior directions follow the host axes: an origin at top-left on a Y-up bed means the interior is +X and −Y.

Compose onto any entity that has local bounds. On a page, it is also where page-local (0,0) sits for children. `height` matters when the host has a Z extent (machine envelope, mesh AABB, 3D zone); planar pages may omit it. Z free-pivot (`offsetZ` / vec3) is not in this draft.

Do **not** put this enum or `offset` on transform - pose stays TRS only. Do **not** re-declare the field on `rig.layout.page` or geometry schemas. Do **not** encode origin as axis invert (`signX` / `signY` / `signZ`). Do **not** treat `point` and `offset` as alternatives - snap to the cell, then nudge.

Bounds come from the entity's size (page trim, rectangle extent, ellipse radii, host AABB for meshes). Without bounds, omit this component.
