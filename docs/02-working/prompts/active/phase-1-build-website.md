---
sync:
  type: doc
  layer: Website — Event & Conference
build:
  status: todo
  phase: 1
  priority: P0
  depends_on: []
  started_at: null
  completed_at: null
---

# Phase 1: Build Event & Conference Website

**Goal:** A complete, deployed event website with all sections — hero + countdown, speakers/performers, schedule/agenda, venue & logistics, sponsors/partners, registration/tickets. Mobile-first, semantic HTML, performance-optimised.

**PRD Reference:** `docs/01-planning/product-requirements/website-event-prd.md`

---

## Build Path Detection

Detect your environment:

- **IDE Path** (Claude Code, Cursor, Codex) — you have filesystem access, can create files, run dev servers
- **Conversational Path** (Claude Desktop, Host Direct) — you have MCP tools, build in conversation, deploy via `host_app_upload`

Both paths produce the same output — a deployed website. Follow the instructions for your environment below.

---

## IDE Path

### 1. Project Setup

Create a single-page website project:

```
website-event/
├── index.html
├── styles.css
├── script.js
└── assets/
    ├── speakers/          # Speaker/performer headshots
    ├── sponsors/          # Sponsor logos (SVG preferred)
    ├── venue/             # Venue photos
    └── favicon.svg
```

### 2. HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="[Event Name] — [Date] at [Venue/Online]. [One-line description]. Register now.">
  <title>[Event Name] — [Date] | [Location]</title>
  <link rel="icon" href="assets/favicon.svg" type="image/svg+xml">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@600;700;800&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css">

  <!-- Structured Data: Event -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Event",
    "name": "[Event Name]",
    "description": "[Event description]",
    "startDate": "[ISO 8601 datetime]",
    "endDate": "[ISO 8601 datetime]",
    "eventStatus": "https://schema.org/EventScheduled",
    "eventAttendanceMode": "https://schema.org/OfflineEventAttendanceMode",
    "location": {
      "@type": "Place",
      "name": "[Venue Name]",
      "address": {
        "@type": "PostalAddress",
        "streetAddress": "[Street]",
        "addressLocality": "[City]",
        "addressRegion": "[State]",
        "postalCode": "[Postcode]",
        "addressCountry": "[Country]"
      }
    },
    "organizer": {
      "@type": "Organization",
      "name": "[Organizer Name]",
      "url": "[Organizer URL]"
    },
    "offers": {
      "@type": "Offer",
      "url": "[Registration URL]",
      "price": "[Price or 0 for free]",
      "priceCurrency": "[Currency code]",
      "availability": "https://schema.org/InStock",
      "validFrom": "[Ticket sale start date ISO]"
    },
    "performer": [
      {
        "@type": "Person",
        "name": "[Speaker Name]"
      }
    ],
    "image": "[Event hero image URL]"
  }
  </script>
</head>
<body>
  <nav id="navbar"><!-- Sticky nav with event name + Register CTA --></nav>
  <main>
    <section id="hero"><!-- Event name, date, location, countdown, Register CTA --></section>
    <section id="speakers"><!-- Speaker/performer grid --></section>
    <section id="schedule"><!-- Multi-day schedule with tabs --></section>
    <section id="venue"><!-- Venue details, map, logistics --></section>
    <section id="tickets"><!-- Pricing cards for ticket tiers --></section>
    <section id="sponsors"><!-- Sponsor logos by tier --></section>
  </main>
  <footer><!-- Organizer info, links, social --></footer>

  <!-- Sticky Register CTA bar (mobile) -->
  <div id="sticky-cta" class="sticky-cta" hidden>
    <a href="#tickets" class="btn btn-accent">Register Now</a>
  </div>

  <script src="script.js"></script>
</body>
</html>
```

### 3. Build Sections

#### 3.1 Navigation

Dark, minimal nav. Event name on left, links + Register CTA on right.

```html
<nav id="navbar" class="navbar">
  <div class="nav-inner container">
    <a href="#hero" class="nav-logo">[Event Name]</a>
    <button class="nav-toggle" aria-label="Toggle menu" aria-expanded="false">
      <span class="hamburger"></span>
    </button>
    <ul class="nav-links">
      <li><a href="#speakers">Speakers</a></li>
      <li><a href="#schedule">Schedule</a></li>
      <li><a href="#venue">Venue</a></li>
      <li><a href="#tickets">Tickets</a></li>
      <li><a href="#sponsors">Sponsors</a></li>
      <li><a href="#tickets" class="nav-cta btn btn-accent">Register Now</a></li>
    </ul>
  </div>
</nav>
```

#### 3.2 Hero + Countdown

Full viewport hero with dark background, event details, and a live countdown timer.

```html
<section id="hero" class="hero">
  <div class="hero-bg">
    <!-- Optional: background image with dark overlay -->
  </div>
  <div class="container hero-content">
    <p class="hero-eyebrow">[Event Type] — [City or Online]</p>
    <h1 class="hero-title">[Event Name]</h1>
    <p class="hero-date">[Full Date] &middot; [Time] &middot; [Venue or Online]</p>
    <p class="hero-subtitle">[One-line event description or tagline]</p>

    <!-- Countdown Timer -->
    <div class="countdown" aria-label="Time until event" data-event-date="[ISO 8601 datetime]">
      <div class="countdown-unit">
        <span class="countdown-value" id="countdown-days">00</span>
        <span class="countdown-label">Days</span>
      </div>
      <div class="countdown-unit">
        <span class="countdown-value" id="countdown-hours">00</span>
        <span class="countdown-label">Hours</span>
      </div>
      <div class="countdown-unit">
        <span class="countdown-value" id="countdown-minutes">00</span>
        <span class="countdown-label">Minutes</span>
      </div>
      <div class="countdown-unit">
        <span class="countdown-value" id="countdown-seconds">00</span>
        <span class="countdown-label">Seconds</span>
      </div>
    </div>

    <a href="#tickets" class="btn btn-accent btn-lg">Register Now</a>
  </div>
</section>
```

- Countdown calculates difference between `now` and `data-event-date`. Updates every second.
- When the event has passed, replace countdown with "Event has started" or "Event concluded."
- Large, glowing countdown numbers using the accent colour.

#### 3.3 Speakers / Performers

Grid of speaker cards with expandable bios.

```html
<section id="speakers" class="speakers">
  <div class="container">
    <h2 class="section-title">Speakers</h2>
    <p class="section-subtitle">Learn from industry leaders and practitioners.</p>

    <div class="speaker-grid">
      <article class="speaker-card">
        <div class="speaker-image">
          <img src="assets/speakers/speaker-1.jpg" alt="[Speaker Name]" loading="lazy">
        </div>
        <div class="speaker-info">
          <h3 class="speaker-name">[Speaker Name]</h3>
          <p class="speaker-title">[Title], [Company]</p>
          <button class="speaker-bio-toggle" aria-expanded="false" aria-controls="speaker-1-bio">
            Read Bio <span class="toggle-icon">+</span>
          </button>
          <div class="speaker-bio" id="speaker-1-bio" hidden>
            <p>[2-3 sentence speaker bio]</p>
          </div>
        </div>
      </article>
      <!-- Repeat for each speaker -->
    </div>
  </div>
</section>
```

- Grid: 1 column on mobile, 2 on tablet, 3-4 on desktop.
- Speaker photo is circular or rounded-square.
- Bio toggles open/closed. Only one bio open at a time (accordion pattern).
- On expand, button text changes to "Close Bio" and icon rotates.

#### 3.4 Schedule / Agenda

Multi-day tabbed schedule displayed as a timeline.

```html
<section id="schedule" class="schedule">
  <div class="container">
    <h2 class="section-title">Schedule</h2>

    <!-- Day Tabs (if multi-day) -->
    <div class="schedule-tabs" role="tablist" aria-label="Event days">
      <button class="schedule-tab active" role="tab" data-day="day-1" aria-selected="true">
        Day 1 — [Date]
      </button>
      <button class="schedule-tab" role="tab" data-day="day-2" aria-selected="false">
        Day 2 — [Date]
      </button>
      <!-- More days as needed -->
    </div>

    <!-- Day 1 Schedule -->
    <div class="schedule-day active" id="day-1" role="tabpanel">
      <div class="schedule-item">
        <div class="schedule-time">9:00 AM</div>
        <div class="schedule-details">
          <h3 class="schedule-session-title">Registration & Coffee</h3>
          <p class="schedule-session-desc">Doors open, grab your badge and a coffee.</p>
        </div>
      </div>
      <div class="schedule-item">
        <div class="schedule-time">9:30 AM</div>
        <div class="schedule-details">
          <h3 class="schedule-session-title">[Session Title]</h3>
          <p class="schedule-session-speaker">[Speaker Name] &middot; [Company]</p>
          <p class="schedule-session-desc">[Brief description of the session]</p>
        </div>
      </div>
      <!-- More schedule items -->
    </div>

    <!-- Day 2 Schedule (hidden by default) -->
    <div class="schedule-day" id="day-2" role="tabpanel" hidden>
      <!-- Day 2 sessions -->
    </div>
  </div>
</section>
```

- Timeline layout: time on the left, details on the right, connected by a vertical line.
- On mobile, stack time above details.
- Tabs switch visible day. Use `role="tabpanel"` and `aria-selected` correctly.
- Break sessions, lunches, and networking events are visually distinct (muted styling).

#### 3.5 Venue & Logistics

Two-column layout: venue photo/map + logistics details.

```html
<section id="venue" class="venue">
  <div class="container venue-grid">
    <div class="venue-image">
      <img src="assets/venue/venue-exterior.jpg" alt="[Venue Name] exterior" loading="lazy">
    </div>
    <div class="venue-details">
      <h2 class="section-title">Venue</h2>
      <h3 class="venue-name">[Venue Name]</h3>
      <address class="venue-address">
        [Street Address]<br>
        [City, State Postcode]<br>
        [Country]
      </address>

      <div class="venue-logistics">
        <div class="logistics-item">
          <h4>Getting There</h4>
          <p>[Public transport directions. Nearest station/stop.]</p>
        </div>
        <div class="logistics-item">
          <h4>Parking</h4>
          <p>[Parking details — on-site, nearby lots, costs]</p>
        </div>
        <div class="logistics-item">
          <h4>Accessibility</h4>
          <p>[Wheelchair access, hearing loops, other accommodations]</p>
        </div>
      </div>

      <a href="https://maps.google.com/?q=[encoded address]" target="_blank" rel="noopener" class="btn btn-outline">
        Open in Google Maps
      </a>
    </div>
  </div>
</section>
```

- For online events, replace venue section with "How to Join" — platform, login link, tech requirements.
- No embedded Google Maps iframe (performance hit). Link to Google Maps instead.

#### 3.6 Tickets / Registration

Pricing cards for each ticket tier. Links to external registration platform.

```html
<section id="tickets" class="tickets">
  <div class="container">
    <h2 class="section-title">Tickets</h2>
    <p class="section-subtitle">Secure your spot. Early bird pricing available until [date].</p>

    <div class="ticket-grid">
      <div class="ticket-card">
        <h3 class="ticket-name">General Admission</h3>
        <div class="ticket-price">
          <span class="price-amount">$[Price]</span>
          <span class="price-period">per person</span>
        </div>
        <ul class="ticket-features">
          <li>Access to all sessions</li>
          <li>Lunch and refreshments</li>
          <li>Event swag bag</li>
        </ul>
        <a href="[Registration URL]" target="_blank" rel="noopener" class="btn btn-accent btn-full">
          Register Now
        </a>
      </div>

      <div class="ticket-card ticket-featured">
        <div class="ticket-badge">Most Popular</div>
        <h3 class="ticket-name">VIP</h3>
        <div class="ticket-price">
          <span class="price-amount">$[Price]</span>
          <span class="price-period">per person</span>
        </div>
        <ul class="ticket-features">
          <li>Everything in General Admission</li>
          <li>Priority seating</li>
          <li>Speaker meet & greet</li>
          <li>Exclusive networking dinner</li>
        </ul>
        <a href="[Registration URL]" target="_blank" rel="noopener" class="btn btn-accent btn-full">
          Register Now
        </a>
      </div>

      <div class="ticket-card">
        <h3 class="ticket-name">Group (5+)</h3>
        <div class="ticket-price">
          <span class="price-amount">$[Price]</span>
          <span class="price-period">per person</span>
        </div>
        <ul class="ticket-features">
          <li>Everything in General Admission</li>
          <li>10% group discount</li>
          <li>Dedicated group seating</li>
        </ul>
        <a href="[Registration URL]" target="_blank" rel="noopener" class="btn btn-accent btn-full">
          Register Now
        </a>
      </div>
    </div>

    <p class="tickets-note">Free events: Registration is free but required. <a href="[Registration URL]">Register here</a>.</p>
  </div>
</section>
```

- Featured/recommended card has a highlighted border or badge.
- For free events, show a single "Register" card with "Free" pricing.
- Link to external platform (Eventbrite, Humanitix, Luma, etc.) — do not build a registration form.

#### 3.7 Sponsors / Partners

Sponsor logos grouped by tier.

```html
<section id="sponsors" class="sponsors">
  <div class="container">
    <h2 class="section-title">Sponsors & Partners</h2>

    <div class="sponsor-tier">
      <h3 class="tier-name">Platinum</h3>
      <div class="sponsor-logos sponsor-logos-lg">
        <a href="[Sponsor URL]" target="_blank" rel="noopener">
          <img src="assets/sponsors/sponsor-1.svg" alt="[Sponsor Name]" loading="lazy">
        </a>
        <!-- More platinum sponsors -->
      </div>
    </div>

    <div class="sponsor-tier">
      <h3 class="tier-name">Gold</h3>
      <div class="sponsor-logos sponsor-logos-md">
        <!-- Smaller logos -->
      </div>
    </div>

    <div class="sponsor-tier">
      <h3 class="tier-name">Community Partners</h3>
      <div class="sponsor-logos sponsor-logos-sm">
        <!-- Smallest logos -->
      </div>
    </div>
  </div>
</section>
```

- Tier sizes: Platinum = large logos, Gold = medium, Community = small.
- Logos in a flex-wrap row, centred, with consistent height per tier.
- SVG logos preferred for crisp rendering. Apply a `filter: grayscale(1)` with colour on hover for visual consistency.

#### 3.8 Footer

```html
<footer class="footer">
  <div class="container footer-inner">
    <div class="footer-brand">
      <p class="footer-event">[Event Name]</p>
      <p class="footer-org">Organised by [Organizer Name]</p>
    </div>
    <div class="footer-links">
      <a href="mailto:[email]">Contact</a>
      <a href="[Code of Conduct URL]">Code of Conduct</a>
      <a href="[Privacy Policy URL]">Privacy</a>
    </div>
    <div class="footer-social">
      <!-- Social links with SVG icons -->
    </div>
    <p class="footer-copy">&copy; [Year] [Organizer]. All rights reserved.</p>
  </div>
</footer>
```

### 4. CSS Architecture

Mobile-first with breakpoints at 768px and 1024px.

```css
/* ============================================
   Design Tokens
   ============================================ */
:root {
  /* Colours — Dark theme (default for events) */
  --color-primary: #ffffff;
  --color-background: #0a0a0a;
  --color-surface: #141414;
  --color-surface-alt: #1a1a1a;
  --color-text: #f0f0f0;
  --color-text-muted: #999999;
  --color-accent: #3b82f6;       /* Electric blue — or user's choice */
  --color-accent-hover: #2563eb;
  --color-accent-glow: rgba(59, 130, 246, 0.3);
  --color-border: #2a2a2a;

  /* Typography */
  --font-heading: 'Syne', sans-serif;
  --font-body: 'Inter', sans-serif;

  /* Spacing */
  --space-xs: 0.5rem;
  --space-sm: 1rem;
  --space-md: 2rem;
  --space-lg: 4rem;
  --space-xl: 6rem;
  --space-section: 8rem;

  /* Sizing */
  --container-max: 1200px;
  --nav-height: 64px;
  --border-radius: 8px;
  --border-radius-lg: 16px;

  /* Transitions */
  --transition-fast: 150ms ease;
  --transition-base: 300ms ease;
}

/* ============================================
   Reset & Base
   ============================================ */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; scroll-padding-top: var(--nav-height); }
body {
  font-family: var(--font-body);
  color: var(--color-text);
  background: var(--color-background);
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
}
img { max-width: 100%; height: auto; display: block; }
a { color: inherit; text-decoration: none; }
ul { list-style: none; }

.container {
  max-width: var(--container-max);
  margin: 0 auto;
  padding: 0 var(--space-sm);
}
@media (min-width: 768px) { .container { padding: 0 var(--space-md); } }

/* ============================================
   Key Patterns
   ============================================ */

section { padding: var(--space-xl) 0; }
@media (min-width: 768px) { section { padding: var(--space-section) 0; } }

.section-title {
  font-family: var(--font-heading);
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 800;
  text-align: center;
  margin-bottom: var(--space-xs);
}
.section-subtitle {
  text-align: center;
  color: var(--color-text-muted);
  margin-bottom: var(--space-lg);
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

/* Hero */
.hero {
  min-height: 100vh;
  display: flex; align-items: center; justify-content: center;
  text-align: center;
  position: relative;
}
.hero-title {
  font-family: var(--font-heading);
  font-size: clamp(2.5rem, 6vw, 5rem);
  font-weight: 800;
  line-height: 1.1;
  margin-bottom: var(--space-sm);
}

/* Countdown */
.countdown {
  display: flex; justify-content: center; gap: var(--space-md);
  margin: var(--space-lg) 0;
}
.countdown-unit { text-align: center; }
.countdown-value {
  display: block;
  font-family: var(--font-heading);
  font-size: clamp(2rem, 5vw, 4rem);
  font-weight: 800;
  color: var(--color-accent);
  text-shadow: 0 0 30px var(--color-accent-glow);
}
.countdown-label {
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--color-text-muted);
}

/* Speaker grid */
.speaker-grid {
  display: grid; grid-template-columns: 1fr; gap: var(--space-md);
}
@media (min-width: 768px) { .speaker-grid { grid-template-columns: repeat(2, 1fr); } }
@media (min-width: 1024px) { .speaker-grid { grid-template-columns: repeat(3, 1fr); } }

.speaker-card {
  background: var(--color-surface);
  border-radius: var(--border-radius-lg);
  overflow: hidden;
  text-align: center;
  padding: var(--space-md);
}
.speaker-image img {
  width: 120px; height: 120px;
  border-radius: 50%; object-fit: cover;
  margin: 0 auto var(--space-sm);
}

/* Schedule timeline */
.schedule-item {
  display: grid;
  grid-template-columns: 100px 1fr;
  gap: var(--space-sm);
  padding: var(--space-sm) 0;
  border-bottom: 1px solid var(--color-border);
}
@media (max-width: 767px) {
  .schedule-item { grid-template-columns: 1fr; }
}
.schedule-time {
  font-family: var(--font-heading);
  font-weight: 700;
  color: var(--color-accent);
  white-space: nowrap;
}

/* Schedule tabs */
.schedule-tabs {
  display: flex; justify-content: center; gap: var(--space-xs);
  margin-bottom: var(--space-md);
  flex-wrap: wrap;
}
.schedule-tab {
  padding: var(--space-xs) var(--space-sm);
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius);
  background: transparent;
  color: var(--color-text);
  font-family: var(--font-body);
  cursor: pointer;
  transition: all var(--transition-fast);
}
.schedule-tab.active {
  background: var(--color-accent);
  border-color: var(--color-accent);
  color: #fff;
}

/* Ticket cards */
.ticket-grid {
  display: grid; grid-template-columns: 1fr; gap: var(--space-md);
}
@media (min-width: 768px) { .ticket-grid { grid-template-columns: repeat(3, 1fr); } }

.ticket-card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius-lg);
  padding: var(--space-md);
  text-align: center;
  position: relative;
}
.ticket-featured {
  border-color: var(--color-accent);
  box-shadow: 0 0 30px var(--color-accent-glow);
}
.ticket-badge {
  position: absolute; top: -12px; left: 50%; transform: translateX(-50%);
  background: var(--color-accent); color: #fff;
  padding: 4px 16px; border-radius: 999px;
  font-size: 0.75rem; font-weight: 600; text-transform: uppercase;
}
.price-amount {
  font-family: var(--font-heading);
  font-size: 2.5rem; font-weight: 800;
  display: block;
}

/* Sponsor logos */
.sponsor-logos {
  display: flex; flex-wrap: wrap;
  justify-content: center; align-items: center;
  gap: var(--space-md);
}
.sponsor-logos img {
  filter: grayscale(1) brightness(0.7);
  transition: filter var(--transition-base);
}
.sponsor-logos img:hover { filter: grayscale(0) brightness(1); }
.sponsor-logos-lg img { height: 60px; }
.sponsor-logos-md img { height: 40px; }
.sponsor-logos-sm img { height: 30px; }

/* Sticky CTA bar (mobile) */
.sticky-cta {
  position: fixed; bottom: 0; left: 0; right: 0;
  background: var(--color-surface);
  border-top: 1px solid var(--color-border);
  padding: var(--space-sm);
  text-align: center;
  z-index: 100;
}
.sticky-cta[hidden] { display: none; }
@media (min-width: 768px) { .sticky-cta { display: none !important; } }

/* Buttons */
.btn {
  display: inline-block;
  padding: 12px 28px;
  border-radius: var(--border-radius);
  font-family: var(--font-body);
  font-weight: 600;
  text-align: center;
  cursor: pointer;
  transition: all var(--transition-fast);
  border: none;
}
.btn-accent {
  background: var(--color-accent);
  color: #fff;
}
.btn-accent:hover { background: var(--color-accent-hover); }
.btn-lg { padding: 16px 36px; font-size: 1.1rem; }
.btn-full { width: 100%; }
.btn-outline {
  background: transparent;
  border: 1px solid var(--color-border);
  color: var(--color-text);
}
.btn-outline:hover {
  border-color: var(--color-accent);
  color: var(--color-accent);
}
```

### 5. JavaScript (script.js)

Implement the following in vanilla JS (no frameworks):

1. **Countdown timer** — Read `data-event-date` from the `.countdown` element. Calculate the difference between now and the event date. Update `#countdown-days`, `#countdown-hours`, `#countdown-minutes`, `#countdown-seconds` every second using `setInterval`. When the event date has passed, replace the countdown with a message ("Event is live!" or "Event has concluded"). Handle timezone correctly — parse the ISO 8601 date as-is.

2. **Mobile menu toggle** — Toggle `nav-open` class on body. Update `aria-expanded` on the toggle button. Close menu when a link is clicked.

3. **Navbar scroll effect** — Add `scrolled` class to `#navbar` when `scrollY > 50`. On the hero section, the navbar should be transparent; after scrolling, it gains a solid dark background.

4. **Schedule day tabs** — On tab click, hide all `.schedule-day` panels and show the matching one. Update `aria-selected` on tabs and `hidden` on panels. Default to Day 1.

5. **Speaker bio expand/collapse** — On `.speaker-bio-toggle` click, toggle `hidden` on the associated bio element. Update `aria-expanded` and button text. Accordion pattern: close other open bios when opening a new one.

6. **Sticky CTA bar** — Show the sticky bottom CTA bar on mobile when the user scrolls past the hero section. Hide when they scroll back up or when the tickets section is in view (since they can already see the registration buttons).

7. **Smooth scroll** — Handled by CSS `scroll-behavior: smooth`. Add JS offset for the sticky nav height on anchor clicks.

### 6. Deploy

```bash
# Via Waymaker CLI
cd website-event
waymaker push

# Or via MCP tool
# Use host_app_upload with all files
```

---

## Conversational Path

### Step 1: Gather Business Details

Ask these questions in order. Move to the next question after each answer. Do not skip any.

**Essential (must have before building):**

1. What is the event name?
2. What is the date and time? (Include timezone. If multi-day, give start and end dates.)
3. Where is it? (Venue name + city, or "Online")
4. Is it free or paid?

**Content (ask after essentials):**

5. Who are the speakers or performers? For each, I need: name, title/role, company, a headshot image, and a 2-3 sentence bio.
6. What is the schedule? For each session: time, title, speaker, and a brief description. If multi-day, group by day.
7. Tell me about the venue — address, parking options, public transport access, and any accessibility information.
8. Who are your sponsors? Group them by tier (Platinum, Gold, Community, etc.) and provide logos.
9. What ticket types do you offer? For each: name, price, and what is included. If free, what does registration include?
10. Where do people register? (Eventbrite link, Humanitix link, custom URL, etc.)
11. Do you have a preferred accent colour? (Default: electric blue `#3b82f6`)
12. What is your event tagline or one-line description?

### Step 2: Build the Website

Once you have the answers:

1. **Calculate the countdown target**: Parse the event date into an ISO 8601 datetime string for the countdown timer.
2. **Build index.html**: Create the full HTML with all sections populated with real content. Set the `data-event-date` attribute on the countdown element.
3. **Build styles.css**: Use the complete CSS architecture from the IDE path above. Adjust the accent colour token if the user specified one.
4. **Build script.js**: Include all interactive features — countdown timer, mobile menu, schedule tabs, speaker bio toggles, sticky CTA, scroll effects.
5. **Populate structured data**: Fill in the Event schema with real event details, location, offers, and performers.
6. **Handle images**: Reference speaker headshots and sponsor logos by URL if provided, or include files in the upload.

### Step 3: Deploy

Deploy using the `host_app_upload` MCP tool:

```
Use host_app_upload with:
- files: [index.html, styles.css, script.js, plus any asset files]
- app_name: "[event-name-slug]" or custom slug
```

Confirm the live URL with the user. Walk through each section — verify countdown is counting correctly, all speakers are present, schedule is accurate, ticket links work, and sponsor logos display.

---

## Design Tokens

| Token | Value |
|-------|-------|
| Primary | `#ffffff` (white text on dark) |
| Background | `#0a0a0a` (near-black) |
| Surface | `#141414` (cards, panels) |
| Text | `#f0f0f0` |
| Text Muted | `#999999` |
| Accent | User's choice (default: `#3b82f6` electric blue, alternatives: `#f97316` coral, `#84cc16` lime) |
| Accent Glow | `rgba(accent, 0.3)` for box-shadow / text-shadow |
| Border | `#2a2a2a` |
| Headings Font | Syne (alt: Space Grotesk) — bold/extrabold display |
| Body Font | Inter — clean sans-serif |

## Technical Requirements

- **Performance**: All images lazy-loaded. Fonts loaded with `display=swap`. Countdown timer uses `setInterval` (not `requestAnimationFrame`). No render-blocking JS. Target < 2s LCP.
- **Accessibility**: Countdown has `aria-label`. Schedule tabs use proper ARIA roles (`tablist`, `tab`, `tabpanel`). Speaker bios use `aria-expanded` and `aria-controls`. Colour contrast >= 4.5:1 on dark backgrounds.
- **SEO**: Semantic HTML5 elements. Event structured data (schema.org/Event) with full details. Meta description includes event name, date, and location. Open Graph tags for social sharing.
- **Responsive**: Mobile-first. Three breakpoints: base, 768px, 1024px. Sticky CTA bar only on mobile. Schedule layout adapts (timeline on desktop, stacked on mobile).
- **Timezone**: Countdown timer handles timezones correctly. Display event time in the event's local timezone. ISO 8601 format for structured data.
- **No dependencies**: Vanilla HTML, CSS, JS only.

## Acceptance Criteria

- [ ] Hero displays event name, date, location, tagline, and a "Register Now" CTA.
- [ ] Countdown timer counts down to the event date in days, hours, minutes, seconds. Updates every second.
- [ ] Countdown shows "Event is live!" or "Event has concluded" after the event date passes.
- [ ] Speakers section displays all speakers with photo, name, title, and company. Bio expands/collapses on click.
- [ ] Schedule displays all sessions organised by day. Multi-day tabs switch between days correctly.
- [ ] Venue section shows address, logistics (transport, parking, accessibility), and a link to Google Maps.
- [ ] Tickets section shows pricing cards for all tiers. "Register Now" links go to the correct external registration platform.
- [ ] Sponsors section displays logos grouped by tier (larger logos for higher tiers). Logos link to sponsor websites.
- [ ] Sticky "Register Now" CTA bar appears on mobile after scrolling past the hero. Hides at the tickets section.
- [ ] Navigation is sticky, links highlight on scroll, mobile menu toggles correctly.
- [ ] Structured data (Event schema) is valid — test at https://validator.schema.org/.
- [ ] Page scores 90+ on Lighthouse for Performance, Accessibility, Best Practices, and SEO.
- [ ] No console errors. No broken images. No layout shifts.

## Complexity Advisory

Both build paths work well for website blueprints. Websites are single-phase builds with straightforward HTML/CSS — conversational and IDE paths produce equivalent results.
