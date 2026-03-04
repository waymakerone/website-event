# Event & Conference

A time-sensitive event website with speakers, schedule, venue info, and registration.

## Build Method

This blueprint supports two build paths:

| Path | Tool | How |
|------|------|-----|
| **IDE** | Claude Code, Cursor, Codex | Clone the template, follow the build prompt, deploy via `waymaker push` or Host |
| **Conversational** | Claude Desktop, Host Direct | Describe your business, AI builds + deploys via MCP `host_app_upload` |

Both paths produce the same output. The build prompt detects your environment and guides you accordingly.

## Documentation

| Folder | Contents |
|--------|----------|
| `docs/01-planning/product-requirements/` | PRD — sections, design spec, content requirements |
| `docs/02-working/prompts/active/` | Build prompt with YAML front matter |
| `docs/02-working/sessions/` | Session briefs as you build |
| `docs/03-knowledge/` | Patterns discovered during the build |

## Build Phases

| Phase | Prompt | Status |
|-------|--------|--------|
| 1 — Build Website | `docs/02-working/prompts/active/phase-1-build-website.md` | todo |

## Sections Quick Reference

| ID | Name | Purpose |
|----|------|---------|
| hero | Hero + Countdown | Event name, date, location, and countdown timer |
| speakers | Speakers/Performers | Headshots, names, titles, and bios |
| schedule | Schedule/Agenda | Time-based session listing, filterable by track or day |
| venue | Venue & Logistics | Location, map, parking, transport, accommodation |
| sponsors | Sponsors/Partners | Tiered logo display for event sponsors |
| registration | Registration/Tickets | Ticket types, pricing, and registration form or link |

## Design Tokens

| Token | Value |
|-------|-------|
| Primary | Dark background |
| Text | White on dark |
| Accent | Vibrant — electric blue / coral / lime |
| Headings | Syne / Space Grotesk |
| Body | Clean sans-serif |
| Mood | Energetic, urgent, professional |

## Critical Rules

- Mobile-first responsive design
- Semantic HTML (`nav`, `main`, `section`, `footer`)
- Performance: compress images, lazy load, minimal JS
- Accessibility: proper heading hierarchy, alt text, colour contrast
- SEO: meta tags, structured data, semantic markup
- Single-page layout with smooth scroll navigation
- Countdown timer above the fold to create urgency
- "Register Now" CTA sticky or repeated every section
- Schedule must be scannable — time-based format, not paragraphs

## How to Build

1. Read the PRD: `docs/01-planning/product-requirements/website-event-prd.md`
2. Open the build prompt: `docs/02-working/prompts/active/phase-1-build-website.md`
3. Follow the instructions for your build path (IDE or Conversational)
4. Update the YAML `status` field as you go: `todo` -> `in-progress` -> `review` -> `done`

## Quick Reference

| What | How |
|------|-----|
| Dev server | Open `index.html` in browser (IDE path) |
| Deploy | `waymaker push` or MCP `host_app_upload` |
| Design spec | See PRD — Design Specification section |
| Content needed | See PRD — Content Requirements section |
