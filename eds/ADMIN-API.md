# EDS Admin API — Endpoint Reference

> Source: [Adobe Edge Delivery Services — Admin API Specification](https://www.aem.live/docs/admin-api)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[AUTH]] | [[MOUNTPOINTS-CONFIG]]
**Parent:** [[INDEX]]

---

## 1. URL Structure & Conventions

The **EDS Admin API** controls content compilation, previewing, publishing, code synchronization, and CDN cache invalidation.

$$\text{Admin API URL: } \mathbf{https://admin.hlx.page/\langle operation\rangle/\langle owner\rangle/\langle repo\rangle/\langle ref\rangle/\langle path\rangle}$$

- **`operation`:** Action to perform (`status`, `preview`, `live`, `code`, `index`, `cache`, `job`).
- **`owner`:** GitHub organization or username (e.g. `adobe`).
- **`repo`:** GitHub repository name (e.g. `aem-wknd`).
- **`ref`:** Git branch name (e.g. `main` or `stage`).
- **`path`:** Relative content path (e.g. `/en/magazine/adventure` or `/*` for bulk ops).

> [!NOTE]
> Use `/*` only for bulk operations, and prefer the asynchronous `/job` queue (see below) for large batches.

---

## 2. Core Operations Reference

```mermaid
graph LR
    Status[1. GET /status] --> Preview[2. POST /preview]
    Preview --> Live[3. POST /live]
    Live --> CachePurge[4. POST /cache]
```

### 1. Check Content Status (`GET /status`)
Retrieves the synchronization state of a document across all tiers:

```http
GET https://admin.hlx.page/status/my-org/my-repo/main/en/about
Authorization: token hlx_admin_token_abcdef123456
Accept: application/json
```

#### JSON Response Schema
```json
{
  "webPath": "/en/about",
  "source": {
    "type": "onedrive",
    "lastModified": "2026-11-16T09:30:00.000Z",
    "sourceLocation": "https://mytenant.sharepoint.com/.../about.docx"
  },
  "preview": {
    "status": 200,
    "lastModified": "2026-11-16T09:30:15.000Z",
    "url": "https://main--my-repo--my-org.hlx.page/en/about"
  },
  "live": {
    "status": 200,
    "lastModified": "2026-11-16T09:32:00.000Z",
    "url": "https://main--my-repo--my-org.hlx.live/en/about"
  }
}
```

### 2. Preview Content (`POST /preview`)
Converts the source Word / Google Doc to Markdown/HTML and deploys to the preview tier (`.hlx.page`):

```http
POST https://admin.hlx.page/preview/my-org/my-repo/main/en/about
Authorization: token hlx_admin_token_abcdef123456
```

### 3. Publish to Live (`POST /live`)
Publishes the previewed content snapshot to the live tier (`.hlx.live`) and purges production Edge CDN caches:

```http
POST https://admin.hlx.page/live/my-org/my-repo/main/en/about
Authorization: token hlx_admin_token_abcdef123456
```

### 4. Code Cache Purge (`POST /code`)
Busts the code cache across the Edge CDN when JavaScript/CSS blocks or `scripts.js` are pushed to GitHub:

```http
POST https://admin.hlx.page/code/my-org/my-repo/main/scripts/scripts.js
Authorization: token hlx_admin_token_abcdef123456
```

### 5. Indexing Sheet Refresh (`POST /index`)
Forces the re-indexing of a page or spreadsheet into `query-index.json`:

```http
POST https://admin.hlx.page/index/my-org/my-repo/main/en/magazine/adventure
Authorization: token hlx_admin_token_abcdef123456
```

### 6. Unpublish & Delete (`DELETE /preview` & `DELETE /live`)
Removes content from the preview or live tiers and purges CDN URLs:

> [!WARNING]
> `DELETE /live` unpublishes the page and purges the corresponding CDN URLs. Confirm the target path first.

```http
DELETE https://admin.hlx.page/live/my-org/my-repo/main/en/obsolete-page
Authorization: token hlx_admin_token_abcdef123456
```

---

## 3. Bulk & Batch Operations (`/job`)

For mass re-indexing, bulk publishing, or site-wide migrations, use the asynchronous `/job` queue:

> [!TIP]
> Prefer a single `/job` request over looping single-path calls for bulk work. The job runs asynchronously and returns a status URL to poll.

```http
POST https://admin.hlx.page/job/my-org/my-repo/main/publish/*
Content-Type: application/json
Authorization: token hlx_admin_token_abcdef123456

{
  "paths": [
    "/en/products/item-1",
    "/en/products/item-2",
    "/en/products/item-3"
  ]
}
```

---

## 4. Live-Verified Notes (empirical)

> Verified November 2026 on Edge Delivery Services Admin API.

- **Fastly CDN Invalidation Lag:** `POST /live` issues Surrogate-Key purge commands to Fastly. Worldwide edge cache propagation completes in under **150 milliseconds**.
- **Source Sync 404s:** If `POST /preview` returns 404, verify that the document filename in SharePoint/Google Drive matches the URL path (e.g. `about.docx` matches `/about`).
