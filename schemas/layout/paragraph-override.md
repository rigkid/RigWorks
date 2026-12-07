---
id: "rig.layout.paragraph_override"
maturity: "fulfillment"
summary: "Local paragraph formatting that replaces fields of the applied style. Format when present."
fields:
  - name: "mask"
    type: "integer"
    required: true
    meaning: "Bit mask of overridden fields"
---
# `rig.layout.paragraph_override`

Local formatting on a `rig.story.paragraph`. The paragraph still names one style. Each set bit replaces that field of the resolved style when the host composes. Absent component means the paragraph matches its style.

This is fulfillment. It is not a second style, and it does not merge stories.
