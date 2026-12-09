# CRX Package Manager — HTTP API Reference

> Source: [Adobe Experience League — How to Work with Packages](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/deploying/restructuring/packages), [Apache Jackrabbit FileVault Documentation](https://jackrabbit.apache.org/filevault/)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[AUTH]] | [[REFERENCE]]
**Parent:** [[INDEX]]

---

## 1. Overview & Endpoint

The **CRX Package Manager HTTP API** provides programmatic content serialization, migration, and backup capabilities via the `/crx/packmgr/service.jsp` endpoint.

- **Base URL:** `https://<aem-host>/crx/packmgr/service.jsp`
- **Supported Formats:** JSON response (`.json`), XML response (`.jsp`)
- **Authentication:** Adobe IMS Bearer token (AEMaaCS) or Basic Auth (AEM 6.5 local)

---

## 2. Core API Commands Reference

```mermaid
graph LR
    Create[1. cmd=create] --> Upload[2. cmd=upload]
    Upload --> Build[3. cmd=build]
    Build --> Install[4. cmd=install]
```

### 1. Create a Package Definition
```http
POST /crx/packmgr/service.jsp?cmd=create
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

packageName=wknd-content-backup&groupName=my-packages&version=1.0.0
```

### 2. Upload a Package (`.zip`)
```http
POST /crx/packmgr/service.jsp?cmd=upload&force=true
Content-Type: multipart/form-data; boundary=----WebKitFormBoundaryABC123
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

------WebKitFormBoundaryABC123
Content-Disposition: form-data; name="file"; filename="wknd-content-backup-1.0.0.zip"
Content-Type: application/zip

<binary zip bytes>
------WebKitFormBoundaryABC123--
```

### 3. Build an Existing Package
```http
POST /crx/packmgr/service.jsp?cmd=build
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

name=my-packages/wknd-content-backup-1.0.0.zip
```

### 4. Install a Package
```http
POST /crx/packmgr/service.jsp?cmd=install&recursive=true
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

name=my-packages/wknd-content-backup-1.0.0.zip
```

### 5. Download a Package Binary
```http
GET /etc/packages/my-packages/wknd-content-backup-1.0.0.zip
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...
```

---

## 3. Package Filters & Import Modes (`filter.xml`)

Content packages are defined by their `META-INF/vault/filter.xml` rules:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<workspaceFilter version="1.0">
    <filter root="/content/dam/wknd" mode="merge">
        <exclude pattern="/content/dam/wknd/archive(/.*)?" />
    </filter>
    <filter root="/content/experience-fragments/wknd" mode="replace" />
</workspaceFilter>
```

### Filter Modes Reference

| Mode | Behavior |
|------|----------|
| `replace` *(default)* | Target content is completely wiped and replaced by the package content. Missing target nodes are deleted. |
| `merge` | Existing target nodes remain intact; new nodes from the package are added. Conflicting properties are merged. |
| `update` | Existing target nodes are updated with package properties; existing child nodes not in the package are kept. |

---

## 4. AEM as a Cloud Service Restrictions

> [!WARNING]
> In AEM as a Cloud Service:
> 1. Packages containing paths under `/apps` or `/libs` **cannot** be installed via Package Manager at runtime. Runtime installations will fail with `AccessDeniedException`. All code changes must deploy via Cloud Manager Git pipelines.
> 2. Package Manager is strictly intended for mutable content deployment (`/content`, `/conf`, `/var/workflow`).

---

## 5. Live-Verified Notes (empirical)

> Verified November 2026 on AEM as a Cloud Service.

- **JSON Status Responses:** Adding `.json` to the URL (`/crx/packmgr/service/.json?cmd=...`) returns structured JSON status payloads (`{"success": true, "msg": "Package installed"}`) instead of legacy XML blocks.
- **Large Package Timeout:** Building packages exceeding 2 GB via `service.jsp` may exceed the 60-second gateway HTTP timeout. The package build continues asynchronously in the background. Check status using `cmd=ls`.
