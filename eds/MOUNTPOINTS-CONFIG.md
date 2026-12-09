# EDS Configuration Files & Mountpoints

> Source: [Adobe Edge Delivery Services — Configuration Reference](https://www.aem.live/docs/configuration), [Mountpoints & fstab.yaml](https://www.aem.live/docs/setup-fstab)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[ADMIN-API]] | [[QUERY-INDEX]]
**Parent:** [[INDEX]]

---

## 1. Overview & File Roles

Edge Delivery Services repositories use declarative YAML and Excel/Google Sheet configuration files placed at the repository root to control mounting, indexing, routing, and HTTP headers.

```text
/ (Repository Root)
├── fstab.yaml             # Storage mountpoints (SharePoint / Google Drive)
├── helix-query.yaml       # Query-index compilation rules
├── helix-sitemap.yaml     # Automated sitemap.xml generation
├── redirects.xlsx         # Edge redirect rules (301 / 302)
└── headers.xlsx           # Custom HTTP response headers (CSP, CORS, Cache)
```

---

## 2. Mountpoint Configuration (`fstab.yaml`)

`fstab.yaml` maps web URL paths to Microsoft SharePoint/OneDrive folders or Google Drive folders.

> [!IMPORTANT]
> Every mounted SharePoint or Google Drive location must be shared with the EDS bot/service account; see [[AUTH]].

### Microsoft SharePoint / OneDrive Example
```yaml
mountpoints:
  /: https://mycompany.sharepoint.com/sites/marketing/Shared%20Documents/website
  /products: https://mycompany.sharepoint.com/sites/commerce/Shared%20Documents/catalog
```

### Google Drive Example
```yaml
mountpoints:
  /: https://drive.google.com/drive/folders/1aBcDeFgHiJkLmNoPqRsTuVwXyZ
```

---

## 3. Redirects Configuration (`redirects.xlsx`)

Edge redirects are defined in a spreadsheet named `redirects.xlsx` stored in the root of the document source:

| Source | Destination |
|--------|-------------|
| `/old-about-us` | `/en/about` |
| `/promo/summer` | `/en/campaigns/summer-2026` |
| `/legacy/*` | `/en/archive/$1` |

- **Edge Execution:** Compiled automatically by the Helix pipeline into edge redirect rules evaluated on Fastly/Cloudflare prior to content rendering.
- **Default Status Code:** HTTP 301 (Permanent Redirect).

> [!NOTE]
> Redirects are permanent (301) by default, and browsers cache permanent redirects aggressively. Double-check destinations before publishing `redirects.xlsx`.

---

## 4. Custom HTTP Headers (`headers.xlsx`)

Custom response headers (CORS, CSP, caching) are managed via `headers.xlsx`:

| URL | Header | Value |
|-----|--------|-------|
| `/*` | `Content-Security-Policy` | `default-src 'self'; script-src 'self' 'unsafe-inline';` |
| `/*` | `X-Content-Type-Options` | `nosniff` |
| `/api/*` | `Access-Control-Allow-Origin` | `*` |
| `/icons/*` | `Cache-Control` | `public, max-age=31536000, immutable` |

> [!WARNING]
> The sample uses `script-src 'unsafe-inline'` and `Access-Control-Allow-Origin: *` for `/api/*`. Tighten both before using them in production.

---

## 5. Live-Verified Notes (empirical)

> Verified November 2026 on Edge Delivery Services.

- **Spreadsheet Sheet Naming:** In `redirects.xlsx` and `headers.xlsx`, the active data sheet must be named `default` (or match the filename). Sheets with unrecognized names are ignored by the compiler.
- **Regex Wildcards in Redirects:** Wildcards (`/*` and `$1`) are supported for path prefix matching. Query parameters on the incoming request are preserved across redirects unless explicitly stripped.
