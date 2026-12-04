# PM report

## Initial recommendations
P0: ship the France calendar without ads. Verify 2027 data (Toussaint and Noël are missing), fix the JSON-LD label, merge the CI work. P1: legal review, then consent and AdSense. P2: expansion after a traffic baseline. Reject horoscope, sponsorship link and "on-going events" (no acquisition or revenue hypothesis).

## Discussion response
- (a) Legal pages `noindex,follow` and sitemap-excluded, unless Legal names a regulatory reason.
- (b) Blocking for launch: LCEN identity, a privacy policy matching the ad-free state, and RP-008 as a checkable test. Everything else is advisory.
- (c) Partial years stay reachable with notice, `noindex` and sitemap exclusion.
- (d) No `app.py` refactor before launch.
- Added tasks: RP-019 (sourcing official dates), RP-022 (go/no-go), RP-028 (Search Console), RP-029 (publisher identity from the owner).

## Final priorities and rationale
P0 RP-001 to RP-008, RP-019, RP-021, RP-022, RP-029 block launch, because without launch there is no traffic or revenue. P1 RP-010 to RP-016 and RP-023 to RP-025 and RP-028 block ads. P2 RP-017, RP-018, RP-020, RP-026 and RP-027 wait for traffic.

## Roadmap/TODO changes
PM-role files only; the shared plan is unchanged.

## Dependencies
RP-022 depends on the launch-gate items; RP-007 depends on RP-029; RP-028 depends on RP-004 and RP-022. RP-017 depends on RP-028. RP-023 depends on RP-007.

## Evidence
- `app.py:30` and `:32` (`ADS_ENABLED`, `NAME_DAYS_ENABLED`).
- `tests/test_site.py:126`, `:151`, `:240` and `:247`.
- The 2027 data in `app.py:104-137` lacks Toussaint and Noël.
- Coordinator-verified: PR #24 merged; `ci-sanity.yml` does not run unittest; 36 tests pass locally.

## Unresolved concerns
- Official 2027 dates may not be published.
- Publisher identity (RP-007).
- CMP vendor, cost and the contextual-versus-no-ads decision (RP-010).
- The branch-protection setting (RP-001).

## Links
- [TODO.md](../../../TODO.md)
- [ROADMAP.md](../../../ROADMAP.md)
- [summary.md](summary.md)
- [planning/agents/pm/ROADMAP.md](../../../planning/agents/pm/ROADMAP.md)
- [planning/agents/pm/TODO.md](../../../planning/agents/pm/TODO.md)
