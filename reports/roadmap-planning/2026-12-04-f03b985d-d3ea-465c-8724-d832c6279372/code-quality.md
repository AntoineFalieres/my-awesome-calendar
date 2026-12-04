# Code Quality Challenger report, 2026-12-04

## Initial recommendations
- P0: make CI real (`unittest`, required check). Add a data-coverage model with a single `is_partial`, JSON-LD label and parity fixes, and a production boot smoke test.
- P1: launch verification as named tests, and housekeeping of stale TODO items.
- P2: consent, AdSense and expansion.
- Challenged as over-engineering or untestable:
  - the revenue-metrics endpoints before traffic exists
  - the generic multi-country scaffolding
  - "verify against sources" without a pass/fail
  - the roughly 27 generic AUTO review lines

## Discussion response
- Agreed with RP-001 to RP-006 and RP-009 to RP-018. For RP-001 I corrected pytest to unittest.
- Objected to the RP-008 "audit" without a testable end state. It was resolved as blocking via a checkable test.
- Agreed the noindex decision for legal pages is implementable as one flag. Supported restricting public exposure to verified years through the RP-002 flag.
- Agreed no `_env_flag` refactor before launch.
- Added: the unsupported-year decision (resolved: reachable with notice, noindex and sitemap exclusion).

## Final priorities and rationale
All items are review gates on shared RP IDs. Priorities follow the shared plan unchanged.
RP-001 comes first because without enforced tests nothing else can be trusted.

## Roadmap/TODO changes
- Two role files only. No shared priority was changed.

## Dependencies
- RP-006 depends on RP-001.
- RP-003 and RP-004 depend on RP-002.
- RP-008 depends on RP-006.
- RP-012 depends on RP-010 and RP-011.

## Evidence
- `app.py:30,32`: the feature flags.
- `app.py:269,284,385,607,739,760`: the ADS_ENABLED gating.
- `app.py:478,709`: the NAME_DAYS_ENABLED gating.
- `tests/test_site.py:126,137,151,240,247`.
- `tests/test_name_days.py:68`.
- `.github/workflows/ci-sanity.yml`: it runs only `py_compile`, import and curl smoke tests. The `deployment-sanity` job does not set production mode.
- The coordinator reported the unittest suite passing locally (36 tests). I did not run it.
- `FRANCE_SEO_YEARS` covers 2025 to 2030, broader than the verified data.

## Unresolved concerns
- The branch-protection setting needs owner input.
- The sitemap and landing pages for 2028 to 2030 need a clear policy via the RP-002 flag.
- Whether the revenue-metrics code is worth keeping (revisit at RP-014).
- Live-API flakiness if any test skips mocking.

## Links
- Plan files: [ROADMAP.md](../../../planning/agents/code-quality/ROADMAP.md), [TODO.md](../../../planning/agents/code-quality/TODO.md)
- Summary: [summary.md](summary.md)
