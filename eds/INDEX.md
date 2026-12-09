# Adobe Edge Delivery Services (EDS) — Category Index

> Adobe Edge Delivery Services (formerly Project Helix / Franklin) architecture, Admin API, Edge rendering pipeline, and Block collection reference. All content verified from [Adobe Experience League — Edge Delivery Services](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/edge-delivery/overview) and [Adobe Developer Portal](https://developer.adobe.com/).
> Source: [Adobe Experience League — Edge Delivery Services](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/edge-delivery/overview), [Adobe Edge Delivery Services Docs](https://www.aem.live/docs/)
> Last verified: November 2026

**Category:** [[OVERVIEW]] | [[AUTH]] | [[ADMIN-API]] | [[MOUNTPOINTS-CONFIG]]
**Parent:** [[../INDEX]]

---

## Documents

| File | Contents |
|------|----------|
| [[OVERVIEW]] | High-level architecture: Document-based authoring, Helix processing pipeline, CDN edge tiers, 100 PageSpeed standard |
| [[AUTH]] | Admin API auth, GitHub App integration, Microsoft Graph / Google Drive permissions, Edge auth gating |
| [[ADMIN-API]] | Admin API v1 endpoints (`/status`, `/preview`, `/live`, `/code`, `/index`, `/cache`), rate limits, batch purging |
| [[MOUNTPOINTS-CONFIG]] | Configuration files: `fstab.yaml`, `helix-query.yaml`, `helix-sitemap.yaml`, `redirects.xlsx`, `headers.xlsx` |
| [[QUERY-INDEX]] | Indexing sheets, `query-index.json` generation, multi-sheet query aggregation, filtering & search patterns |
| [[BLOCKS-ARCHITECTURE]] | DOM decoration lifecycle (`decorateMain`, `loadHeader`, `loadLazy`, `loadDelayed`), CSS/JS conventions, variant classes |
| [[UNIVERSAL-EDITOR]] | Universal Editor instrumentation (`data-aue-*`), cross-origin postMessage editing protocol, AEM Author + EDS |
| [[SIDEKICK]] | AEM Sidekick extension configuration (`tools/sidekick/config.json`), built-in actions, custom plugins |
| [[FORMS]] | EDS Form authoring (spreadsheets/JSON forms), form definition format, submission handling |
| [[COMMERCE]] | EDS Commerce integration, Drop-ins architecture, GraphQL commerce endpoints |
| [[TROUBLESHOOTING]] | Fastly / Cloudflare cache invalidation, CORS edge errors, Admin API 429 rate limits, index corruption |

---

## Quick Facts

- **Admin API Base URL:** `https://admin.hlx.page/{operation}/{owner}/{repo}/{ref}/{path}`
- **Edge CDN Domains:**
  - Preview: `https://{ref}--{repo}--{owner}.hlx.page/`
  - Live (Pre-production): `https://{ref}--{repo}--{owner}.hlx.live/`
  - Production: Custom CNAME / Apex Domain with Fastly / Cloudflare Edge delivery
- **Authoring Sources:** Microsoft OneDrive / SharePoint, Google Drive, or AEM Author with Universal Editor
- **Pipeline Model:** Zero build step client-side rendering (vanilla ES6 JavaScript + CSS blocks), 100/100 Core Web Vitals target
- **Mountpoint Config:** `fstab.yaml` in project repository root
- **Index Configuration:** `helix-query.yaml` compiled to `/query-index.json` at root
