# Event & Conference Website — Product Requirements

**Status:** Approved
**Author:** Waymaker
**Date:** 2026-03-03

## Problem Statement

Events live and die by attendance. Whether it's a tech conference, a community fundraiser, a music festival, or a corporate summit, the single most important job of the event website is to convert a curious visitor into a registered attendee. Every other channel — social media posts, email invitations, word of mouth — points back to one place: the event website.

Social media posts get buried in feeds within hours. Email forwards lose formatting and context. PDF flyers can't be updated when a speaker changes or a session time shifts. An event website is the single source of truth — always current, always accessible, always on-brand. It creates urgency with a countdown timer, showcases the speakers (the single biggest driver of registrations), lays out the schedule so attendees can plan, and provides a clear path to register.

Without a dedicated event website, organisers rely on Eventbrite listing pages or Facebook events — platforms that don't reflect the event's brand, can't be customised, and compete for attention with every other event on the platform. A purpose-built site says "this event is worth attending" before the visitor reads a single word.

## Goals

1. Create urgency — countdown timer and prominent date/location make the event feel imminent
2. Showcase speakers — names, credentials, and headshots drive registrations
3. Communicate the schedule — attendees need to know what happens and when
4. Convert visitors to registrations — clear, persistent CTA throughout the page
5. Provide logistics — venue, parking, hotels, transport so attendees can plan

## Non-Goals

- This is NOT a ticketing platform — registration links to external providers (Eventbrite, Humanitix, Luma)
- This is NOT a live streaming service — no video playback or virtual event hosting
- This is NOT a CMS — content is baked into the build, not managed through a dashboard
- This is NOT a social platform — no attendee profiles, networking features, or chat

## Sections

### Hero + Countdown

**Purpose:** Create urgency and excitement. The hero section must answer three questions in under 3 seconds: What is this event? When is it? Where is it? The countdown timer adds urgency — every second ticking down is a reminder that the event is approaching and tickets may sell out.

**Content Questions:**
- What is the event name?
- What is the date and time? (start and end, including timezone)
- Where is it? (venue name + city, or "Online" for virtual events)
- What is the event tagline or theme? (one line)
- Is there a hero image or event branding? (banner, key art, or photo from a previous year)

**Design Notes:** Full-width hero section. Large event name in a bold display font. Date, location, and tagline clearly visible. Countdown timer showing days, hours, minutes (and optionally seconds) until the event start. A prominent "Register Now" CTA button. Bold and energetic — the hero should make the visitor feel excited. If the event has brand colours, use them here. Dark background with vibrant accents works well for urgency.

---

### Speakers / Performers

**Purpose:** Names and credentials drive registrations. If the lineup is strong, this section does the selling. Attendees scan speaker lists to decide if the event is worth their time and money. Keynotes should be visually elevated above regular speakers.

**Content Questions:**
- Who are the speakers or performers?
- For each: name, title/role, company or affiliation, headshot photo, and a brief bio (2-3 sentences)
- Who are the keynote speakers vs. regular session speakers?

**Design Notes:** Speaker card grid — 3-4 columns on desktop, 1-2 on mobile. Circular or rounded-square headshots for consistency. Keynote speakers displayed larger or in a featured row above the main grid. Each card shows name, title, and company. Clicking a card expands to reveal the full bio (accordion, modal, or inline expansion). Keep bios short — this is a highlight reel, not a resume.

---

### Schedule / Agenda

**Purpose:** What happens and when. The schedule is the practical backbone of the event site — attendees use it to plan their day, decide which sessions to attend, and coordinate with colleagues. It must be scannable and clear.

**Content Questions:**
- What is the full event schedule? (time, session title, speaker, brief description for each)
- Is this a single-day or multi-day event?
- Are there different tracks or stages? (e.g. Main Stage, Workshop Room, Breakout Sessions)

**Design Notes:** Timeline or table layout — time on the left, session details on the right. For multi-day events, use tab navigation to switch between days. For multi-track events, show tracks as columns or filterable tabs. Each session row shows: time, title, speaker name, and a one-line description. The schedule should be scannable — attendees skim for sessions that interest them, they don't read every entry.

---

### Venue & Logistics

**Purpose:** Practical information that removes barriers to attendance. If someone has decided to attend, this section answers "How do I get there?" and "Where do I stay?" For online events, it explains the platform and access details.

**Content Questions:**
- What is the venue name and full address?
- Is there parking? (cost, nearby options)
- Are there nearby hotels? (recommendations, group rates)
- What public transport options serve the venue?
- For online events: what platform (Zoom, Hopin, etc.) and how do attendees access it?

**Design Notes:** Venue photo alongside an embedded map or map link. Logistics presented as an icon list — parking icon, hotel icon, train/bus icon — each with a brief note. For online events, replace the map with platform information and access instructions. Keep it practical and concise.

---

### Sponsors / Partners

**Purpose:** Acknowledge the organisations that make the event possible. Sponsors expect visibility proportional to their contribution. This section also adds credibility — well-known sponsors signal a quality event.

**Content Questions:**
- Who are the sponsors and partners?
- Do you have their logos? (high-resolution, preferably SVG or PNG with transparency)
- Are there sponsor tiers? (e.g. Platinum, Gold, Silver, or Presenting Partner, Supporting Partner)

**Design Notes:** Logo bar or tiered grid. Higher-tier sponsors get larger logos and appear first. All logos link to the sponsor's website (opens in new tab). For tiered sponsorship, use clear visual hierarchy — Platinum logos at 2x the size of Silver, for example. Grayscale logos with colour on hover is an elegant approach that maintains visual consistency.

---

### Registration / Tickets

**Purpose:** The conversion point. Every other section on the page exists to bring the visitor here. The registration section must be clear about what they're getting, what it costs, and how to sign up. Any friction here loses attendees.

**Content Questions:**
- Is the event free or paid?
- What ticket types are available? (e.g. General Admission, VIP, Student, Group)
- What does each ticket type include?
- What is the price for each tier?
- Is there early bird pricing? (if so, what's the deadline?)
- What external ticketing platform is used? (Eventbrite, Humanitix, Luma, Tito, etc.)
- What information is collected at registration? (name, email, company, dietary requirements, etc.)

**Design Notes:** Pricing cards — one card per ticket type, 2-3 columns on desktop. The most popular or recommended tier should be visually featured (larger, different colour, "Most Popular" badge). Each card shows: tier name, price, what's included (bullet list), and a CTA button. For early bird pricing, show the regular price with a strikethrough and the early bird price highlighted. If using an external platform, the CTA links out. If the event is free, a single "Register Free" button with a simple form (name + email) may be sufficient.

## Design Specification

| Token | Value |
|-------|-------|
| Colour Palette | Energetic and on-brand — use event brand colours if available. Dark backgrounds with vibrant accents (electric blue, coral, lime) for urgency. White text on dark. |
| Typography | Bold display font for the event name (e.g. Syne, Space Grotesk). Clean sans-serif for schedule and body text. Large headings throughout. |
| Mood | Energetic, urgent, professional. The site should make people excited to attend. |
| Layout | Full-width sections with bold colours. Countdown timer prominent. Schedule as a clear timeline. Sticky "Register" CTA visible at all times. |

## Content Requirements

What the user must provide:

- Event name, tagline or theme
- Event date, time (with timezone), and end date/time
- Location: venue name + address, or "Online" with platform details
- Hero image or event branding
- Speaker/performer list, each with: name, title, company, headshot photo, bio (2-3 sentences)
- Keynote designation for featured speakers
- Full schedule: time, session title, speaker, brief description per session
- Multi-day/multi-track structure (if applicable)
- Venue photo
- Logistics: parking, hotels, public transport details
- Sponsor/partner logos (with tier designation if applicable)
- Ticket types, prices, and what's included in each
- Early bird pricing and deadline (if applicable)
- External ticketing platform URL
- Registration fields required (name, email, etc.)

## Technical Requirements

- Single-page layout with smooth scroll navigation
- Semantic HTML: `nav`, `main`, `section`, `footer`
- Mobile-first responsive design (375px → 768px → 1024px+)
- Performance: compressed images, lazy loading, minimal JS
- Accessibility: proper heading hierarchy, alt text, colour contrast (WCAG AA)
- SEO: meta title + description, Open Graph tags, semantic markup
- JavaScript countdown timer that calculates days, hours, and minutes to the event date — updates every second, handles timezone correctly, shows "Event has started" or "Event has ended" when appropriate
- External ticketing platform links (Eventbrite, Humanitix, Luma, Tito) — open in new tab
- Schedule displayed as a responsive table or timeline — tab navigation for multi-day events, filterable for multi-track events
- Speaker grid with expandable bios (accordion or modal)
- Sticky "Register" CTA button visible during scroll (fixed position or appears on scroll past hero)
- `Event` structured data (schema.org) for SEO — includes name, date, location, description, offers (ticket prices)
- Map embed or link to Google Maps for the venue
- `tel:` and `mailto:` links for contact information

## Success Criteria

| Metric | Target |
|--------|--------|
| Mobile responsive | Works on 375px+ screens |
| Page load | < 3 seconds on 3G |
| Accessibility | WCAG AA compliant |
| SEO ready | Meta tags, semantic HTML, Event structured data |
| Build time (with AI) | < 30 minutes |
| Countdown accuracy | Timer matches event date/time within 1 second |
| Registration CTA | Visible within 1 scroll from any section |
| Schedule readability | All sessions scannable without horizontal scroll on mobile |
