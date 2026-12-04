# Full-Stack roadmap

Shared plan: [TODO.md](../../../TODO.md) ·
Report: [full-stack.md](../../../reports/roadmap-planning/2026-12-04-f03b985d-d3ea-465c-8724-d832c6279372/full-stack.md)

Role scope: implementation only. No new product commitments; priorities follow
the shared plan.

## Step 1 - Public launch without ads

- Make CI a real gate: run the unit tests and require the check (RP-001).
- Add one table-driven `is_partial(year, zone)` helper and reuse it in UI,
  JSON-LD, sitemap and robots meta (RP-002). 2027 stays partial; no invented dates.
- Implement SEO policies in code: JSON-LD label and parity test (RP-003),
  noindex and sitemap exclusion (RP-004), UX states and ad-free DOM (RP-005).
- Add a production-mode ad-free boot smoke job (RP-006).
- Support Legal: template text (RP-007, after RP-029) and the RP-008 audit using the RP-006 helper.
- Record data source and verification date next to the data (RP-019, with PM).
- Fix layout defects from the viewport pass (RP-021).

## Step 2 - Consent and monetization readiness

- Integrate the chosen CMP and persist consent (RP-012), after RP-010 and RP-011.
- Add the publisher-ID/`ads.txt` check with Ad Ops (RP-013).
- Minimise stored metrics data as Legal decides (RP-025).
- Post-deploy sitemap check after go-live (RP-028).

## Step 3 - Measure and expand

- Per-year Nager.Date cache once confirmed needed (RP-020).

## Constraints

- No `app.py` refactor or `_env_flag` helper before launch (PM decision).
- `ADS_ENABLED` and `NAME_DAYS_ENABLED` are already implemented and tested;
  no further work.
