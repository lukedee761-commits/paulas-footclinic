# Phase 3 — Website Strategy: paulas-footclinic.vercel.app

Demo site for prospect outreach. Stack: static HTML/CSS/JS (matches Andrew Kelly + Kyle Court builds — fast, free to host, no build step). Canonical URL set to **https://paulas-footclinic.vercel.app** from day one (domain already allocated in the SuirView lead sheet).

## Page plan (kept deliberately lean for a sole-practitioner demo)

| Page | Purpose |
|---|---|
| `index.html` | Convert: find a trusted local foot clinic, ring Paula |
| `treatments.html` | All services with what-to-expect descriptions |
| `about.html` | Trust: who Paula is (heavily placeholder-flagged), why patients stay |
| `contact.html` | Call CTA, address/map, hours placeholder, home-visit requests |
| `privacy.html` + accessibility statement (footer-linked section or page) | GDPR + target-standard statement (drafts for client legal review) |

No gallery (no permitted imagery exists — client photo brief instead). No team page (sole practitioner — folded into About). No custom booking system (phone-first; GDPR-safe). No pricing anywhere (standing rule).

## Homepage section order

1. **Hero** — "Professional foot care in Tralee" + rating badge ("5.0 on Facebook · 9 reviews") + tap-to-call CTA. [Verified data]
2. **Intro** — one short paragraph: local clinic at Manor Village, personal care from Paula. [Verified + confirmation-flagged]
3. **Treatments overview** — 8 verified services as cards linking to treatments page. [Verified list]
4. **Conditions we help with** — corns/calluses, nail problems, fungal infections, verrucae, diabetic foot needs. [Verified — mirrors services, conservative language]
5. **Home visits callout** — differentiator band. [Verified service]
6. **Why choose Paula's** — personal continuity, 5.0★ reputation, local, home visits. [Recommendation, built on verified facts]
7. **Reviews** — compliant summary only (no copied review text): "Rated 5.0 on Facebook from 9 reviews" + invitation to read them on Facebook. [Verified; text-copying prohibited]
8. **FAQ** — 4–6 practical questions (first visit, home visits, referral needed?, parking). Drafted conservatively, flagged. [Recommendation/Confirmation]
9. **Contact + CTA** — phone-first, address, hours placeholder. [Verified phone; hours flagged]

## Copy & compliance guardrails (apply in Phases 6–7)

- **No protected titles**: never "podiatrist"; "chiropodist" only after client confirms. Brand as "foot clinic / professional foot care". Qualifications block ships as a marked placeholder.
- **Conservative treatment language**: "commonly used to…", "may help…" — no cure/outcome claims. Diabetic-care copy limited to routine care/monitoring framing.
- **Reviews**: summary + link only; recommend client gathers written-permission testimonials later.
- **Forms**: none that invite medical detail. Contact = tel: links + email link (or a minimal name/phone callback form with a "please don't include medical details" note). Privacy policy draft flagged for legal review.
- **Images**: no scraping from Facebook. Placeholder art + a photo brief for Paula (clinic exterior/interior, treatment room, Paula portrait, tools/hygiene).
- **JSON-LD**: LocalBusiness (HealthAndBeautyBusiness/MedicalBusiness type: **Podiatric** avoided — use generic) with only verified properties: name, phone, address (flagged), Facebook sameAs. No aggregateRating markup (Facebook ratings don't qualify for self-serve rich snippets under Google policy).

## SEO targets

- "foot clinic Tralee", "chiropodist Tralee" (careful title use in meta only if confirmed — otherwise "foot care Tralee"), "foot care Kerry", "home visit foot care Tralee"
- Google Business Profile recommendation for Paula is part of the client handoff (she has none visible — biggest single local-SEO win)

## Design direction (Phase 4 preview — for approval)

Must be visually distinct from the two previous demos (Andrew Kelly: clinical blue dental; Kyle Court: forest-green/parchment serif). Proposal: warm, approachable "cared-for" palette — soft terracotta/coral accent on warm cream, deep slate-plum text, rounded friendly geometry, generous type (older core audience → 18px+ body, high contrast ≥4.5:1, big tap targets). Personal and warm rather than corporate-clinical — fits "Paula's" as a name-brand.

---

**Paused here for Luke's go-ahead before Phase 4 (design system) and the build, per the master process.**
