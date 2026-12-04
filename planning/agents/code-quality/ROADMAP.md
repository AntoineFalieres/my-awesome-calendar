# Code Quality Challenger roadmap

Shared plan: [TODO.md](../../../TODO.md)
Report: [code-quality.md](../../../reports/roadmap-planning/2026-12-04-f03b985d-d3ea-465c-8724-d832c6279372/code-quality.md)

Role: challenge complexity and untestable criteria and review test and CI quality.
I don't own any shared task. I add review criteria only and no product commitments.

## Step 1 - Public launch without ads
- RP-001: CI runs `python -m unittest discover`. Run it on PRs and make it a required check.
- RP-002: review that `is_partial` is pure and table-driven. 2027 is partial and 2025 and 2026 are complete.
- RP-003/RP-004: review that the parity test enumerates `/sitemap.xml` dynamically. Noindex and sitemap exclusion both use the RP-002 flag.
- RP-006: review that the production job sets `ENV=production` and `SITE_URL`, leaves `ADS_ENABLED` unset, returns 404 for `/ads.txt` and `/api/metrics/revenue`, and uses the shared helper.
- RP-008: review that the audit reuses the RP-006 helper (external hosts, `Set-Cookie`) with no duplicate assertion.
- RP-009: review that ticks are evidence-backed.

## Step 2 - Consent and monetization readiness
- RP-012/RP-025: review that stored consent fields are minimal and that tests cover consent states.
- RP-025: also ask whether the revenue-metrics endpoint earns its complexity.

## Step 3 - Measure and expand
- RP-020: review that the cache is simple and has no premature abstraction.

## Constraints
- No `app.py` refactor and no `_env_flag` helper before launch (council decision).
- Mock network calls in tests. No tests that depend on live APIs.
