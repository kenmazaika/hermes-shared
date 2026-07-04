# Apartment Rental Scouting Skill

A Hermes Agent skill for finding, inspecting, scoring, and summarizing rental apartment/house listings.

It is designed for noisy rental-search workflows where listing portals may be blocked, duplicated, stale, or inconsistent. The skill emphasizes verification, address-level deduplication, confidence labeling, and concise shareable recommendations.

## What's included

- `SKILL.md` — main Hermes skill definition and workflow.
- `references/` — supporting references and output formats.

## How to use in Hermes

Copy this folder into your Hermes skills directory, for example:

```bash
mkdir -p ~/.hermes/skills/productivity
cp -R apartment-rental-scouting ~/.hermes/skills/productivity/apartment-rental-scouting
```

Then ask Hermes to use the `apartment-rental-scouting` skill for rental searches, apartment scouting, or recurring housing digests.

## Notes

This skill is intentionally source-agnostic. It can use web search, browser inspection, maps/routing, and listing mirror pages depending on the tools available in your Hermes setup.
