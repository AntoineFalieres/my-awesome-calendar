# Code Quality Challenger TODO

Shared plan: [TODO.md](../../../TODO.md)
Report: [code-quality.md](../../../reports/roadmap-planning/2026-12-04-f03b985d-d3ea-465c-8724-d832c6279372/code-quality.md)

I own no shared tasks. These are review items, each with a shared RP ID.

## P0 reviews
- [ ] **RP-001 (P0, review; owner: Full-Stack)** Confirm the workflow runs `python -m unittest discover` and that a deliberately failing test on a throwaway PR turns the check red. Done when: the red run is recorded. Open: the branch-protection setting needs owner input.
- [ ] **RP-002 (P0, review; owner: Full-Stack)** Confirm `is_partial` is a single pure helper with a test that 2027 is partial and 2025 and 2026 are complete. Done when: no second year list exists, and source and verification date are noted next to the data.
- [ ] **RP-003 (P0, review; owner: SEO)** Confirm the JSON-LD parity test enumerates sitemap URLs dynamically and uses mocked Nager data. Depends on: RP-002.
- [ ] **RP-004 (P0, review; owner: SEO)** Confirm a test asserts that a partial page has `noindex` and is absent from the sitemap, from the same flag. Depends on: RP-002.
- [ ] **RP-006 (P0, review; owner: Full-Stack)** Confirm the production boot job asserts 200 on `/` and 404 on `/ads.txt` and `/api/metrics/revenue`. Depends on: RP-001.
- [ ] **RP-008 (P0, review; owner: Legal)** Confirm a test asserts no external script hosts in the ad-free HTML. Depends on: RP-006.
- [ ] **RP-009 (P0, review; owner: PM)** Confirm each tick links to evidence.

## P1 reviews
- [ ] **RP-012 (P1, review; owner: Full-Stack)** Confirm consent tests cover the consented, non-consented and policy-version-change states. Depends on: RP-010, RP-011.
- [ ] **RP-025 (P1, review; owner: Legal)** Confirm stored fields match the retention decision. Depends on: RP-010.
- [ ] **RP-014 (P1, review; owner: Ad Ops)** Decide whether the revenue-metrics code earns its complexity. Depends on: RP-012, RP-013.

## P2 reviews
- [ ] **RP-020 (P2, review; owner: Full-Stack)** Confirm the per-year cache is simple and tested.
