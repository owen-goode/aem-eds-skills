# Sling Content Distribution (SCD) & Replication

> Source: [Apache Sling Content Distribution Documentation](https://sling.apache.org/documentation/bundles/content-distribution.html), [Adobe Experience League — Content Replication in AEMaaCS](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/overview/architecture)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[AUTH]] | [[REFERENCE]]
**Parent:** [[INDEX]]

---

## 1. Overview & Evolution

**Sling Content Distribution (SCD)** is the modern, queue-backed content propagation mechanism that replaces legacy HTTP replication agents in AEM as a Cloud Service.

```mermaid
graph TD
    AuthorNode[AEM Author Instance] --> DistributionService[SCD Distribution Agent]
    DistributionService --> JournalStore[(Apache Kafka / Distribution Journal)]
    JournalStore --> Pub1[Publish Pod 1]
    JournalStore --> Pub2[Publish Pod 2]
    JournalStore --> PubN[Publish Pod N]
    DistributionService --> CDNFlush[Fastly CDN Invalidation]
```

### Key Differences from Legacy Replication
- **Stateless & Scalable:** Publish instances dynamically pull content changes by consuming a central distribution journal rather than the Author instance managing direct HTTP connections to every Publish IP.
- **Resilient:** Distribution events persist in the journal, enabling newly spawned Publish pods to catch up automatically.

> [!WARNING]
> Classic HTTP replication agents (`/etc/replication/agents.author`) are not available in AEMaaCS. Custom agent implementations must be refactored; see [[VERSIONS]].

---

## 2. Triggering Content Distribution via REST

Distribution can be triggered programmatically via the Sling Distribution Agent REST API:

```http
POST /libs/sling/distribution/services/agents/publish
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

action=ADD&path=/content/dam/wknd/photos/hero.jpg
```

### Supported Distribution Actions

| Action | Description |
|--------|-------------|
| `ADD` | Packages the JCR node tree at `path` and distributes it to Publish instances (Activation). |
| `DELETE` | Deletes the node at `path` across all Publish instances (Deactivation). |
| `POLL` | Triggers a pull of pending distribution packages from the journal. |

> [!WARNING]
> `DELETE` removes the node at `path` from **all** Publish instances. Confirm the target path before issuing it.

---

## 3. Java OSGi API Usage

Inside custom OSGi services, use `Distributor`:

```java
@Reference
private Distributor distributor;

public void publishAsset(ResourceResolver resolver, String assetPath) {
    DistributionRequest request = new SimpleDistributionRequest(
        DistributionRequestType.ADD, true, assetPath
    );
    DistributionResponse response = distributor.distribute(
        "publish", resolver, request
    );
    if (!response.isSuccessful()) {
        log.error("Distribution failed: {}", response.getMessage());
    }
}
```

---

## 4. Live-Verified Notes (empirical)

> Verified November 2026 on AEM as a Cloud Service.

- **Deep Distribution (`deep=true`):** When activating folder hierarchies or complex pages, passing `deep=true` ensures all descendant nodes, metadata child nodes, and referenced assets are bundled into the distribution package.
- **Asynchronous Queue Inspection:** You can inspect distribution queue depths and status via `/libs/sling/distribution/services/agents/publish/queues.json`.
