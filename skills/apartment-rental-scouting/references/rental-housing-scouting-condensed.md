# Rental Housing Scouting (Condensed Reference)

This reference preserves the former `rental-housing-scouting` skill as a condensed
standalone variant. The master workflow lives in `apartment-rental-scouting`.
This file captures the key differences and standalone-format output templates.

## Differences from the main skill

- Uses addresses as primary unit (not URLs), with cross-source dedup by address.
- Stronger language on never bypassing access controls.
- Output templates are more concise — useful for quick-start tunings.
- Separate "Fit score" from "Confidence" more explicitly for family searches.

## Core workflow (condensed)

1. **Extract search criteria + scoring rubric** — capture neighborhoods, budget, commute,
property-type, schools, must-haves, dealbreakers. Separate fit score from confidence.
2. **Search broadly, address as primary unit** — normalize by exact address, dedup by
address + price/beds/baths.
3. **Verification pass** — search exact address + "rent" in quotes. Cross-check across
sources. If any source says leased/closed/off-market, don't surface unless another
credible source proves active.
4. **Blocked sources** — if Zillow/Realtor shows a human challenge, mark blocked and
search mirrors/brokerage pages. Blocked = confidence issue, not auto-discard.
5. **Inspect photos** — evaluate brightness, layout, exterior. Flag hidden critical areas.
6. **Commute, schools, hidden concerns** — estimate route, check school signals, flag
noise/complex-feel/staleness.
7. **Score + confidence** — High/Medium-high/Medium/Low. Penalize over-budget.
8. **Surface strongest candidates** — concise leads in user's requested format.

## Output templates

### Full candidate
```text
Apartment lead: 91/100 — High confidence — Rancho Park — $5,250

2519 S Bentley Ave, Los Angeles, CA 90064
[link]

Type: Single-family home
Beds/baths: 3 bed / 1 bath
Commute: ~10 min OSM estimate to Santa Monica Pier; real traffic may vary
School: Strong Overland Elementary signal; assignment must be verified

Why it's interesting:
- Real single-family home with private yard
- Bright updated interior
- Under target budget

Concerns:
- Only 1 bathroom
- Verify school assignment and availability

Recommendation: Act quickly
```

### Blocked/partial candidate
```text
Apartment lead: 83/100 — Medium confidence — Santa Monica — price unclear

[Address]
[link]

Concerns:
- Zillow/Realtor blocked full inspection
- Price/photos need manual verification
- Alternate source says off-market/closed, so do not surface unless reactivated

Recommendation: Worth manual click / Do not surface until active status is proven
```

## Pitfalls (condensed)

- Do not rely on a single listing page, especially Zillow/Realtor, for active status.
- Do not surface as active when credible brokerage/MLS page says closed/off-market.
- Do not bury confidence caveats; put them near the score/recommendation.
- Do not overvalue a beautiful listing above budget.
- Do not assume school from proximity.
- Do not attempt to bypass human challenges or CAPTCHAs.

This file was absorbed from `rental-housing-scouting` (archived).
