# Learning Hub

A personal archive of engineering topics I've asked Claude to teach me — each one a self-contained HTML lesson, all of them browsable together as an animated mind map.

**Live site:** https://mfathy234.github.io/learning-hub/

## Structure

- `index.html` — the mind map (radial knowledge graph, drag to pan, scroll to zoom, filter by keyword)
- `topics/<slug>.html` — one lesson per topic, single file, works offline via `file://`
- `CLAUDE.md` / `PRODUCT.md` / `DESIGN.md` — operating manual and design system for future lessons

## Adding a lesson

1. Write `topics/<slug>.html` (copy an existing page for the shared styles + theme toggle).
2. Push one entry to the `TOPICS` array in `index.html` — slug, title, one-line summary, category, date, optional `links` to related topics.

That's it. Nothing else touches when adding a topic; the map renders from data.
