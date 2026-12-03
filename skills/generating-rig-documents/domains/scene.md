# Scene - spatial, geometry, paint, render

Load for: scenes, shapes, drawings, meshes, lights, cameras. Parent slice: [`SKILL.md`](../SKILL.md). Copy: [`examples/minimal-scene.json`](../../../examples/minimal-scene.json), [`examples/lights.json`](../../../examples/lights.json), [`examples/environment.json`](../../../examples/environment.json), [`examples/path3d-spline3d.json`](../../../examples/path3d-spline3d.json), [`examples/usd-stage.json`](../../../examples/usd-stage.json). USD / Blender stay encodings: [`docs/usd.md`](../../../docs/usd.md), [`docs/blender.md`](../../../docs/blender.md).

## Compose

| Want | Compose |
|---|---|
| A scene root | Unparented `rig.spatial.vertex` + `rig.spatial.frame` (required: explicit axes, `unit`, `frontFace`) |
| A placed thing | `rig.spatial.transform` + `rig.spatial.relationship` (`parent`) + geometry |
| A label | `rig.meta.named` (never re-declare `name` on other schemas) |
| A group / folder | `rig.spatial.group`; children set `parent` to it |
| A reused drawing | `rig.spatial.instance` (`source`) - the `<use>` spelling |
| Which bounds cell sits at `position` | `rig.spatial.anchor` (`point`, optional `height`) - never axis inversion or transform pivot |
| Show / hide | `rig.render.visibility` (not on `rig.spatial.layer`) |
| Blend / opacity | `rig.render.blend` (not on `rig.pixel.layer`) |
| A light | `rig.render.light`; IBL is `rig.render.environment` (`hdri`: `asset_ref`) |
| A material | `rig.render.material`; a sprite is `rig.render.sprite` |
| Inline colour | `rig.paint.fill_stroke` (`fillRgba` / `strokeRgba` / `strokeWidth`) |
| Shared paint | `rig.paint.solid` or `gradient` entity, referenced by `rig.paint.fill` / `stroke`; swatch list is `paint.library` |
| Caps, joins, dash | `rig.paint.stroke_style` (not on `fill_stroke`) |
| Clip, mask, markers, pattern, filter | `rig.paint.clip` / `mask` / `markers` + `marker` / `pattern` / `filter` + `filter_step` |
| Layer list chrome | `rig.spatial.layer` (`order` is list order; sibling order is `relationship.order`) |
| Pickable thing | `rig.interact.selectable`; current pick is `rig.interact.selected` |
| Tags | `rig.meta.tags` |

Shapes: `rectangle`, `ellipse`, `line`, `polygon`, `regular_polygon`, `star`, `arc`, `ring`, `path`, `path3d`, `spline`, `spline3d`, `mesh`, `nurbs_surface`. Text colour is paint, not `rig.media.text`; canvas text is `rig.media.text`, on a contour `text_path`, `@font-face` is `font_face` ([layout-story.md](layout-story.md)).

## Guards

- Never carry both spellings for one slot (`rig.paint.fill` + `fill_stroke.fillRgba`, or stroke) - validator error.
- Rotation lives on `transform` only; rectangle `(x, y)` is the minimum corner (`+X`, `+Y`).
- Spatial documents require a root `rig.spatial.frame` (root-only, orthogonal axes, no defaults); non-spatial documents omit it.
- Mesh corners stay packed arrays. No `rig.geometry.vertex`, mesh edge table, `rig.spatial.scene`, `vertex.kind`, or `vertex` coords.
- Extents are non-negative where required (`rectangle` width/height < 0 fails validation).

## Ids in this slice

`rig.spatial.transform`, `rig.spatial.frame`, `rig.spatial.anchor`, `rig.spatial.relationship`, `rig.spatial.vertex`, `rig.spatial.group`, `rig.spatial.instance`, `rig.spatial.camera`, `rig.spatial.layer`, `rig.geometry.mesh`, `rig.geometry.path`, `rig.geometry.path3d`, `rig.geometry.rectangle`, `rig.geometry.ellipse`, `rig.geometry.line`, `rig.geometry.polygon`, `rig.geometry.regular_polygon`, `rig.geometry.star`, `rig.geometry.arc`, `rig.geometry.spline`, `rig.geometry.spline3d`, `rig.geometry.nurbs_surface`, `rig.geometry.ring`, `rig.paint.solid`, `rig.paint.gradient`, `rig.paint.fill_stroke`, `rig.paint.fill`, `rig.paint.stroke`, `rig.paint.stroke_style`, `rig.paint.library`, `rig.paint.brush`, `rig.paint.order`, `rig.paint.clip`, `rig.paint.mask`, `rig.paint.markers`, `rig.paint.marker`, `rig.paint.pattern`, `rig.paint.filter`, `rig.paint.filter_step`, `rig.meta.named`, `rig.meta.tags`, `rig.render.light`, `rig.render.environment`, `rig.render.material`, `rig.render.visibility`, `rig.render.blend`, `rig.render.sprite`, `rig.render.image_fit`, `rig.interact.selectable`, `rig.interact.selected`, `rig.media.asset_ref`, `rig.light.look`, `rig.pixel.canvas`, `rig.pixel.source`, `rig.pixel.layer`, `rig.pixel.raster`, `rig.pixel.palette`, `rig.pixel.tile_set`, `rig.pixel.tile_map`, `rig.pixel.effect_chain`, `rig.pixel.region`, `rig.pixel.mask_path`, `rig.pixel.composite`
