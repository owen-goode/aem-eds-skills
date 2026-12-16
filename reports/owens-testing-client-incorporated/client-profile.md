# Client Profile: Owen's Testing Client (Incorporated) — AEM Sites to EDS Migration

_Last updated: 2026-12-16_

> **FICTIONAL TEST DATA.** Every value below was invented to test the `aem-client-discovery` skill. None of it describes a real client.

## Summary
Owen's Testing Client (Incorporated) is a fictional media/publishing company running 5 AEM Sites (3 locales) on Adobe Managed Services, heavily customised and with custom Sling servlets. It is moving to Edge Delivery Services mainly for faster authoring, using Universal Editor. The target timeline is 5 months with no hard deadline, on a low budget, with limited in-house AEM/front-end knowledge. The approach is phased and all content is to be migrated.

## Business Context
- Business: Media/publishing company
- Sites / brands / regions in scope: 5 sites (regions Unknown)
- Reason for moving to EDS: Faster authoring
- Timeline and hard deadlines: 5 months, no hard deadline
- Budget / capacity constraints: Low budget

## Stakeholders
- Sponsor: Head of Digital
- Technical owner: In-house technical lead
- Content / marketing owner: Editorial director
- Agency / SI: None
- Go-live approver: Steering committee (sponsor, technical lead, editorial director)
- Team skills (front-end JS, AEM Java, DevOps): Limited in-house knowledge (specific skill areas Unknown)
- Communication cadence: Daily stand-ups

## Current AEM Estate
- AEM flavour and version: AEM on Adobe Managed Services (AMS); exact version Unknown
- Sites, locales, page counts: 5 sites, 3 locales (which locales Unknown); pages per site Unknown
- Multi-site setup (MSM, live copies, language copies): Multi Site Manager (live copy / language copy details Unknown)
- Components (core vs custom, count): Heavily customised; number of custom components Unknown
- Templates, Experience Fragments, Content Fragments: Editable templates and Content Fragments; Experience Fragments Unknown
- DAM size and Dynamic Media usage: Small DAM (under 100 GB); Dynamic Media usage Unknown

## Authoring and Content Operations
- Authors and publishing frequency: 5 authors, publishing weekly
- Workflow, approval, translation: No formal approval; translation process Unknown
- Target authoring experience (Universal Editor / Document Authoring): Universal Editor
- Governance, scheduling, personalisation reliance: None (basic page authoring and publishing)

## Integrations and Dynamic Features
- Search, forms, commerce, login: Search; forms, commerce and login Unknown
- Third-party systems (CRM, analytics, tag manager, consent, A/B): Google Analytics only
- Custom Sling servlets / backend APIs: Yes, custom servlets (which features they serve is Unknown; run `assess-aem-apis` for detail)
- Adobe products in use: AEM Sites only

## Delivery, Security, and Compliance
- CDN, dispatcher rules, redirects, URL preservation: Unknown
- SEO requirements: Standard (metadata and sitemaps)
- Authentication / protected areas: Paywalled content
- Compliance (WCAG, GDPR/CCPA, data residency): Unknown

## Front-end and Design
- Design system / redesign plans: Existing design system, no redesign planned
- Performance baseline and target: No baseline measured; target Unknown
- Browser / device support: Mobile-first, desktop secondary (specific browser list Unknown)

## Migration Approach and Success Criteria
- Big-bang vs phased, pilot candidate: Phased; pilot site Unknown
- Content to migrate vs retire: Migrate everything
- Known blockers: None
- Success criteria: Authors publish noticeably faster with no loss of content or SEO ranking; delivered on time and within the low budget; measurable performance improvement (Lighthouse / Core Web Vitals)

## EDS Fit Observations
- **High complexity: paywalled content.** EDS serves public static content from the edge, so gated access needs a separate solution (e.g. edge/CDN logic or a third-party service).
- **High complexity: custom Sling servlets.** Servlets do not run on EDS, so search and any other servlet-backed features need re-implementation (e.g. client-side blocks, App Builder, or a third-party service).
- **High complexity: heavily customised components.** Each custom component will need an equivalent EDS block. Combined with limited in-house skills and a low budget, this puts the 5-month timeline at risk.
- **Medium complexity: Multi Site Manager across 5 sites and 3 locales.** EDS has no live copy inheritance, so a localisation strategy is needed.
- **Medium complexity: Content Fragments.** The delivery and authoring model in EDS needs to be defined.
- **Low complexity: authoring.** Universal Editor is the preferred tool, there is no approval workflow, and only 5 authors publish weekly.
- **Low complexity: integrations.** Google Analytics is the only third-party system and no other Adobe products are used.
- **Low complexity: design.** An existing design system and no redesign planned.

## Open Questions
- Which regions and locales do the sites cover, and how many pages does each site have?
- Exact AEM version, number of custom components, and Experience Fragment / Dynamic Media usage?
- What does translation look like today?
- Which features do the custom servlets serve? (Run `assess-aem-apis`.)
- Do forms, commerce, or login exist beyond the paywall?
- CDN, dispatcher rules, redirects, and whether URLs must be preserved?
- Compliance requirements (WCAG, GDPR/CCPA, data residency)?
- Performance baseline and target?
- Specific browser support list?
- Which site is the pilot?
- Which in-house skills are missing (front-end JS, AEM Java, DevOps)?

## Suggested Next Steps
- Run `assess-aem-apis` against the codebase to inventory the custom servlets and search implementation.
- Decide on a paywall approach for EDS.
- Choose a pilot site, ideally the smallest and simplest.
- Take a Lighthouse / Core Web Vitals baseline so the performance success criterion can be measured.
- Run a custom component inventory to size the block development effort against the low budget.
