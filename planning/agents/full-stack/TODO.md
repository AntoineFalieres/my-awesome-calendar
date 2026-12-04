# Full-Stack TODO

Shared plan: [TODO.md](../../../TODO.md) ·
Report: [full-stack.md](../../../reports/roadmap-planning/2026-12-04-f03b985d-d3ea-465c-8724-d832c6279372/full-stack.md)

Priorities and IDs are owned by the shared plan; this file only lists Full-Stack
slices.

## P0

- [ ] **RP-001 (P0, owner: Full-Stack; with: Code Quality)** Add a CI step
  running `python -m unittest discover -s tests` in `.github/workflows/ci-sanity.yml`
  with network calls mocked. The repo owner marks the check required on `main`.
  Depends on: none. Done when: a failing test turns CI red.
- [ ] **RP-002 (P0, owner: Full-Stack; with: PM, Code Quality)** Implement
  `is_partial(year, zone)` (complete only with all five expected school periods;
  public-holiday fetch failure counts as partial) and use it everywhere.
  Depends on: none. Done when: tests assert 2027 partial and 2025/2026 complete.
- [ ] **RP-003 (P0, Full-Stack slice; owner: SEO)** Take the JSON-LD label year
  from the period start and write the parity test over every dynamic sitemap URL.
  Depends on: RP-002. Done when: the parity test passes.
- [ ] **RP-004 (P0, Full-Stack slice; owner: SEO)** Emit `noindex,follow` and
  drop partial pages from the sitemap using the RP-002 flag; handle `/france`.
  Depends on: RP-002. Done when: the sitemap/noindex test passes.
- [ ] **RP-005 (P0, Full-Stack slice; owner: UX/UI)** Render the partial notice,
  loading/empty/error states, and gate `.ad-slot` and the cookie link on
  `ADS_ENABLED`. Depends on: RP-002 (notice). Done when: Flask-client tests pass.
- [ ] **RP-006 (P0, owner: Full-Stack; with: Ad Ops, Code Quality)** Add the
  production-mode ad-free boot CI job. Depends on: RP-001. Done when: the job
  fails if a gated reference leaks.
- [ ] **RP-007 (P0, Full-Stack slice; owner: Legal)** Put the Legal-supplied
  text into the templates, with ad wording conditional on `ADS_ENABLED` and a
  test. Depends on: PM supplies publisher identity. Done when: the test passes.
- [ ] **RP-008 (P0, Full-Stack slice; owner: Legal)** Add a test that ad-free
  HTML has no external script hosts and fix any findings. Depends on: RP-006.
- [ ] **RP-019 (P0, Full-Stack slice; owner: PM)** Store source URL and
  verification date beside the school-holiday data. Depends on: PM verification.
- [ ] **RP-021 (P0, Full-Stack slice; owner: UX/UI)** Fix layout defects found
  in the 360/768/1280 px pass. Depends on: RP-005.

## P1

- [ ] **RP-012 (P1, owner: Full-Stack; with: Ad Ops, Legal)** Integrate the
  CMP and persist consent. Depends on: RP-010, RP-011.
- [ ] **RP-013 (P1, Full-Stack slice; owner: Ad Ops)** Startup/CI check that the
  `ads.txt` publisher ID matches `ADSENSE_CLIENT_ID`. Depends on: RP-023.
- [ ] **RP-025 (P1, Full-Stack slice; owner: Legal)** Stop storing IP/user agent
  in `/api/metrics/revenue`. Depends on: RP-010.
- [ ] **RP-028 (P1, Full-Stack slice; owner: SEO)** Post-deploy check that
  sitemap URLs return 200 on `SITE_URL`. Depends on: RP-004.

## P2

- [ ] **RP-020 (P2, owner: Full-Stack)** Per-year Nager.Date cache after
  checking whether pages fetch per request. Depends on: none.

## Open input needed

- Branch-protection setting (RP-001), publisher identity (RP-007), CMP vendor
  and contextual-vs-no-ads decision (RP-010).
