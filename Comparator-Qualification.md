<!-- Generated from docs/quality/comparator-protocol.md at db42d9f77c77f836968adb143b2cb6fc91af4d77. Do not edit the Wiki directly. -->

# Comparator and qualification protocol

> Retrieval mirror synchronized from Alpine `main` revision
> `db42d9f77c77f836968adb143b2cb6fc91af4d77`. The repository mdBook is canonical.

Alpine reports renderer-only, adaptation-only, framework, normalized-product,
and stock-product measurements separately. Every claim pins code, workload,
hardware, OS, display, power, thermal state, fonts, settings, and tool versions.

Correctness, lifecycle, accessibility, and residency invariants must be green
before a performance claim is eligible. Raw paired samples, randomized AB/BA
order, cold and warm separation, percentiles, effect sizes, confidence
intervals, and explicit invalidation reasons are retained. No universal
framework claim is inferred from editor-only evidence.

Canonical source: [comparator protocol](https://github.com/dbuddha/alpine-gpui/blob/db42d9f77c77f836968adb143b2cb6fc91af4d77/docs/quality/comparator-protocol.md)

---
Canonical path: `docs/quality/comparator-protocol.md`  
Tracking: [116](https://github.com/dbuddha/alpine-gpui/issues/116), [175](https://github.com/dbuddha/alpine-gpui/issues/175)
