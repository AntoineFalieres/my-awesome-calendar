# ROADMAP

## Step 1 - Public launch without ads

**Goal:** ship the smallest usable France calendar without production ads.

- France national public holidays and school zones A/B/C
- Current and next calendar years, subject to available source data
- Mobile-first month view, with existing additional views retained
- Stable data loading, error handling, and basic SEO
- Production deployment with ads and optional measurement disabled

**Done when:**
- Available dates are verified against their sources for each year and zone;
  missing or partial data is clearly indicated rather than presented as complete
- Year/zone selection and month view work on mobile and desktop, including
  loading, empty, and error states
- Key pages are crawlable and semantically structured; JSON-LD matches rendered
  holiday data, and legal/privacy pages are reachable
- An ad-free production configuration starts successfully and does not
  initialize ads or optional measurement

## Step 2 - Consent and monetization readiness

**Goal:** prepare production ads without compromising consent or layout.

- PM and legal review: confirm applicable requirements for the deployment and
  [consent policy](CONSENT_POLICY.md)
- SEO and UX/UI: verify legal-page metadata, links, and accessible consent controls
- Full-Stack and Ad Ops: implement consent state handling and validate ad and
  optional measurement behavior against the consent policy
- Configure production AdSense IDs and `ads.txt`; preserve reserved ad space
  and safe behavior on no-fill, blocking, or loading failure

**Done when:**
- Production ad configuration and `ads.txt` are valid
- Required consent behavior is verified before production ad initialization
  and optional measurement; non-consented behavior follows the policy
- Ads do not break the UI or cause layout shifts when loading fails or is blocked
- Legal/privacy pages, consent controls, and deployment requirements are reviewed

## Step 3 - Measure and expand

**Goal:** use observed traffic and indexing to prioritize improvements.

- Review search demand and indexing before expanding France landing pages or
  considering additional countries
- Optimize ad placements using permitted measurement after production ads launch

## Next

Shared plan from the roadmap council (run 2026-12-04-f03b985d). Task details,
owners and acceptance criteria live in [TODO.md](TODO.md); role plans are in
[`planning/agents/`](planning/agents/); see the
[summary](reports/roadmap-planning/2026-12-04-f03b985d-d3ea-465c-8724-d832c6279372/summary.md).

Done since the last plan: `ADS_ENABLED` and `NAME_DAYS_ENABLED` settings
(default off, tested); PR #24 merged.

1. **M1 - Launch safety net (P0):** RP-001 CI runs unit tests; RP-006 ad-free
   production smoke test.
2. **M2 - Data truth (P0):** RP-019 verify dates against official sources;
   RP-002 partial-year flag; RP-003 JSON-LD label fix and parity test; RP-004
   index policy for partial pages.
3. **M3 - Launch UX and legal basics (P0):** RP-005 partial notice and
   loading/empty/error states; RP-021 viewport verification; RP-007 legal
   pages (needs RP-029 publisher identity from the owner); RP-008 third-party
   request audit; RP-022 go/no-go checklist (includes RP-029).
4. **M4 - Consent and ads (P1, after M3 and RP-010):** RP-010 consent decision
   and CMP choice; RP-011, RP-012 consent UI and integration; RP-013, RP-014
   AdSense, `ads.txt`, consent-state and CLS verification; RP-028 Search Console
   submission once live (after RP-022 go-live).
5. **M5 - Measure and expand (P2):** RP-017 traffic and indexing review (after
   RP-028) before any expansion (RP-018 stays deferred).

Dependency order: RP-001 -> RP-006 -> RP-008; RP-002 -> RP-003, RP-004, RP-005;
RP-005 -> RP-021; RP-029 -> RP-007 -> RP-015, RP-023 -> RP-013 -> RP-014;
RP-010 -> RP-011 -> RP-012 -> RP-014; RP-004 + RP-022 -> RP-028 -> RP-017 ->
RP-018. RP-022 waits on the whole launch gate (RP-001 to RP-008, RP-019,
RP-021, RP-029).

## Auto-managed updates

<!-- AUTO-ROADMAP-UPDATES:START -->
### Next from merged PRs

- 2026-11-25 - PR #24 `Dev` - Roles: SEO, UX/UI, Full-Stack, Ad Ops (https://github.com/AntoineFalieres/my-awesome-calendar/pull/24) <!-- AUTO-PR:24 -->

- 2026-10-31 - PR #18 `feat(calendar): add daily date and saint-name views` - Roles: UX/UI, Full-Stack (https://github.com/AntoineFalieres/my-awesome-calendar/pull/18) <!-- AUTO-PR:18 -->
- 2026-10-31 - PR #16 `chore(agentic): add Anthropic frontend design skill` - Roles: PM, SEO, UX/UI (https://github.com/AntoineFalieres/my-awesome-calendar/pull/16) <!-- AUTO-PR:16 -->
- 2026-10-28 - PR #14 `docs(github): add caveman commit skill` - Roles: UX/UI (https://github.com/AntoineFalieres/my-awesome-calendar/pull/14) <!-- AUTO-PR:14 -->
- 2026-10-26 - PR #12 `feat(legal): add compliance reviewer and consent policy` - Roles: PM, UX/UI, Full-Stack, Ad Ops (https://github.com/AntoineFalieres/my-awesome-calendar/pull/12) <!-- AUTO-PR:12 -->
- 2026-10-26 - PR #9 `feat: add Code Quality Challenger engineer agent` - Roles: PM, SEO, UX/UI, Full-Stack, Ad Ops (https://github.com/AntoineFalieres/my-awesome-calendar/pull/9) <!-- AUTO-PR:9 -->

- 2026-07-07 - PR #7 `feat(agentic): automate roadmap/todo/changelog updates from merged PRs` - Roles: PM, SEO, UX/UI, Full-Stack, Ad Ops (https://github.com/AntoineFalieres/my-awesome-calendar/pull/7) <!-- AUTO-PR:7 -->

- 2026-06-25 - PR #4 `feat(ui): add legal footer links and GDPR script placeholder` - Roles: SEO, UX/UI, Full-Stack, Ad Ops (https://github.com/AntoineFalieres/my-awesome-calendar/pull/4) <!-- AUTO-PR:4 -->
<!-- AUTO-ROADMAP-UPDATES:END -->
