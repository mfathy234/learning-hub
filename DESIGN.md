# Design

Visual system for the Learning Hub. All values OKLCH. Dark is the default theme; light is a first-class alternative. Every page is a self-contained HTML file (inline CSS/JS, system fonts) that works from `file://`.

## Color

Strategy: **Restrained** — graphite neutrals tinted faintly toward the brand hue (110°), one moss-green accent doing all the identity work, terracotta as a rare counterpoint (warnings / "watch out" callouts only).

### Dark (default, `:root` / `[data-theme="dark"]`)

| Token | Value | Use |
|---|---|---|
| `--bg` | `oklch(0.155 0.008 110)` | page background |
| `--surface` | `oklch(0.195 0.010 110)` | panels, code blocks |
| `--surface-2` | `oklch(0.24 0.012 110)` | hover, raised elements |
| `--line` | `oklch(0.32 0.015 110)` | borders, map edges |
| `--ink` | `oklch(0.93 0.010 110)` | body text |
| `--ink-muted` | `oklch(0.72 0.020 110)` | secondary text |
| `--accent` | `oklch(0.80 0.145 115)` | links, active nodes, highlights |
| `--accent-ink` | `oklch(0.20 0.02 115)` | text on accent fills |
| `--warn` | `oklch(0.72 0.115 45)` | terracotta — caution callouts |

### Light (`[data-theme="light"]` and `prefers-color-scheme: light` fallback)

| Token | Value | Use |
|---|---|---|
| `--bg` | `oklch(1 0 0)` | pure white |
| `--surface` | `oklch(0.965 0.004 110)` | panels, code blocks |
| `--surface-2` | `oklch(0.93 0.006 110)` | hover |
| `--line` | `oklch(0.86 0.01 110)` | borders |
| `--ink` | `oklch(0.24 0.015 110)` | body text |
| `--ink-muted` | `oklch(0.46 0.02 110)` | secondary |
| `--accent` | `oklch(0.46 0.095 112)` | deep sun-cured olive |
| `--accent-ink` | `oklch(0.99 0 0)` | text on accent |
| `--warn` | `oklch(0.55 0.13 45)` | terracotta |

## Typography

One family: `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`. Code: `ui-monospace, "Cascadia Code", Consolas, monospace`.

Fixed rem scale (1.2 ratio): 0.8125 / 0.9375 / 1 / 1.25 / 1.5625 / 1.9375 / 2.4rem. Lesson body 1rem/1.7, max-width 72ch. `text-wrap: balance` on h1–h3, `pretty` on prose. No display fonts, no fluid clamp headings.

## Components

- **Map node**: pill (topics) or circle (hub/categories); `--surface` fill, `--line` border; hover → `--surface-2` + accent border + soft accent glow; focus-visible ring in `--accent`. Ghost/planned nodes: dashed border, muted, non-interactive.
- **Lesson page**: sticky mini-TOC (wide screens), breadcrumb back to map, callout blocks (`note` accent-tinted, `warn` terracotta-tinted — full 1px border + tinted bg, never a side stripe), comparison tables, code blocks with hand-marked `<span>` token classes (`k` keyword, `t` type, `s` string, `c` comment, `f` function — colored via tokens).
- **Theme toggle**: top-right icon button, persists to `localStorage("learning-theme")`, stamps `data-theme` on `<html>`.

## Motion

- Map: edges draw in once (stroke-dashoffset, 600–900ms ease-out-quint, slight stagger); nodes fade/scale in; idle drift ≤3px amplitude sine per node via rAF; pan/zoom with eased wheel zoom.
- Lessons: content visible by default; only subtle 200ms fades on TOC-active state and hovers. No orchestrated page-load choreography on lesson pages.
- `prefers-reduced-motion: reduce`: no drift, no draw-in — everything instant/static. Non-negotiable.

## Layout

- Map: full-viewport canvas, top-left title, top-right controls (search, theme), bottom-left hint line.
- Lesson: single centered column (72ch) with TOC rail at ≥1100px; TOC collapses away below.
- Z-scale: map edges 0 < nodes 1 < header/controls 10 < tooltip 20.
