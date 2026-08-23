<!-- Generated from docs/case-studies/zed-editor.md at d8143cbc896759a5c5bdd8666250c81a2e409e28. Do not edit the Wiki directly. -->

# Zed and GPUI findings

> Retrieval mirror synchronized from Alpine `main` revision
> `d8143cbc896759a5c5bdd8666250c81a2e409e28`. The repository mdBook is canonical.

Alpine retains Zed's useful patterns: demand-driven invalidation, explicit
layout/prepaint/paint phases, visible-range work, current and previous frame
text-layout reuse, primitive batching, bounded buffers, removable atlas
entries, and source-isolated comparator instrumentation.

Alpine deliberately excludes collaboration clocks and histories, multiplayer,
cloud services, hosted AI, telemetry, remote development, and extension-host
weight. GPUI compatibility is not an Alpine product architecture goal.

Canonical source: [Zed editor case study](https://github.com/dbuddha/alpine-gpui/blob/d8143cbc896759a5c5bdd8666250c81a2e409e28/docs/case-studies/zed-editor.md)

---
Canonical path: `docs/case-studies/zed-editor.md`  
Tracking: [113](https://github.com/dbuddha/alpine-gpui/issues/113), [175](https://github.com/dbuddha/alpine-gpui/issues/175)
