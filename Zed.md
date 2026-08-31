<!-- Generated from docs/case-studies/zed-editor.md at 667d5b47d8f391409c1a8e522de10494a77b37dd. Do not edit the Wiki directly. -->

# Zed and GPUI findings

> Retrieval mirror synchronized from Alpine `main` revision
> `667d5b47d8f391409c1a8e522de10494a77b37dd`. The repository mdBook is canonical.

Alpine retains Zed's useful patterns: demand-driven invalidation, explicit
layout/prepaint/paint phases, visible-range work, current and previous frame
text-layout reuse, primitive batching, bounded buffers, removable atlas
entries, and source-isolated comparator instrumentation.

Alpine deliberately excludes collaboration clocks and histories, multiplayer,
cloud services, hosted AI, telemetry, remote development, and extension-host
weight. GPUI compatibility is not an Alpine product architecture goal.

Canonical source: [Zed editor case study](https://github.com/dbuddha/alpine-gpui/blob/667d5b47d8f391409c1a8e522de10494a77b37dd/docs/case-studies/zed-editor.md)

---
Canonical path: `docs/case-studies/zed-editor.md`  
Tracking: [113](https://github.com/dbuddha/alpine-gpui/issues/113), [175](https://github.com/dbuddha/alpine-gpui/issues/175)
