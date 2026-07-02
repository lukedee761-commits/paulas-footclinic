# Phase 4 — Brand & Design System: Paula's Foot Clinic

Deliberately distinct from the two previous demos (Andrew Kelly: clinical blue dental; Kyle Court: forest-green/parchment serif). Direction: **warm, personal, "cared-for"** — a name-brand clinic run by one person, serving an older core audience.

## Palette (contrast-checked)

| Token | Hex | Use | Contrast |
|---|---|---|---|
| `--ink` | `#2E2126` | Headings/body on cream & white | ~13:1 ✓ |
| `--ink-soft` | `#5C4B52` | Secondary text | 7.7:1 on cream ✓ |
| `--cream` | `#FBF6EF` | Page background | — |
| `--sand` | `#F3E8DB` | Alternate section background | — |
| `--card` | `#FFFFFF` | Cards | — |
| `--terra` | `#A8431F` | Primary (buttons, links, accents) | 6.0:1 white text ✓, 5.7:1 on cream ✓ |
| `--terra-deep` | `#8A3617` | Hover state | ✓ |
| `--sage` | `#4C6B54` | Secondary accent (badges, icons) | 5.9:1 white text ✓ |
| `--line` | `#E7D9CB` | Borders | decorative |

All body-text combinations ≥ 4.5:1; large-text/UI accents ≥ 3:1 (WCAG 2.1 AA).

## Typography

- **Headings:** Fraunces (warm display serif — friendly, established, feminine without being twee)
- **Body:** Atkinson Hyperlegible (designed for maximum legibility — deliberate choice for an older patient base)
- Body size **18px**, line-height 1.65; h1 clamp(2.2–3.3rem). Google Fonts, `display=swap`.

## Components & motifs

- **Pebble motif**: soft asymmetric blob shapes (organic border-radius) — echoes smooth stones/comfort, not clinical
- Cards: white, 20px radius, soft warm shadow, sage/terra line icons
- Buttons: pill (999px radius); primary solid terracotta, secondary outlined ink; min 48px tap targets
- Rating chip: gold stars + "5.0 · 9 Facebook reviews"
- Sticky solid header (no `backdrop-filter` — avoids the fixed-menu containing-block bug found on Kyle Court)
- Motion: gentle fade-up reveals via IntersectionObserver, fully disabled under `prefers-reduced-motion`
- Focus: visible 3px terracotta outline on all interactive elements

## Imagery style

No stock-photo pastiche, no scraped Facebook images. Inline SVG illustration/iconography in palette until Paula supplies photos (brief in IMAGE-PROMPTS.md).
