[Shared plan](../../../TODO.md) · [Report](../../../reports/roadmap-planning/2026-12-04-f03b985d-d3ea-465c-8724-d832c6279372/ad-ops.md)

# Ad Ops roadmap

**Role:** keep monetization safe for UX, SEO and consent. No product commitments beyond the shared plan.

## Step 1 - Public launch without ads
No Ad Ops deliverable of its own. Ad Ops co-owns the proof that ads stay off:
- RP-006: contributes assertions to the shared `assert_ad_free_response` helper (no `adsbygoogle`, CMP, gtag, `/api/metrics`, no `Set-Cookie`).
- RP-008: supports the third-party request audit of ad-free pages, which reuses that helper.
- Ad Ops puts no ad, consent or measurement code in the ad-free build.

## Step 2 - Consent and monetization readiness
Starts after RP-010. Ad Ops owns:
- RP-023: AdSense pre-application content check and the canonical [slot policy](../../../TODO.md) (defined in the shared RP-023 only).
- RP-013: real AdSense IDs and `ads.txt`, with a check that the `ads.txt` publisher ID matches `ADSENSE_CLIENT_ID`.
- RP-014: browser verification of the consent states, no-fill, ad blocker and CLS ≤ 0.1; it verifies the RP-023 slot policy and adds no rules.
- Ad Ops supports RP-012 (CMP integration).

## Step 3 - Measure and expand
- RP-027: weekly aggregate RPM/CTR/viewability report by page type and consent state.
- Premium networks stay deferred under RP-018 (PM).

## Open inputs
- RP-010: CMP vendor and cost, and whether non-consented visitors get contextual ads or no ads. The code currently makes no ad request without consent.
- AdSense account ownership (publisher identity comes from RP-029).
