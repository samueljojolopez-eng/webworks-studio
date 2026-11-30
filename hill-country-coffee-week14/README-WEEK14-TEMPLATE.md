# Hill Country Coffee

## WebWorks Studio Final Client Project

**Current Sprint:** Week 14 — Production  
**Role:** Junior Front-End Developer

This repository continues the Hill Country Coffee client project begun in Week 13.

---

## Project Summary

Hill Country Coffee is a small-batch coffee roaster based in Fredericksburg, Texas, needing a clean, accessible web presence to showcase its signature roasts, roasting philosophy, and tasting room hours. This MVP delivers a single-page responsive website built with semantic HTML and fluid CSS that adapts seamlessly across mobile, tablet, and desktop viewports as well as browser zoom levels.

---

## Live Development Site

**GitHub Pages URL:**  
[Paste the live development-site URL here.]

Test this URL before submitting.

---

## MVP Production Status

Update this section using your Week 13 MVP.

### Complete

- [x] Semantic HTML5 homepage structure (`index.html`)
- [x] Responsive visual system and fluid typography (`css/styles.css`)
- [x] Keyboard-accessible navigation with skip link and visible focus indicators
- [x] Signature Texas Roasts showcase cards and Roastery location details

### In Progress

- [ ] Insert final compressed photography assets into `images/` directory (`hero-roast.jpg`, `roast-pecan.jpg`, `roast-pedernales.jpg`, `roast-sunrise.jpg`)
- [ ] Deploy and verify live GitHub Pages URL

### Known Issues / Dependencies

- [ ] Image elements currently reference local file paths in `images/` that require final image assets before launch.

### Intentionally Deferred / Out of Scope

- E-commerce shopping cart and online checkout flow
- Custom JavaScript font-resizing widgets (handled natively via fluid CSS units and browser zoom)
- Additional multi-page routes

---

## Technology Used

### HTML

Semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`), logical heading hierarchy (`h1` through `h3`), description lists (`<dl>`), and accessible skip-to-content navigation.

### CSS

Custom vanilla CSS utilizing CSS custom properties (variables), fluid `clamp()` typography, relative `rem` spacing, and intrinsic CSS Grid layouts (`repeat(auto-fit, minmax(...))`) to ensure full responsiveness and reflow across narrow (`320px`), intermediate, and wide viewports without horizontal overflow.

### JavaScript

None required for MVP functionality. Native HTML anchor navigation and browser zoom/reflow behavior are used instead of scripted interactions.

### Additional Libraries

None.

---

## Accessibility Built Into Production

Confirm what is already implemented before Week 15 QA.

- [x] Semantic HTML
- [x] Logical heading hierarchy
- [x] Keyboard-operable navigation
- [x] Visible focus
- [x] Accessible color contrast
- [x] Meaningful alternative-text decisions
- [x] Descriptive links/buttons
- [x] Responsive reflow
- [ ] Accessible states/labels for custom interaction, if used (N/A — no custom JS widgets used)

---

## Week 13 Discovery

The project plan remains here:

[Discovery & Sprint Plan](docs/discovery-plan.md)

---

## Week 14 Production Handoff

Before submitting:

- [x] All MVP pages exist.
- [x] Approved content is present.
- [x] Navigation works.
- [x] Responsive layout works at narrow, medium, and wide widths.
- [x] Required interaction works.
- [x] Major accessibility requirements are implemented.
- [ ] I used multiple meaningful Git commits.
- [ ] Backlog status is current.
- [ ] The published GitHub Pages site works.
- [x] Known issues are documented above.