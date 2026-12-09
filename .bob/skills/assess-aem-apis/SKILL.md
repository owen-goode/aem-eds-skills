---
name: assess-aem-apis
description: Use when the user wants to assess, audit, or inventory API calls, backend integrations, Sling servlets, and non-EDS-supported endpoints in an AEM codebase for Edge Delivery Services (EDS) migration and compatibility.
---

# Assess AEM API Calls for Edge Delivery Services (EDS) Compatibility

This skill audits an AEM codebase to identify backend and frontend API calls, custom servlets, external integrations, and server-side dynamic dependencies that are not natively supported in Edge Delivery Services (EDS), and provides remediation architectures.

---

## Background & EDS Context

Edge Delivery Services (EDS) delivers content as fast, static edge-rendered HTML and client-side JavaScript blocks without traditional AEM server-side rendering (Sling Models, HTL scripts, OSGi servlets). 

When assessing an AEM codebase for EDS:
- **Direct Java Backend HTTP calls** (in OSGi services, models, filters, or schedulers) cannot execute during page delivery.
- **Custom Sling Servlets** (`/bin/*`, resource-type-bound endpoints) are not present on the EDS edge origin.
- **Dynamic server-side data fetching** must be moved to client-side JS blocks, Adobe App Builder / Adobe I/O Runtime actions, Edge Workers, or API Mesh.
- **Authenticated/Secret-bearing integrations** cannot simply be moved to client-side JS; they require serverless middleware (App Builder) to protect credentials.

---

## Step 1: Scan for Backend Outbound API Calls & Integrations

Use `grep` across the Java modules (e.g., `core/src/main/java`) to detect network clients, HTTP libraries, and external integrations:

1. **HTTP Client Libraries & Connections**:
   - Apache HTTP Client: `HttpClient`, `CloseableHttpClient`, `HttpClients.createDefault`, `HttpGet`, `HttpPost`, `HttpRequest`
   - Java Standard: `HttpURLConnection`, `java.net.http.HttpClient`, `URL.openConnection`
   - Third-party HTTP clients: `OkHttpClient`, `RestTemplate`, `WebClient`, `Unirest`, `Retrofit`, `AsyncHttpClient`
   - Adobe/Cloud SDKs: `com.adobe.cq.*`, `com.adobe.granite.*`, Target SDKs, Analytics/AEP APIs

2. **OSGi Configurations & Secret Endpoints**:
   - Use `grep` in `ui.config` and Java `@ObjectClassDefinition` / `@AttributeDefinition` for parameters like `endpoint`, `url`, `api.key`, `apiKey`, `secret`, `token`, `serviceUrl`, `host`.

3. **Background & Event-Driven Network Tasks**:
   - Schedulers & Jobs: `@Component(service = { Runnable.class, JobConsumer.class })`, Sling Jobs making remote calls.
   - Resource Event Listeners: `ResourceChangeListener`, `EventHandler` triggering external webhooks/APIs.

---

## Step 2: Scan for Custom Inbound Endpoints & Servlets

Find custom endpoints exposed by AEM that clients or external services currently call:

1. **Sling Servlets**:
   - `grep` for `@SlingServletPaths`, `@SlingServletResourceTypes`, `extends SlingSafeMethodsServlet`, `extends SlingAllMethodsServlet`.
   - Note the path (e.g., `/bin/myservice`) or resource type, methods supported (`GET`, `POST`, `PUT`, `DELETE`), and authentication requirements.

2. **Sling Filters & Preprocessors**:
   - `grep` for `implements Filter`, `service.ranking`, intercepting requests or proxying external services.

3. **Exported Models & JSON Endpoints**:
   - `@Exporter(name = "jackson", extensions = "json")` or models exposing content fragment / live queries.

---

## Step 3: Scan Frontend & Client-side API Calls

Use `grep` across `ui.frontend/src`, `ui.apps/src/.../clientlibs`, and JS/TS files for client-side API calls:

1. **Client Fetch & AJAX**:
   - `fetch(`, `axios`, `$.ajax`, `$.get`, `$.post`, `XMLHttpRequest`
   - Calls to local endpoints: `/bin/`, `/content/*.json`, `/graphql`, `.model.json`
   - Calls to third-party endpoints: CDNs, analytics, search engines (Algolia, Coveo), payment gateways, auth providers.

2. **GraphQL Queries**:
   - Search for `.graphql` files or `query ` / `mutation ` strings querying AEM Headless or external GraphQL schemas.

---

## Step 4: Categorize & Evaluate EDS Compatibility

For each detected API call, classify it into one of the following EDS compatibility tiers:

| Tier | Classification | Description | Recommended EDS Architecture |
|---|---|---|---|
| **Tier 1: Unsupported on EDS Origin** | Server-side Java HTTP Call | Outbound REST/SOAP call inside Sling Model or OSGi service. | Move to **Adobe App Builder (I/O Runtime)** action or client-side fetch in EDS block (if public & CORS enabled). |
| **Tier 2: Inbound Custom Endpoint** | Custom Sling Servlet (`/bin/*`) | Custom backend logic hosted on AEM publish. | Move to **Adobe App Builder Action**, **Edge Worker (Fastly/Cloudflare)**, or **API Mesh**. |
| **Tier 3: Dynamic Page Render Logic** | Sling Model JCR/Service querying | Synchronous data resolution during HTL render. | Replace with **EDS Block JavaScript** fetching structured JSON (e.g. EDS indexing spreadsheets or App Builder endpoint). |
| **Tier 4: Client-side Public API** | Frontend `fetch`/AJAX to public REST | Browser calls public API (e.g. weather, maps). | Retain as **EDS Block client-side fetch**. Ensure CORS and CSP allow the domain. |
| **Tier 5: Client-side Private / Secret API** | Frontend calling API requiring secrets | Browser calls needing API keys or OAuth tokens. | Route through an **App Builder Proxy Action** to keep credentials secret. |

---

## Step 5: Generate the Assessment Report

Persist the assessment report to disk inside a dedicated directory named after the target project, and present the structured summary to the user.

### Commands to Create Report Directory & Output Report

Run the following commands to detect the project name, create the project folder, and write the report file:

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

# 3. Write report to the project folder
REPORT_FILE="${REPORT_DIR}/aem-api-assessment.md"

cat << 'EOF' > "${REPORT_FILE}"
# AEM API & Integration Assessment Report

**Project:** ${PROJECT_NAME}
**Date:** $(date -u +"%Y-%m-%d %H:%M:%SZ")

...
EOF
```

---

## Report Structure & Contents

The generated report in `${REPORT_FILE}` must include:

### 1. Executive Summary
- Total API integrations / endpoints identified.
- Breakdown by category (Outbound Java calls, Inbound Servlets, Frontend AJAX, Schedulers/Listeners).
- Overall EDS readiness rating.

### 2. Detailed Inventory Table
Columns:
- **Source Location / Class / File**: File path and line number.
- **Type**: Outbound Backend, Inbound Servlet, Frontend Client, Scheduler.
- **Target / Endpoint**: URL, path, or 3rd-party service name.
- **Protocol / Method**: REST (GET/POST), SOAP, GraphQL, WebSocket.
- **Auth / Secrets**: API key, Bearer token, Basic Auth, none.
- **EDS Compatibility**: Incompatible / Requires Serverless Middleware / Compatible in Block.

### 3. Recommended EDS Target Architecture
Provide specific, actionable migration patterns:
- How to replace custom Sling Servlets with Adobe App Builder microservices.
- How to transform synchronous Sling Model backend calls into EDS client-side block scripts.
- How to manage API secrets and CORS with Adobe I/O Runtime.
- Any indexing or content spreadsheet alternatives (e.g. EDS query indexes for content retrieval).
