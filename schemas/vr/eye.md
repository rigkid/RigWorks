---
id: "rig.vr.eye"
maturity: "draft"
summary: "One eye of a stereo view. Format when present."
fields:
  - name: "side"
    type: "string"
    enum: ["left","right"]
    required: true
    meaning: "left, right"
  - name: "headset"
    ref: "entity"
    meaning: "Optional. rig.vr.headset. Absent = the player's only headset"
    absent: "the player's only headset"
---
# `rig.vr.eye`

One eye of a stereo view. Format when present.

Projection is [`rig.spatial.camera`](../spatial/camera.md). Pose is [`rig.spatial.transform`](../spatial/transform.md), parented to the head [`rig.vr.tracker`](tracker.md) with [`rig.spatial.relationship`](../spatial/relationship.md). Off-axis frustums use the camera's `leftDegrees` / `rightDegrees` / `upDegrees` / `downDegrees`.

| Field | Type | Meaning |
|-------|------|---------|
| `side` | enum | `left`, `right` |
| `headset` | entity | Optional. [`rig.vr.headset`](headset.md). Absent = the player's only headset |

Left is `-right` from the head in the root [`rig.spatial.frame`](../spatial/frame.md). The eye looks along local `+forward`.

A depth image on this view is [`rig.sensor.depth`](../sensor/depth.md) on the same entity. The depth buffer stays in the host.
