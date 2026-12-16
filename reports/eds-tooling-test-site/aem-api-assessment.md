# AEM API & Integration Assessment Report

**Project:** eds-tooling-test-site
**Date:** 2026-12-09
**Skill version:** assess-aem-apis (commit c2ce24a)

## 1. Executive Summary

**EDS readiness: High (provisional). It becomes Medium if the commerce proxies are active.** There are no Tier 1 or Tier 5 findings. The one Tier 3 item is a trivial Sling Model with no injected services and no queries. The Tier 2 rows in the inventory are dispatcher proxy rules that only apply if `COMMERCE` is defined. That is unconfirmed, so the rating is provisional (see Scan Coverage).

| Category | Findings (excluding Tier 0) | Notes |
|---|---|---|
| Outbound Java HTTP calls | 0 | No HTTP client, SDK or network class found. |
| Inbound servlets | 0 | `SimpleServlet` is Tier 0 (demo). |
| Filters | 0 | `LoggingFilter` is Tier 0 (log-only). |
| Schedulers / listeners | 0 | Both are Tier 0 (log-only). |
| Frontend AJAX / fetch | 0 | No network calls in any JS/TS. |
| OSGi secrets / external endpoints | 0 | Only a `localhost:3000` CORS origin. |
| Dispatcher proxies | 1 conditional | Commerce GraphQL proxies, guarded by `<IfDefine COMMERCE...>`. Not confirmed active. |
| HTL / Sling Model dependencies | 1 | `HelloWorldModel` (Tier 3, trivial). |

Total integrations / endpoints needing migration: **1 confirmed** (`HelloWorldModel`), **1 unconfirmed** (commerce proxy).

## 2. Scan Coverage

- **Modules present:** all, core, ui.frontend, ui.apps, ui.apps.structure, ui.config, ui.content, it.tests, dispatcher, ui.tests. Scanned: `core/src/main`, `ui.config/src`, `ui.frontend/src`, `ui.apps/src`, `dispatcher/src`.
- **Excluded:** `target/`, `node_modules/`, `src/test`, `it.tests`, `ui.tests`, `ui.content`.
- **Not verified:**
  - Whether `COMMERCE` and `COMMERCE_ENDPOINT_2..5` are defined in any real environment. No `Define` statement exists in `dispatcher/src`, so they would have to be supplied by the deployment.
  - `body.js` (used by `xfpage/content.html`) is inherited from the AEM product component `cq/experience-fragments/components/xfpage` and is not in this codebase.
  - The 26 proxy components in `ui.apps` were not read individually. Only their HTL `data-sly-use` references were scanned.

## 3. Detailed Inventory

| Source | Type | Target | Protocol | Auth | Tier | EDS compatibility |
|---|---|---|---|---|---|---|
| `core/.../servlets/SimpleServlet.java:40` | Inbound servlet | `eds-tooling-test-site/components/page`, `.txt` | GET | none | 0 | Remove |
| `core/.../filters/LoggingFilter.java:38` | Filter | all requests, ranking -700 | n/a | none | 0 | Remove |
| `core/.../listeners/SimpleResourceListener.java:33` | Listener | JCR changes | n/a | none | 0 | Remove |
| `core/.../schedulers/SimpleScheduledTask.java:31` | Scheduler | cron `*/30 * * * * ?` | n/a | none | 0 | Remove |
| `core/.../models/HelloWorldModel.java:36` | Sling Model | `PageManager.getContainingPage` | n/a | none | 3 | Replace with block JS |
| `dispatcher/src/conf.d/dispatcher_vhost.conf:178-194` | Dispatcher proxy | `${COMMERCE_ENDPOINT}` via `/api/graphql` | GraphQL | cookie `aep-segments-membership` forwarded as header | 2 | Requires CDN or API Mesh, if active |
| `dispatcher/.../dispatcher_vhost.conf:195-241` | Dispatcher proxy | `${AEM_COMMERCE_ENDPOINT_2..5}` via `/api/graphql/endpoint-N` | GraphQL | none seen | 2 | Requires CDN or API Mesh, if active |
| `dispatcher/.../filters/default_filters.any:97` | Dispatcher filter | `/graphql/execute.json*` | GET, POST, OPTIONS | none | 2 | Persisted queries need an alternative, if used |
| `ui.config/.../CORSPolicyImpl~...cfg.json:2` | Config | `http://localhost:3000` | GET, HEAD | n/a | n/a | Dev-only, not applicable |

## 4. Related Blockers (Out of Scope)

- **HTL rendering.** `xfpage/content.html`, `customheaderlibs.html`, `customfooterlibs.html` and the page templates depend on server-side rendering. EDS replaces them with blocks and `head.html`.
- **Core Component models.** `xfpage` uses `com.adobe.cq.wcm.core.components.models.Page`, which has no EDS equivalent.
- **Experience Fragments** (header and footer) become the nav and footer documents.
- **Components.** 26 proxy components (accordion, carousel, form, search, embed and others) each need a block or a decision to drop them.

## 5. Recommended EDS Target Architecture

1. Delete the four Tier 0 demo classes. They have no dependencies, and nothing replaces them.
2. Reimplement `HelloWorldModel` as a `hello-world` block. "Current page" is `window.location.pathname`.
3. Confirm with the deployment owner whether `COMMERCE` is defined. If not, delete the proxy blocks. If so, re-create `/api/graphql` at the CDN (Fastly or Cloudflare) or in API Mesh. The cookie-to-header forwarding for `aep-segments-membership` would have to be re-created there too.
4. Confirm whether any client uses `/graphql/execute.json` persisted queries. If so, plan an App Builder or API Mesh replacement.
5. No App Builder action is needed for secrets, because none were found.
