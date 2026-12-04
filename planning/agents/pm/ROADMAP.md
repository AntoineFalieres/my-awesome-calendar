# PM roadmap

Shared plan: [TODO.md](../../../TODO.md) · Report: [pm.md](../../../reports/roadmap-planning/2026-12-04-f03b985d-d3ea-465c-8724-d832c6279372/pm.md)

## Role scope
Scope, data truth, launch gate, and deferral discipline. No product commitments beyond the shared plan.

## Phases
1. **Step 1, launch without ads:** RP-029 (publisher identity from the owner), RP-019 (source official dates, name the annual update owner), RP-002 (wording approval), RP-009 (reconcile stale backlog), RP-022 (go/no-go checklist). The blocking list for RP-007 is limited to LCEN identity and a privacy policy matching the ad-free state. RP-008 is blocking via a checkable test.
2. **Step 2, consent and ads (starts after RP-010):** RP-010 (with Legal), RP-023 sign-off.
3. **Step 3, measure and expand:** RP-017, RP-018 and RP-026 only after the traffic baseline.

## Rules
- Partial or unverified years inside the supported range stay reachable with a notice, `noindex` and sitemap exclusion, and never carry invented dates. Years outside the range return 404 (RP-004).
- Legal pages are `noindex,follow` and sitemap-excluded.
- No `app.py` refactor before launch.
- Ideas without an acquisition or revenue hypothesis are rejected (horoscope, sponsorship link, "on-going events").

## Risks
- Official 2027 dates may not be published yet.
- Publisher identity (RP-029, blocks RP-007) and the CMP decision (RP-010) need owner input.
