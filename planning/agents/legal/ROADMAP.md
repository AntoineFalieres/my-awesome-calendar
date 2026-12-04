# Legal role roadmap

Shared plan: [TODO.md](../../../TODO.md) · Report: [legal.md](../../../reports/roadmap-planning/2026-12-04-f03b985d-d3ea-465c-8724-d832c6279372/legal.md)

Risk assessment for France/EU (RGPD), not a compliance certification. Sources
were not re-checked; citations are unverified until counsel confirms.

## Step 1 - ad-free launch (blocking: RP-007, RP-008)
- RP-007: LCEN identity (publisher, director, host, contact) and a privacy
  policy matching the ad-free state (art. 13: controller, bases, log
  retention, recipients, rights, CNIL complaint).
- RP-008: audit that ad-free pages make no third-party browser requests and
  set no cookies, using the shared RP-006 test helper.
- Advisory only: policy wording polish, DPIA screening note.

## Step 2 - consent and ads
- RP-010: written decision on whether any ad request needs prior consent
  (non-personalized AdSense still uses storage), plus the CMP choice.
- RP-011 review: approve the consent copy.
- RP-012 review: reject-all parity, withdrawal from the footer link, re-request
  on policy-version change, reconcile CMP cookie with CONSENT_POLICY.md.
- RP-024, RP-025: policy update at ads activation; metrics retention and minimization.

## Step 3
- RP-026: licence and attribution check for data sources.

## Needs owner input
Publisher identity (RP-029, blocks RP-007); CMP vendor and the contextual-vs-no-ads decision (RP-010).
