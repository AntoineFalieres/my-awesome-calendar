# Code Quality Challenger TODO

Shared plan: [TODO.md](../../../TODO.md)
Report: [code-quality.md](../../../reports/roadmap-planning/2026-12-04-f03b985d-d3ea-465c-8724-d832c6279372/code-quality.md)

I own no shared tasks. These are review items, each with a shared RP ID. Priority, owner and dependencies are in the shared plan.

## P0 reviews
- [ ] **RP-001 (review)** Confirm the workflow runs `python -m unittest discover` and that a deliberately failing test on a throwaway PR turns the check red. Done when: the red run is recorded. Open: the branch-protection setting needs owner input.
- [ ] **RP-002 (review)** Confirm `is_partial` is a single pure, table-driven helper. Done when: no second year list exists and the 2027-partial and 2025/2026-complete test is present.
- [ ] **RP-003 (review)** Confirm the parity test enumerates sitemap URLs dynamically with mocked Nager data. Done when: no hard-coded URL list exists in the test.
- [ ] **RP-004 (review)** Confirm the noindex and sitemap-exclusion tests read the same `is_partial` flag. Done when: both tests call the helper, and the 404 and `/france` 301 cases are tested.
- [ ] **RP-006 (review)** Confirm the production job sets `ENV=production` and `SITE_URL`, leaves `ADS_ENABLED` unset, and uses the shared `assert_ad_free_response` helper. Done when: the job asserts 200 on `/` and 404 on `/ads.txt` and `/api/metrics/revenue`.
- [ ] **RP-008 (review)** Confirm the audit reuses the RP-006 helper rather than adding a second assertion. Done when: only one helper asserts external hosts and `Set-Cookie`.
- [ ] **RP-009 (review)** Confirm each tick links to evidence. Done when: every ticked manual item cites code or a test.

## P1 reviews
- [ ] **RP-012 (review)** Confirm consent tests cover the consented, non-consented and policy-version-change states. Done when: one test exists per state.
- [ ] **RP-025 (review)** Confirm stored fields match the retention decision, and ask whether the revenue-metrics endpoint earns its complexity (remove it if not). Done when: the fields are confirmed and the keep-or-remove outcome is recorded.

## P2 reviews
- [ ] **RP-020 (review)** Confirm the per-year cache is simple and tested. Done when: a test shows no refetch within the TTL.
