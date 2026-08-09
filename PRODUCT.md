# Product

## Register

product

## Users

One user: Mohamed, a senior .NET backend engineer at Microtec (multi-tenant ERP — Platforms / InfrastructureServices / Microtec.Packages repos). He asks Claude to teach him a new topic, then browses the accumulated lessons later — usually at night, on a large monitor, in dark surroundings. The job: recall and connect what he has learned, and find the lesson that applies to the problem in front of him.

## Product Purpose

A personal learning hub. Every topic Claude teaches becomes a self-contained HTML lesson page in `topics/`, and `index.html` is an animated mind map that shows all lessons as a connected knowledge graph. Success = opening `index.html` months from now and instantly seeing the shape of everything learned, with one click to any lesson. Everything must work offline from `file://` — no CDNs, no server, no build step.

## Brand Personality

Quiet, precise, alive. A field notebook in a dark lab — moss-green phosphor on graphite. The map should feel like a living organism that grows a node each time something is learned; the lessons should read like excellent engineering documentation, not marketing.

## Anti-references

- Corporate LMS / course-platform look (progress bars, badges, certificates).
- SaaS-landing-page grammar: hero metrics, gradient text, glass cards, eyebrow kickers.
- Mind-map tools that look like whiteboard clipart (bubbly ovals, rainbow branches).

## Design Principles

1. **The graph is the interface** — navigation happens on the map; lists are secondary.
2. **Lessons are documents, not slides** — long-form, dense, readable at 65–75ch, code-first.
3. **Every lesson lands in Mohamed's stack** — abstract theory always ends in "here is where this fits in Microtec Platforms."
4. **Grows gracefully** — the design must look intentional with 1 topic and with 60.
5. **Offline and durable** — single-file pages, system fonts, no dependencies that rot.

## Accessibility & Inclusion

Dark theme default, light theme honored via `prefers-color-scheme` + toggle. Body text ≥4.5:1 in both themes. Full `prefers-reduced-motion` alternatives (static map, instant transitions). Keyboard: map nodes focusable and Enter-activatable.
