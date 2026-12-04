# Full-Stack report

## Initial recommendations

- `ADS_ENABLED` (`app.py:30`) and `NAME_DAYS_ENABLED` (`app.py:32`) are already
  implemented and tested, so the TODO items are stale.
- PR #24 is merged; only the missing CI test gate remains.
- Bugs: JSON-LD label uses the page year ("Noël 2026" for the 2025-12-20
  break); 2027 lacks Toussaint and Noël but `FRANCE_SEO_YEARS` is 2025-2030 and
  the sitemap lists partial years.
- Priorities: CI tests, coverage flag, JSON-LD fix and parity test,
  production ad-free smoke test, view-state verification; consent work in P1.

## Discussion response

- Agreed with the draft ranking. RP-002 uses one data-driven `is_partial` rule.
- Legal-page noindex: no technical objection; implemented as a template meta tag
  with a test.
- Verified-years-only exposure: agreed; partial years stay reachable, noindexed.
- No `app.py` refactor before launch: agreed.
- Added RP-019 (source/verification note) and RP-020 (Nager.Date cache).

## Final priorities and rationale

P0: RP-001, RP-002, RP-003/004/005 (code slices), RP-006, RP-007/008 (template
and test slices), RP-019, RP-021. P1: RP-012, RP-013, RP-025, RP-028.
P2: RP-020. Rationale: stop launching unverified data and ungated tests first;
consent work waits for the legal decision.

## Roadmap/TODO changes

See [ROADMAP](../../../planning/agents/full-stack/ROADMAP.md) and
[TODO](../../../planning/agents/full-stack/TODO.md). No shared priorities changed.

## Dependencies

RP-003, RP-004, RP-005 (notice) depend on RP-002; RP-006 on RP-001; RP-008 on
RP-006; RP-012 on RP-010 and RP-011; RP-013 on RP-023.

## Evidence

- `app.py`: ADS_ENABLED gating (lines 30, 276-300, 385, 604-610, 739, 760);
  school table and 2027 gap; `FRANCE_SEO_YEARS` (line 25); label built at
  `france_school_holidays_page`; sitemap builder.
- `tests/test_site.py:111-177, 240-251`; `tests/test_name_days.py:68`.
- `.github/workflows/ci-sanity.yml`: py_compile, import, smoke checks only.
- `gh pr view 24`: MERGED. Coordinator: 36 unit tests pass locally.

## Unresolved concerns

- Branch protection is a repo-owner setting.
- Whether pages call Nager.Date per request is unverified (RP-020).
- Hardcoded school data needs an annual owner (RP-019).
- In-process rate limiter/cache do not scale across multiple workers.

## Links

- [Shared TODO](../../../TODO.md)
- [Full-Stack ROADMAP](../../../planning/agents/full-stack/ROADMAP.md)
- [Full-Stack TODO](../../../planning/agents/full-stack/TODO.md)
- [summary.md](summary.md)
