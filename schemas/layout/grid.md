---
id: "rig.layout.grid"
maturity: "stable"
summary: "Document baseline grid and modular column/row defaults. Format when present. One entity per document."
fields:
  - name: "baselineEnabled"
    ref: "bool"
    meaning: "Optional. Absent = true"
    absent: "true"
  - name: "baselineStart"
    ref: "float"
    meaning: "Optional. Offset from the top margin to the first baseline, in points. Absent = 0"
    absent: "0"
  - name: "baselineIncrement"
    ref: "float"
    meaning: "Optional. Baseline spacing in points. Absent = host default (typically the body leading)"
    absent: "host default (typically the body leading)"
  - name: "baselineViewThreshold"
    ref: "float"
    meaning: "Optional. Advisory: minimum zoom before a host draws the grid on screen. Not print data"
  - name: "columns"
    ref: "int"
    meaning: "Optional. Default column count for page text areas. Absent = 1"
    absent: "1"
  - name: "gutter"
    ref: "float"
    meaning: "Optional. Column gutter in points"
  - name: "rows"
    ref: "int"
    meaning: "Optional. Modular row count inside the margin box. Absent = 1 (column-only grid)"
    absent: "1"
  - name: "rowGutter"
    ref: "float"
    meaning: "Optional. Row gutter in points. Absent = host default (typically same as gutter)"
    absent: "host default (typically same as gutter)"
---
# `rig.layout.grid`

Document baseline grid and modular column/row defaults. Format when present. One entity per document.

The grid is anchored to each page: `baselineStart` measures down from the page's top margin, then baselines repeat every `baselineIncrement`. Columns (and optional rows) fill the margin box with gutters between cells. The grid alone moves nothing - text opts in per [`rig.layout.paragraph_style`](paragraph-style.md) via `alignToBaselineGrid` (and `baselineGridFirstLineOnly` for headings that register only their first line). Layout conditions may target a grid cell through [`rig.layout.conditions`](conditions.md).

| Field | Type | Meaning |
|-------|------|---------|
| `baselineEnabled` | bool | Optional. Absent = `true` |
| `baselineStart` | float | Optional. Offset from the top margin to the first baseline, in points. Absent = `0` |
| `baselineIncrement` | float | Optional. Baseline spacing in points. Absent = host default (typically the body leading) |
| `baselineViewThreshold` | float | Optional. Advisory: minimum zoom before a host draws the grid on screen. Not print data |
| `columns` | int | Optional. Default column count for page text areas. Absent = `1` |
| `gutter` | float | Optional. Column gutter in points |
| `rows` | int | Optional. Modular row count inside the margin box. Absent = `1` (column-only grid) |
| `rowGutter` | float | Optional. Row gutter in points. Absent = host default (typically same as `gutter`) |

Snapping quantises line positions to the next grid slot, so `spaceBefore` / `spaceAfter` round up rather than land exactly. Frames and masters do not carry their own grids - one rhythm per document.
