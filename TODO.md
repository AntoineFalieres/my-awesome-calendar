# TODO

## Shared plan (roadmap council 2026-12-04-f03b985d)

Latest report: [summary](reports/roadmap-planning/2026-12-04-f03b985d-d3ea-465c-8724-d832c6279372/summary.md).
Role plans: [`planning/agents/`](planning/agents/). This section owns cross-role
IDs, priority and status; the P0/P1/P2 lists below keep the original backlog
wording and link to these IDs. Never renumber IDs.

Launch gate (PM decision): Step 1 is blocked by RP-001 to RP-008, RP-019, RP-021,
RP-022 and RP-029. RP-007 is limited to the blocking list in the summary; wording polish
is advisory. Step 2 starts after RP-010.

### Shared P0 - Public launch without ads

- [ ] **RP-001 (P0, owner: Full-Stack; with: Code Quality)** CI runs the unit
  tests and the check is required on `main`. Depends on: none.
  Evidence: `.github/workflows/ci-sanity.yml` only runs `py_compile`, import and
  curl smoke checks; `python -m unittest discover -s tests` passes locally (36
  tests). Done when: a PR with a failing test turns CI red, network calls are
  mocked, and branch protection marks the check required (repo-owner setting).
- [ ] **RP-002 (P0, owner: Full-Stack; with: PM, Code Quality)** Single pure
  `is_partial(year, zone)` helper, table-driven (complete only when all five
  expected school periods exist), reused by UI, JSON-LD, sitemap and robots meta;
  public-holiday fetch failures also count as partial. Depends on: none.
  Evidence: 2027 lacks Toussaint and Noël in `app.py`; `FRANCE_SEO_YEARS` is
  2025-2030. Done when: a test asserts 2027 partial and 2025/2026 complete for
  each zone, and the change adds no school-period dates to the data.
- [ ] **RP-003 (P0, owner: SEO; with: Full-Stack)** Fix the school-holiday
  JSON-LD label (year taken from the period start, not the page year) and add a
  parity test of rendered dates against JSON-LD over every sitemap URL, with
  mocked Nager data. Depends on: RP-002. Evidence: 2025-12-20 break labelled
  "Noël 2026". Done when: the parity test enumerates `/sitemap.xml` dynamically
  and passes.
- [ ] **RP-004 (P0, owner: SEO; with: Full-Stack)** Index policy driven by the
  RP-002 flag: partial pages stay reachable with a server-rendered notice,
  `noindex,follow`, and are excluded from the sitemap; a year outside
  `FRANCE_SEO_YEARS` returns 404; `/france` is a 301 to `/france/<current
  verified year>` (the current year if complete, else the newest complete year).
  Depends on: RP-002. Evidence: sitemap lists any year with at least one period.
  Done when: tests assert no sitemap URL is noindex, every partial page is
  noindex and absent, an out-of-range year returns 404, and `/france` returns
  301 to the expected URL.
- [ ] **RP-005 (P0, owner: UX/UI; with: Full-Stack)** Partial-data notice
  (non-dismissible; contrast 4.5:1 checked manually and recorded in RP-021) and month-view loading, empty ("no holiday"
  vs "data unavailable") and error-with-retry states; with `ADS_ENABLED=false`
  render no `.ad-slot` and no "Gérer les cookies" link. Depends on: RP-002 (notice
  only; states can start now). Evidence: no partial or loading UI found in
  `templates/index.html`; cookie button unconditional at `base.html:56`.
  Done when: Flask-client tests assert each state and the ad-free DOM.
- [ ] **RP-006 (P0, owner: Full-Stack; with: Ad Ops, Code Quality)** CI job that
  boots with production env, `SITE_URL` set and `ADS_ENABLED` unset, asserts `/`
  and key routes return 200, `/ads.txt` and `/api/metrics/revenue` return 404, and
  creates the one shared test helper `assert_ad_free_response(response)` (no ad,
  CMP, gtag, external script host or `/api/metrics` reference in the HTML, and no
  `Set-Cookie` header). Depends on: RP-001. Evidence: `deployment-sanity` job
  does not set production mode. Done when: the job is green and fails if a gated
  reference or cookie leaks.
- [ ] **RP-007 (P0, owner: Legal; with: Full-Stack, PM)** Complete the
  mentions légales (publisher identity, publication director, host, contact) and a
  privacy policy matching the ad-free state (controller, purposes and legal basis,
  retention including server logs, recipients, transfers, rights, CNIL complaint),
  with ad wording conditional on `ADS_ENABLED`. Depends on: RP-029. Evidence: current mentions are generic. Done when: the blocking list
  in the summary is met and a test checks the conditional ad wording. Risk
  assessment only, not legal certification.
- [ ] **RP-008 (P0, owner: Legal; with: Full-Stack)** Third-party request audit
  of ad-free pages (fonts, CDN, browser calls) with a checklist result recorded
  in `reports/`; reuses the RP-006 helper (external script hosts, `Set-Cookie`)
  and adds no second assertion. Depends on: RP-006. Done when: findings are fixed
  (self-host) or documented and the helper covers the audited hosts.
- [ ] **RP-009 (P0, owner: PM)** Reconcile the manual backlog with evidence
  (see annotations below) without touching AUTO blocks. Depends on: none (cite
  RP-001 evidence once available). Done when: each ticked item cites code/test evidence and obsolete items are
  annotated.
- [ ] **RP-019 (P0, owner: PM; with: Full-Stack)** Verify school and public
  holiday dates for zones A/B/C, current and next year, against the official
  Éducation nationale calendar; record source URL and verification date next to
  the data; name an annual update owner. Depends on: none. Done when: each
  verified year carries a source and date, unverified years stay partial, and
  an annual update owner is named.
- [ ] **RP-021 (P0, owner: UX/UI; with: Full-Stack)** Verify month view and
  year/zone selection at 360, 768 and 1280 px (no horizontal scroll, 44 px day
  cells, keyboard reachable) with a screenshot pass saved under `reports/`;
  also records the manual 4.5:1 contrast check of the RP-005 notice.
  Depends on: RP-005. Done when: the checklist, contrast result and screenshots
  are recorded.
- [ ] **RP-022 (P0, owner: PM)** Own the launch go/no-go checklist (RP-001 to
  RP-008, RP-019, RP-021, RP-029). Depends on: RP-001 to RP-008, RP-019,
  RP-021, RP-029. Done when: all items are evidenced.
- [ ] **RP-029 (P0, owner: PM; input: repo owner)** The repo owner supplies the
  publisher identity (legal name or company, publication director, host,
  contact address) to PM. Depends on: none. Done when: the identity is recorded
  where Legal can use it (not in a public commit unless the owner agrees).

### Shared P1 - Consent and monetization readiness (Step 2)

- [ ] **RP-010 (P1, owner: Legal; with: PM)** Written decision on whether ad
  requests need prior consent (until decided: no ad request without consent),
  contextual vs no ads for non-consented visitors, and certified TCF CMP choice;
  reconcile `euconsent-v2` with `CONSENT_POLICY.md`. Depends on: none. Done when:
  decision recorded and CONSENT_POLICY.md consistent. Risk assessment only.
- [ ] **RP-011 (P1, owner: UX/UI; with: Legal)** Consent banner/modal design and
  French copy: equal-weight accept/reject, granular choices, footer re-open,
  focus trap, no layout shift. Depends on: RP-010. Done when: copy approved by
  Legal (Legal review line in its TODO) and design reviewed at 360 and 1280 px.
- [ ] **RP-012 (P1, owner: Full-Stack; with: Ad Ops, Legal)** Integrate the
  chosen CMP, persist consent, reject-all parity, withdrawal from the footer,
  re-request after policy-version change. Depends on: RP-010, RP-011.
  Done when: tests cover each consent state.
- [ ] **RP-013 (P1, owner: Ad Ops; with: Full-Stack)** Production AdSense IDs and
  `ads.txt` with a startup/CI check that the publisher ID matches
  `ADSENSE_CLIENT_ID`. Depends on: RP-023. Done when: the check fails on mismatch.
- [ ] **RP-014 (P1, owner: Ad Ops; with: UX/UI, Full-Stack)** Browser verification
  of no-consent, ads-only and full-consent states (no ad request or cookie before
  the choice), plus CLS ≤ 0.1 under no-fill, blocker and slow load, and that
  placements follow the slot policy defined in RP-023 (verify only, no new rules).
  Depends on: RP-012, RP-013. Done when: results are recorded in `reports/`.
- [ ] **RP-015 (P1, owner: SEO; with: Legal)** Legal pages `noindex,follow`,
  excluded from the sitemap, linked from every page footer, self-canonical.
  Depends on: RP-007. Done when: a test checks meta, sitemap exclusion and footer link.
- [ ] **RP-016 (P1, owner: SEO)** Metadata matrix (unique
  title/description/H1 per page type) and Event schema hardening. Depends on:
  RP-003. Done when: tests assert uniqueness per page type.
- [ ] **RP-023 (P1, owner: Ad Ops; with: PM, UX/UI)** AdSense pre-application
  content check and the canonical slot policy (single source; other plans link
  here): max 2 slots per page; below the fold on mobile; allowed below the grid
  and after the legend or list on landing pages; never next to the year/zone
  controls, inside the grid or day-detail sheet, in the consent UI, or on legal
  or error pages; no sticky, anchor or interstitial formats. Depends on: RP-007.
  Done when: PM signs off the policy.
- [ ] **RP-024 (P1, owner: Legal)** Update the privacy policy at ads activation
  (Google, cookies, withdrawal). Depends on: RP-010. Done when: policy names
  ad partners and withdrawal path.
- [ ] **RP-025 (P1, owner: Legal; with: Full-Stack)** Retention and
  minimisation of `/api/metrics/revenue` data (no IP or user agent stored).
  Depends on: RP-010. Done when: a test or code review confirms stored fields.
- [ ] **RP-028 (P1, owner: SEO; with: Full-Stack)** After go-live, submit the
  sitemap to Search Console and add a post-deploy check that sitemap URLs return
  200 on `SITE_URL`. Depends on: RP-004, RP-022 (go-live). Done when: submission
  and check are recorded.

### Shared P2 - Measure and expand (Step 3)

- [ ] **RP-017 (P2, owner: PM; with: SEO)** Traffic and indexing review before
  landing-page expansion. Depends on: RP-028. Done when: decision recorded.
- [ ] **RP-018 (P2, owner: PM)** Additional countries, moon phases, premium
  networks and paid data stay deferred. Depends on: RP-017. Done when: revisited
  with traffic evidence.
- [ ] **RP-020 (P2, owner: Full-Stack)** Per-year cache for Nager.Date calls
  (verify first whether pages fetch per request). Depends on: none. Done when:
  repeated requests do not refetch within the TTL.
- [ ] **RP-026 (P2, owner: PM; with: Legal)** Check licences and attribution for
  Nager.Date and school-holiday data. Depends on: none. Done when: attribution
  is displayed or no requirement is documented.
- [ ] **RP-027 (P2, owner: Ad Ops)** Weekly aggregate RPM/CTR/viewability report
  by page type and consent state (min about 1,000 pageviews per segment).
  Depends on: RP-014. Done when: first report is saved.

## P0 - Public launch without ads

- [x] Implement France public holidays endpoint (Nager.Date).
- [x] Keep and render France school holidays by zone (A/B/C).
- [x] Build mobile-first calendar experience (desktop + mobile rendering).
- [x] Generate JSON-LD Event data from displayed holidays.
- [x] Add AdSense-ready placeholder slots with CLS-safe reserved space.
- [x] Add and serve `ads.txt`.
- [x] **Full-Stack (do first):** add an `ADS_ENABLED` setting (default false). Evidence: `app.py:30`, tests in `tests/test_site.py` (council RP-009).
  When false, production startup skips the ad/CMP/`ads.txt` checks, and no
  ad, consent-manager or measurement scripts load and no `/api/metrics` calls
  are made. Placeholder values are still rejected when ads are enabled. Cover
  both cases with tests. This is the first step of the ad-free deployment item
  below.
- [ ] **Full-Stack:** (conflict part obsolete: PR #24 merged 2026-11-25; remaining CI part is RP-001) resolve the PR #24 (`dev` to `main`) conflicts in
  `app.py` and `templates/index.html` after the `ADS_ENABLED` change, and add
  CI checks so launch changes are validated before merge.
- [x] **Full-Stack + PM:** disable the saint-name views by default for launch
  behind a `NAME_DAYS_ENABLED` setting (default false); they are not a Step 1
  requirement.
- [ ] (RP-019, RP-002) Verify available France public and school-holiday dates for zones A/B/C
  for the current and next calendar years against their sources; clearly
  indicate missing or partial coverage. Do not add unchecked dates: 2027 is
  currently missing Toussaint and Noël, so mark it partial in the UI and
  JSON-LD until verified against the official calendar.
- [ ] (RP-003, RP-004) **SEO:** fix the school-holiday JSON-LD label (Christmas break starting
  2025-12-20 is shown as "Noël 2026"), keep empty or partial-year pages out of
  the sitemap or `noindex`, and add a test comparing rendered dates with
  JSON-LD for every sitemap URL.
- [ ] (RP-005, RP-021) Verify month view, year/zone selection, and loading, empty, and error
  states on mobile and desktop. Existing week, semester, and year views remain
  available but are not launch blockers.
- [ ] (RP-003, RP-007) Verify key routes, basic SEO, legal/privacy links, and consistency between
  rendered holiday data and JSON-LD.
- [ ] (RP-006, RP-008) Enable and verify an ad-free production deployment: current production
  startup requires ad/CMP settings and a non-placeholder `ads.txt`. Ensure ads
  and optional measurement do not initialize for this launch.

## P1 - Implemented follow-up work

- [x] Replace hardcoded AdSense placeholders with environment-driven publisher/slot IDs.
- [x] Add route/template-level revenue tracking (CTR/RPM by page type).
- [x] Expand France SEO landing pages (`/france/{year}/...`) with internal links.
- [x] Improve legal/privacy template metadata to match SEO checks.
- [x] Add legal footer links and dedicated legal routes/pages (`/mentions-legales`, `/privacy-policy`).
- [x] Add GDPR consent script placeholder in base homepage head.
- [x] Redesign the calendar in a Google Calendar style (week, month, semester and year grid views).

## P1.5 - Required before production ads (role-owned)

- [x] **PM:** document the consent policy in [CONSENT_POLICY.md](CONSENT_POLICY.md) (required vs optional processing, consent granularity, and auditability).
- [ ] **PM + legal review:** confirm applicable consent and deployment
  requirements before production ad activation.
- [ ] **SEO:** define index/canonical/meta policy for legal pages and verify internal linking weight.
- [ ] **UX/UI:** design and copy a mobile-first cookie consent banner/modal with clear accept/reject actions.
- [ ] **Full-Stack:** integrate real consent manager script and persist consent state for templates/scripts.
- [ ] **Ad Ops:** configure Consent Mode before ad initialization; block personalized ads without opt-in while allowing contextual ads as defined in [CONSENT_POLICY.md](CONSENT_POLICY.md).
- [ ] **Full-Stack + Ad Ops:** set and validate production AdSense values and
  `ads.txt`, and verify layout stability and failure behavior.
- [ ] **Full-Stack + Ad Ops:** verify ad and measurement behavior for both
  consented and non-consented states against the consent policy; optional
  analytics must remain disabled without its separate opt-in.

## P2 - Deferred until traffic baseline

- [ ] Add additional countries.
- [ ] Add moon phases only if PM confirms acquisition/revenue impact.
- [ ] Evaluate premium ad networks after eligibility thresholds.
- [ ] Evaluate paid data providers only after MVP revenue validation.

## Idea box

- Add a link to a calendar seller website that allows sponsorship.
- Add a horoscope section.
- Add an "on-going events" section.

## Agent handoff workflow

1. PM defines scope and acceptance criteria.
2. SEO + UX provide requirements and constraints.
3. Full-Stack implements task slices.
4. Ad Ops validates monetization safety and performance impact.

## Auto-managed updates

<!-- AUTO-TODO-UPDATES:START -->
### Role-owned follow-ups from merged PRs
- [ ] **SEO:** review metadata/indexability implications from merged PR #4. <!-- AUTO-PR:4;ROLE:SEO -->
- [ ] **UX/UI:** review readability and interaction impact from merged PR #4. <!-- AUTO-PR:4;ROLE:UX/UI -->
- [ ] **Full-Stack:** validate implementation consistency from merged PR #4. <!-- AUTO-PR:4;ROLE:Full-Stack -->
- [ ] **Ad Ops:** review monetization/compliance implications from merged PR #4. <!-- AUTO-PR:4;ROLE:Ad Ops -->
- [ ] **PM:** review scope and roadmap impact from merged PR #7. <!-- AUTO-PR:7;ROLE:PM -->
- [ ] **SEO:** review metadata/indexability implications from merged PR #7. <!-- AUTO-PR:7;ROLE:SEO -->
- [ ] **UX/UI:** review readability and interaction impact from merged PR #7. <!-- AUTO-PR:7;ROLE:UX/UI -->
- [ ] **Full-Stack:** validate implementation consistency from merged PR #7. <!-- AUTO-PR:7;ROLE:Full-Stack -->
- [ ] **Ad Ops:** review monetization/compliance implications from merged PR #7. <!-- AUTO-PR:7;ROLE:Ad Ops -->
- [ ] **PM:** review scope and roadmap impact from merged PR #9. <!-- AUTO-PR:9;ROLE:PM -->
- [ ] **SEO:** review metadata/indexability implications from merged PR #9. <!-- AUTO-PR:9;ROLE:SEO -->
- [ ] **UX/UI:** review readability and interaction impact from merged PR #9. <!-- AUTO-PR:9;ROLE:UX/UI -->
- [ ] **Full-Stack:** validate implementation consistency from merged PR #9. <!-- AUTO-PR:9;ROLE:Full-Stack -->
- [ ] **Ad Ops:** review monetization/compliance implications from merged PR #9. <!-- AUTO-PR:9;ROLE:Ad Ops -->
- [ ] **PM:** review scope and roadmap impact from merged PR #12. <!-- AUTO-PR:12;ROLE:PM -->
- [ ] **UX/UI:** review readability and interaction impact from merged PR #12. <!-- AUTO-PR:12;ROLE:UX/UI -->
- [ ] **Full-Stack:** validate implementation consistency from merged PR #12. <!-- AUTO-PR:12;ROLE:Full-Stack -->
- [ ] **Ad Ops:** review monetization/compliance implications from merged PR #12. <!-- AUTO-PR:12;ROLE:Ad Ops -->
- [ ] **UX/UI:** review readability and interaction impact from merged PR #14. <!-- AUTO-PR:14;ROLE:UX/UI -->
- [ ] **PM:** review scope and roadmap impact from merged PR #16. <!-- AUTO-PR:16;ROLE:PM -->
- [ ] **SEO:** review metadata/indexability implications from merged PR #16. <!-- AUTO-PR:16;ROLE:SEO -->
- [ ] **UX/UI:** review readability and interaction impact from merged PR #16. <!-- AUTO-PR:16;ROLE:UX/UI -->
- [ ] **UX/UI:** review readability and interaction impact from merged PR #18. <!-- AUTO-PR:18;ROLE:UX/UI -->
- [ ] **Full-Stack:** validate implementation consistency from merged PR #18. <!-- AUTO-PR:18;ROLE:Full-Stack -->
- [ ] **SEO:** review metadata/indexability implications from merged PR #24. <!-- AUTO-PR:24;ROLE:SEO -->
- [ ] **UX/UI:** review readability and interaction impact from merged PR #24. <!-- AUTO-PR:24;ROLE:UX/UI -->
- [ ] **Full-Stack:** validate implementation consistency from merged PR #24. <!-- AUTO-PR:24;ROLE:Full-Stack -->
- [ ] **Ad Ops:** review monetization/compliance implications from merged PR #24. <!-- AUTO-PR:24;ROLE:Ad Ops -->
<!-- AUTO-TODO-UPDATES:END -->