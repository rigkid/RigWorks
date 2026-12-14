---
id: "rig.layout.conditions"
maturity: "draft"
summary: "Declarative layout rules on a page item. Format when present. Solved on demand or during compose - never every frame."
fields:
  - name: "enabled"
    ref: "bool"
    meaning: "Optional. When false, hosts keep the authored pose and skip this item. Absent = true"
    absent: "true"
  - name: "padTop"
    ref: "float"
    meaning: "Optional. Keep-out above the item in page units (float / stack rules). Absent = 0"
    absent: "0"
  - name: "padRight"
    ref: "float"
    meaning: "Optional. Keep-out to the right in page units. Absent = 0"
    absent: "0"
  - name: "padBottom"
    ref: "float"
    meaning: "Optional. Keep-out below the item in page units. Absent = 0"
    absent: "0"
  - name: "padLeft"
    ref: "float"
    meaning: "Optional. Keep-out to the left in page units. Absent = 0"
    absent: "0"
  - name: "rules"
    type: "array"
    items:
      type: "object"
    meaning: "Optional. Ordered condition rules. Empty or absent = no rules"
---
# `rig.layout.conditions`

Declarative layout rules on a page item. Format when present. Solved on demand or during compose - never every frame.

Compose on the same entity as the page item (`rig.spatial.transform` + geometry). Manual drag and resize stay free: toggling `enabled` to `false` freezes the hand-adjusted pose across later solves. Hosts that speak this id solve a fixed-point pass over enabled items and write back transform / rectangle bounds.

| Field | Type | Meaning |
|-------|------|---------|
| `enabled` | bool | Optional. When false, hosts keep the authored pose and skip this item. Absent = `true` |
| `padTop` | float | Optional. Keep-out above the item in page units (float / stack rules). Absent = `0` |
| `padRight` | float | Optional. Keep-out to the right in page units. Absent = `0` |
| `padBottom` | float | Optional. Keep-out below the item in page units. Absent = `0` |
| `padLeft` | float | Optional. Keep-out to the left in page units. Absent = `0` |
| `rules` | object[] | Optional. Ordered condition rules (see below). Empty or absent = no rules |

### Rule object

| Field | Type | Meaning |
|-------|------|---------|
| `kind` | enum | Required. `left-to-left`, `right-to-right`, `top-to-top`, `bottom-to-bottom`, `center-x`, `center-y`, `fit-width`, `fit-height`, `fit-box`, `fit-grid-cell`, `shrink-to-text-height`, `float-top`, `float-left`, `below-ref`, `right-of-ref`, `snap-top-to-baseline` |
| `target` | enum | Optional. What the rule aligns or fits to: `margin` (default), `trim`, `bleed`, `grid-cell`, `sibling`. Absent = `margin` |
| `ref` | entity | Optional. Sibling entity for `sibling` / `below-ref` / `right-of-ref` |
| `col` | int | Optional. Zero-based column for `grid-cell` / `fit-grid-cell`. Absent = `0` |
| `row` | int | Optional. Zero-based row for `grid-cell` / `fit-grid-cell`. Absent = `0` |
| `colSpan` | int | Optional. Column span. Absent = `1` |
| `rowSpan` | int | Optional. Row span. Absent = `1` |
| `offset` | float | Optional. Signed page-unit offset along the rule axis. Absent = `0` |
| `minValue` | float | Optional. Floor for shrink / fit sizes. Absent = `0` |

Edge rules move one side of the item. Fit rules resize. Float rules stack against prior items whose spans overlap, honouring pad fields. Grid cell targets use the document [`rig.layout.grid`](grid.md) on the parent page.
