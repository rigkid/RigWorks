---
id: "rig.pixel.layer"
maturity: "stable"
summary: "Compositor stack entry. Format when present."
fields:
  - name: "kind"
    type: "string"
    enum: ["vector","overlay-image","solid","group"]
    required: true
    meaning: "vector, overlay-image, solid, group"
  - name: "image"
    ref: "entity"
    meaning: "Overlay rig.media.asset_ref when kind needs it"
  - name: "rgba"
    ref: "rgba"
    meaning: "Solid fill; required when kind=solid"
  - name: "maskSource"
    type: "string"
    enum: ["none","luma","alpha","path"]
    meaning: "Optional. none, luma, alpha, path; absent = none"
    absent: "none"
  - name: "maskAsset"
    ref: "entity"
    meaning: "Luma image asset when maskSource=luma"
  - name: "maskLayer"
    ref: "entity"
    meaning: "Alpha source layer when maskSource=alpha"
  - name: "maskPathEntity"
    ref: "entity"
    meaning: "Path entity when maskSource=path"
  - name: "invertMask"
    ref: "bool"
    meaning: "Optional. Invert mask; absent = false"
    absent: "false"
  - name: "clipTo"
    ref: "entity"
    meaning: "Optional. Clip this layer to another layer's coverage; absent or none = unclipped"
    absent: "or none = unclipped"
  - name: "groupParent"
    ref: "entity"
    meaning: "Optional. Compositor group parent; absent or none = root"
    absent: "or none = root"
---
# `rig.pixel.layer`

Compositor stack entry. Format when present.

**Chrome** (`order`, `locked`, tint, label) lives on [`rig.spatial.layer`](../spatial/layer.md) + [`rig.meta.named`](../meta/named.md) on the same entity. Show/hide is [`rig.render.visibility`](../render/visibility.md). Blend and opacity are [`rig.render.blend`](../render/blend.md). Do not duplicate those fields here.

| Field | Type | Meaning |
|-------|------|---------|
| `kind` | enum | vector, overlay-image, solid, group |
| `image` | entity | Overlay [`rig.media.asset_ref`](../media/asset-ref.md) when kind needs it |
| `rgba` | vec4 | Solid fill; required when `kind=solid` |
| `maskSource` | enum | Optional. none, luma, alpha, path; absent = none |
| `maskAsset` | entity | Luma image asset when `maskSource=luma` |
| `maskLayer` | entity | Alpha source layer when `maskSource=alpha` |
| `maskPathEntity` | entity | Path entity when `maskSource=path` |
| `invertMask` | bool | Optional. Invert mask; absent = false |
| `clipTo` | entity | Optional. Clip this layer to another layer's coverage; absent or none = unclipped |
| `groupParent` | entity | Optional. Compositor group parent; absent or none = root |

`groupParent` is **not** `parent` on [`rig.spatial.relationship`](../spatial/relationship.md) - different graph.

Rasters: [raster.md](raster.md).
