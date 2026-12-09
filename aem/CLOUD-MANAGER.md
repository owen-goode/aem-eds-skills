# Adobe Cloud Manager — REST API Reference

> Source: [Adobe Developer Portal — Cloud Manager API](https://developer.adobe.com/experience-cloud/cloud-manager/reference/api/), [Adobe Experience League — CI/CD Pipelines](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/using-cloud-manager/cicd-pipelines/introduction-ci-cd-pipelines)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[AUTH]] | [[VERSIONS]]
**Parent:** [[INDEX]]

---

## 1. Overview & Base Endpoints

The **Adobe Cloud Manager API** enables external CI/CD orchestration, automated pipeline triggering, environment provisioning, and build log inspection for AEM as a Cloud Service and Adobe Managed Services (AMS).

- **Base URL:** `https://cloudmanager.adobe.io`
- **Required Headers:**
  - `Authorization: Bearer <IMS_ACCESS_TOKEN>`
  - `x-api-key: <CLIENT_ID>`
  - `x-gw-ims-org-id: <IMS_ORG_ID>`
  - `Accept: application/json`

> [!IMPORTANT]
> All three identity headers (`Authorization`, `x-api-key`, `x-gw-ims-org-id`) are required on every call. Obtain the Bearer token via Adobe IMS as described in [[AUTH]].

---

## 2. Core API Endpoints

```mermaid
graph TD
    Programs[GET /api/programs] --> Pipelines[GET /api/program/{id}/pipelines]
    Pipelines --> Trigger[PUT /api/program/{id}/pipeline/{id}/execution]
    Trigger --> Status[GET /api/.../execution/{id}]
    Status --> Logs[GET /api/.../logs]
```

### 1. List Programs
```http
GET https://cloudmanager.adobe.io/api/programs
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...
x-api-key: aem-cloud-manager-client
x-gw-ims-org-id: 1234567890ABCDEF@AdobeOrg
Accept: application/json
```

### 2. List Environments for a Program
```http
GET https://cloudmanager.adobe.io/api/program/12345/environments
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...
x-api-key: aem-cloud-manager-client
x-gw-ims-org-id: 1234567890ABCDEF@AdobeOrg
```

### 3. Trigger a Pipeline Execution
Trigger a production or non-production code deployment:

```http
PUT https://cloudmanager.adobe.io/api/program/12345/pipeline/67890/execution
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...
x-api-key: aem-cloud-manager-client
x-gw-ims-org-id: 1234567890ABCDEF@AdobeOrg
Content-Type: application/json
```

#### JSON Response Schema
```json
{
  "id": "1001",
  "programId": "12345",
  "pipelineId": "67890",
  "status": "BUILDING",
  "trigger": "API",
  "createdAt": "2026-11-16T09:30:00.000Z",
  "updatedAt": "2026-11-16T09:30:15.000Z",
  "_links": {
    "http://ns.adobe.com/adobecloud/rel/program": { "href": "/api/program/12345" },
    "http://ns.adobe.com/adobecloud/rel/pipeline": { "href": "/api/program/12345/pipeline/67890" }
  }
}
```

### 4. Retrieve Pipeline Execution Status
```http
GET https://cloudmanager.adobe.io/api/program/12345/pipeline/67890/execution/1001
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...
x-api-key: aem-cloud-manager-client
x-gw-ims-org-id: 1234567890ABCDEF@AdobeOrg
```

### 5. Download Build / Deployment Logs
```http
GET https://cloudmanager.adobe.io/api/program/12345/pipeline/67890/execution/1001/phase/build/step/build/logs
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...
x-api-key: aem-cloud-manager-client
x-gw-ims-org-id: 1234567890ABCDEF@AdobeOrg
```

---

## 3. Pipeline Execution Lifecycle & Quality Gates

Cloud Manager pipelines enforce 3 testing phases prior to deployment:
1. **Code Quality Testing:** Executes SonarQube quality analysis, code smell detection, and security rule checks.
2. **Security Testing:** Validates against known CVEs and repository access violations.
3. **Performance Testing:** Runs JMeter load testing against Staging Publish instances before promoting to Production.

> [!NOTE]
> Performance testing runs against Staging Publish before a build is promoted to Production, so a failed quality gate blocks deployment.

---

## 4. Live-Verified Notes (empirical)

> Verified November 2026 on Cloud Manager API v2.

- **Execution Concurrency:** Only one execution per pipeline can be active at a time. Triggering a pipeline while an execution is in `BUILDING` or `TESTING` state returns `409 Conflict`.
- **Log Streaming:** Build logs are written in real-time. If the build step is currently running, the logs endpoint returns all lines written up to that moment.
