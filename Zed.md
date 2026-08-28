<!-- Generated from docs/case-studies/zed-editor.md at e1788d7085e79afe92cf246e068d07763c77a16f. Do not edit the Wiki directly. -->

# Zed and GPUI findings

> Retrieval mirror synchronized from Alpine `main` revision
> `e1788d7085e79afe92cf246e068d07763c77a16f`. The repository mdBook is canonical.

Alpine retains Zed's useful patterns: demand-driven invalidation, explicit
layout/prepaint/paint phases, visible-range work, current and previous frame
text-layout reuse, primitive batching, bounded buffers, removable atlas
entries, and source-isolated comparator instrumentation.

Alpine deliberately excludes collaboration clocks and histories, multiplayer,
cloud services, hosted AI, telemetry, remote development, and extension-host
weight. GPUI compatibility is not an Alpine product architecture goal.

Canonical source: [Zed editor case study](https://github.com/dbuddha/alpine-gpui/blob/e1788d7085e79afe92cf246e068d07763c77a16f/docs/case-studies/zed-editor.md)

---
Canonical path: `docs/case-studies/zed-editor.md`  
Tracking: [113](https://github.com/dbuddha/alpine-gpui/issues/113), [175](https://github.com/dbuddha/alpine-gpui/issues/175)
