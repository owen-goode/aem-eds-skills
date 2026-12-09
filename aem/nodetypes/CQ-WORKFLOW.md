# JCR Node Type: cq:Workflow & Workflow Models

> Source: [Adobe Experience League — Workflow Administration & APIs](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/sites/administering/workflows/administering-workflows), [Granite Workflow JavaDoc](https://developer.adobe.com/experience-manager/reference-materials/cloud-service/javadoc/com/adobe/granite/workflow/package-summary.html)
> Last verified: November 2026

**Category:** [[INDEX]] | [[../OVERVIEW]] | [[../REFERENCE]]
**Parent:** [[INDEX]]

---

## 1. Structural Definition

AEM Workflow instances represent running or completed workflow executions stored under `/var/workflow/instances/*`.

> [!NOTE]
> Instances live under `/var/workflow/instances`, while models live under `/var/workflow/models`. Both are runtime data, not deployable code.

- **Workflow Instance Primary Type:** `cq:Workflow`
- **Workflow Model Primary Type:** `cq:WorkflowModel` (stored under `/var/workflow/models/*`)
- **Workflow Step / WorkItem Type:** `cq:WorkItem`

```text
/var/workflow/instances/server0/2026-11-16/model_12345   [cq:Workflow]
├── data                                                 [nt:unstructured]
│   └── payload                                          [nt:unstructured] (payloadPath = "/content/dam/wknd/hero.jpg")
├── history                                              [nt:unstructured] (Execution audit log)
└── workItems                                            [nt:unstructured]
    └── item0                                            [cq:WorkItem] (Active step)
```

---

## 2. Core Properties Reference (`cq:Workflow`)

| Property | JCR Type | Flags | Description |
|----------|----------|-------|-------------|
| `jcr:primaryType` | `Name` | `MANDATORY` | Value: `cq:Workflow` |
| `status` | `String` | `INDEXED` | State: `RUNNING`, `COMPLETED`, `ABORTED`, `SUSPENDED`. |
| `modelId` | `String` | `MANDATORY` | Absolute JCR path to parent `cq:WorkflowModel`. |
| `initiator` | `String` | `READ_ONLY` | User ID or technical account who started the workflow. |
| `startTime` | `Date` | `AUTOLOAD` | Workflow initiation timestamp. |
| `endTime` | `Date` | `OPTIONAL` | Workflow completion timestamp. |

---

## 3. Workflow REST API Operations

### Start a Workflow Instance via REST
```http
POST /libs/cq/workflow/api/models/dam-update-asset.json
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

payload=/content/dam/wknd/photos/hero.jpg
&payloadType=JCR_PATH
&workflowTitle=Manual%20Reprocessing
```

### Abort / Terminate a Running Workflow

> [!WARNING]
> Setting `state=ABORTED` terminates the running instance. Confirm the instance path before sending the request.

```http
POST /libs/cq/workflow/api/instances/server0/2026-11-16/model_12345.json
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

state=ABORTED
```

---

## 4. Live-Verified Notes (empirical)

> Verified November 2026 on AEM as a Cloud Service.

- **Workflow Instance Auto-Purge:** AEMaaCS runs automated maintenance jobs that purge completed/aborted workflow instances older than 30 days from `/var/workflow/instances` to keep JCR index size optimal.
- **Microservices Shift:** In AEMaaCS, heavy media processing (transcoding, image renditions) no longer runs in `DAM Update Asset` workflow steps; processing is delegated to external serverless Asset Compute microservices.
