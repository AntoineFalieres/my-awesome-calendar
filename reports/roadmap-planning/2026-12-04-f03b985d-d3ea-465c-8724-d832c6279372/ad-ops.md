# Ad Ops report

## Initial recommendations
- Close the `ADS_ENABLED` item: it defaults off (`app.py:30`) and is covered by tests.
- Consent wiring is largely in place: TCF listener, Consent Mode default of denied, ad script injected only after consent, non-personalized ads without opt-in (`static/site.js`), and the "Gérer les cookies" control (`base.html:56`).
- Missing: a real CMP URL, real AdSense IDs and `ads.txt` publisher ID, and a real-browser test.
- Proposed placements: at most 2 slots, below the fold, none on legal or error pages, no sticky formats.

## Discussion response
- Agreed with RP-001 to RP-018.
- Added: the AdSense pre-application check (now RP-023), the contextual-vs-no-ads decision in RP-010, and the revenue report (now RP-027).
- Agreed that thin pages hurt AdSense approval, and that there is no app.py refactor before launch.
- Legal-page indexing is for Legal and SEO to decide.

## Final priorities and rationale
- P0 (co-owner): RP-006 and RP-008 prove the ad-free state.
- P1: RP-023, then RP-013, then RP-014. Approval has external lead time.
- P2: RP-027.

## Roadmap/TODO changes
- Ad Ops files created at `planning/agents/ad-ops/`.
- Stale Ad Ops items are annotated through RP-009.

## Dependencies
RP-001 -> RP-006 -> RP-008. RP-007 -> RP-023 -> RP-013. RP-010 -> RP-011 -> RP-012. RP-012 and RP-013 -> RP-014 -> RP-027.

## Evidence
`app.py:30`, `app.py:284`, `app.py:607`, `static/site.js` (consent default, TCF), `base.html:56`, `tests/test_site.py` (ads on/off tests), `ads.txt` (placeholder ID).

## Unresolved concerns
- CMP vendor and cost, and whether non-consented visitors get contextual ads or no ads (RP-010).
- AdSense account ownership and publisher identity (RP-007).
- Slots are `hidden` until consent, which could cause layout shift. RP-014 must measure this.
- The policy and the code differ on non-consented behavior.

## Links
- [Shared plan](../../../TODO.md)
- [Ad Ops TODO](../../../planning/agents/ad-ops/TODO.md)
- [Ad Ops roadmap](../../../planning/agents/ad-ops/ROADMAP.md)
- [summary.md](summary.md)
