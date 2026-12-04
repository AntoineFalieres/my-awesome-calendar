# UX/UI role TODO

Shared plan: [TODO.md](../../../TODO.md) · Report: [ux-ui.md](../../../reports/roadmap-planning/2026-12-04-f03b985d-d3ea-465c-8724-d832c6279372/ux-ui.md)

## P0
- [ ] **RP-005 (P0, owner: UX/UI; with: Full-Stack)** Partial-data notice, plus loading, empty and error states.
  - Notice: shown for partial years, above the grid, never presented as "no holiday". Contrast of at least 4.5:1.
  - Loading: fixed-height skeleton with `aria-busy`.
  - Error: inline message with a retry button that keeps year and zone.
  - Empty: distinguishes "no holiday this month" from "data unavailable".
  - With `ADS_ENABLED=false`, no `.ad-slot` and no "Gérer les cookies" link (currently unconditional at `base.html:56`).
  - Depends on: RP-002 (notice only). The states work can start now.
  - Done when: states are verified with `aria-live`, keyboard reachable, and no ad or cookie UI when ads are off.
- [ ] **RP-021 (P0, owner: UX/UI; with: Full-Stack)** Month-view checklist at 360px, 768px and 1280px.
  - Items: no horizontal scroll, day cells of at least 44px, holiday not conveyed by colour alone, year/zone persist after retry.
  - Depends on: RP-005.
  - Done when: the checklist and screenshots are recorded.

## P1
- [ ] **RP-011 (P1, owner: UX/UI; with: Legal)** Consent banner/modal design and French copy.
  - Bottom sheet on mobile, centred modal on desktop.
  - Accept and reject have equal weight, with a "Personnaliser" option. Granularity follows `CONSENT_POLICY.md`.
  - Focus trap, Esc closes, no layout shift, covers at most about 40% of the mobile viewport, re-open from the footer.
  - If the CMP supplies its own UI, scope shrinks to copy review, theming and the re-open entry.
  - Depends on: RP-010.
  - Done when: copy is approved by Legal.
- [ ] **RP-014 (supporting; owner: Ad Ops)** Provide ad-slot guardrails.
  - Max two slots per page. Allowed below the grid and after the legend or list on landing pages.
  - Excluded: above the fold on mobile, next to the year/zone controls, inside the grid or day-detail sheet, the consent UI, and legal pages.
  - No sticky, anchor or interstitial ads. CLS no more than 0.05 with no-fill and with ad blocking.
  - Depends on: RP-012, RP-013.

## P2
- No UX-owned items. Revisit hierarchy polish ("Prochain férié : J-n") after RP-017.

## Notes on the manual backlog
- The UX-targeted AUTO-PR review boilerplate (PRs #4 to #24) is consolidated into RP-005, RP-011 and RP-021. AUTO blocks are not edited.
