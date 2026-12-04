# Full-Stack TODO

Shared plan: [TODO.md](../../../TODO.md) ·
Report: [full-stack.md](../../../reports/roadmap-planning/2026-12-04-f03b985d-d3ea-465c-8724-d832c6279372/full-stack.md)

Priorities, dependencies and done-when are owned by the shared plan; this file
only lists Full-Stack slices.

## P0

- [ ] **RP-001** Add the CI step running `python -m unittest discover -s tests` in `.github/workflows/ci-sanity.yml` with network calls mocked. The repo owner marks it required on `main`.
- [ ] **RP-002** Implement `is_partial(year, zone)` and use it everywhere.
- [ ] **RP-003** Take the JSON-LD label year from the period start; write the parity test over every dynamic sitemap URL.
- [ ] **RP-004** Emit `noindex,follow`, drop partial pages from the sitemap, return 404 for out-of-range years and 301 `/france` to `/france/<current verified year>`, all from the RP-002 flag.
- [ ] **RP-005** Render the partial notice and loading/empty/error states; gate `.ad-slot` and the cookie link on `ADS_ENABLED`.
- [ ] **RP-006** Add the production-mode ad-free boot CI job and create the shared `assert_ad_free_response` test helper.
- [ ] **RP-007** Put the Legal-supplied text into the templates, with ad wording conditional on `ADS_ENABLED`. Waits on RP-029.
- [ ] **RP-008** Reuse the RP-006 helper for the audit; fix findings (self-host). No second assertion.
- [ ] **RP-019** Store source URL and verification date beside the school-holiday data. Waits on PM verification.
- [ ] **RP-021** Fix layout defects found in the 360/768/1280 px pass.

## P1

- [ ] **RP-012** Integrate the CMP and persist consent.
- [ ] **RP-013** Startup/CI check that the `ads.txt` publisher ID matches `ADSENSE_CLIENT_ID`.
- [ ] **RP-025** Apply Legal's retention decision to the fields stored by `/api/metrics/revenue`.
- [ ] **RP-028** Post-deploy check that sitemap URLs return 200 on `SITE_URL`; runs after go-live (RP-022).

## P2

- [ ] **RP-020** Per-year Nager.Date cache after checking whether pages fetch per request.

## Open input needed

- Branch-protection setting (RP-001), publisher identity (RP-029, blocks RP-007), CMP vendor and contextual-vs-no-ads decision (RP-010).
