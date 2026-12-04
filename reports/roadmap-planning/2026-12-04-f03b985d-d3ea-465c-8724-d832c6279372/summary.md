# Roadmap council summary, run 2026-12-04-f03b985d-d3ea-465c-8724-d832c6279372

Complete run: all seven specialists responded. Planning only; no application code, `CHANGELOG.md` or AUTO block was changed.
Shared plan: [TODO.md](../../../TODO.md), [ROADMAP.md](../../../ROADMAP.md).
Reports: [pm](pm.md), [seo](seo.md), [ux-ui](ux-ui.md), [full-stack](full-stack.md), [code-quality](code-quality.md), [ad-ops](ad-ops.md), [legal](legal.md).

## Discussion
All seven specialists independently found that the `ADS_ENABLED` and `NAME_DAYS_ENABLED` backlog items were stale, since both flags exist (`app.py:30,32`), default off and are tested. They also found:
- 2027 school data is partial (Toussaint and Noël are missing).
- The JSON-LD school-holiday label can show the wrong year.
- `FRANCE_SEO_YEARS` (2025-2030) is broader than the verified data.
- The legal pages are thin.
- CI does not run the unittest suite.

A draft ranking (RP-001..RP-018) and four open disputes went to all specialists for one round.

## Decisions
1. **Legal pages:** `noindex,follow`, footer-linked, excluded from the sitemap (PM decision, Legal agreed, SEO conceded). Revisit if Legal later finds a regulatory reason.
2. **Launch blockers:** LCEN identity and a privacy policy matching the ad-free state (RP-007). RP-008 is blocking via a checkable test (no external script hosts in ad-free HTML). Wording polish is advisory.
3. **Partial or unverified years:** reachable with a visible notice, `noindex` and sitemap exclusion. Not 404, and no invented dates.
4. **No `app.py` refactor or `_env_flag` helper before launch.**
5. Tasks RP-019..RP-028 were added from the discussion.

## Dissent
- UX objected to hiding 2027 entirely, and PM sided with reachable-with-notice.
- SEO first preferred 404 or noindex for unverified years, and accepted the notice-plus-noindex outcome.
- SEO and PM split on indexing the legal pages, resolved as noindex.
- Code Quality objected to RP-008 as an untestable audit, resolved as a test plus a checklist.
- No scope or priority dispute is left unresolved.

## Priority changes
- Legacy P0 items were annotated with RP IDs.
- The `ADS_ENABLED` item was ticked with evidence. The PR #24 conflict item is obsolete because #24 is merged.
- `ROADMAP.md` `## Next` was replaced with milestones M1-M5.
- Full detail is in `TODO.md`.

## Handoffs
- PM to Full-Stack: RP-019 verified dates feed RP-002.
- RP-002 gates RP-003, RP-004 and RP-005.
- RP-010 (Legal and PM) gates RP-011, RP-012, RP-013 and RP-014.
- RP-007 gates RP-023.

## Open items
- Owner input needed: publisher identity (RP-007); CMP vendor, cost and the contextual-vs-no-ads decision (RP-010); the branch-protection setting (RP-001).
- Official 2027 dates may not be published yet.
- Whether non-personalized ads without consent need counsel (Legal citations are unverified).
- Metrics-code retention (RP-025) and Nager.Date caching (RP-020).
- Specialist notes: the Code Quality and Legal agents did not read every shared-plan line, so the Challenger PR review should check those role plans against the shared plan.
