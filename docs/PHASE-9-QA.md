# Phase 9 — Quality Review (2 July 2026)

Verified on a live local server (serve.ps1, port 8082) via DOM inspection. Screenshots were unavailable (the preview window's renderer throttles captures — a known environment quirk that also occurred on the Kyle Court build; not a site issue).

## Checks passed

| Area | Result |
|---|---|
| All routes (`/`, `/treatments`, `/about`, `/contact`, `/privacy`, `/accessibility`) | 200 + correct titles |
| Assets (CSS, JS, favicon, robots.txt, sitemap.xml) | 200 |
| Console errors/warnings | None on any page |
| Fonts | Fraunces + Atkinson Hyperlegible confirmed loaded (`document.fonts.check`) |
| JSON-LD | Parses as valid JSON |
| Body type | 18px / 1.65 line-height, ink `#2E2126` on cream `#FBF6EF` (≈13:1) |
| Primary buttons | Terracotta `#A8431F` + white (6.0:1), 48px+ min height |
| Desktop (1280px) | 2-col hero, full nav, hamburger hidden |
| Mobile (375px) | 1-col hero, hamburger menu opens/closes with correct `aria-expanded`, **no horizontal overflow**, 60px nav tap targets |
| Scroll reveal | Fires on scroll; static under `prefers-reduced-motion` (code path verified) |

## Issues found & fixed during QA

1. **Mobile menu button had no accessible name** — the hidden `<span>Menu</span>` provided nothing to screen readers. Fixed: `aria-label="Menu"` on all 6 pages.

## Deliberate design-for-audience decisions

- No `backdrop-filter` on the sticky header (avoids the fixed-menu containing-block bug found on Kyle Court)
- Larger-than-usual base type and tap targets for an older core patient base
- No third-party scripts at all (fonts are the only external requests) → LCP/CLS/INP risk is minimal on a static site

## Outstanding (pre-launch, not demo blockers)

- Lighthouse run on the deployed Vercel URL
- Screen-reader pass (NVDA) once real content replaces placeholders
- Re-verify Facebook rating/count at launch
