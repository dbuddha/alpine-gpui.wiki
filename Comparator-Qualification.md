<!-- Generated from docs/quality/comparator-protocol.md at 4292ce9cc4b63edf23988d3e988ebe40d6d910c9. Do not edit the Wiki directly. -->

# Comparator and qualification protocol

> Retrieval mirror synchronized from Alpine `main` revision
> `4292ce9cc4b63edf23988d3e988ebe40d6d910c9`. The repository mdBook is canonical.

Alpine reports renderer-only, adaptation-only, framework, normalized-product,
and stock-product measurements separately. Every claim pins code, workload,
hardware, OS, display, power, thermal state, fonts, settings, and tool versions.

Correctness, lifecycle, accessibility, and residency invariants must be green
before a performance claim is eligible. Raw paired samples, randomized AB/BA
order, cold and warm separation, percentiles, effect sizes, confidence
intervals, and explicit invalidation reasons are retained. No universal
framework claim is inferred from editor-only evidence.

Canonical source: [comparator protocol](https://github.com/dbuddha/alpine-gpui/blob/4292ce9cc4b63edf23988d3e988ebe40d6d910c9/docs/quality/comparator-protocol.md)

---
Canonical path: `docs/quality/comparator-protocol.md`  
Tracking: [116](https://github.com/dbuddha/alpine-gpui/issues/116), [175](https://github.com/dbuddha/alpine-gpui/issues/175)
