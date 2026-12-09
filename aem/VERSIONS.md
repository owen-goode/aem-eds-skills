# Adobe Experience Manager (AEM) — Versioning & Release Matrix

> Source: [Adobe Experience League — Release Notes AEM as a Cloud Service](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/release-notes/home), [AEM 6.5 Service Pack Release Notes](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/release-notes/home)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[AUTH]] | [[REFERENCE]]
**Parent:** [[INDEX]]

---

## 1. Versioning Models Overview

AEM exists under two fundamentally different release and lifecycle models:

1. **AEM as a Cloud Service (AEMaaCS):** Continuous delivery platform. Software updates, security patches, and performance optimizations are rolled out automatically by Adobe without downtime or version numbers in customer configurations.
2. **AEM 6.5 (On-Premise / Adobe Managed Services):** Traditional enterprise release model with scheduled quarterly Service Packs (SPs) and Cumulative Fix Packs (CFPs) requiring manual installation.

---

## 2. AEM as a Cloud Service Release Cadence

AEMaaCS updates are identified by a release tag formatted as:

$$\text{Version Format: } \mathbf{YYYY.M.patch.build}$$

*Example:* `2026.10.18241.20261028T000000Z`

```mermaid
timeline
    title AEM as a Cloud Service Update Cycle
    Daily Updates : Automated maintenance & zero-downtime security fixes
                  : Push to Stage & Prod environments
    Monthly Release : Feature releases enabled via Feature Flags
                    : Available first in Pre-Release Channel
    Early Adopter : Custom features activated per IMS Org on request
```

### Release Channels
- **Production Channel:** Deployed automatically to all customer staging and production environments.
- **Pre-Release Channel:** Sandbox and non-production environments can opt into the pre-release channel up to one month ahead of public rollout to validate upcoming features and API changes.

> [!TIP]
> Use a sandbox or other non-production environment on the pre-release channel to validate upcoming features and API changes before they reach Stage and Production.

---

## 3. AEM 6.5 Service Pack Schedule & Lifecycle

AEM 6.5 is the long-term stable on-premise baseline. Service Packs are cumulative quarterly bundles containing hotfixes, dependency updates, and feature backports.

| Service Pack | Release Date | Key Focus Areas | Support Status |
|--------------|--------------|-----------------|----------------|
| **AEM 6.5.22** | Q3 2026 | JDK 21 runtime validation, Oak 1.68 indexing updates | Active |
| **AEM 6.5.21** | Q1 2026 | Direct Binary Upload backports, security fixes | Active |
| **AEM 6.5.20** | Q3 2025 | GraphQL persisted queries enhancements | Active |
| **AEM 6.5.19** | Q1 2025 | Core Components v2.24 support, IMS integration fixes | Active |
| **AEM 6.5.0**  | April 2019 | Base release (Initial General Availability) | Superseded by SPs |

---

## 4. Major API & Architectural Evolution

| Capability | Introduced In | Cloud Service Status | AEM 6.5 Equivalent |
|------------|---------------|----------------------|--------------------|
| **Direct Binary Upload** | AEMaaCS 2020 / SP 6.5.8+ | **Standard (Mandatory)** | Optional via `/api/assets` |
| **Asset Compute Microservices** | AEMaaCS (Initial) | **Standard (Serverless)** | Not available (local workflows) |
| **GraphQL Persisted Queries** | AEMaaCS 2021.5 / SP 6.5.11+ | **Standard (GET execution)** | Available via package |
| **Sling Content Distribution** | AEMaaCS (Initial) | **Standard (SCD)** | Traditional Replication Agents |
| **Universal Editor Support** | AEMaaCS 2023.10+ | **Active** | Limited backport |
| **Composite NodeStore** | AEMaaCS (Initial) | **Standard (Read-only `/libs`, `/apps`)** | Traditional TarMK / MongoMK |

---

## 5. Deprecations & Breaking Changes

### 1. Read-Only Repository at Runtime (`/libs` & `/apps`)
In AEMaaCS, `/libs` and `/apps` are mounted from an immutable read-only image at runtime. Dynamic code generation, runtime node creation, or package installation modifying `/apps` at runtime will fail with `javax.jcr.AccessDeniedException`.

> [!WARNING]
> Any runtime write to `/libs` or `/apps` (code generation, node creation, package install) fails with `javax.jcr.AccessDeniedException`. Ship code and config through the Cloud Manager pipeline instead; see [[CLOUD-MANAGER]].

### 2. Traditional Replication Agents Removed
The `/etc/replication/agents.author` endpoint and Classic UI replication agents are not available in AEMaaCS. All distribution is executed via Sling Content Distribution (SCD). Custom replication agent implementations must be refactored to OSGi Event Handlers listening to `DistributionEvent`.

### 3. Classic UI Retirement
All Classic UI interfaces (`/siteadmin`, `/cf#`, etc.) are permanently removed in Cloud Service and deprecated in AEM 6.5. All authoring operations use Touch UI or Universal Editor.

### 4. Legacy OAuth / Direct Login Blocked
The `/libs/granite/oauth/token` endpoint and direct `/j_security_check` cookie logins from external hosts are blocked on AEMaaCS. External API consumers must use Adobe IMS OAuth 2.0 Server-to-Server tokens.

> [!IMPORTANT]
> External API consumers must authenticate with Adobe IMS OAuth 2.0 Server-to-Server tokens; see [[AUTH]].
