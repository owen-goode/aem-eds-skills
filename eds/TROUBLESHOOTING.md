# Edge Delivery Services (EDS) — Troubleshooting Guide

> Source: [Adobe Edge Delivery Services — Troubleshooting & FAQ](https://www.aem.live/docs/troubleshooting), [Edge Debugging](https://www.aem.live/docs/debug)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[ADMIN-API]] | [[BLOCKS-ARCHITECTURE]]
**Parent:** [[INDEX]]

---

## 1. Fastly / Cloudflare CDN Cache Issues

### Stale Content on Live Tier
- **Symptom:** Content was published via Sidekick or `POST /live`, but production visitors still see old content.
- **Root Cause:**
  1. The document was published only to Preview (`.hlx.page`) and not to Live (`.hlx.live`).
  2. Edge CDN `Surrogate-Key` mismatch caused by modified mountpoint paths.
- **Resolution:**
  1. Verify status via `GET https://admin.hlx.page/status/{owner}/{repo}/{ref}/{path}` to check `live.lastModified`.
  2. Force a cache purge via `POST https://admin.hlx.page/live/{owner}/{repo}/{ref}/{path}`.

> [!TIP]
> Compare `preview.lastModified` and `live.lastModified` in the `/status` response. If live is older, the page was never re-published.

---

## 2. Admin API Errors & Rate Limits

| HTTP Status | Error Cause | Remedy |
|-------------|-------------|--------|
| **401 Unauthorized** | Missing or invalid Helix Admin Token / IMS Bearer. | Pass `Authorization: token <token>` header in request. |
| **403 Forbidden** | User account lacks permission on Google Drive / SharePoint source folder. | Verify Microsoft 365 or Google Drive permissions for the calling user. |
| **404 Not Found** | URL path does not match document filename in storage mountpoint. | Ensure filename in SharePoint/Drive (e.g. `press-releases.docx`) matches web path (`/press-releases`). |
| **429 Too Many Requests** | Exceeded 100 requests per 10 minutes anonymous rate limit. | Authenticate requests using a Helix Admin Token (raises limit to 5,000 req/10 min). |

> [!IMPORTANT]
> Authenticated calls raise the limit from 100 to 5,000 requests per 10 minutes. See [[AUTH]].

---

## 3. Query Index Errors & Spreadsheet Parsing

### `query-index.json` Missing Entries or Stale Rows
- **Symptom:** New articles or products do not appear in index feeds.
- **Root Cause:**
  1. Target path does not match `include` rules in `helix-query.yaml`.
  2. Spreadsheet contains broken formulas (`#REF!`, `#VALUE!`) or un-named sheets.
- **Resolution:**
  1. Run manual re-indexing via `POST https://admin.hlx.page/index/{owner}/{repo}/{ref}/{path}`.
  2. Verify that the primary sheet is named `default` or `data`.

---

## 4. CORS Errors & Universal Editor Embedding

### Universal Editor Frame Refuses to Connect
- **Symptom:** Universal Editor displays a blank white preview frame or logs `Refused to display ... in a frame because an ancestor violates CSP`.
- **Resolution:**
  1. Ensure `headers.xlsx` includes the Universal Editor origin:
     ```text
     Content-Security-Policy: frame-ancestors 'self' https://experience.adobe.com
     Access-Control-Allow-Origin: https://experience.adobe.com
     ```
  2. Re-publish `headers.xlsx` using `POST /live/.../headers.xlsx`.

> [!WARNING]
> Keep `frame-ancestors` limited to `'self'` and `https://experience.adobe.com`. Do not use `*`.

---

## 5. Core Web Vitals Performance Regressions

```mermaid
graph TD
    Score[PageSpeed Score < 100] --> LCPCheck{Is LCP > 1.0s?}
    LCPCheck -- Yes --> FixLCP[Check Hero: Remove loading=lazy, add fetchpriority=high, optimize WebP]
    LCPCheck -- No --> TBTCheck{Is TBT > 0ms?}
    TBTCheck -- Yes --> FixTBT[Move heavy JS / third-party trackers to Delayed Phase]
    TBTCheck -- No --> CLSCheck{Is CLS > 0?}
    CLSCheck -- Yes --> FixCLS[Set explicit aspect-ratio on images & skeleton placeholders]
```

---

## 6. Live-Verified Notes (empirical)

> Verified November 2026 on Edge Delivery Services.

- **Fastly Header Inspection:** To debug edge routing, inspect the following response headers returned by `.hlx.live`:
  - `x-hlx-source`: Indicates whether the source document was fetched from SharePoint or Google Drive.
  - `surrogate-key`: Lists all cache keys bound to the active page snapshot.
- **Trailing Slashes:** EDS normalizes URLs by stripping trailing slashes (e.g. `/en/about/` redirects to `/en/about`).
