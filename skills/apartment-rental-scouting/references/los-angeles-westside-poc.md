# Los Angeles Westside rental POC notes

Session context: Ken wanted a Hermes-owned proof of concept for apartment hunting: no n8n, no Claw, no separate automation layer. The goal was to prove Hermes can search, inspect, score, and surface useful rental leads.

## User criteria from the POC

Target: Los Angeles rentals, preferably near Santa Monica.

Ideal listing:
- Bright, nice-looking interior
- Whole house preferred
- Townhouse good
- Apartment acceptable but less ideal
- Backyard/outdoor space is a plus
- Nice street/neighborhood feel
- Avoid freeway/loud major-road adjacency
- Reasonable commute to Santa Monica, ideally around 30 minutes or less
- Good elementary school zone, ideally around 8/10 or better
- Budget ideally under $6,000/month; slightly over is a major negative unless unusually strong

Target areas:
- Santa Monica
- Brentwood
- Cheviot Hills
- Playa Vista
- Strong nearby Westside neighborhoods

Avoid:
- Dark interiors
- Bad layouts
- Freeway noise
- Bad street
- Weak school zone
- Ugly/dated interiors
- Poor commute
- Misleading photos
- Apartment-complex feel unless otherwise excellent

## Sources and access observations

Useful/inspectable in the POC:
- Westside Rentals
- Coldwell Banker Homes
- Pardee Properties
- RentHop
- Estately
- RentalSource for details, but verify because listings may be removed

Often blocked or partial:
- Zillow may show press-and-hold verification
- Realtor.com may block requests

Workaround: search exact address/title snippets to find syndicated duplicates on broker/property-manager pages. Use duplicate pages for photos, details, school text, and live/expired status.

## Scoring examples from first POC

Rubric used:
- Location/commute: 25
- Interior quality/brightness: 20
- Property type: 15
- Outdoor space: 10
- School quality: 10
- Price/value: 15
- Hidden concern risk: 5

Example leads:

### 2519 S Bentley Ave, Los Angeles, CA 90064 — 91/100
- Source: Westside Rentals
- $5,250; 3 bed / 1 bath; single-family home; Rancho Park
- Pros: whole house, under $6k, natural light, open plan, rear covered patio, large private landscaped backyard, fruit trees, gated driveway, detached finished 2-car garage usable as office/playroom
- School signal: listing said Overland Avenue Elementary, tenant to verify; U.S. News showed very strong Overland stats (#16 CA elementary, 92% math/reading)
- Commute proxy: OSM route to Santa Monica Pier ~10 min, real traffic caveat
- Concern: only 1 bathroom

### 1420 Princeton St #5, Santa Monica, CA 90404 — 84/100
- Source: Coldwell Banker
- $4,800; 2 bed / 2.5 bath; townhouse; Santa Monica
- Pros: updated end-unit townhouse, high ceilings, hardwood, fireplace, modern kitchen, in-unit W/D, central HVAC, two patios, 2 secured side-by-side parking spaces
- Concerns: only 2 bedrooms; 5-unit townhouse complex; patio not real yard

### 1552 Berkeley St #1, Santa Monica, CA 90404 — 82/100
- Source: Pardee Properties
- $5,200; 3 bed / 3 bath; 1,675 sq ft townhouse/apartment; Santa Monica Mid-City
- Pros: spacious, updated, quartz counters, stainless appliances, first-floor bedroom/bath
- Concerns: listed as apartment in some places, 89 days on market, only 1 parking space, outdoor space unclear, cooling listed as none/wall heat

### 2530 S Bentley Ave, Los Angeles, CA 90064 — 81/100
- Source: Estately
- $6,300; 3 bed / 2 bath; 1,586 sq ft single-family; Rancho Park
- Pros: real house, fenced yard, garage, hardwood, open plan, guest/studio house mention
- Concerns: above ideal budget, traditional/possibly dated interior, 43 days on market

### 1234 21st St, Santa Monica, CA 90404 — initially 83/100, then verification downgraded to do-not-surface
- Initial source state: snippets suggested a promising detached 3 bed / 2.5 bath + bonus room; Zillow/Realtor access was blocked, so it was first marked evidence-limited.
- Extra-effort Zillow pass: Zillow search page and direct Zillow URL still showed a human challenge; search snippets said Zillow considered the property off-market.
- Fallback evidence: Zumper opened and confirmed house details/photos/amenities but showed rent blank; Coldwell Banker opened and confirmed $7,495, 3 bed / 2.5 bath, 1,850 sq ft, single-family, SMMUSD, but status was Closed; Realtor snippet said active at $7,495.
- Judgment: property looked high-fit if active, but source status conflicted and reliable broker page said Closed; price was far over the $6k target. Do not surface unless a fresh source proves active availability.
- Lesson: when Zillow/Realtor block, use exact-address fallbacks and compare active/off-market/closed states before surfacing. This catches false positives that look good from snippets.

Lower-priority examples:
- 2600 S Sepulveda Blvd Unit 509: decent value/commute but condo/apartment feel and Sepulveda location lowered score
- 921 10th St: good Santa Monica location/value but apartment-building feel, no pets/on-site laundry/waitlist concerns

## Output/tuning behavior

For a first POC run, include 3–5 leads and a brief “not surfaced/lower priority” note to show judgment boundaries. End with tuning questions:
- Were these worth looking at?
- Did the score match gut reaction?
- False positives?
- Should penalties be harsher for 2 bedrooms, 1 bathroom, no true yard, dated interiors, price >$6k?
- Should geography broaden or tighten?