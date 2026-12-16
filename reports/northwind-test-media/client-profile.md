# Client Profile: Northwind Test Media (Fictional) — AEM Sites to EDS Migration

_Last updated: 2026-12-16_

> **FICTIONAL TEST DATA.** Every value below is a scripted answer used to test the `aem-client-discovery` skill end to end. None of it describes a real client.

## Summary
Northwind Test Media is a fictional regional news and magazine publisher running 4 AEM as a Cloud Service sites (UK and Ireland, English and Irish). It is moving to Edge Delivery Services for faster authoring and lower hosting cost, with a 6-month timeline tied to an AEM contract renewal in month 7. Budget is fixed and low, and the team lacks front-end JS and DevOps skills. The site has a subscriber paywall (Auth0), custom servlets (search proxy, newsletter signup, poll voting), and an events feed consumed by a mobile app. The plan is phased, starting with the events site.

## Business Context
- Business: Regional news and magazine publisher
- Sites / brands / regions in scope: 4 sites (2 news, 1 magazine, 1 events), UK and Ireland
- Reason for moving to EDS: Faster authoring and lower hosting cost
- Timeline and hard deadlines: 6 months; hard deadline is the AEM contract renewal in month 7
- Budget / capacity constraints: Low budget. Total cost is fixed; the events site redesign and non-critical components could be cut

## Stakeholders
- Sponsor: Chief Digital Officer
- Technical owner: Lead developer
- Content / marketing owner: Managing editor
- Agency / SI: None
- Go-live approver: Steering committee
- Team skills (front-end JS, AEM Java, DevOps): Limited in-house skills. Front-end JS and DevOps are missing; no agency planned, two developers will be upskilled
- Communication cadence: Weekly call

## Current AEM Estate
- AEM flavour and version: AEM as a Cloud Service
- Sites, locales, page counts: 4 sites; English and Irish (Gaeilge); about 8,000 / 6,000 / 2,000 / 500 pages per site
- Multi-site setup (MSM, live copies, language copies): Language copies only, no live copies
- Components (core vs custom, count): Mix of Core Components and about 30 custom components; most complex are the article body with embedded polls, the live blog, and the events calendar
- Templates, Experience Fragments, Content Fragments: Editable templates; about 1,200 Content Fragments (author bios, events); events fragments are consumed as JSON by a mobile app; Experience Fragments Unknown
- DAM size and Dynamic Media usage: Medium (about 400 GB), no Dynamic Media

## Authoring and Content Operations
- Authors and publishing frequency: 20 authors, publishing dozens of times per day
- Workflow, approval, translation: Single approval by the section editor; Irish content translated in-house
- Target authoring experience (Universal Editor / Document Authoring): Undecided, wants a recommendation
- Governance, scheduling, personalisation reliance: Scheduled publishing and embargoes

## Integrations and Dynamic Features
- Search, forms, commerce, login: Search, newsletter signup forms, comments, subscriber login (Auth0, hosted SaaS)
- Third-party systems (CRM, analytics, tag manager, consent, A/B): Google Analytics 4, Google Tag Manager, OneTrust (client-side); Mailchimp (server-side call from a servlet)
- Custom Sling servlets / backend APIs: Search proxy, newsletter signup, poll voting. Mailchimp API key and an Elastic API key are held in OSGi config. Run `assess-aem-apis` for detail
- Adobe products in use: AEM Sites only

## Delivery, Security, and Compliance
- CDN, dispatcher rules, redirects, URL preservation: URLs must be preserved; redirects live in dispatcher rewrite maps (about 3,000 rules)
- SEO requirements: Critical: news SEO, structured data, Google News sitemap
- Authentication / protected areas: Subscriber paywall for premium articles; access enforced by dispatcher permission-sensitive caching plus an Auth0 token check in a filter
- Compliance (WCAG, GDPR/CCPA, data residency): WCAG 2.1 AA and GDPR; whether an audit or sign-off is required before go-live Unknown

## Front-end and Design
- Design system / redesign plans: Existing design system; homepage-only refresh planned
- Performance baseline and target: Lighthouse about 45 on mobile; target 90+
- Browser / device support: Evergreen browsers only, mobile-first

## Migration Approach and Success Criteria
- Big-bang vs phased, pilot candidate: Phased. Pilot is the events site (smallest, no paywall); news sites go last because of the paywall and servlets
- Content to migrate vs retire: Retire content older than 5 years (about 30% of content)
- Known blockers: Editorial team is resistant to change; the managing editor owns resolving it
- Success criteria: Article time-to-publish under 5 minutes; Lighthouse 90+; no loss of SEO ranking

## EDS Fit Observations
- **High complexity: subscriber paywall.** EDS serves public content from the edge, so gating premium articles needs edge/CDN logic or a third-party service. The current dispatcher + Auth0 filter approach does not carry over.
- **High complexity: custom servlets with secrets.** Search proxy, newsletter signup, and poll voting do not run on EDS. Secret-bearing calls (Mailchimp, Elastic) need serverless middleware such as App Builder rather than client-side JS.
- **High complexity: publishing volume and scale.** 16,500 pages and dozens of publishes per day is a large migration for a low budget and a 6-month deadline with a hard deadline at month 7.
- **High complexity: 3,000 redirect rules.** These must be recreated at the CDN layer or as EDS redirects, and URL preservation is mandatory.
- **Medium complexity: 30 custom components.** Each needs an EDS block; the poll-embedded article body, live blog, and events calendar are the riskiest.
- **Medium complexity: Content Fragments consumed by a mobile app.** The JSON feed for events needs an EDS replacement or an API that keeps the app working.
- **Medium complexity: skills gap.** Front-end JS and DevOps are missing, and the editorial team is resistant to change.
- **Low complexity: multi-site.** Language copies only, with no live copy inheritance to replace.
- **Low complexity: analytics and consent.** Client-side GA4, GTM, and OneTrust.

## Open Questions
- Is an accessibility or privacy audit required before go-live?
- Is search backed by Elastic only, and what does it index?
- How are comments implemented, and where are they stored?
- Experience Fragment usage?
- Which authoring experience (Universal Editor or Document Authoring) suits the authors?
- Hosting and CDN configuration for the redirect rules?

## Suggested Next Steps
- Run `assess-aem-apis` against the codebase to inventory servlets, secrets, and the search proxy.
- Decide on a paywall approach for EDS.
- Confirm the pilot (events site) and agree the phase order.
- Run a custom component inventory, starting with the poll article body, live blog, and events calendar.
- Plan an upskilling path for the two developers and a change-management approach for the editorial team.
- Recommend an authoring experience to the client.
