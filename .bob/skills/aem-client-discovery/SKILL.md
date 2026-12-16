---
name: aem-client-discovery
description: Use when the user wants to run a client discovery, intake, or onboarding interview to capture knowledge about a client's AEM Sites estate ahead of an Edge Delivery Services (EDS) migration — asks guided questions and produces a client profile.
---

# AEM Client Discovery (Sites to EDS)

Guide the user through a structured interview and record the answers in a client profile. The output feeds EDS migration planning and complements `assess-aem-apis` (which covers the code audit).

## Ground rules

- Ask **one question per turn** with `ask_followup_question` (it only supports one at a time). Offer 2-4 realistic suggested answers; the user can always type their own.
- Record only what the user tells you or what you verify in the workspace. Never invent or assume client facts. Unknown answers are recorded as `Unknown` and added to "Open Questions".
- Accept "skip" or "don't know" without pushing. Do not ask about a topic the user has already answered, except for the follow-ups described below.
- If the user volunteers several answers at once, record them all and skip the matching questions.

## Follow-up questions

After each answer, decide whether a follow-up is warranted. Ask one only when the answer is **partial** (it covers only part of a multi-part question) or **triggers a known EDS migration risk** from the table below. Otherwise move on.

- Ask at most **one follow-up per question**, using `ask_followup_question` with suggested answers like any other question. Do not chain follow-ups on follow-ups.
- Never follow up on a "skip" or "don't know". Record `Unknown` and move on.
- Do not follow up on low-impact answers (e.g. communication cadence). Keep the interview moving.
- Record follow-up answers in the same profile field as the original answer.

| Answer given | Follow-up to ask |
|---|---|
| Only some sites/locales/page counts given | The missing figure (which locales, pages per site) |
| Multi Site Manager / live copies | How many live copies are actively rolled out, and do locales diverge from the source? |
| Heavily customised / many custom components | Roughly how many custom components, and which are the most complex or business-critical? |
| Content Fragments or Experience Fragments | How many, and are they consumed by headless/API clients or only by pages? |
| Dynamic Media or large DAM | Which renditions/features are used (video, image presets, smart crop)? |
| Translation vendor or connector | Which vendor/connector, and must it keep working after migration? |
| Search | Is it Oak/Solr, a third-party service, or a custom servlet, and what does it index? |
| Forms, commerce, or login | Which system handles submission/transactions/identity, and where is it hosted? |
| Custom Sling servlets or backend APIs | Which features do they serve, and do they use secrets or authenticated calls? |
| Third-party integrations named | Are they client-side tags, or server-side calls from AEM? |
| URLs must be preserved / existing redirects | Where do redirects live today (dispatcher, CDN, AEM redirect maps) and roughly how many? |
| Paywall / SSO / protected areas | Which system enforces access (AEM, CDN, identity provider)? |
| Compliance requirement named (WCAG, GDPR, residency) | Which level or region, and is an audit or sign-off required before go-live? |
| Limited in-house skills | Which skill is missing (front-end JS, AEM Java, DevOps), and will an agency or SI fill the gap? |
| Phased migration | Which site is the pilot candidate, and what drives the order? |
| Low budget or tight timeline | What is the fixed constraint (cost, date, headcount), and what could be cut? |
| Known blockers or resistance | Who owns resolving them? |
| Multiple success criteria or vague criteria ("faster", "better") | What measurable target would count as success? |

## Step 1: Identify the client and output location

1. Ask for the client name and a short project name (if not already given).
2. Derive a slug (`^[a-z0-9]+(-[a-z0-9]+)*$`). The profile is written to `reports/<slug>/client-profile.md`.
3. If that file already exists, read it and offer to **update** it rather than start over. Only ask about sections that are empty or `Unknown`.

## Step 2: Interview, by section

Work through the sections in order. Ask only the questions that are still unanswered, applying the follow-up rules above after each answer. After each section, write or update the profile file with `write_file` / `apply_diff` so progress is not lost, then give a one-line recap and move on.

### A. Business context
- What does the client do, and which brands/regions/sites are in scope?
- Why are they moving to EDS (performance, cost, authoring speed, AEM version end-of-life, other)?
- Target timeline and any hard deadlines (contract renewal, campaign, replatform)?
- Budget or team-capacity constraints?

### B. Stakeholders and ways of working
- Sponsor, technical owner, content/marketing owner, and any agency or SI involved?
- Who approves go-live?
- Team skills: front-end JS, AEM Java, DevOps?
- Preferred communication and decision cadence?

### C. Current AEM estate
- AEM flavour and version: AEMaaCS, 6.5 on-prem, or AMS?
- Number of sites, languages/locales, and approximate page count per site?
- Multi-site setup: Multi Site Manager, live copies, language copies, shared templates?
- Components: core components vs heavily customised; approximate number of custom components?
- Editable templates vs static templates? Experience Fragments? Content Fragments?
- DAM size and asset usage (Dynamic Media, Assets Delivery)?

### D. Authoring and content operations
- Who authors, how many authors, and how often is content published?
- Workflow, approval, translation, and localisation processes (translation vendor, connectors)?
- Preferred authoring experience going forward: Universal Editor, Document Authoring (Google Docs / SharePoint), or undecided?
- Content governance, scheduling, or personalisation features authors rely on?

### E. Integrations and dynamic features
- Search, forms, commerce, login/personalisation, gated content, user-generated content?
- Third-party systems: CRM, marketing automation, analytics, tag management, consent, A/B testing?
- Custom Sling servlets or backend APIs the front end calls? (Offer to run `assess-aem-apis` for detail.)
- Any use of Adobe Target, Analytics, AEP, Campaign, or Commerce?

### F. Delivery, security, and compliance
- CDN, dispatcher rules, redirects/rewrites, and URL structure requirements (must URLs be preserved)?
- SEO requirements: metadata, sitemaps, structured data, redirect mapping?
- Authentication or protected areas (SSO, paywalls)?
- Compliance: accessibility level (WCAG), privacy (GDPR/CCPA), data residency, security reviews?

### G. Front-end and design
- Existing design system or component library? Is a redesign planned alongside the migration?
- Performance baseline (Core Web Vitals, Lighthouse) and target?
- Browser and device support requirements?

### H. Migration approach and risks
- Preference: big-bang vs phased by site/section? Pilot site candidate?
- Content volume to migrate vs content that can be retired?
- Known blockers, previous migration attempts, or organisational resistance?
- Success criteria: how will the client judge the migration a success?

## Step 3: Write the client profile

Use this structure for `reports/<slug>/client-profile.md`. Keep answers concise and factual, and mark unknowns explicitly.

```markdown
# Client Profile: <Client name> — <Project name>

_Last updated: <date>_

## Summary
<3-5 sentences: who the client is, why they are migrating, scale, timeline.>

## Business Context
## Stakeholders
## Current AEM Estate
## Authoring and Content Operations
## Integrations and Dynamic Features
## Delivery, Security, and Compliance
## Front-end and Design
## Migration Approach and Success Criteria

## EDS Fit Observations
<Only observations directly supported by the answers, e.g. "Heavy use of Multi Site Manager live copies needs a localisation strategy in EDS". Label each as Low / Medium / High migration complexity.>

## Open Questions
- <Every `Unknown` or skipped item, with a suggested owner if known>

## Suggested Next Steps
- <e.g. run `assess-aem-apis`, content inventory, pilot selection>
```

## Step 4: Wrap up

1. Tell the user where the profile was saved and list the open questions.
2. Offer next steps: run `assess-aem-apis` on the codebase, or revisit unanswered sections later (re-running this skill updates the existing profile).
