# Code Quality Challenger: PR #33 review

Run: 2026-12-04-f03b985d-d3ea-465c-8724-d832c6279372 · [summary](summary.md)

Limits: the Challenger had no shell and could not run `gh pr diff`. The coordinator confirmed the PR file list separately.

## Passed
- RP-001..RP-028 are all defined, with no gaps or duplicates.
- Every dependency target exists and there are no cycles.
- The relative links resolve.
- The evidence claims were spot-checked: `app.py:30,32`, `base.html:56`, CI runs only `py_compile`.

## Findings (no blocking items)
### Important
1. Publisher identity has no RP ID or owner, although RP-007, RP-015, RP-023, RP-013, RP-014 and RP-022 wait on it. Fix: add RP-029 (P0, owner input, PM) and make RP-007 depend on it.
2. CLS threshold conflict: UX says ≤ 0.05; shared RP-014 and Ad Ops say ≤ 0.1. Fix: keep ≤ 0.1.
3. The slot policy is duplicated between the UX and Ad Ops plans. Fix: one canonical list in shared RP-023, and RP-014 only verifies it.
4. RP-028 is P1/Step 2 in `TODO.md` but sits under M5 (P2) in `ROADMAP.md`. Fix: align (P1, depends on go-live).
5. RP-008 has three overlapping assertions across RP-006, RP-008 and the Legal and Ad Ops plans, and "no cookies" is not covered by the test. Fix: one shared helper plus a `Set-Cookie` assertion.
6. The Legal plan omits the RP-011 copy approval.
7. The PM RP-019 line drops "annual update owner" and the shared done-when.
8. Code Quality plan: the RP-002 done-when was misplaced, the RP-014 review added scope, and several review lines lacked a done-when.
9. Untestable criteria: RP-002 "no date is invented", RP-004 open-ended outcomes, RP-005 contrast check, and SEO RP-016 extra criteria.
10. Role lines lack or differ from the shared done-when. Use the pointer pattern.

### Nits
11. RP-022 and RP-009 dependencies. 12. RP-016 "PM-optional" wording. 13. ROADMAP dependency order incomplete. 14. SEO RP-004 wording. 15. Full-Stack roadmap omits RP-021 and RP-028. 16. Full-Stack RP-025 prejudges Legal. 17. UX RP-011 extra criteria.

## Pair-programming questions
Single HTML-assertion helper for RP-006 and RP-008? `/france` as a 301 to the current verified year? Is the revenue-metrics endpoint worth keeping?

## Approval Signal
Conditional approval. The planning is sound. Recommend fixing items 1-3, 6 and 7 before merge. Items 4, 5 and 8-10 can go in the same commit. Nits are optional.

## Re-check after fix round (commit 2fc3dff)
Items 1-10 and nits 11-17 are resolved. IDs RP-001..RP-029 are unique, with no cycles and no broken links.

Remaining, non-blocking (left for the user to decide; one fix round only):
- Medium: RP-029 says the publisher identity must not go in a public commit without owner consent, while RP-007 puts the Legal text into committed templates. Record the owner's consent, or inject the values by config.
- Low: `pm.md` still says "Publisher identity (RP-007)"; use RP-029.
- Low: `code-quality.md` says to revisit the metrics code at RP-014; use RP-025.
- Low: the summary says RP-010 gates RP-013, but the shared plan has RP-013 depending only on RP-023.
- Low: RP-004 `/france` has no fallback when no year is complete; the UX plan's contrast record should say RP-021.

Approval Signal: Approved.
