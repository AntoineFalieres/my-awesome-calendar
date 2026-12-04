# UX/UI role TODO

Shared plan: [TODO.md](../../../TODO.md) · Report: [ux-ui.md](../../../reports/roadmap-planning/2026-12-04-f03b985d-d3ea-465c-8724-d832c6279372/ux-ui.md)

Shared plan owns wording and done-when. Role lines give the ID and the UX note.

## P0
- [ ] **RP-005** Design notes: the notice sits above the grid and is never presented as "no holiday"; loading is a fixed-height skeleton with `aria-busy`; the error is inline with a retry button that keeps year and zone; empty distinguishes "no holiday this month" from "data unavailable". States use `aria-live` and are keyboard reachable. Contrast is checked manually and recorded in RP-021.
- [ ] **RP-021** Checklist items: no horizontal scroll, day cells of at least 44px, holiday not conveyed by colour alone, year/zone persist after retry, notice contrast at least 4.5:1 (manual check, result recorded here).

## P1
- [ ] **RP-011** Bottom sheet on mobile, centred modal on desktop; "Personnaliser" option per `CONSENT_POLICY.md`; if the CMP supplies its own UI, scope shrinks to copy review, theming and the re-open entry. Legal approves the copy (Legal TODO).
- [ ] **RP-014** Supporting only: placements are verified against the canonical slot policy in [RP-023](../../../TODO.md); CLS threshold is ≤ 0.1 as in the shared plan. No separate slot list or CLS value here.

## P2
- No UX-owned items. Revisit hierarchy polish ("Prochain férié : J-n") after RP-017.

## Notes on the manual backlog
- The UX-targeted AUTO-PR review boilerplate (PRs #4 to #24) is consolidated into RP-005, RP-011 and RP-021. AUTO blocks are not edited.
