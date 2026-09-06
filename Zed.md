<!-- Generated from docs/case-studies/zed-editor.md at 48cbdea092ccf06567206b0452c5f074ae6eb0ed. Do not edit the Wiki directly. -->

# Zed and GPUI findings

> Retrieval mirror synchronized from Alpine `main` revision
> `48cbdea092ccf06567206b0452c5f074ae6eb0ed`. The repository mdBook is canonical.

Alpine retains Zed's useful patterns: demand-driven invalidation, explicit
layout/prepaint/paint phases, visible-range work, current and previous frame
text-layout reuse, primitive batching, bounded buffers, removable atlas
entries, and source-isolated comparator instrumentation.

Alpine deliberately excludes collaboration clocks and histories, multiplayer,
cloud services, hosted AI, telemetry, remote development, and extension-host
weight. GPUI compatibility is not an Alpine product architecture goal.

Canonical source: [Zed editor case study](https://github.com/dbuddha/alpine-gpui/blob/48cbdea092ccf06567206b0452c5f074ae6eb0ed/docs/case-studies/zed-editor.md)

---
Canonical path: `docs/case-studies/zed-editor.md`  
Tracking: [113](https://github.com/dbuddha/alpine-gpui/issues/113), [175](https://github.com/dbuddha/alpine-gpui/issues/175)
