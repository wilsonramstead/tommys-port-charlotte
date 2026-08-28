# Tommy's Port Charlotte Air Conditioning & Heating — demo site

Demo single-page site built by Wilson Innovations for pitch purposes. Not the client's site, not live
for them yet — `<meta name="robots" content="noindex, nofollow">` is in place and must be removed if it
ships.

## Provenance

- **Wave:** 84 (south file), lead index 1 — the wave whale
- **Built:** 2026-08-28
- **Live demo:** https://wilsoninnovations.net/tommys-port-charlotte/
- **Tier:** 1 — Clean Slate (trust trade)
- **Business:** Tommy's Port Charlotte — heating & air conditioning, Port Charlotte, FL
- **Full GBP name:** Tommy's Port Charlotte Air Conditioning & Heating (confirmed live via Places API)
- **Owner:** unknown — `owner_name` is null in the manifest. Team shop; see call items.
- **Phone used everywhere:** (941) 625-5270 — matched at enrichment **and** re-matched live against the
  Places API record during this build.
- **Address:** 17194 Toledo Blade Blvd, Ste B, Port Charlotte, FL 33954 (commercial shop — map link OK)
- **Google:** 4.8 from 389 reviews — the biggest review book in the south file
- **Hours:** open 24 hours, all seven days (straight from the GBP record)
- **Existing website:** none at enrichment; Places API returned no `websiteUri` during this build either.
  Re-check before the call.

## Rating treatment (4.8 band)

4.8 is the **normal-soft** band: the rating is shown, but it is not shouted in every section. It appears
in a hero chip (`4.8 · 389 Google reviews`), once in the trust strip, and once as the reviews-section
aggregate. The aggregate is a plain stat card — deliberately **not** quote-styled, per standing rule.

## Sub-5 mandates (the single 2-star is a four-year-old install sticker-shock complaint)

All three were treated as hard build constraints:

1. **Zero price content anywhere.** No figures, no "free estimates", no financing, no "affordable", no
   "value", no "cost". This was enforced with a grep sweep before commit, which also caught and removed
   two soft hits: a "a guess costs you either way" line and the HVAC term "refrigerant charge" (rewritten
   to "refrigerant levels" purely so a price audit greps clean).
2. **No live review embed.** Reviews are static, hand-placed verbatim quotes.
3. **Install/replacement content leads with process and warranty, never cost.** The `#install` section is
   a four-step process ladder followed by an amber warranty panel ("And if something is not right
   afterward"). Nothing in it touches money.

The 2-star review itself is not quoted, and its author's photos were rejected from the image set.

## Build notes

- **Palette:** "tommy navy" — indigo-deep navy (`#0A1230` → `#4763B5`) on **crisp white over a warm shell**
  (`#FAF8F4`), with a single warm honey-amber accent (`#E5931F` / `#B06A0E`) carrying every primary CTA.
  No coral anywhere.
- **Sibling differentiation (this is the hard one):** `rob-kirkus-heating-air` is in the **same town** and
  also runs navy + amber. Pushed apart on three axes: (a) hue — Kirkus is petrol/teal-leaning
  (`#0C2A47`, cyan side), Tommy's is indigo/violet-leaning (`#111F4C`); (b) surface temperature — Kirkus
  sits on cool mist (`#F5F8FB`), Tommy's on warm shell (`#FAF8F4`); (c) amber — Kirkus `#E8A317` is
  yellower, Tommy's `#E5931F` is deeper and oranger. Also differentiated from `scotties-cooling-heating`
  (navy + `#f2a63b` star) and `nova-air-cooling` (arctic + coral, North Port).
- **Structure**, also deliberately unlike both same-town siblings: 50/50 light split hero with a 5:4 photo
  card and an amber "24 hours" badge; a three-up dark trust strip; a six-card service grid; a numbered
  install-process ladder capped by a warranty panel; an inside/outside stacked-image duct-design split; a
  dark "measured, then explained" diagnostics split; a commercial split; 2-column reviews; a shop/hours
  pair; a navy CTA band. No gallery grid, no bottom call bar, no contact form.
- **Fonts:** Mogra (display) + Public Sans (body). Mogra was live-verified on `fonts.googleapis.com/css2`
  during this build and is absent from the rest of the portfolio.
- **Mogra tuning (documented, as required):** Mogra is a heavy, rounded, brush-weight display face and
  ships a **single 400 weight**, so it cannot carry any UI text. It is restricted to the wordmark, H1, H2s,
  card/step headings, the aggregate score, the CTA phone number and the step numerals — never body copy,
  never nav, never buttons, and never below ~19px. Letter-spacing is nudged to `.005em` and line-height
  pinned to `1.14` because the default leading collides on two-line headings. All-caps is avoided
  entirely; Mogra's caps are too dense to read at heading size. Public Sans carries 100% of the running
  text, nav, buttons and labels.
- **H1** is `Cool air, around the clock.` — verified at **2 lines at 390px** (32px Mogra), which is the
  cap. Ties directly to the 24-hour posted hours rather than to the rating.

## Images — all six are the business's own Google Business Profile photos

Pulled via the Google Places API (`GOOGLE_PLACES_API_KEY`), processed with PIL, every file ≤350KB,
self-hosted in `img/`. **Zero stock photography was used**, so the Unsplash collision surface for this
build is empty — the pre-commit ID grep across `websites/*/index.html`, `websites/*/README.md` and
`templates/*/index.html` returns **0 IDs from this build**.

| File | Source | Notes |
|---|---|---|
| `hero-van-tech.jpg` | GBP (customer-posted) | Branded van + technician. Painted phone on the van reads **941-625-5270** — verified digit-by-digit against the GBP number. |
| `install-air-handler.jpg` | GBP (owner-posted) | New air handler + insulated supply plenum. Waste-bin account number blurred. |
| `condenser-outdoor.jpg` | GBP (owner-posted) | Finished outdoor condensing unit. |
| `diagnostics-gauge.jpg` | GBP (owner-posted) | Digital manifold gauge on a condenser — carries the "measured, then explained" section. |
| `commercial-rooftop.jpg` | GBP (owner-posted) | Technician on a flat commercial roof — carries the commercial section. |
| `og-cover.jpg` | GBP (customer-posted) | 1200×630 crop of the hero frame. |

**Screening performed on every photo (all inspected visually, not just by metadata):**

- **Painted-phone check:** every visible digit on every shipped photo matches (941) 625-5270.
- **GPS-watermark check:** no location/timestamp overlays on any shipped photo.
- **Foreign-brand check:** no third-party company logo, stock-house mark or other company's vehicle wrap
  on any shipped photo. Manufacturer marks on equipment the company installs (Rheem/Ruud) and tool-maker
  marks on the technician's own tools (Fieldpiece) were treated as in-scope, not foreign branding.
- **Plate/house-number check:** no readable plates or street numbers; the one identifying number in the
  set (a waste-bin account number) was blurred.

**Rejected from the pull, and why:**

- Three photos posted by the 2-star reviewer — excluded on sight; they are the complaint photos.
- The company's cut-out van graphic — its transparency is lost in the API render (it comes back on a solid
  black field), and it carries a **second company's phone number** at full legibility, which fails the
  painted-phone rule.
- One duplicate customer air-handler shot — redundant against a better owner-posted frame.

## Content rules honored

- No invented facts. Every claim traces to the GBP record, the review pull, or something visible in the
  business's own photos.
- Reviews are **verbatim**, first name + last initial (`Brent`, `Chris C.`, `Angela L.`, `Valarie S.`),
  **no dates**, no fabricated cards. Two are quoted in full; the long one is a contiguous verbatim excerpt
  marked with an ellipsis.
- Reviews grid is **2-column on desktop, 1-column on mobile** — never 3-column towers.
- No contact forms; phone and SMS CTAs only. No bottom call bar. No owner-personality section.
- US spellings throughout (grep-verified). No meta-commentary.
- Service area is stated only as "Port Charlotte and the surrounding Charlotte County communities" —
  deliberately **not** a town list, because no source confirms the coverage radius.
- A staff section was deliberately **not** built. Kyle, Allan, Ryan and Michelle are all named in the
  reviews, but their roles are inferred, so they surface only inside the verbatim quotes.

## Technical

- Self-contained single file; only external requests are Google Fonts.
- `noindex, nofollow` + a `DEMO` comment at the top of the document.
- Open Graph / Twitter images and URLs are absolute.
- JSON-LD `HVACBusiness` with address, 24/7 `openingHoursSpecification` and a 4.8/389 `aggregateRating`.
- Exactly **one** footer credit → https://wilsoninnovations.net
- Reveal animations are JS-gated (`.js` class added at runtime) and honor `prefers-reduced-motion`;
  with JS off the page renders fully visible.
- **CSS base rule carries `height:auto`** (`img{max-width:100%;height:auto;display:block}`) so the HTML
  `width`/`height` attributes cannot override `aspect-ratio` and stretch the images. Verified in-browser:
  all five rendered boxes match their intended ratios.
- Verified at 390px and 1280px in Edge via puppeteer: H1 2 lines, **no horizontal scroll**, header call
  CTA flush right and icon-only at ≤560px (46px tall), tap targets ≥44px.

## Call items

1. **Multi-branch / second brand — ask first.** The company's own van wrap carries **"Florida Comfort Air
   Conditioning"** and a **second phone number (941-764-0026)** alongside the Tommy's branding. The
   manifest already flagged a possible multi-branch operation and this is the evidence. Ask how the two
   are related, which number should be primary, and whether the site should carry both. The demo uses
   only (941) 625-5270 and never mentions Florida Comfort.
2. **Who is Tommy / who owns it?** `owner_name` is null and the GBP name is branch-flavored
   ("Port Charlotte"), which is kept in the wordmark.
3. **Confirm the team.** Kyle, Allan and Ryan read as technicians and Michelle as office/scheduling. If
   confirmed, a staff section is the single biggest addition available for this site.
4. **Is 24/7 real dispatch?** Hours are posted as 24 hours a day, seven days a week and the site leans on
   that hard. Confirm someone actually answers overnight before this goes live.
5. **Service area.** Confirm the radius — Punta Gorda and North Port are the obvious neighbors but nothing
   in the source data confirms them, so they were left out.
6. **License and insurance.** `CAC1815451` is legible on the van in two of their own photos, but the van
   is dual-branded, so it is unclear whether it belongs to Tommy's or Florida Comfort. No license or
   insurance claim appears anywhere in the copy. Confirm both before adding.
7. **Equipment brands.** Rheem and Ruud both appear in their own photos. Confirm dealer status before any
   brand name goes into the copy — currently none does.
8. **Re-check website status** at the call; it was none at enrichment and none during this build.
