# AEM MCP Server — Capabilities

> Source: AEM MCP server `list-aem-capabilities` output (summary view)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]]
**Parent:** [[INDEX]]

---

## 1. Asset Management

Upload, search, retrieve, and manage digital assets such as images, videos, and PDFs. The server also issues a temporary one-hour URL for a local file to pass to an importer. This is not durable DAM storage.

- Apply Tags to an Asset
- Asset Relationships
- Copy Assets
- Delete Asset
- Delete Folders (Experimental)
- Delete Tag (Experimental)
- Download Assets
- Edit Asset Metadata
- Generate Asset Rendition
- Get a URL for a Local File
- Import Assets
- Manage Folders (Experimental)
- Manage Tags (Experimental)
- Move Assets (Experimental)
- Move or Rename Assets
- Search Assets
- Search Assets (Experimental)
- Upload Assets

---

## 2. Content Fragment Management

Create, read, update, and delete content fragments. Manage variations and versions.

- Content Fragment Models
- Content Fragment GraphQL API
- AEM GraphQL Schema
- Basic Structure and Handling of Content Fragments in the Console
- Copy a Content Fragment
- Create a Variation
- Creating a Content Fragment
- Create Version
- Delete a Variation
- Deleting a Fragment
- Editing the Content of Your Fragment (and Variations)
- Filtering Content Fragment Lists
- Finding Language Copies of Your Fragment
- Get Content Fragment Model
- Publishing and Previewing a Fragment
- Renaming a Variation
- Revert to a Version
- Save and Edit
- Searching Fragments
- Unpublishing a Fragment

---

## 3. Launches & Scheduled Publishing

Create content branches (launches) for review and scheduling.

- Comparing Launches and Promoted Launches
- Creating Launches
- Editing a Launch
- Getting a Content Launch
- Launches Console
- Promoting Launches
- Schedule a Page Launch

---

## 4. Experience Workspace

Document Authoring (DA) and SourceBus pages on `da.live`, `api.aem.live`, and related hosts. Also covers Structured Content forms.

- Add Image to DA Page
- Browse DA Content
- Copy or Move DA Content
- Create DA Page
- Create DA Structured Content Schema
- Delete DA Page
- Edit DA Page
- Look Up DA Fragment
- Manage DA Versions
- Publish DA Page
- Structured Content Editor Link

---

## 5. Page Lifecycle

Create, delete, move, copy, and restore pages.

- Copying a Page
- Creating New Pages
- Delete Page Template
- Deleting a Page
- Get Page Template
- Managing Pages
- Moving or Renaming a Page

---

## 6. Brand Governance

Evaluate text, images, and pages against brand governance checks. Discover brands and resolve brand ownership by URL. Retrieve brand guidelines and checks. Author brand-context rules. Audit effective repository permissions and explore ACL policies.

> [!IMPORTANT]
> All nine use cases below require `FT_AEMAGT-2532`.

- Brand Discovery
- Evaluate Image Against Brand Governance
- Evaluate Page Against Brand Governance
- Evaluate Text Against Brand Governance
- Get Brand Checks
- Get Brand Guidelines
- Manage Brand Context Rules
- Audit AEM Permissions
- Explore AEM Access Policies

---

## 7. Publishing & Unpublishing

Publish or unpublish pages, fragments, and assets to the delivery tier immediately.

- Publish Assets (Experimental)
- Publishing Assets
- Publishing Pages from the Sites Console

---

## 8. Page Content Management

Read page component trees to find content fragment references. Edit inline content of known Experience Fragment variations.

- Edit Experience Fragment
- Opening a Page For Editing
- Viewing Page Properties

---

## 9. Templates & Models

Manage content fragment visualization templates.

- Creating a Content Fragment Model

---

## 10. Content Search & Query

Search and filter content fragments, pages, and JCR content.

- Listing Pages
- Searching Fragments

---

## 11. Forms Management

Manage adaptive forms through the Forms Manager REST API (`/adobe/forms/fm/v1`) and the Forms Manager basemanage servlet.

- Copy a Form
- Create a Form

---

## 12. Security Governance

Lists Security Health findings in Experience Hub (formerly AEM Trust Center) for the caller's IMS organization. Shows CVE severity, CVSS score, and remediation guidance. It does not apply fixes automatically.

> [!IMPORTANT]
> Both use cases require `FT_AEMAGT-2532`.

- List Vulnerabilities
- Vulnerability Detail

---

## 13. Sites & Navigation

List available sites and browse their pages.

- Managing Pages

---

## 14. Cloud Migration (BPA Findings)

Review Best Practices Analyzer (BPA) findings from Cloud Acceleration Manager (CAM) to plan AEM 6.x to AEM as a Cloud Service migration. The area is enabled by default and provides read-only access. The Cloud Migration skill calls the tools below automatically during a session. Adobe's [Using AEM MCP Server Cloud Migration Capabilities](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/migration-journey/cloud-migration-skill/using-cloud-migration-mcp) page covers setup.

> [!IMPORTANT]
> The server output lists this area under `FT_AEMAGT-3120`. Adobe's Cloud Migration page does not mention the flag.

### Tools

| Tool | Description |
|------|-------------|
| `fetch-cam-bpa-findings-by-pattern` | Returns BPA findings for one migration pattern from the latest BPA report in a CAM project |
| `fetch-cam-bpa-findings-by-importance` | Returns all BPA findings at one severity (`CRITICAL`, `MAJOR`, `ADVISORY`, `INFO`) from the latest report, sorted by descending count |

### Migration Patterns

The `by-pattern` tool accepts these pattern IDs:

| Pattern ID | Target |
|------------|--------|
| `scheduler` | Classes using `sling.commons.scheduler` or Scheduler injection |
| `assetApi` | Deprecated `AssetManager`, `DAMEvent`, or unsupported DAM APIs |
| `eventListener` | OSGi `EventListener` implementations |
| `resourceChangeListener` | `ResourceChangeListener` implementations |
| `eventHandler` | Synchronous OSGi `EventHandler` services |
| `guavaCache` | Guava cache usage (`com.google.common.cache.*`), migrated to Caffeine |
| `lui` | Classic UI, ExtJS, and Coral 2 dialogs, migrated to Coral 3 |
| `cdw` | Custom Design Widgets |
| `inputStream` | `java.io.InputStream` usage flagged by BPA (`java.io.inputstream`) |
| `htlLint` | `data-sly-test` redundant constant comparison warnings in HTL templates. Found by file scan, not BPA CSV |
| `all` | Every pattern |

> [!NOTE]
> The `by-pattern` tool description lists only the IDs above without `inputStream` and `htlLint`. The Adobe Cloud Migration skill page also documents `osgi-cloud-manager` (OSGi configs to Cloud Manager format), which is not in the tool's list. Adobe's page output was truncated before its end, so other patterns may exist.

### Usage

- Ask for findings by pattern: `Fetch scheduler findings for project <name>/<id>.`
- Ask for severity counts before you start: `Show me CRITICAL findings from CAM for project <name>/<id>.`
- The agent asks you to confirm the project before it fetches findings. Confirm the project explicitly.

---

## 15. PDF to Interactive Communication

Extract per-page images, ground truth, and OCR layouts from a PDF in AEM DAM. Output is written to formsgenai blob storage and returned as signed URLs.

> [!IMPORTANT]
> Requires `FT_AEMAGT-3250`.

- Convert PDF to Interactive Communication

---

## 16. PDF Field Overlays & Ground Truth

Extract per-page field overlays and ground-truth JSON from a PDF in AEM DAM. Output is returned as signed URLs for Adaptive Form generation.

> [!IMPORTANT]
> Requires `FT_AEMAGT-3250`.

- Convert PDF to Adaptive Form

---

## 17. Workflow Management

Start, monitor, and control AEM workflow instances through the legacy AEM Workflow REST API, bridged by five custom endpoints.

- Interacting with Workflows Programmatically

---

## 18. Notes

- The server lists some use case names more than once. This document lists each name once.
- Use cases marked **(Experimental)** may change.
