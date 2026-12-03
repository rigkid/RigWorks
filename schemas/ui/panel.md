---
id: "rig.ui.panel"
maturity: "stable"
summary: "Portable **tool surface** - a window/panel of controls that any UI pack can redraw. Labels compose rig.meta.named - do not re-declare name here."
topJson: "{\"description\":\"Portable tool or HUD surface. role is a stable id; surface absent = tool. Dock/chrome is fulfillment.\"}"
fields:
  - name: "role"
    ref: "string"
    meaning: "Optional. Stable id (e.g. led.install, mod.lfo, play.hud) so another host can find or merge the surface"
  - name: "surface"
    type: "string"
    enum: ["tool","hud"]
    meaning: "Optional. tool or hud; absent = tool"
    absent: "tool"
  - name: "order"
    ref: "int"
    meaning: "Optional. Sort key among sibling panels; absent = 0"
    absent: "0"
  - name: "visible"
    ref: "bool"
    meaning: "Optional. Whether the panel is shown; absent = true"
    absent: "true"
  - name: "preferredWidth"
    ref: "float"
    meaning: "Optional. Advisory width hint in the root rig.spatial.frame unit (or host UI pixels when no spatial frame exists); hosts may ignore"
  - name: "preferredHeight"
    ref: "float"
    meaning: "Optional. Advisory height hint; hosts may ignore"
---
# `rig.ui.panel`

Portable **tool surface** - a window/panel of controls that any UI pack can redraw. Labels compose [`rig.meta.named`](../meta/named.md) - do not re-declare `name` here.

| Field | Type | Meaning |
|-------|------|---------|
| `role` | string | Optional. Stable id (e.g. `led.install`, `mod.lfo`, `play.hud`) so another host can find or merge the surface |
| `surface` | enum | Optional. `tool` or `hud`; absent = `tool` |
| `order` | int | Optional. Sort key among sibling panels; absent = 0 |
| `visible` | bool | Optional. Whether the panel is shown; absent = true |
| `preferredWidth` | float | Optional. Advisory width hint in the root [`rig.spatial.frame`](../spatial/frame.md) `unit` (or host UI pixels when no spatial frame exists); hosts may ignore |
| `preferredHeight` | float | Optional. Advisory height hint; hosts may ignore |

Controls, actions, and [`rig.ui.group`](group.md) reference this entity via their `panel` field. `surface` `hud` is the same controls drawn as a play overlay. Layout chrome (docks, tabs, ESP page shells, toolkit window flags) is fulfillment - not this schema.

A host that implements six schemas and ignores the rest may still ship a panel over the fields it understands. Ship what you support.
