# Paula's Foot Clinic — Demo Website

Demo site built by SuirView Digital for outreach to **Paula's Foot Clinic, Manor Village, Killerisk, Tralee, Co. Kerry** (chiropody/foot care prospect — no existing website).

**Live target:** https://paulas-footclinic.vercel.app (domain per lead sheet)

## Stack

Plain static HTML/CSS/JS — no build step, no dependencies. Same architecture as the Andrew Kelly and Kyle Court demos.

| | |
|---|---|
| Pages | Home, Treatments, About, Contact, Privacy, Accessibility |
| Fonts | Fraunces + Atkinson Hyperlegible (Google Fonts) |
| Design | Warm terracotta/cream "pebble" system — see `docs/PHASE-4-DESIGN-SYSTEM.md` |
| SEO | Meta + OG on all pages, MedicalBusiness JSON-LD (verified facts only), sitemap.xml |

## Run locally

```powershell
powershell -ExecutionPolicy Bypass -File serve.ps1   # -> http://localhost:8082
```

## Deploy (Luke)

1. Create a GitHub repo `paulas-footclinic` under lukedee761-commits and push:
   `git remote add origin https://github.com/lukedee761-commits/paulas-footclinic.git && git push -u origin main`
2. Vercel → New Project → Import `paulas-footclinic` → preset **Other** → project name `paulas-footclinic` (gives the paulas-footclinic.vercel.app domain). No build command, no output directory — deploy as-is.

## ⚠️ Demo safeguards currently ON

The site is **deliberately blocked from search engines** (`meta noindex` on every page + `robots.txt` Disallow) because it's an unapproved demo of a real business. **When Paula signs off and the site moves to her own domain:** remove the `<meta name="robots" content="noindex, nofollow">` tag from all 6 pages, remove the `Disallow: /` line in robots.txt, and update canonicals/sitemap to the new domain.

## Client-confirmation checklist (before real launch)

All flagged inline with `<!-- CLIENT CONFIRMATION REQUIRED -->` comments:

1. **Paula's surname, background, qualifications, registration** (About page placeholder) — do NOT add "podiatrist"/"chiropodist" titles without confirmation ("podiatrist" is CORU-protected)
2. **Exact address wording + eircode** (currently "Manor Village, Killerisk, Tralee")
3. **Opening hours** (currently "by arrangement — call")
4. **Home-visit coverage area**
5. **Treatment copy practitioner review** (all conservative, but she should sign off)
6. **Review count/rating** — "5.0 from 9 Facebook reviews" was correct July 2026; re-check at launch
7. **Photos** — shot list in `IMAGE-PROMPTS.md`; SVG art is placeholder
8. **Privacy policy** — draft; recommend her own legal review
9. **Established date / years in practice** — not stated anywhere (unverified)

## Standing rules honoured

No pricing anywhere. No protected titles. No copied review text. No scraped images. No invented facts — every unverifiable statement is either omitted or visibly placeholder.

## Post-launch measurement

- Lighthouse: expect ≥95 Performance / 100 Accessibility-signals / 100 SEO (static site, no JS frameworks)
- Validate JSON-LD with Google's Rich Results Test after removing noindex
- Set up a **Google Business Profile** for Paula — the single biggest local-SEO win available (she currently has none visible)

## Docs

Phase-by-phase deliverables in `docs/`: research (1), competitors (2), strategy (3), design (4), imagery (5), copy decisions (6), QA (9), verification report (10).
