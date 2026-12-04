# Legal report

Risk assessment, not a compliance certification. Citations are unverified.

## Initial recommendations
Overall: Review needed. At launch, mentions légales were generic and the
privacy policy incomplete (art. 13). Check third-party requests. Contextual ads
without consent is a legal risk. Choose a CMP.

## Discussion response
- Conceded noindex,follow on legal pages if they stay footer-linked.
- RP-007 and RP-008 are blocking, limited to the blocking list.
- Agreed to verified years only, and no app.py refactor.

## Final priorities and rationale
P0: RP-007, RP-008 (publisher identity, transparency, IP exposure).
P1: RP-010, RP-012 review, RP-024, RP-025. P2: RP-026.

## Roadmap/TODO changes
Added RP-024, RP-025, RP-026 and the RP-010 and RP-012 amendments.

## Dependencies
Owner input on publisher identity (RP-029) and the CMP vendor/cost. RP-008 depends on RP-006.

## Evidence
`app.py:30`, `:284`, `:739`; `site.js` (consent default denied, TCF); the
generic `mentions_legales.html` and `privacy_policy.html` templates.

## Unresolved concerns
Whether non-personalized ads need consent (counsel or the CNIL). Citations
(LCEN art. 6-III, GDPR art. 13, ePrivacy art. 5(3), LIL art. 82) are unverified.

## Links
- [TODO.md](../../../TODO.md), [ROADMAP.md](../../../ROADMAP.md)
- [planning/agents/legal/ROADMAP.md](../../../planning/agents/legal/ROADMAP.md), [planning/agents/legal/TODO.md](../../../planning/agents/legal/TODO.md)
- [summary.md](summary.md)
