---
name: apartment-rental-scouting
description: Search, inspect, score, and surface rental apartment/house listings with concise Telegram-ready recommendations.
---

# Apartment Rental Scouting

Use this skill when the user asks to find rental homes/apartments, rank listings, run a rental search POC, or set up a recurring rental-listing scout.

## Core workflow

1. **Extract the search brief**
   - Target geography and commute anchor.
   - Budget target and hard ceiling.
   - Property preferences: house, townhouse, apartment, bedrooms/baths, outdoor space, parking, pets, laundry.
   - Soft qualitative criteria: bright interior, nice street, neighborhood feel, modern/updated finishes, avoid freeway/major-road noise.
   - School expectations and whether school zone is a hard filter or a scoring factor.

2. **Search broadly, but prefer inspectable sources**
   - Search listing sites and indexed pages: Zillow, Trulia, Realtor, Redfin, Apartments.com, Westside Rentals, RentHop, Coldwell Banker, brokerage pages, Estately, Homes.com, RentalSource, local property managers.
   - When major portals block extraction/browser access, use alternate syndicated pages for the same address.
   - Search by address fragments from snippets to find duplicate listings with richer photos/details.
   - Mark listings as `verified live`, `snippet-only`, `removed/expired`, or `access blocked`.

3. **Open and inspect promising listings**
   - Verify: title/address, price, neighborhood, type, beds/baths, size, availability, parking, laundry, pets, utilities/fees, days on market.
   - Use browser screenshots/vision when photos matter. Assess brightness, interior finish quality, layout feel, outdoor space, staging/misleading-photo risk, and visible red flags.
   - Do not surface removed/expired listings except as leads to similar active listings.

4. **Add a verification pass before scoring**
   - Normalize the exact address and treat the address as the primary ID, not the first URL found.
   - Search the exact address across fallback sources and compare status, price, bed/bath count, property type, photos, and availability.
   - If a source says removed/leased/off-market/closed, do not surface unless another credible source clearly shows active.
   - For 45+ days on market, add a stale-listing concern even if the listing still looks strong.

5. **Work harder on Zillow/Realtor, but do not bypass human challenges**
   - Try legitimate browser-like paths before giving up: portal search page first, direct listing URL, `site:zillow.com`/`site:realtor.com` discovery, and exact address search.
   - If Zillow/Realtor shows a human challenge or blocks access, mark that source as blocked and immediately search the exact address on mirrors/broker/property-manager pages.
   - Prefer active broker/MLS-derived pages and property-manager pages over stale portal snippets when source status conflicts.
   - A blocked primary portal lowers confidence; it does not automatically discard a lead when alternate evidence is strong.

6. **Estimate location, commute, and schools**
   - Use a consistent commute anchor if the user does not provide one (e.g. Santa Monica Pier or workplace/neighborhood center) and label it as a proxy.
   - Use map/routing tools for rough drive-time/distance. Note that real LA traffic can differ materially.
   - Check school signals from listing text, district tools, U.S. News/GreatSchools/Niche/PublicSchoolReview, and direct school pages. Always say when school assignment is unverified.

7. **Score with the user’s rubric**
   - Default weighted rubric when none is supplied:
     - Location/commute: 25
     - Interior quality/brightness: 20
     - Property type/layout: 15
     - Outdoor space: 10
     - School quality: 10
     - Price/value: 15
     - Hidden concern risk: 5
   - Labels:
     - 90–100: Act quickly
     - 80–89: Worth reviewing
     - 70–79: Maybe
     - Under 70: Ignore unless unusual
   - Penalize heavily for: over-budget, apartment-complex feel when house/townhouse is preferred, poor commute, freeway/major-road adjacency, weak/unknown school zone, dark or dated interiors, misleading/incomplete photos, unclear availability, and stale listings.

8. **Assign confidence separately from fit**
   - High: accessible detail page + useful photos + live status + commute + school/neighborhood signal inspected.
   - Medium-high: good detail page and live signal, but one important detail is unverified.
   - Medium: promising but blocked primary page, missing photos, unclear price, or partial source conflict.
   - Low: snippet-only or major conflicts; usually do not surface.
   - When a listing is high-fit but low/medium confidence, label it as a manual-verification lead rather than a fully verified recommendation.

9. **Surface only the strongest candidates**
   - For first POC/tuning runs, be slightly more inclusive and include a few borderline examples to calibrate.
   - For mature recurring runs, send only `Worth reviewing` or better unless inventory is very thin.
   - Keep Telegram output short and click-oriented.

10. **Include a skipped-summary for tuning recurring scouts**
   - Track why listings were filtered out while searching. Do not dump every rejected listing; summarize the filter behavior.
   - Useful skip buckets for apartment scouts:
     - duplicates/already seen
     - over budget / fees make it effectively over budget
     - wrong geography or commute too weak
     - apartment-complex feel when house/townhouse is preferred
     - no outdoor space / parking / laundry / pet fit if relevant
     - stale, removed, leased, or live status unclear
     - blocked primary portal + weak fallback evidence
     - weak photos, dark/dated interior, poor layout, or obvious hidden-concern risk
     - school/zone confidence too low when school quality matters
   - Output a compact `Skipped today:` line or short bullet list with counts and, when helpful, 1–3 representative examples.
   - Use this as a steering surface: if Ken/Natalie correct a skip reason, update the rubric for future runs.

## Telegram output format

Use this shape for each surfaced listing:

```text
Apartment lead: [Score]/100 — [Confidence] — [Neighborhood] — [$Price]

[Link]

Why it’s interesting:
- [Short reason]
- [Short reason]

Concerns:
- [Short concern]

Recommendation: [Act quickly / Worth reviewing / Maybe]
```

For a fuller report, include:
- Title/address
- Link
- Price
- Neighborhood
- Property type
- Bedrooms/bathrooms
- Commute estimate and anchor
- School notes
- Pros
- Concerns
- Score
- Recommendation

## Email digest output format (Tier 3 — card-style)

Use this when an apartment scout is delivered by email. This is the Tier 3 format from `rowan-email-templates`: sans-serif font, card-style sections with light borders, visual hierarchy.

Cron setup pattern:
- Prefer built-in cron delivery to explicit email targets, e.g. `email:kmazaika@gmail.com,email:nzhou1122@gmail.com`, rather than having the cron agent run an SMTP command.
- Tell the cron agent the final response is the email deliverable.
- First line: `Subject: 2026 housing search — YYYY-MM-DD` (or the user's requested subject format), then a blank line, then the HTML body.

Recommended body shape:

```html
<!DOCTYPE html>
<html><body style="font-family:Arial,Helvetica,sans-serif;font-size:15px;color:#222;max-width:600px;padding:20px">

<p style="color:#555;">[N] new matching listings today.</p>

<div style="border:1px solid #ddd;border-radius:6px;padding:16px;margin-bottom:16px;">
<p><strong style="font-size:16px;">1. Street Address — Neighborhood — $Price</strong></p>
<p style="color:#555;font-size:13px;">Bd/ba · Sqft · ~N min commute · Type + outdoor</p>
<p style="color:#555;font-size:13px;">School: School Name - rating/10 (unverified) · Score: XX</p>
<p><a href="LISTING_URL" style="color:#1a73e8;">View Listing on Source</a></p>
<p><strong>Why it fits:</strong></p>
<p>· short direct fact<br>· short direct fact<br>· short direct fact</p>
<p><strong>Watchout:</strong> short direct caveat.</p>
</div>

<div style="border:1px solid #ddd;border-radius:6px;padding:16px;margin-bottom:16px;">
<p><strong style="font-size:16px;">2. Street Address — Neighborhood — $Price</strong></p>
<p style="color:#555;font-size:13px;">Bd/ba · Sqft · ~N min commute · Type + outdoor</p>
<p style="color:#555;font-size:13px;">School: School Name - rating/10 (unverified) · Score: XX</p>
<p><a href="LISTING_URL" style="color:#1a73e8;">View Listing on Source</a></p>
<p><strong>Why it fits:</strong></p>
<p>· short direct fact<br>· short direct fact</p>
<p><strong>Watchout:</strong> short direct caveat.</p>
</div>

<hr style="border:none;border-top:1px solid #ddd;margin:20px 0;">

<p style="color:#888;font-size:13px;"><strong>Skipped today:</strong> X duplicates/already seen, Y over budget, Z wrong geography/commute, A too stale.</p>

</body></html>
```

Email design rules:
- Font: Arial, Helvetica, sans-serif. Size: 15px body, 16px card titles, 13px meta.
- Cards: one per listing, with `border:1px solid #ddd;border-radius:6px;padding:16px;margin-bottom:16px`.
- Links: Google blue `#1a73e8`.
- Do not repeat the subject/date in the body.
- Do not add a top "best first" list — listings are already sorted.
- Prioritize skim data: bed/bath, sqft, property type, outdoor space, address, price, score, commute, school.
- School line format: `School: Clover Elementary - 10/10 (unverified)`.
- Link text must name the source: `View Listing on Trulia`, etc.
- Use short direct sentences. No run-ons.
- Keep each listing under ~100–130 words.
- If no strong new leads, still send with `No strong new leads today` plus skipped-summary.

## Pitfalls

- **Do not trust snippets alone for final recommendations.** Open/inspect at least the highest-priority listings and label evidence level for the rest.
- **Do not let blocked Zillow/Realtor pages become false positives.** Work harder with legitimate portal attempts, then cross-check the exact address on broker/mirror/property-manager pages. If fallback sources show closed/off-market or price far over budget, downgrade or skip even when the snippet looked excellent.
- **Do not surface expired/removed listings as live leads.** If an expired page has useful data, use it only to discover similar active listings.
- **Do not overstate school-zone certainty.** Listing text often says “tenant to verify”; repeat that caveat.
- **Do not let low price hide bad fit.** Apartment-complex feel, no outdoor space, weak layout, no pets, or bad road adjacency can outweigh value.
- **Do not ignore days-on-market.** A strong-looking listing sitting 40–90 days may have hidden issues; mark as a concern.
- **Avoid fair-housing risk.** Evaluate properties, commute, school information, noise/roads, layout, price, and listing quality. Do not make demographic claims about neighborhoods or residents.

## References

- See `references/ken-email-digest-format.md` for Ken’s current preferred Gmail-style apartment scout email format, including the final listing metadata layout and examples.
- See `references/los-angeles-westside-poc.md` for the first LA Westside/Santa Monica rental POC pattern, scoring examples, and source notes.