# Adobe Edge Delivery Services (EDS) — Authentication Guide

> Source: [Adobe Edge Delivery Services Documentation — Authentication & Access](https://www.aem.live/docs/admin-api#authentication), [Microsoft Graph & Google Drive Permissions](https://www.aem.live/docs/sharepoint-onedrive)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[ADMIN-API]] | [[MOUNTPOINTS-CONFIG]]
**Parent:** [[INDEX]]

---

## 1. Authentication Layers Overview

Security and access control in Edge Delivery Services operate across three primary integration points:

```mermaid
graph TD
    AdminAPIUser([CI/CD / Sidekick User]) -->|Admin API Token / IMS Bearer| AdminAPI[EDS Admin API admin.hlx.page]
    AdminAPI -->|Microsoft Graph / Google Service Account| Storage[SharePoint / OneDrive / Google Drive]
    EndUser([End User / Visitor]) -->|Edge Worker JWT / Basic Auth / Open| CDN[Edge CDN / Fastly / Cloudflare]
    CDN --> WebPage([Rendered Web Page])
```

1. **Admin API Authentication:** Authorizing programmatic preview, live publishing, and cache purging calls.
2. **Content Source Storage Authentication:** Granting the EDS pipeline permission to read source `.docx` and Google Doc files.
3. **Edge / End-User Authentication:** Gating access to restricted web pages on the Edge CDN before serving content.

---

## 2. Admin API Authentication

Protected Admin API endpoints (such as re-indexing code or accessing private preview environments) require authentication headers:

### Header Authentication Format
```http
POST https://admin.hlx.page/preview/my-org/my-repo/main/en/index
Authorization: token hlx_admin_token_abcdef123456
x-auth-token: hlx_admin_token_abcdef123456
```

### Supported Token Types
- **Helix Admin Token:** Configured in repository secrets via GitHub App or Adobe Admin Console.
- **Adobe IMS Bearer Token:** Used when invoking Admin API actions from Adobe Developer Console / IMS-integrated tools (`Authorization: Bearer eyJhbGci...`).
- **GitHub Personal Access Token (PAT):** Used for code repository sync and webhook trigger validation.

> [!IMPORTANT]
> Treat Admin tokens, IMS bearer tokens and PATs as secrets. Keep them in repository or CI secret stores and never commit them.

---

## 3. Content Source Storage Permissions

### Microsoft SharePoint & OneDrive Setup
To allow the EDS pipeline to read Word documents and Excel sheets:
1. Register the **Adobe Experience Manager Helix Bot** in Microsoft Azure Active Directory (Entra ID).
2. Grant Microsoft Graph Application permissions:
   - `Files.Read.All`: Allows the ingestion engine to stream `.docx` / `.xlsx` files.
   - `Sites.Read.All`: Allows resolving SharePoint site collections and folder hierarchies.
3. In `fstab.yaml`, configure the target SharePoint drive URL (see [[MOUNTPOINTS-CONFIG]]).

### Google Drive Setup
1. Create a Google Cloud Project with the Google Drive API enabled.
2. Share the target root Google Drive folder with the Adobe Helix Google Service Account:
   `helix@helix-225321.iam.gserviceaccount.com` (with `Viewer` permissions).
3. Reference the Google Drive folder ID in `fstab.yaml`.

> [!IMPORTANT]
> Grant the service account `Viewer` access only. The pipeline needs to read content, not modify it.

---

## 4. Authentication at the Edge (Protected Sites)

By default, EDS sites served over `.hlx.live` and custom domains are publicly cached and readable. For enterprise intranets or gated member portals, authentication is enforced at the **Edge CDN** level before cache evaluation:

> [!WARNING]
> Without edge authentication, anything published is publicly readable and cached. Do not publish confidential content to an ungated site.

```mermaid
sequenceDiagram
    autonumber
    actor User as Corporate User
    participant Edge as Edge CDN (Cloudflare Worker / Fastly Compute)
    participant IdP as Enterprise IdP (Okta / Azure AD)
    participant EDS as EDS Content Origin (.hlx.live)

    User->>Edge: GET /internal/benefits.html
    Edge->>Edge: Inspect JWT session cookie
    alt Cookie Missing or Expired
        Edge-->>User: 302 Redirect to IdP Auth URL
        User->>IdP: Authenticate & Consent
        IdP-->>User: Redirect back with Auth Code
        User->>Edge: GET /auth/callback?code=...
        Edge->>Edge: Exchange code for JWT & Set-Cookie
    end
    Edge->>EDS: Forward Request with internal validation signature
    EDS-->>Edge: Return Semantic HTML
    Edge-->>User: 200 OK (Rendered Secure Page)
```

### Edge Auth Strategies
- **Cloudflare Access / Fastly Compute@Edge:** Intercepts incoming requests, validates enterprise JWT / OAuth2 tokens, and strips unauthorized callers at the edge.
- **Basic Auth at Edge:** Configured via Cloudflare Transform Rules or Fastly VCL for staging environments.

---

## 5. Live-Verified Notes (empirical)

> Verified November 2026 on Edge Delivery Services Admin API v1.

- **Admin API Rate Limiting (429):** Anonymous Admin API calls to `admin.hlx.page` are capped at 100 requests per 10 minutes per IP. Supplying an `Authorization: token ...` header increases the rate limit to 5,000 requests per 10 minutes.
- **Sidekick User Consent:** When an author opens Sidekick for the first time, Sidekick uses OAuth popup consent to grant the user's Microsoft 365 or Google identity permission to trigger preview and publish operations.
