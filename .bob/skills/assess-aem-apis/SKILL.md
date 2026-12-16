---
name: assess-aem-apis
description: Use when the user wants to assess, audit, or inventory API calls, backend integrations, Sling servlets, and non-EDS-supported endpoints in an AEM codebase for Edge Delivery Services (EDS) migration and compatibility.
---

# Assess AEM API Calls for Edge Delivery Services (EDS) Compatibility

This skill audits an AEM codebase to identify backend and frontend API calls, custom servlets, external integrations, dispatcher/CDN proxies, and server-side dynamic dependencies that are not natively supported in Edge Delivery Services (EDS), and provides remediation architectures.

---

## Background & EDS Context

Edge Delivery Services (EDS) delivers content as fast, static edge-rendered HTML and client-side JavaScript blocks without traditional AEM server-side rendering (Sling Models, HTL scripts, OSGi servlets). 

When assessing an AEM codebase for EDS:
- **Direct Java Backend HTTP calls** (in OSGi services, models, filters, or schedulers) cannot execute during page delivery.
- **Custom Sling Servlets** (`/bin/*`, resource-type-bound endpoints) are not present on the EDS edge origin.
- **Dynamic server-side data fetching** must be moved to client-side JS blocks, Adobe App Builder / Adobe I/O Runtime actions, Edge Workers, or API Mesh.
- **Authenticated/Secret-bearing integrations** cannot simply be moved to client-side JS; they require serverless middleware (App Builder) to protect credentials.
- **Dispatcher / CDN proxy rules** (`ProxyPass`, `ProxyPassMatch`, `/renders`) do not exist on EDS and must be re-created at the CDN layer or in API Mesh.

---

## Step 0: Scope the Scan

Large AEM projects contain tens of thousands of build artifacts. Scope every search before running it.

1. **Discover modules** from the root `pom.xml` `<modules>` list. Typical modules: `core`, `ui.apps`, `ui.config`, `ui.content`, `ui.frontend`, `dispatcher`, `all`. Record which exist.
2. **Search only source directories**:
   - Java: `*/src/main/java` (exclude `src/test`)
   - OSGi config: `ui.config/src`
   - Frontend: `ui.frontend/src`, `ui.apps/src/**/clientlibs`
   - HTL: `ui.apps/src/**/*.html`
   - Dispatcher: `dispatcher/src`
3. **Always exclude**: `target/`, `node_modules/`, `dist/`, `build/`, `.git/`, `*.min.js`, generated clientlib output, and `src/test`.
4. **Record what was not scanned** (missing modules, excluded paths) and include it in the report under "Scan Coverage".

---

## Step 1: Scan for Backend Outbound API Calls & Integrations

Use `grep` across the Java source directories from Step 0 to detect network clients, HTTP libraries, and external integrations:

1. **HTTP Client Libraries & Connections**:
   - Apache HTTP Client: `HttpClient`, `CloseableHttpClient`, `HttpClients.createDefault`, `HttpGet`, `HttpPost`, `HttpRequest`, `HttpClientBuilderFactory`
   - Java Standard: `HttpURLConnection`, `java.net.http.HttpClient`, `URL.openConnection`
   - Third-party HTTP clients: `OkHttpClient`, `RestTemplate`, `WebClient`, `Unirest`, `Retrofit`, `AsyncHttpClient`
   - Cloud / marketing SDKs that call remote services: `com.adobe.target`, `com.adobe.analytics`, `com.adobe.aep`, `io.adobe`, and vendor SDK imports (payment, search, CRM, email).
   - **Do not treat `com.adobe.cq.*` or `com.adobe.granite.*` imports as outbound calls.** They are internal AEM APIs and produce false positives. Only flag them if the surrounding code makes a remote call.

2. **OSGi Configurations & Secret Endpoints**:
   - In `ui.config` and Java `@ObjectClassDefinition` / `@AttributeDefinition`, look for keys matching `endpoint|serviceUrl|api[._-]?key|secret|token|password|clientId|clientSecret`.
   - Also look for config **values** matching `https?://`. Ignore `localhost`, licence headers, and XML namespaces.
   - A bare key such as `url` or `host` is only a finding when its value or usage points at an external service.

3. **Background & Event-Driven Network Tasks**:
   - Schedulers & Jobs: `@Component(service = { Runnable.class, JobConsumer.class })`, Sling Jobs making remote calls.
   - Resource Event Listeners: `ResourceChangeListener`, `EventHandler` triggering external webhooks/APIs.

4. **Verify every hit.** Read the file and confirm the code actually makes a network call or touches credentials before recording a finding.

---

## Step 2: Scan for Custom Inbound Endpoints & Servlets

Find custom endpoints exposed by AEM that clients or external services currently call:

1. **Sling Servlets**:
   - `grep` for `@SlingServletPaths`, `@SlingServletResourceTypes`, `extends SlingSafeMethodsServlet`, `extends SlingAllMethodsServlet`.
   - Note the path (e.g., `/bin/myservice`) or resource type, methods supported (`GET`, `POST`, `PUT`, `DELETE`), extensions/selectors, and authentication requirements.
   - Read the handler body. Record whether it calls external services, reads or writes the repository, or only returns static or demo content.

2. **Sling Filters & Preprocessors**:
   - `grep` for `implements Filter`, `service.ranking`, intercepting requests or proxying external services.
   - Record whether the filter changes the response, redirects, or authenticates, or only logs.

3. **Exported Models & JSON Endpoints**:
   - `@Exporter(name = "jackson", extensions = "json")` or models exposing content fragment / live queries.

---

## Step 3: Scan Frontend & Client-side API Calls

Use `grep` across the frontend source directories from Step 0 (`ui.frontend/src`, `ui.apps/src/.../clientlibs`) with `include` limited to `*.js`, `*.ts`, `*.tsx`, `*.jsx`:

1. **Client Fetch & AJAX**:
   - `fetch(`, `axios`, `$.ajax`, `$.get`, `$.post`, `XMLHttpRequest`, `WebSocket`, `EventSource`, `navigator.sendBeacon`
   - Calls to local endpoints: `/bin/`, `/content/*.json`, `/graphql`, `.model.json`
   - Calls to third-party endpoints: CDNs, analytics, search engines (Algolia, Coveo), payment gateways, auth providers.

2. **Absolute URLs**:
   - Search for `https?://` in JS/TS only, and in HTL for `<script src=` / `<link href=`.
   - Ignore licence headers, `w3.org`, `schema.org`, `apache.org/licenses`, XML namespaces, and `data:` URIs.

3. **GraphQL Queries**:
   - Search for `.graphql` files or `query ` / `mutation ` strings querying AEM Headless or external GraphQL schemas.

---

## Step 4: Scan Dispatcher & CDN Proxy Rules

Proxy rules expose or tunnel integrations without any Java or JS code. Search `dispatcher/src`:

- `ProxyPass`, `ProxyPassMatch`, `ProxyRemote`, `RewriteRule .*\[P`, `/renders`, `LocationMatch` blocks pointing at external hosts or `${..._ENDPOINT}` variables.
- Filter rules allowing custom paths: `/bin/*`, `/graphql/execute.json*`, `/api/*`.
- Rewrite rules for GraphQL persisted queries, commerce endpoints, or external APIs.

Record each external target. Stock archetype boilerplate (health probes, `/system/probes/*`, AEM-internal proxies) is not a finding.

**Conditional rules.** Many proxies sit inside `<IfDefine NAME>` blocks or use `${VARIABLE}` targets. For each one, search `dispatcher/src` and any `.vars` / `Define` statements for where `NAME` is defined. Then record it with one of these statuses:
- **Active**: `NAME` is defined in the project.
- **Conditional**: `NAME` is not defined in the project and would be supplied by the deployment. Ask the user to confirm.
- **Inactive**: the block is commented out or provably unreachable.

Conditional findings are listed in the inventory with status "Conditional" and are not counted in the confirmed totals. They are still counted in the rating rules (see EDS Readiness Rating).

---

## Step 5: Scan HTL & Components for Server-Side Data Dependencies

Tier 3 findings are found by following HTL into Java, not by searching Java alone.

- `grep` `ui.apps/src/**/*.html` for `data-sly-use` and list every Java class, JS Use-API script, or template it references.
- **Product-supplied references.** If a `data-sly-use` target (a `.js` Use-API script, template, or model) does not exist in the project, check the component's `sling:resourceSuperType` in its `.content.xml`. If it resolves to an AEM product or Core Component (for example `cq/experience-fragments/components/xfpage`), record it as "inherited from product, not scanned". Do not guess at its contents.
- **Component inventory.** List every component under `ui.apps/src/**/components/` and read each `.content.xml` for `sling:resourceSuperType`. Most are thin proxies to Core Components. For each, record the Core Component and flag the ones that commonly depend on a backend: `form`, `search`, `embed`, `contentfragment`, `contentfragmentlist`, `list`, `navigation`, `languagenavigation`, `experiencefragment`, `pdfviewer`, `download`. These components have no `data-sly-use` in the project, so the `data-sly-use` search alone misses them.
- For each referenced Sling Model, read it and record: injected OSGi services (`@OSGiService`), resource or JCR queries, `PageManager`/`QueryBuilder` use, and any external calls.
- Use `FindReferencingSymbols` on flagged services to see which components depend on them and assess migration impact.
- Note HTL that relies on Core Component models (`com.adobe.cq.wcm.core.components.models.*`) and Experience Fragments. These have no direct EDS equivalent and are replaced with blocks, fragments, and the nav/footer documents.

---

## Step 6: Categorize & Evaluate EDS Compatibility

For each detected item, classify it into one of the following tiers. If an item fits more than one tier, use the most restrictive one. Order of severity, highest first: Tier 5 and Tier 1 (credentials or server-side external calls), Tier 2, Tier 3, Tier 4. Tier 0 applies only when the item has no external effect at all. For example, a servlet that calls an external service is **Tier 1**, not Tier 2, and a client-side call that needs a secret is **Tier 5**, not Tier 4.

| Tier | Classification | Description | Recommended EDS Architecture |
|---|---|---|---|
| **Tier 0: Benign / Non-functional** | Demo, log-only, or no-op code | Servlet, filter, listener, or scheduler with no external effect and no meaningful output (e.g. archetype samples that only log). | **Remove.** No migration needed. |
| **Tier 1: Unsupported on EDS Origin** | Server-side Java HTTP Call | Outbound REST/SOAP call inside Sling Model or OSGi service. | Move to **Adobe App Builder (I/O Runtime)** action or client-side fetch in EDS block (if public & CORS enabled). |
| **Tier 2: Inbound Custom Endpoint** | Custom Sling Servlet (`/bin/*`) or dispatcher proxy | Custom backend logic hosted on AEM publish, or an external API proxied at the dispatcher. | Move to **Adobe App Builder Action**, **Edge Worker (Fastly/Cloudflare)**, or **API Mesh**. |
| **Tier 3: Dynamic Page Render Logic** | Sling Model JCR/Service querying | Synchronous data resolution during HTL render. | Replace with **EDS Block JavaScript** fetching structured JSON (e.g. EDS indexing spreadsheets or App Builder endpoint). |
| **Tier 4: Client-side Public API** | Frontend `fetch`/AJAX to public REST | Browser calls public API (e.g. weather, maps). | Retain as **EDS Block client-side fetch**. Ensure CORS and CSP allow the domain. |
| **Tier 5: Client-side Private / Secret API** | Frontend calling API requiring secrets | Browser calls needing API keys or OAuth tokens. | Route through an **App Builder Proxy Action** to keep credentials secret. |

### EDS Readiness Rating

Rate the project using only non-Tier-0 findings, and count **Active** findings. Report the rating separately for **Conditional** findings: if the rating would be worse when they are included, state both, for example "High (Medium if the commerce proxies are active)".

| Rating | Criteria |
|---|---|
| **High** | No Tier 1, 2, or 5 findings. At most a few trivial Tier 3 models (no external services, no queries). |
| **Medium** | Tier 2, 3, or 4 findings, but no Tier 1 or Tier 5 findings, and no credentials. |
| **Low** | Any Tier 1 or Tier 5 finding, any finding that handles credentials, or Tier 2 findings that proxy authenticated external systems. |

If a scan finds nothing in a category, say so explicitly ("0 outbound HTTP calls found") rather than omitting the category. A clean result still gets a rating with the reason stated.

Mark the rating **provisional** when any of these apply: Conditional findings exist, product-supplied code could not be read, or flagged components from the Step 5 component inventory have not been checked for backend dependencies.

---

## Step 7: Generate the Assessment Report

Persist the assessment report to disk inside a dedicated directory named after the target project, and present the structured summary to the user.

### Commands to Resolve the Project Name & Create the Report Directory

```bash
# 1. Resolve project name (pom.xml artifactId -> package.json name -> git root -> current directory name)
PROJECT_NAME=$(mvn help:evaluate -Dexpression=project.artifactId -q -DforceStdout 2>/dev/null \
  || node -p "require('./package.json').name" 2>/dev/null \
  || basename "$(git rev-parse --show-toplevel 2>/dev/null || pwd)")

# Clean and sanitize folder name if necessary
PROJECT_NAME=$(echo "${PROJECT_NAME}" | tr -dc '[:alnum:]-_')

# 2. Create the project-named report folder
REPORT_DIR="reports/${PROJECT_NAME}"
mkdir -p "${REPORT_DIR}"

# 3. Report path
REPORT_FILE="${REPORT_DIR}/aem-api-assessment.md"
echo "${REPORT_FILE}"
```

Then write the report to `${REPORT_FILE}` with the `write_file` tool, filling in the resolved project name and the current UTC date. Do not write the report through a quoted shell heredoc, because variables and `$(date)` would not be expanded.

`reports/` is created relative to the **current workspace root**, not the assessed project. Tell the user the full path of the report. Do not add the report to git, and do not edit `.gitignore`, unless the user asks. Mention that `reports/` will appear as untracked if the workspace is a git repository.

---

## Report Structure & Contents

The generated report in `${REPORT_FILE}` must include:

### 1. Executive Summary
- Total API integrations / endpoints identified (excluding Tier 0), split into **confirmed** (Active) and **unconfirmed** (Conditional).
- Breakdown by category (Outbound Java calls, Inbound Servlets, Frontend AJAX, Schedulers/Listeners, Dispatcher proxies, HTL/Sling Model dependencies), including categories with zero findings.
- Overall EDS readiness rating and the criteria that produced it.

### 2. Scan Coverage
- Modules scanned and modules not present.
- Paths excluded (`target/`, `node_modules/`, tests).
- Items that could not be verified (for example, environment-variable values in dispatcher config).
- Product-supplied code that was referenced but not readable (inherited via `sling:resourceSuperType`).
- Components from the Step 5 inventory that were flagged as backend-dependent but not examined further.

### 3. Detailed Inventory Table
Columns:
- **Source Location / Class / File**: File path and line number.
- **Type**: Outbound Backend, Inbound Servlet, Filter, Frontend Client, Scheduler, Listener, Dispatcher Proxy, Sling Model.
- **Target / Endpoint**: URL, path, or 3rd-party service name.
- **Protocol / Method**: REST (GET/POST), SOAP, GraphQL, WebSocket.
- **Auth / Secrets**: API key, Bearer token, Basic Auth, none.
- **Tier**: 0 to 5.
- **Status**: Active / Conditional / Inactive (see Step 4). Use Active for everything that isn't a conditional dispatcher rule.
- **EDS Compatibility**: Incompatible / Requires Serverless Middleware / Compatible in Block / Remove.

Example row:

| Source | Type | Target | Protocol | Auth | Tier | Status | EDS Compatibility |
|---|---|---|---|---|---|---|---|
| `core/.../servlets/SimpleServlet.java:40` | Inbound Servlet | `eds-tooling-test-site/components/page` (`.txt`) | GET | none | 0 | Active | Remove |

### 4. Related Blockers (Out of Scope)
List, without assessing in depth, other EDS migration concerns noticed during the scan: HTL/component rendering, Experience Fragments, workflows, MSM/translation, forms, personalization (Target/ACS), and authenticated content.

### 5. Recommended EDS Target Architecture
Provide specific, actionable migration patterns:
- How to replace custom Sling Servlets with Adobe App Builder microservices.
- How to transform synchronous Sling Model backend calls into EDS client-side block scripts.
- How to re-create dispatcher proxy rules at the CDN or in API Mesh.
- How to manage API secrets and CORS with Adobe I/O Runtime.
- Any indexing or content spreadsheet alternatives (e.g. EDS query indexes for content retrieval).
