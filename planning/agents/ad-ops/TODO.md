[Shared plan](../../../TODO.md) · [Report](../../../reports/roadmap-planning/2026-12-04-f03b985d-d3ea-465c-8724-d832c6279372/ad-ops.md)

# Ad Ops TODO

No Ad Ops-owned P0 work. Co-owned P0 work is listed first.

## P0 (co-owner)
- [ ] **RP-006 (P0, owner: Full-Stack; with: Ad Ops)** Ad Ops supplies the assertions for the ad-free boot smoke test. Depends on: RP-001. Done when: the CI job fails if any ad/CMP/gtag/`/api/metrics` reference appears with `ADS_ENABLED` unset, or if `/ads.txt` returns anything but 404.
- [ ] **RP-008 (P0, owner: Legal; with: Ad Ops)** Review the third-party request audit for ad vendors. Depends on: RP-006. Done when: no Google ad or consent requests appear on ad-free pages.

## P1
- [ ] **RP-023 (P1, owner: Ad Ops; with: PM)** AdSense pre-application content check and slot policy sign-off. Depends on: RP-007. Done when: PM signs off.
- [ ] **RP-013 (P1, owner: Ad Ops; with: Full-Stack)** Production AdSense IDs and `ads.txt`, with a startup or CI check that the `ads.txt` publisher ID matches `ADSENSE_CLIENT_ID`. Depends on: RP-023. Done when: the check fails on mismatch.
- [ ] **RP-014 (P1, owner: Ad Ops; with: UX/UI, Full-Stack)** Browser verification for no consent, ads-only consent and full consent. It also covers no-fill, ad blocker and mobile CLS ≤ 0.1 with no regression against the ad-free baseline. Depends on: RP-012, RP-013. Done when: results are recorded in `reports/`.
- [ ] **RP-012 (P1, owner: Full-Stack; with: Ad Ops, Legal)** Ad Ops reviews that Consent Mode stays at its denied default until the CMP signals consent. Depends on: RP-010, RP-011. Done when: Ad Ops confirms.

## P2
- [ ] **RP-027 (P2, owner: Ad Ops)** Weekly aggregate RPM/CTR/viewability report by page type and consent state. It uses aggregate data only, with a minimum of about 1,000 pageviews per segment. Depends on: RP-014. Done when: the first report is saved.

## Stale items (see RP-009)
- "Ad Ops: configure Consent Mode before ad initialization" is implemented (`static/site.js` consent default). It stays open for verification only (RP-014).
- The "Ad Ops: review ... merged PR" AUTO lines are noise. They are reconciled by RP-009 through a manual note only, without editing the AUTO blocks.
