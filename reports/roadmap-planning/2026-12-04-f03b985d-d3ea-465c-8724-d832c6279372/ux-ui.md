# UX/UI report (ux.conversion-designer)

## Initial recommendations
- Partial-data banner for 2027.
- State matrix for the month view: loading, empty, error, partial.
- Mobile month view with tappable day cells and a bottom-sheet day detail.
- Ad-free hygiene: no ad slots or cookie link when `ADS_ENABLED=false`.
- Consent banner design and French copy.
- Ad zone map: max two slots, with exclusion areas.

## Discussion response
- Split RP-005 into the notice (depends on RP-002) and the states (independent).
- Added a verification task for the month view, now RP-021.
- Disagreed with hiding 2027 entirely. PM resolved this: reachable with notice, noindex and sitemap exclusion.
- Agreed that RP-007 is blocking and RP-008 advisory. PM kept RP-008 blocking via a checkable test, and I do not object.
- Agreed with no `app.py` refactor before launch.

## Final priorities and rationale
- P0: RP-005 and RP-021. Without visible partial or failure states, launch misrepresents the data.
- P1: RP-011, plus the guardrails supporting RP-014.
- P2: none.

## Roadmap/TODO changes
- Stale or consolidated: the UX AUTO-PR review items map to RP-005, RP-011 and RP-021.
- The "Verify month view…states" line maps to RP-005 and RP-021.
- No shared priorities changed.

## Dependencies
- RP-005 (notice) depends on RP-002.
- RP-021 depends on RP-005.
- RP-011 depends on RP-010 and the CMP choice.

## Evidence
- `app.py:30,32` (flags).
- `base.html:56` (unconditional cookie button).
- `index.html:137,146,171,186,898` (error, aria-live and empty message).
- `site.js:12-167` (TCF and Consent Mode logic, no banner UI).
- No loading or partial indicator found by grep.

## Unresolved concerns
- A CMP-supplied UI may override the custom design (needs the RP-010 vendor decision).
- Loading and error states are in about 1000 lines of inline JS in `index.html`, which makes them harder to test.
- Final French consent copy needs Legal's lawful-basis wording.

## Links
- [Role ROADMAP](../../../planning/agents/ux-ui/ROADMAP.md)
- [Role TODO](../../../planning/agents/ux-ui/TODO.md)
- [summary.md](summary.md)
