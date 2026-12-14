---
id: "rig.vision.pose"
maturity: "draft"
summary: "Authored pose / keypoints request. Format when present. Keypoints are host cache."
fields:
  - name: "source"
    ref: "entity"
    required: true
    meaning: "Frame to read: a rig.pixel.canvas, raster, image rig.media.asset_ref, or video source"
  - name: "model"
    ref: "entity"
    meaning: "Optional. Entity carrying rig.vision.model. Absent = host default model"
    absent: "host default model"
  - name: "target"
    type: "string"
    enum: ["body", "face", "hand"]
    meaning: "Optional. Subject landmark topology hint (body skeleton, face landmarks / mesh, or hand landmarks). Absent = body"
    absent: "body"
  - name: "scoreThreshold"
    ref: "float"
    meaning: "Optional. Minimum score 0-1. Absent = 0.5"
    absent: "0.5"
  - name: "maxResults"
    type: "integer"
    minimum: 1
    meaning: "Optional. Cap on returned poses. Absent = 16"
    absent: "16"
  - name: "roi"
    ref: "entity"
    meaning: "Optional. Region of interest: a rig.geometry.rectangle entity for a static crop, or an upstream rig.vision.detect / pose entity for per-box cascade (for example face detect into face landmarks). Absent = full source frame"
    absent: "full source frame"
  - name: "roiMargin"
    type: "number"
    minimum: 0
    meaning: "Optional. Fractional padding added around each side of the ROI box (0.25 pads to 1.5x). Absent = 0"
    absent: "0"
---
# `rig.vision.pose`

Authored pose / keypoints request. Format when present. Keypoints are host cache.

| Field | Type | Meaning |
|-------|------|---------|
| `source` | entity | Frame to read: a [`rig.pixel.canvas`](../pixel/canvas.md), raster, image [`rig.media.asset_ref`](../media/asset-ref.md), or video source |
| `model` | entity | Optional. Entity carrying [`rig.vision.model`](model.md). Absent = host default model |
| `target` | enum | Optional. `body`, `face`, or `hand` landmark topology hint. Absent = `body` |
| `scoreThreshold` | float | Optional. Minimum score 0-1. Absent = 0.5 |
| `maxResults` | int | Optional. Cap on returned poses. Absent = 16 |
| `roi` | entity | Optional. Region of interest: a [`rig.geometry.rectangle`](../geometry/rectangle.md) entity for a static crop, or an upstream [`rig.vision.detect`](detect.md) / `pose` entity for per-box cascade (for example face detect into 468-point face landmarks). Absent = full source frame |
| `roiMargin` | float | Optional. Fractional padding added around each side of the ROI box (`0.25` pads to 1.5x). Absent = `0` |

This describes the request, not its results. Keypoint lists (body skeletons, face landmarks, hand keypoints) stay in the host, capped by `maxResults` and keyed by a frame id. A static frozen face or body mesh baked into a document stays [`rig.geometry.mesh`](../geometry/mesh.md).
