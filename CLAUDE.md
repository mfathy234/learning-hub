# CLAUDE.md — Learning Hub

This is Mohamed's **personal learning project**. Each session he asks Claude to teach him a new engineering topic. Every topic becomes a permanent, self-contained lesson page, and all lessons are browsable together in an animated mind map (`index.html`). This file is the operating manual — follow it exactly when adding or editing lessons.

## Who is learning, and against what stack

Mohamed is a senior .NET backend engineer at **Microtec** (multi-tenant SaaS ERP). Every lesson MUST end by grounding the topic in this real stack — never leave a topic abstract.

The Microtec ecosystem (three sibling Azure DevOps repos, org `MicrotecEgypt`):

| Repo | Local path | Role |
|---|---|---|
| **Platforms** | `C:\Users\tuy_2\Desktop\Work\Platforms` | Main multi-tenant ERP — AppsPortal (Accounting/Inventory/HR), BusinessOwners, Integration, YARP Gateway (`:14164`), Auth. Consumes the packages + calls InfrastructureServices via `*.Client` packages. |
| **InfrastructureServices** | `C:\Users\tuy_2\Desktop\Work\InfrastructureServices` | Cross-cutting microservices — Attachments (`:2030`), Notifications (`:2031`), Templates (`:2036`), Reporting. |
| **MicrotePackages** | `C:\Users\tuy_2\Desktop\Work\MicrotePackages` | Source of the ~31 shared `Microtec.*` NuGet packages (Domain, Contracts, Persistence, Messaging, Web.Core/Hosting, Keycloak, `*.Client`/`*.Contracts`, …). Versioned `1.0.0.<AzureBuildId>` on a private feed. |

Stack facts to tailor lessons to: **.NET 8** (packages repo moving to .NET 10 / EF Core 10), Clean Architecture + vertical slices, **CQRS with MediatR**, EF Core + repository/UoW + multi-tenant global query filters, **Keycloak** (JWT), **Redis**, **RabbitMQ + MassTransit** (integration events), **YARP** reverse proxy, Serilog + Seq, OpenTelemetry, Hangfire, QuestPDF, Blazor WASM admin clients, SQL Server, Docker, Azure DevOps CI. Service-to-service today = sync HTTP via typed `*.Client` packages + async RabbitMQ events. Each repo's own `CLAUDE.md` has deep detail — read `Platforms\CLAUDE.md` and `MicrotePackages\CLAUDE.md` when a lesson needs precise code references.

## Project structure

```
Learning/
├── CLAUDE.md      # this file — how to add lessons
├── PRODUCT.md     # who/why (impeccable design context)
├── DESIGN.md      # visual system: tokens, components, motion — FOLLOW IT
├── index.html     # THE MIND MAP — browsable graph of all lessons
└── topics/
    └── grpc.html  # one self-contained lesson page per topic
```

## The contract for every new lesson

When Mohamed says "teach me X":

1. **Teach in chat first** — a clear, conversational explanation with the TLDR up front.
2. **Write `topics/<slug>.html`** — the permanent lesson document:
   - Self-contained single file: inline CSS/JS, system fonts, **no CDN, no fetch, no build step** — must work opened directly via `file://`.
   - Copy the `<head>` styles + theme toggle + breadcrumb pattern from an existing topic page (e.g. `topics/grpc.html`) so all lessons share one design. Tokens and component rules live in `DESIGN.md`.
   - Structure: title + one-paragraph TLDR → concepts (with diagrams/tables where they help) → **"Where this fits in Microtec"** section with concrete, copy-pasteable C#/.NET code against the real projects → pitfalls/watch-outs (terracotta `warn` callouts) → a short "further reading" list.
   - Depth bar: excellent internal engineering documentation. Not a blog post, not slides.
3. **Register the topic in `index.html`** — add one entry to the `TOPICS` array (slug, title, one-line summary, category, date, optional `links` to related topic slugs). Do NOT restructure the map code for a new topic; it renders from data.
   - Categories are created implicitly by first use. Existing set: `Communication`, `Architecture`, `Data & Persistence`, `Security`, `Operations`, `.NET Internals`. Reuse before inventing.
4. Nothing else. No README per topic, no duplicate markdown copy — the HTML page is the single source of truth.

## Rules

- **Never delete or rewrite an existing lesson** unless explicitly asked — lessons are an archive. Corrections: edit in place, append an "Updated YYYY-MM-DD" note near the title.
- **Design discipline**: respect `DESIGN.md` (dark default + light theme, contrast ≥4.5:1, `prefers-reduced-motion` alternatives, no gradient text / side-stripe borders / glassmorphism). The `impeccable` skill was used to establish this system — invoke it again for significant UI work on the hub itself.
- **Verify in browser** when changing `index.html`: open it (file://) and confirm the map renders, animates, and every node's link resolves.
- This folder is not a git repo and holds no company secrets — lesson code samples must use placeholder URLs/credentials, never real ones from the work repos.
- Dates: today's real date on every lesson (`data-date` + visible).

## Current topics

| Slug | Title | Category | Added |
|---|---|---|---|
| `grpc` | gRPC — service-to-service communication | Communication | 2026-07-23 |
| `service-mesh` | Service Mesh — data/control plane, mTLS, traffic management | Communication | 2026-07-23 |
| `service-discovery` | Service Discovery — registries, client/server-side, .NET options | Communication | 2026-07-23 |
| `sidecar` | Sidecar Pattern — proxy/ambassador/adapter/agent, library vs sidecar | Architecture | 2026-07-23 |

Keep this table in sync when adding topics (it's the greppable index for sessions; the map is the browsable one).
