[Shared plan](../../../TODO.md) · [SEO report](../../../reports/roadmap-planning/2026-12-04-f03b985d-d3ea-465c-8724-d832c6279372/seo.md)

# SEO TODO

Detailed wording, evidence and done-when criteria live in the shared plan. These lines only add SEO-specific acceptance notes.

- [ ] **RP-003 (P0, owner: SEO; with: Full-Stack)** Fix the school-holiday JSON-LD label (year from the period start, not the page year) and add the parity test. Depends on: RP-002. Done when: 2025-12-20 is never labelled 2026, and the test enumerates `/sitemap.xml` dynamically with mocked Nager data.
- [ ] **RP-004 (P0, owner: SEO; with: Full-Stack)** Index policy driven by `is_partial`. Depends on: RP-002. Done when: the robots meta and the sitemap use the same helper, no sitemap URL is noindex, every partial or 503 page is noindex and absent from the sitemap, and the `/france` redirect is fixed.
- [ ] **RP-015 (P1, owner: SEO; with: Legal)** Legal pages `noindex,follow`, footer-linked, sitemap-excluded. Depends on: RP-007. Done when: tests cover the meta tag, the sitemap exclusion and the footer link.
- [ ] **RP-016 (P1, owner: SEO; PM-optional)** Metadata matrix and Event schema hardening (`url`, `description`). Depends on: RP-003. Done when: PM approves, titles, descriptions and H1s are unique per page type, and the Rich Results test is clean.
- [ ] **RP-028 (P1, owner: SEO; with: Full-Stack)** Submit the sitemap to Search Console after launch. Depends on: RP-004. Done when: the submission is confirmed.
- [ ] **RP-017 (P2, owner: PM; with: SEO)** SEO input to the traffic and indexing review. Depends on: RP-028.
