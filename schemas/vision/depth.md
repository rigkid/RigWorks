---
id: "rig.vision.depth"
maturity: "draft"
summary: "Authored monocular / neural depth estimation request. Format when present. Depth buffer is host cache."
fields:
  - name: "source"
    ref: "entity"
    required: true
    meaning: "Frame to read: a rig.pixel.canvas, raster, image rig.media.asset_ref, or video source"
  - name: "model"
    ref: "entity"
    meaning: "Optional. Entity carrying rig.vision.model (task depth). Absent = host default model"
    absent: "host default model"
  - name: "scale"
    type: "string"
    enum: ["relative", "metric"]
    meaning: "Optional. relative (affine / inverse-disparity depth) or metric (scene-unit depth). Absent = relative"
    absent: "relative"
  - name: "roi"
    ref: "entity"
    meaning: "Optional. Region of interest: a rig.geometry.rectangle entity for a static crop, or an upstream rig.vision.detect / pose entity. Absent = full source frame"
    absent: "full source frame"
  - name: "roiMargin"
    type: "number"
    minimum: 0
    meaning: "Optional. Fractional padding added around each side of the ROI box (0.25 pads to 1.5x). Absent = 0"
    absent: "0"
---
# `rig.vision.depth`

Authored monocular / neural depth estimation request. Format when present. Depth buffer is host cache.

| Field | Type | Meaning |
|-------|------|---------|
| `source` | entity | Frame to read: a [`rig.pixel.canvas`](../pixel/canvas.md), raster, image [`rig.media.asset_ref`](../media/asset-ref.md), or video source |
| `model` | entity | Optional. Entity carrying [`rig.vision.model`](model.md) (`task` `depth`). Absent = host default model |
| `scale` | enum | Optional. `relative` (inverse-disparity / affine depth) or `metric` (scene-unit depth). Absent = `relative` |
| `roi` | entity | Optional. Region of interest: a [`rig.geometry.rectangle`](../geometry/rectangle.md) entity for a static crop, or an upstream [`rig.vision.detect`](detect.md) / [`pose`](pose.md) entity. Absent = full source frame |
| `roiMargin` | float | Optional. Fractional padding added around each side of the ROI box (`0.25` pads to 1.5x). Absent = `0` |

This is an ML inference request over an RGB frame - distinct from [`rig.sensor.depth`](../sensor/depth.md), which describes a physical or simulated depth sensor. Compose [`rig.spatial.camera`](../spatial/camera.md) and [`rig.spatial.transform`](../spatial/transform.md) when a host needs camera intrinsics to unproject depth to 3D.

The dense depth map stays in the host keyed by a frame id - it does not travel in the document.
