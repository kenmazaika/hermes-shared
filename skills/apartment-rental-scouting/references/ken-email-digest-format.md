# Ken apartment scout email digest format (Tier 3 — card-style)

Use this reference when formatting apartment/rental scout email digests for Ken + Natalie.
This is the Tier 3 format from `rowan-email-templates`: sans-serif font, card-style sections with light borders, visual hierarchy.

## What the body should do
The subject already carries the date/context, e.g. `2026 housing search — YYYY-MM-DD`. Do not repeat that in the email body.

Start with only:
```html
<p style="color:#555;">[N] new matching listings today.</p>
```

Do not add a subtitle like "Westside LA / Santa Monica rental scout" and do not add a top "best first" summary. The listings are already sorted.

## Card format (one per listing)

```html
<div style="border:1px solid #ddd;border-radius:6px;padding:16px;margin-bottom:16px;">
<p><strong style="font-size:16px;">1. Street Address — Neighborhood — $Price</strong></p>
<p style="color:#555;font-size:13px;">Bd/ba · Sqft · ~N min commute · Type + outdoor</p>
<p style="color:#555;font-size:13px;">School: School Name - rating/10 (unverified) · Score: XX</p>
<p><a href="LISTING_URL" style="color:#1a73e8;">View Listing on Source</a></p>
<p><strong>Why it fits:</strong></p>
<p>· short direct fact<br>· short direct fact<br>· short direct fact</p>
<p><strong>Watchout:</strong> short direct caveat.</p>
</div>
```

Rules:
- Put commute as `~N min commute`, not `~N min / N mi to Colorado Center`.
- Put type and score on their own line: `School: School Name - 10/10 (unverified) · Score: 83`
- School line format: `School: Clover Elementary - 10/10 (unverified)`.
- Link text must name the source: `View Listing on Trulia`, `View Listing on Zillow`, etc.
- Include square footage when listed; use `sqft not listed` only if useful.
- Card border: `border:1px solid #ddd;border-radius:6px;padding:16px;margin-bottom:16px`
- Links: Google blue `#1a73e8`

## Copy style
After the header, use short direct bullets:
· Whole house. Yard. Pets allowed.
· Updated kitchen and baths.
· Listed less than a day ago.

Avoid long run-on sentences. The goal is "product-manager skimmable": high-signal facts first, then short reasons and one caveat.

## Bottom skipped-summary
Keep the skipped section muted and compact:
```html
<hr style="border:none;border-top:1px solid #ddd;margin:20px 0;">
<p style="color:#888;font-size:13px;"><strong>Skipped today:</strong> 0 duplicates/already seen; ~18 over budget; ~27 wrong geography/commute; ~9 apartment/townhouse/community-feel downgrades.</p>
```

## Full HTML template
```html
<!DOCTYPE html>
<html><body style="font-family:Arial,Helvetica,sans-serif;font-size:15px;color:#222;max-width:600px;padding:20px">

<p style="color:#555;">[N] new matching listings today.</p>

<!-- Repeat this card for each listing -->
<div style="border:1px solid #ddd;border-radius:6px;padding:16px;margin-bottom:16px;">
<p><strong style="font-size:16px;">1. Street Address — Neighborhood — $Price</strong></p>
<p style="color:#555;font-size:13px;">Bd/ba · Sqft · ~N min commute · Type + outdoor</p>
<p style="color:#555;font-size:13px;">School: School Name - rating/10 (unverified) · Score: XX</p>
<p><a href="LISTING_URL" style="color:#1a73e8;">View Listing on Source</a></p>
<p><strong>Why it fits:</strong></p>
<p>· short direct fact<br>· short direct fact<br>· short direct fact</p>
<p><strong>Watchout:</strong> short direct caveat.</p>
</div>

<hr style="border:none;border-top:1px solid #ddd;margin:20px 0;">
<p style="color:#888;font-size:13px;"><strong>Skipped today:</strong> X duplicates/already seen, Y over budget, Z wrong geography/commute, A too stale.</p>

</body></html>
```
