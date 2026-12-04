[Shared plan](../../../TODO.md) · [Report](../../../reports/roadmap-planning/2026-12-04-f03b985d-d3ea-465c-8724-d832c6279372/ad-ops.md)

# Ad Ops roadmap

**Role:** keep monetization safe for UX, SEO and consent. No product commitments beyond the shared plan.

## Step 1 - Public launch without ads
No Ad Ops deliverable of its own. Ad Ops co-owns the proof that ads stay off:
- RP-006: the production boot smoke test with `ADS_ENABLED` unset. It asserts no `adsbygoogle`, CMP, gtag or `/api/metrics` in the HTML, and a 404 on `/ads.txt`.
- RP-008: supports the third-party request audit of ad-free pages.
- Ad Ops puts no ad, consent or measurement code in the ad-free build.

## Step 2 - Consent and monetization readiness
Starts after RP-010. Ad Ops owns:
- RP-023: AdSense pre-application content check and slot policy sign-off.
  - Proposed slot policy: at most 2 slots, below the fold, none on legal or error pages, no sticky or interstitial formats.
- RP-013: real AdSense IDs and `ads.txt`, with a check that the `ads.txt` publisher ID matches `ADSENSE_CLIENT_ID`.
- RP-014: browser verification of the consent states, no-fill, ad blocker and CLS.
- Ad Ops supports RP-012 (CMP integration).

## Step 3 - Measure and expand
- RP-027: weekly aggregate RPM/CTR/viewability report by page type and consent state.
- Premium networks stay deferred under RP-018 (PM).

## Open inputs
- RP-010: CMP vendor and cost, and whether non-consented visitors get contextual ads or no ads. The code currently makes no ad request without consent.
- AdSense account ownership and publisher identity.
