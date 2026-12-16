# Codebase Assessment: Northwind Test Media (Fictional) — eds-tooling-test-site

**Client profile:** reports/northwind-test-media/client-profile.md (last updated 2026-12-16)
**Codebase:** /Users/owengoode/Development/projects/internal/eds_check/workspace/eds-tooling-test-site, mode A: AEM source
**Date:** 2026-12-16
**API assessment used:** reports/eds-tooling-test-site/aem-api-assessment.md (2026-12-09). The project name matches. Every source file under `core`, `ui.apps` and `dispatcher` is dated 25 Nov 2026, before the assessment, so it is not stale. Its slug (`eds-tooling-test-site`) differs from the client slug (`northwind-test-media`).

> **Test context.** The profile is fictional test data, and the codebase is an unmodified AEM Project Archetype with a few sample classes. The two do not describe the same estate. See section 1, risk 1, and section 6.

## 1. Executive Summary

**Overall rating: Amber (provisional).** The overall rating is the worst of the three dimension ratings.

| Dimension | Rating | Provisional | Deciding criterion |
|---|---|---|---|
| Aims alignment | Green | Yes, low confidence | No hard constraint is At risk or Blocked. This is because the code contains almost nothing to confirm or refute the aims, not because the aims are met. |
| Code quality | Green | No | No Blocker. One Major pattern (2 locations), which is "at most a few Major". |
| EDS compliance (Mode A) | Amber | Yes | `assess-aem-apis` rating is High but provisional. Several readiness items are Needs rework. None are Blocked. |

**Top risks to the client's aims**

1. **The codebase does not match the client profile (Q-00).**
   - The profile describes about 30 custom components, 3 servlets, Mailchimp and Elastic keys in OSGi config, an Auth0 filter and about 3,000 redirect rules.
   - The code has 1 custom component, 0 client servlets, 0 secrets, no auth filter and 0 redirect rules. See API assessment §1.
   - Either this is the wrong repository, or the profile does not describe this repository. Settle this before relying on any verdict below.
2. **The paywall, search proxy, newsletter signup, poll voting and events JSON feed are not in this code.** The profile's High complexity items for them cannot be confirmed or refuted (A4, A5, A11).
3. **No SEO artefacts in code.** There is no structured data, no Google News sitemap configuration, and no sitemap rewrite except the commented examples in `default_rewrite.rules`. A3 (SEO) is Not assessable, and the profile calls it critical.
4. **Redirect rules cannot be located.** `dispatcher/src/conf.d/rewrites/rewrite.rules` has 2 active `RewriteRule` lines and neither is a redirect. The profile claims about 3,000 (A2).
5. **26 proxy components and the HTL page rendering need blocks.** This is real work but stock Core Component rework, not a custom-code blocker (section 4: Components, HTL page rendering).

## 2. Aims Register and Verdicts

The register was built from the profile. It was not shown to the user for correction before scanning, because the session ran without that checkpoint. Treat it as unreviewed.

| ID | Aim (client wording) | Type | Verdict | Evidence | What would change the verdict |
|---|---|---|---|---|---|
| A1 | "6 months; hard deadline is the AEM contract renewal in month 7" | Hard constraint | Not assessable from code | Needs a delivery plan and team velocity. | A plan, the real component count, and a resourcing decision. |
| A2 | "URLs must be preserved; redirects live in dispatcher rewrite maps (about 3,000 rules)" | Hard constraint | Not assessable from code | 0 redirect rules found. `rewrite.rules` has 2 active internal rewrites (root to `/content/${CONTENT_FOLDER_NAME}/us/en.html`, and `/content` prefixing). See section 4, Redirects. | The client's real dispatcher repository. `redirects.xlsx` content cannot be verified from code. |
| A3 | "Critical: news SEO, structured data, Google News sitemap" | Hard constraint | Not assessable from code | No JSON-LD, `schema.org` or sitemap configuration found in `ui.apps`, `dispatcher/src` or `ui.content`. Only the default `/aem0054` sitemap filter exists. | The real project's HTL, and a crawl of the live site. |
| A4 | "Subscriber paywall for premium articles; access enforced by dispatcher permission-sensitive caching plus an Auth0 token check in a filter" | Hard constraint | Not assessable from code | 0 filters other than the log-only `LoggingFilter`. 0 CUG, `AuthenticationRequired` or Auth0 references. Dispatcher `/auth_checker` is not configured in the files read. | The real filter code. Profile High item is neither confirmed nor refuted. |
| A5 | "Mailchimp API key and an Elastic API key are held in OSGi config" | Hard constraint (risk area) | Not assessable from code | 0 secret-like keys in `ui.config/src`. The only external value is a `localhost:3000` CORS origin. | The real OSGi configs. If the keys exist, they are Tier 5 and need App Builder. |
| A6 | "WCAG 2.1 AA and GDPR" | Hard constraint | Not assessable from code | The profile says audit status is Unknown. No code evidence either way. | An audit report, and a rendered-page accessibility test. |
| A7 | "Lighthouse about 45 on mobile; target 90+" | Target | Not assessable from code | Needs measurement. | A Lighthouse or CrUX run on the live site. |
| A8 | "Article time-to-publish under 5 minutes" | Target | Not assessable from code | A process measure. | A pilot publish test on EDS. |
| A9 | "No loss of SEO ranking" | Target | Not assessable from code | See A2 and A3. | Rank tracking before and after the pilot. |
| A10 | "Retire content older than 5 years (about 30% of content)" | Preference | Not assessable from code | `ui.content` has 25 files with a resource type. This is sample content only. | A content inventory with dates. |
| A11 | "Events fragments are consumed as JSON by a mobile app" | Target (risk area) | At risk | `contentfragment` and `contentfragmentlist` components exist as proxies. The dispatcher allows `/adobe/contentFragments*` (`default_filters.any:106-107`) and `/graphql/execute.json*` (`:97`). No events model is in this repo. Both routes stop working on EDS (API assessment Tier 2). | Which route the app calls, and whether the real project uses it. |
| A12 | "Pilot is the events site (smallest, no paywall)" | Preference | Supported | The code has no paywall or servlet dependency, so a pilot on it faces no code blocker. This is true of an almost empty codebase. | A component inventory of the real events site. |
| A13 | "Wants a recommendation" on Universal Editor or Document Authoring | Preference | Not assessable from code | 2 editable templates (`page-content`, `xf-web-variation`), 0 static. See section 4, Authoring. | A discovery session with the 20 authors. |

**Profile EDS Fit Observations against the code**

| Observation | Code result |
|---|---|
| High: subscriber paywall | Code does not contain it. Neither confirmed nor refuted. |
| High: servlets with secrets | Code contradicts it: 0 client servlets, 0 secrets. Only the demo `SimpleServlet` (Tier 0). |
| High: publishing volume (16,500 pages) | Not assessable. `ui.content` is sample content only. |
| High: 3,000 redirect rules | Code contradicts it: 0 redirects found. |
| Medium: 30 custom components | Code contradicts it: 1 custom (`helloworld`), 25 proxies of Core Components, plus the `form` group. |
| Medium: Content Fragments for mobile app | Partly consistent. CF components and Delivery API filters exist, but no events model. |
| Low: analytics and consent | Consistent. 0 GA4, GTM or OneTrust references in HTL or clientlibs. If they are loaded they come from a tag manager, not this code. |

## 3. Code Quality Findings

**Counts per check**

| Check | Count | Notes |
|---|---|---|
| `getAdministrativeResourceResolver` / `loginAdministrative` | 0 | |
| Secrets in `ui.config/src` | 0 | |
| Sensitive paths exposed in `dispatcher/src` | 0 | `/crx/*`, `/system/*`, `/apps/*`, `/bin/*` are commented out in `default_filters.any:14-19`. The `/crx/(de\|server)/` proxy in `dispatcher_vhost.conf` is inside `<IfDefine ENVIRONMENT_DEV>`. |
| `context='unsafe'` | 2 | Q-01, Q-02 |
| `context='html'` | 0 | |
| Referrer filter `allow.empty=true` | 0 | No Referrer Filter config in `ui.config`. The default applies. See Observations. |
| Java HTML output without XSSAPI | 0 | `SimpleServlet.java:53-54` writes `text/plain`, not markup. |
| `org.apache.felix.scr.annotations` | 0 | |
| `getServiceResourceResolver` | 0 | |
| Unchecked `adaptTo` | 0 | `HelloWorldModel.java:52` wraps the result in `Optional.ofNullable`. |
| Queries or commits in the render path | 0 | |
| `*.jsp` | 0 | |
| Files under `jcr_root/libs/` | 0 | |
| Clientlib folders without `allowProxy` | 0 | All 4 set it to true. |
| `jquery*.js` in project clientlibs | 0 | |
| `reindex=true` | 0 | The only `oak:index` is a vault filter entry (`filter.xml:6`). |
| `System.out`, `printStackTrace`, `java.util.logging` | 0 | |
| `javax.inject.Inject` | 0 | |
| Path-bound servlets | 0 | `SimpleServlet` uses `@SlingServletResourceTypes`. |
| Naming | 0 | `HelloWorldModel`, `SimpleServlet`, `LoggingFilter` follow the rules. No services, so no `Impl` check applies. |
| Component definitions missing `jcr:title` or `componentGroup` | 0 | The 3 grep hits were `_cq_template` and `_cq_dialog` nodes, not `cq:Component` definitions. Rejected after reading. |
| Inline `style=` in HTL | 0 | |
| `!important` without comment | 0 | One use, `grid.less:43`, has a comment on the line before. |
| Static templates | 0 | 2 editable templates for 2 page structures (page, experience fragment variation). |
| Error page overlay | 0 present | Q-03 |

| ID | Severity | Location | Finding | Standard | Related aims |
|---|---|---|---|---|---|
| Q-00 | Not rated | whole repository | The codebase does not match the client profile (see section 1). | n/a | All |
| Q-01 | Major | `ui.apps/.../components/xfpage/customheaderlibs.html:28` | `data-sly-element="${item.element.name @ context='unsafe'}"`. The value comes from the Core Components `Page.getHtmlPageItems()`, which is configured by author policy, not by site visitors. That makes it Major, not Blocker. Archetype code, but the standard still applies. | `coding-standards/FRONTEND-STANDARDS.md` §1.4, `SECURITY.md` §1 | A6 |
| Q-02 | Major | `ui.apps/.../components/xfpage/customfooterlibs.html:23` | The same pattern as Q-01. | as Q-01 | A6 |
| Q-03 | Minor | `ui.apps` | No `sling/servlet/errorhandler` overlay, so stock AEM error pages are used. | `coding-standards/OVERVIEW.md` §6, `SECURITY.md` §7 | A6, A9 |

## 4. EDS Compliance (Mode A readiness)

Uses the API assessment (rating High, provisional) and the scans above.

| Area | Status | Evidence | EDS pattern |
|---|---|---|---|
| Components | Needs rework | 27 directories under `components/`: 25 proxies of Core Components, 1 custom (`helloworld`, Tier 3), 1 `form` group of 5 sub-components with no root `.content.xml`. The API assessment counts 26 proxies. The difference is how the `form` sub-components are counted. The profile's 30 custom components is not borne out. | One block each: `eds/BLOCKS-ARCHITECTURE.md` |
| Server-side logic | Ready | 0 Tier 1, 2, 3 (confirmed), or 5 findings besides the trivial `HelloWorldModel` (Tier 3). Four Tier 0 demo classes to delete. | Block JS: `eds/BLOCKS-ARCHITECTURE.md` |
| Redirects | Needs confirmation | 0 redirect rules in `dispatcher/src`. The profile says about 3,000. | `redirects.xlsx`: `eds/MOUNTPOINTS-CONFIG.md` §3 |
| Response headers | Needs confirmation | The only header set is `X-Frame-Options SAMEORIGIN` (`default.vhost:45`). No CSP and no cache rules beyond `mod_expires` defaults. The CORS OSGi config is author-only, localhost-only (`config.author/...CORSPolicyImpl~...cfg.json`). | `headers.xlsx`: `eds/MOUNTPOINTS-CONFIG.md` §4 |
| Protected content | Needs confirmation | 0 CUG, `AuthenticationRequired` or auth filter. Contradicts the profile paywall. | Edge authentication: `eds/AUTH.md` §4 |
| Forms | Needs rework | A `form` component group exists. 0 servlet-backed submission, but `/aem0014` allows `POST /content/*.form.html`. | `eds/FORMS.md` |
| Search and listing | Needs rework | `search` and `list` proxy components. 0 `QueryBuilder` or search servlets. The profile's search proxy is not present. | `eds/QUERY-INDEX.md` |
| Fragments | Needs rework | 2 Experience Fragments (`header`, `footer`). `contentfragment` and `contentfragmentlist` proxies. Delivery API and persisted-query filters are allowed (Tier 2, conditional). | Nav and footer documents; `eds/QUERY-INDEX.md` |
| Third-party tags | Ready | 0 GTM, GA4 or OneTrust references in `ui.apps`, `ui.frontend/src`, `ui.config`. | Delayed phase: `eds/BLOCKS-ARCHITECTURE.md` §2 |
| Authoring | Needs rework | 2 editable templates, policies in `ui.content/.../policies`. | `eds/UNIVERSAL-EDITOR.md` |
| HTL page rendering | Needs rework | `xfpage/content.html:16` uses `body.js` inherited from the product. `customheaderlibs.html` and `customfooterlibs.html` use `Page` model and ContextHub. | `head.html` and blocks |
| Commerce proxy (conditional) | Needs confirmation | `dispatcher_vhost.conf` lines 178-241 apply only if `COMMERCE` is defined. No `Define` in `dispatcher/src`. Unresolved. | API Mesh or CDN: `eds/COMMERCE.md` |

## 5. Scan Coverage

- **Modules present:** all, core, ui.frontend, ui.apps, ui.apps.structure, ui.config, ui.content, it.tests, dispatcher, ui.tests (from root `pom.xml`).
- **Scanned:** `core/src/main`, `ui.apps/src`, `ui.config/src`, `ui.frontend/src`, `dispatcher/src`, `ui.content/src` (read-only counts).
- **Excluded:** `target/`, `node_modules/`, `src/test`, `it.tests`, `ui.tests`, `all/target`. A broad content grep initially matched only files under excluded paths (`all/target/...`, `ui.tests/.../node_modules`). Those hits were discarded.
- **Not verified:**
  - Whether `COMMERCE` and `COMMERCE_ENDPOINT_2..5` are defined in any environment.
  - `body.js` for `xfpage` is product-supplied and not in this repository.
  - Environment variables and Cloud Manager pipeline values.
  - `.cloudmanager/` and `it.tests` were not read.
- **Skipped as not applicable:** the Sling Referrer Filter check (no config present), `oak:index` reindex check (no index definitions), and JSP, `/libs` overlay, jQuery and clientlib checks (0 present, reported as zero).
- **AEMaaCS versus 6.5:** the profile says AEMaaCS. The standards target 6.5 LTS. No finding depends on a 6.5-only behaviour. The project uses `aem.sdk.api` 2025.6 and core components 2.28.0.

## 6. Profile Gaps and Open Questions

**Answered by code**

- Experience Fragment usage (profile Unknown): yes, 2 (`header`, `footer`) under `ui.content/.../experience-fragments/eds-tooling-test-site/us/en/site/`.
- Template strategy: editable only, 2 templates.

**Not answered**

- Whether an audit is required before go-live, and how comments are implemented. No code evidence.
- Whether search is Elastic only. The search proxy is not in this code.
- Hosting and CDN configuration for the redirect rules. Only the dispatcher is present, and it holds no redirects.

**New questions raised by the code**

- Is this the repository for any of the 4 Northwind sites? Is it a sample project, a different branch, or a different repository?
- If a separate repository holds the 30 custom components, servlets, OSGi secrets and rewrite maps, where is it?
- Are `COMMERCE` and `COMMERCE_ENDPOINT_*` defined anywhere? They matter only if commerce is in use, which the profile does not mention.

## 7. Observations (no project standard)

- Tests: 6 test classes in `core/src/test`, all for the demo classes.
- No Referrer Filter OSGi config in `ui.config`, so Sling's default applies.
- `HelloWorldModel` uses `@SlingObject` and `@ValueMapValue` injection annotations, not `@Inject`.
- Java 11 enforcer (`pom.xml:91`), Maven 3.3.9 minimum.
- `default_filters.any` is marked "DO NOT EDIT" and carries Forms and Screens rules. These are product defaults and have no bearing on Northwind.

## 8. Recommended Actions

Ordered by effect on the aims.

1. **Confirm which repository holds Northwind's real code (Q-00; all aims).** Re-run this assessment, and `assess-aem-apis`, against it. Nothing in sections 2 and 4 is reliable until then.
2. **Obtain the real dispatcher rewrite maps and redirect rules (A2; section 4, Redirects).** They are a hard constraint with no code evidence here.
3. **Locate the paywall filter, servlets and OSGi secrets (A4, A5).** If they exist, plan App Builder and edge-auth work for them. The profile rates these High.
4. **Capture SEO requirements in code (A3, A9).** Find structured data and Google News sitemap generation in the real project.
5. **Resolve the conditional commerce proxy (A11; section 4, Commerce proxy).** Confirm `COMMERCE` is undefined, or plan API Mesh. Confirm which JSON route the mobile app uses.
6. **Fix Q-01 and Q-02 only if the real project carries the same archetype HTL.** The values come from policy, so the risk is low. Replace `context='unsafe'` with an explicit allow-list of element names.
7. **Add an error handler overlay (Q-03).** Low effort, and the standard calls for it. It is only worth doing if the site stays on AEM for a while.
8. **Run a component inventory on the real project (A1, A13).** Start with the poll article body, live blog and events calendar.
