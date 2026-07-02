# Phase 10 — Verification Report (2 July 2026)

Every public source consulted for this build, what it verified, and what remains unconfirmed.

## Sources consulted (live, 2 July 2026)

| Source | What it verified |
|---|---|
| facebook.com/Traleefootclinic | Business name + existence (page interior not readable anonymously) |
| infobel.com Tralee podiatrist listing (search-indexed) | Address (Manor Village, Killerisk), phone (+353 89 415 4424), email (mspaulmorris@live.ie), services list, 5.0★/9 reviews, "prices from €30" (not used — no-pricing rule) |
| goldenpages.ie Tralee chiropodist category | Paula NOT listed (supports the "invisible online" pitch); competitor names/addresses |
| podiatryclinic.ie (live fetch) | Killarney/Tralee Podiatry Clinic — the only Tralee foot-care competitor with a website |
| goldenpages.ie Anna Marie Horgan listing | Same business as podiatryclinic.ie (shared phone/email) |
| whatclinic.com Kerry Footcare Clinic | Competitor detail (Beata Slattery, no own website) |
| totalcarephysio.ie → totalcareclinic.ie (redirect confirmed) | Physio group offering chiropody as sideline |
| SuirView_Digital_Leads_1.xlsx | Lead row: phone, demo domain paulas-footclinic.vercel.app |
| Web searches (multiple) | Confirmed NO website exists for Paula's Foot Clinic |

## Verified facts used on the site

Name; address (Manor Village, Killerisk, Tralee, Co. Kerry); phone; email; Facebook page + 5.0/9 rating summary; 8 services (nail care, corns/calluses, ingrown toenails, fungal, verrucae, diabetic footcare, sports foot care, home visits).

## NOT verified — shipped as placeholders/omissions, never as facts

1. Paula's surname (email suggests Morris — inference only, not published)
2. Qualifications, professional registration, professional-body membership
3. Whether she uses the title "chiropodist" (CORU-protected "podiatrist" avoided entirely)
4. Opening hours ("by arrangement — call" used instead)
5. Established date / years in practice (omitted)
6. Exact address wording + eircode
7. Home-visit coverage area
8. Photos (none — SVG placeholder art, shot list provided)

## Compliance measures in the shipped demo

- `meta noindex` + `robots.txt Disallow` until Paula approves (unapproved demo of a real business must not enter search results)
- No pricing, no protected titles, no copied review text, no scraped images, no invented biography/history
- No forms; privacy policy draft marked for legal review; accessibility statement claims a target, not conformance
- Conservative treatment-benefit language throughout, flagged for practitioner review

## Research limitations

Facebook's page interior (hours, posts, review text) is unreadable without login — the richest primary source is only partially usable. Chrome-assisted browsing was unavailable this session. Recommend Luke skim the Facebook page manually for hours/surname before sending outreach, or simply leave those to the client-confirmation call.
