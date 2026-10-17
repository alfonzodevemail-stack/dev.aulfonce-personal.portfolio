# Project Guide & Documentation: Portfolio & Club Landing Page

> **Goal:** Replicate and elevate the dark minimalist landing page inspired by the Google Sites reference (`itsalphonzo`) using pure Vanilla Web Stack (HTML5, CSS3, JavaScript).  
> **Deadline:** Wednesday, October 14, 2026  
> **Role:** Front-End Web Developer (Tech Team, AWS Student Builder Group)

---

## 1. Project Directory Layout

```text
atorrenzo_portfolio/
│
├── PROJECT_GUIDE.md    # Shared documentation and progress tracker (this file)
├── index.html          # Semantic HTML5 skeleton and content structure
├── style.css           # Styling, typography, flexbox layouts, responsiveness
├── script.js           # Minimal JavaScript for interactions (smooth scroll, mobile nav)
└── assets/
    └── images/         # Profile pictures, icons, backgrounds, logos
```

---

## 2. Design System & Tokens (Extracted from Google Sites Reference)

* **Theme:** Sleek, Dark-Mode Minimalist Tech & Terminal aesthetic
* **Color Palette:**
  * Background Main: `#0a0a0a` (Deep Onyx / Jet Black)
  * Background Secondary / Cards: `#141414` or `#1c1c1c`
  * Text Primary: `#ffffff` (Clean White)
  * Text Secondary / Subtitles: `#a3a3a3` (Muted Slate Gray)
  * Accent / Borders: `#333333` / `#444444` (Subtle dark divider lines)
  * Highlight (Optional AWS / Terminal accent): `#ff9900` (AWS Orange) or `#00e5ff` (Cyan)
* **Typography (Google Fonts):**
  * **Headlines / Badges:** `'Martian Mono', monospace` — heavy, geometric, futuristic developer look.
  * **Subheadings / Metadata:** `'JetBrains Mono', monospace` — crisp code aesthetic.
  * **Navigation & Body Text:** `'Lato', sans-serif` — clean, highly readable modern sans-serif.

---

## 3. Page Architecture & Section Roadmap

- [ ] **1. Head & Boilerplate**: UTF-8, Viewport, Google Fonts links, stylesheet link.
- [ ] **2. Navigation Bar (`<header>` / `<nav>`)**:
  - Brand name / Logo: `itsalphonzo` (or AWS Student Builder chapter logo)
  - Navigation links: `HOME`, `PORTFOLIO`, `REFLECTION`, `BIO` (or Club Tracks)
- [ ] **3. Hero Banner (`<section id="hero">`)**:
  - Full-screen / hero-height dark container with subtle dark overlay.
  - Centered tagline badge: `IT STUDENT | GAMER | EDITOR | ARTIST` (in Martian Mono).
  - Metadata / Subheading bar: Course / University / Club details (in JetBrains Mono).
  - Interactive "Scroll Down" down-arrow button pointing to the next section.
- [ ] **4. Content Sections (Below the fold)**:
  - About / Bio / Mission.
  - Portfolio / Projects or Club Tracks cards.
- [ ] **5. Footer (`<footer>`)**:
  - Copyright, university chapter affiliation, and social links.
- [ ] **6. JavaScript Enhancements**:
  - Smooth scrolling for the down arrow.
  - Mobile hamburger toggle menu.

---

## 4. Front-End Core Concepts Quick Reference

### HTML (The Bones)
* Use **semantic tags**: `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>` instead of wrapping everything in generic `<div>`s.
* `<meta name="viewport" content="width=device-width, initial-scale=1.0">`: Ensures the site scales properly on mobile screens.

### CSS (The Skin & Layout)
* **CSS Reset**: Always zero out default browser margins and set `box-sizing: border-box`.
* **Flexbox Cheat Sheet**:
  * `display: flex;` -> Activates flex layout on the parent container.
  * `justify-content: space-between;` -> Pushes items to opposite sides (perfect for Navbars).
  * `justify-content: center;` -> Centers items horizontally along the main axis.
  * `align-items: center;` -> Centers items vertically.
  * `flex-direction: column;` -> Stacks items on top of each other.

### JavaScript (The Interactivity)
* `document.querySelector('selector')`: Grabs an HTML element from the DOM.
* `element.addEventListener('click', () => { ... })`: Listens for user interactions.

---

## 5. Development Progress Log

| Date | Milestone | Status | Notes |
| :--- | :--- | :--- | :--- |
| Oct 13, 2026 | Project setup & Guide creation | Done | Starter files and `PROJECT_GUIDE.md` established |
| Oct 13, 2026 | HTML Skeleton (`<head>`, `<header>`, Hero) | Done | Semantic HTML structure completed |
| Oct 13, 2026 | Base & Hero CSS Styling + Footer | Done | Variables, Flexbox Navbar, Hero layout & Bottom Footer completed |
| Oct 13, 2026 | Sections (`#portfolio`, `#reflection`, `#bio`) | Up Next | Content cards, grid layout, smooth scroll |
| Oct 13, 2026 | Responsiveness & Polish | Pending | Mobile adjustments & minimal JS |
