# SEO report (2026-12-04)

## Initial recommendations
- Fix the JSON-LD label: the name is built as `f"{name} {year}"` with the page year, so the 2025-12-20 break appears as "Noël 2026".
- Noindex and sitemap-exclude partial or empty pages. Add a parity test of rendered dates against JSON-LD.
- Legal pages: `noindex,follow`, footer-linked.
- Metadata matrix and Event schema are PM-optional, with no revenue promise.

## Discussion response
- Agreed with RP-001 to RP-006.
- RP-007 and RP-008 launch-blocking status was left to PM.
- I conceded the legal-page index question, then PM decided on `noindex,follow` and Legal agreed.
- I asked for RP-002 to also cover public-holiday fetch failures.
- I raised the `/france` 302.

## Final priorities and rationale
- P0: RP-003 and RP-004 prevent wrong or thin pages being indexed at launch.
- P1: RP-015, RP-016 and RP-028.
- P2: RP-017.

## Roadmap/TODO changes
- Role files under `planning/agents/seo/` only. No shared priorities were changed.

## Dependencies
- RP-003 and RP-004 depend on RP-002.
- RP-006 provides the ad-free HTML check.
- PM supplies the verified year list.

## Evidence
- `app.py`: the school page JSON-LD builds `f"{period['name']} {year} – zone {zone}"`.
- `app.py`: `sitemap_xml` lists `/france/{year}` and `/public-holidays` for every year in `FRANCE_SEO_YEARS` (2025–2030).
- `app.py`: `/france` uses `redirect()`, whose default is 302.
- `tests/test_site.py:274`: 2025-12-20 appears in the 2026 events.
- Not checked: the templates, the school-holiday data and the real 2027 gaps.

## Unresolved concerns
- Noindex on unverified years costs long-tail traffic until the data is verified.
- Changing the sitemap or canonical after launch resets crawl signals.
- If Legal later finds a regulatory reason to index the legal pages, RP-015 should be revisited.

## Links
- [TODO](../../../TODO.md)
- [ROADMAP](../../../ROADMAP.md)
- [summary](summary.md)
- [SEO ROADMAP](../../../planning/agents/seo/ROADMAP.md)
- [SEO TODO](../../../planning/agents/seo/TODO.md)
