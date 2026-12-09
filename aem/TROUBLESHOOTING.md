# AEM API & Dispatcher — Troubleshooting Guide

> Source: [Adobe Experience League — Troubleshooting AEM as a Cloud Service](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/troubleshooting/home), [Dispatcher Troubleshooting](https://experienceleague.adobe.com/en/docs/experience-manager-dispatcher/using/troubleshooting/dispatcher-troubleshooting)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[REFERENCE]] | [[ASSETS]]
**Parent:** [[INDEX]]

---

## 1. Dispatcher & CDN Cache-Bypass Traps

```mermaid
graph TD
    Request([Incoming Client Request]) --> AuthCheck{Has Authorization / Cookie Header?}
    AuthCheck -- Yes --> Bypass1[Bypass Dispatcher & CDN Cache]
    AuthCheck -- No --> ParamCheck{Has URL Query Params?}
    ParamCheck -- Yes --> IgnoreCheck{Param in /ignoreUrlParams?}
    IgnoreCheck -- No --> Bypass2[Bypass Dispatcher Cache]
    IgnoreCheck -- Yes --> CacheHit[Serve from Dispatcher / CDN Cache]
    ParamCheck -- No --> CacheHit
```

### Common Pitfalls
1. **Authorization Headers Stripped on Publish:**
   - *Symptom:* Requests with `Authorization: Bearer ...` fail or are converted to anonymous requests on Publish instances.
   - *Fix:* Ensure the target header is explicitly allowed in Dispatcher `clientheaders.any`:
     ```text
     /clientheaders {
       "authorization"
       "x-api-key"
     }
     ```
2. **Dynamic Query Parameters Bypassing Cache:**
   - *Symptom:* Cache hit ratio drops to 0% when clients attach tracking parameters (`?utm_source=...`, `?ref=...`).
   - *Fix:* Configure `/ignoreUrlParams` in `dispatcher.any` to ignore non-functional query strings:
     ```text
     /ignoreUrlParams {
       /0001 { /glob "*" /type "deny" }
       /0002 { /glob "utm_*" /type "allow" }
       /0003 { /glob "gclid" /type "allow" }
     }
     ```

---

## 2. Oak Query Traversal & Indexing Errors

### `OakMerge0004` & Traversal Warnings
- *Error Message:* `org.apache.jackrabbit.oak.query.RuntimeNodeTraversalException: The query read or traversed more than 100000 nodes.`
- *Cause:* A QueryBuilder or JCR SQL-2 query does not match an existing index in `/oak:index/*` and performs a sequential scan of repository nodes.
- *Remedy:*
  1. Scope the query using a narrower `path=/content/dam/specific-folder`.
  2. Always include a specific `type=dam:Asset` or `type=cq:Page`.
  3. Ensure all filter properties are declared as indexed properties in custom Lucene index definitions.

---

## 3. JCR Locking & 409 Conflicts

### `javax.jcr.lock.LockException`
- *Symptom:* `PUT /api/assets/...` or Sling POST returns `HTTP 409 Conflict` or `LockException`.
- *Cause:* The asset or page is currently checked out by a workflow or user (`jcr:lockOwner` exists on `jcr:content`).
- *Remedy:* Check node properties for `jcr:lockIsDeep` and `jcr:lockOwner`. Clear the lock programmatically or ensure asynchronous workflows have completed before writing.

---

## 4. Sling POST Servlet Status Quirks

When executing state-changing operations against the Sling POST Servlet (`/content/path`), Sling returns an HTML status response by default:

```http
POST /content/dam/wknd/photos/hero.jpg
Content-Type: application/x-www-form-urlencoded

:operation=delete
```

> [!TIP]
> **Enforce JSON Status:** Always pass `:status=browser` or set `Accept: application/json` so Sling returns a machine-readable JSON status payload (`{"status.code": 200, "status.message": "OK"}`) instead of an HTML page.

---

## 5. Direct Binary Upload Failures

| Issue | Root Cause | Resolution |
|-------|------------|------------|
| `403 Forbidden` on PUT | Pre-signed cloud storage token expired. | Complete binary upload within 60 minutes of `initiateUpload.json` call. |
| Corrupted Binary | Incomplete byte range uploaded to multi-part URI. | Match exact byte slices to `uploadURIs` chunk indices. |
| Asset Stuck in `Processing` | Missing `completeUpload.json` invocation. | Ensure step 3 (`completeUpload.json`) is always executed after part uploads. |

---

## 6. Live-Verified Notes (empirical)

> Verified November 2026 on AEM as a Cloud Service.

- **Fastly Surrogate-Key Headers:** You can inspect whether an AEM response is cached by checking the `Surrogate-Key` and `X-Cache` response headers returned by the CDN. A `X-Cache: HIT` header indicates edge caching.
- **Sling POST Parameter Prefixing:** Operational parameters sent to the Sling POST Servlet must always be prefixed with a colon (`:`), such as `:operation=delete`, `:applyTo`, `:status=browser`, and `:replaceProperties=true`.
