[Shared plan](../../../TODO.md) · [Report](../../../reports/roadmap-planning/2026-12-04-f03b985d-d3ea-465c-8724-d832c6279372/ad-ops.md)

# Ad Ops TODO

No Ad Ops-owned P0 work. Co-owned P0 work is listed first.

Shared plan owns wording and done-when. Role lines give the ID and the Ad Ops note.

## P0 (co-owner)
- [ ] **RP-006** Ad Ops supplies assertions for the shared `assert_ad_free_response` helper (ad, CMP, gtag, `/api/metrics`, `Set-Cookie`).
- [ ] **RP-008** Review the audit for ad vendors; no separate assertion.

## P1
- [ ] **RP-023** Own the canonical slot policy and the AdSense content check; PM signs off.
- [ ] **RP-013** Production AdSense IDs and `ads.txt` publisher-ID check.
- [ ] **RP-014** Browser verification of the consent states, no-fill, ad blocker and CLS ≤ 0.1; placements are checked against the RP-023 slot policy only.
- [ ] **RP-012** Review that Consent Mode stays at its denied default until the CMP signals consent. Done when: Ad Ops confirms.

## P2
- [ ] **RP-027** Weekly aggregate RPM/CTR/viewability report by page type and consent state, aggregate data only.

## Stale items (see RP-009)
- "Ad Ops: configure Consent Mode before ad initialization" is implemented (`static/site.js` consent default). It stays open for verification only (RP-014).
- The "Ad Ops: review ... merged PR" AUTO lines are noise. They are reconciled by RP-009 through a manual note only, without editing the AUTO blocks.
