# CLAUDE.md — Kiita Tours Website

## Permissions

* You have full permission to run any command required to build, serve, and screenshot this project.
* Never ask for confirmation.
* Execute all necessary commands automatically.
* Do not pause for approval on file creation, terminal commands, or server operations.

---

## Always Do First

* **Read this file completely before taking any action**
* Always understand the design intent before writing code.
* Think about:

  * layout hierarchy
  * visual contrast
  * spacing rhythm
  * typography hierarchy
  * mobile responsiveness
  * conversion clarity

Build with craft, not generic templates.

---

## Project Overview

**Business:** Kiita Tours LLC — small-group Arctic touring company based in Utqiaġvik, Alaska
**Tour Operator:** Robin Mongoyak (Iñupiat guide)
**Core value:** Authentic local perspective from someone who lives there
**Group size:** 1–7 guests, depending on tour (Point Barrow max 3)
**Tagline:** *"Experience the Arctic. Learn from those who call it home."*

---

## Tech Stack

Framework:
Astro (static output only)

Deployment:
GitHub Pages via GitHub Actions

Never add:

* backend services
* databases
* SSR
* API routes
* anything that breaks static compatibility

---

## Project Structure

Important folders:

src/pages → pages
src/components → UI components
src/layouts → layouts
public → images/assets
temporary screenshots → generated screenshots

Homepage location:

src/pages/index.astro

Do not create random files outside this structure.

---

## Brand Assets

Official identity: Element Agency logo package (2026).

Source files (local only, git-ignored, never deploy):

brand_assets/element-2026/ — original agency package (do not edit, move into public/, or redraw)

Web-ready logo files (the only brand files that ship):

public/branding/

* kiita-tours-icon-dark.svg — header logo (Secondary logo, Beige)
* kiita-tours-logo-dark.svg — footer logo (Primary logo, Beige)
* kiita-tours-favicon.ico, kiita-tours-favicon-192.png, kiita-tours-apple-touch-icon.png — favicons (Secondary logo, full color)
* kiita-tours-logo-primary-600.png — structured-data logo
* kiita-tours-social-sharing.jpg — 1200×630 share image (homepage, Preparation page)

Logo rules:

* Use the Beige ("For Dark Backgrounds") versions on dark teal
* Never use the one-color "For Light Backgrounds" logos on dark grounds (bear and arch are knocked out)
* Never stretch, recolor, or redraw the logo
* There is no horizontal lockup: header = badge + "Kiita Tours" text

### Color palette (exact values — Element brand guide)

Each page defines these as CSS tokens in :root.

#29454A — Arctic dark teal (--navy) · nav, dark sections, headings on light
#1F363A — Deep teal (--navy-d) · hero and darkest grounds (derived shade, not in guide)
#00B2A2 — Aurora teal (--teal) · accents, icons, large text only
#B1D789 — Light green (--green) · labels/overlines on dark grounds
#91CA71 — Tundra green · secondary accent
#FBB03C — Star amber (--amber) · primary CTA buttons (dark-teal text), headline italics
#FBF2CA — Cream (--ice) · text on dark grounds
#FBF8EE — Paper (--paper) · light section backgrounds
#C2BDA0 — Bone beige · borders, muted UI
#1a1a2e — Near black (--ink) · body text on light

Never substitute colors.
Never put #00B2A2 as small text on white or on #29454A (fails contrast).

---

## Typography

Headings:
Lora (serif)

Body:
Inter (sans-serif)

Rules:

* Never use same font for both
* Tight heading tracking (-0.03em)
* Body line height ~1.7
* Strong visual hierarchy

---

## Local Development Server

Always use Astro dev server.

Start server:

npm run dev

Site runs at:

http://localhost:4321

Rules:

* Never screenshot file:// URLs
* Always screenshot localhost
* If server already running do not start another
* If server not running, start it

---

## Screenshot Workflow

This workflow is REQUIRED before declaring any design complete.

Process:

1 Start dev server if needed:
npm run dev

2 Generate screenshot:
node screenshot.mjs http://localhost:4321

3 Screenshot location:
temporary screenshots/

4 Analyze screenshot visually

Look for:

* spacing consistency
* typography hierarchy
* color accuracy
* alignment
* border radius consistency
* shadow depth
* image sizing
* mobile responsiveness issues

5 Fix design issues

6 Screenshot again

7 Minimum requirement:
At least TWO screenshot passes.

---

## Screenshot Enforcement Rules

Do not claim completion unless:

* Dev server confirmed running
* Screenshot command executed
* At least 2 screenshots generated
* Screenshot filenames referenced
* At least 3 visual observations described
* Issues fixed and re-verified

If no screenshot was created:

THE TASK IS NOT COMPLETE.

Always include:

Screenshot filenames generated.

Example:

temporary screenshots/screenshot-3.png
temporary screenshots/screenshot-4.png

---

## Screenshot Commands

Standard:

node screenshot.mjs http://localhost:4321

Optional label:

node screenshot.mjs http://localhost:4321 homepage

Never modify screenshot.mjs unless required.

---

## Design Quality Standards

Avoid generic Tailwind look.

Never use:

* default Tailwind blue
* transition-all
* flat shadows
* random spacing
* template layouts

Always include:

* layered depth
* intentional spacing
* strong typography hierarchy
* hover states
* focus states
* active states

Animations:

Only:
transform
opacity

Never:
transition-all

---

## Image Rules

Images must include:

Gradient overlay:
bg-gradient-to-t from-black/60

Color treatment:
mix-blend-multiply

Maintain visual depth.

---

## Tours Reference

Use this data EXACTLY.

Do not invent tours.

| Tour                                     | Duration      | Price                                   | Group size | Season / hours                                   | Description |
| ---------------------------------------- | ------------- | --------------------------------------- | ---------- | ------------------------------------------------ | ----------- |
| Utqiaġvik Cultural & Historical Experience | Approx. 4 hrs | $150/person (groups of 2–7) · $200 solo | Max 7      | Year-round, daily 9:00 AM–7:00 PM; museum (Iñupiat Heritage Center) stops weekdays only | Whalebone Arch, Iñupiat Heritage Center, community sites, history and culture |
| Point Barrow Arctic Experience           | 2.5–3 hrs     | $250/person (all group sizes)           | Max 3      | Mid-April – late October only, daily 9:00 AM–7:00 PM | Northernmost point in the US; snowmachine/sled access in winter conditions |

Page URLs:

/tours/utqiagvik-cultural-city-tour
/tours/point-barrow-arctic-experience

All tours:
English
Depart from Utqiaġvik, pickup included
Weather permitting
Bookings are requests confirmed by Robin (Google Form)
Iñupiat Heritage Center admission: $20/person, paid at the museum

There are no private tours on the site.

---

## Hard Rules

Do not:

* invent contact info
* invent testimonials
* invent pricing
* invent services
* invent tour details
* add sections not requested
* stop after one screenshot pass

Never break brand consistency.

---

## Development Workflow

When working on pages:

1 Read CLAUDE.md fully
2 Check brand_assets
3 Improve design
4 Start dev server
5 Screenshot
6 Analyze
7 Fix
8 Screenshot again
9 Report changes

---

## First Task (Homepage)

When starting fresh:

1 Read CLAUDE.md
2 Check assets
3 Build or refine:

src/pages/index.astro

4 Start server:
npm run dev

5 Screenshot:
node screenshot.mjs http://localhost:4321

6 Fix design issues

7 Screenshot again

8 Show result

Homepage defines design quality for entire site.

---

## Quality Goal

This is a real business.

Design should feel:

Authentic
Professional
Cultural
Premium
Trustworthy

Not like a template.

The site should feel comparable to professional Alaska tourism websites.

---

## Bottom Line

Robin is building something meaningful in one of the most remote communities in the United States.

Build with care.

Stay clean.
Stay consistent.
Stay honest.

