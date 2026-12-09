# Adobe Experience Manager (AEM) — Architecture & Overview

> Source: [Adobe Experience League — AEM as a Cloud Service Architecture](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/overview/architecture), [Sling Architecture](https://sling.apache.org/documentation/the-sling-engine/architecture.html), [Apache Jackrabbit Oak Documentation](https://jackrabbit.apache.org/oak/docs/)
> Last verified: November 2026

**Category:** [[INDEX]] | [[AUTH]] | [[VERSIONS]] | [[REFERENCE]]
**Parent:** [[INDEX]]

---

## High-Level Architecture

Adobe Experience Manager (AEM) is an enterprise content management platform built on an extensible Java stack comprising **OSGi (Apache Felix)**, a **RESTful Web Framework (Apache Sling)**, and a **Hierarchical Content Repository (Apache Jackrabbit Oak)** conforming to JSR-283 (JCR 2.0).

In modern deployments—specifically **AEM as a Cloud Service (AEMaaCS)**—the architecture is decoupled into scalable microservices, containerized author/publish compute clusters, and cloud-native binary storage.

```mermaid
graph TD
    User([End User / Client]) --> CDN[Edge CDN / Fastly]
    CDN --> Dispatcher[Apache Dispatcher / Reverse Proxy]
    Dispatcher --> Publish[AEM Publish Tier Pods]
    AuthorUser([Content Author / Marketer]) --> AuthorCDN[Author CDN & IMS Gateway]
    AuthorCDN --> Author[AEM Author Tier Pods]
    Author -. Replication / SCD .-> Publish
    Author --> BlobStore[(Cloud Blob Storage / S3 / Azure Blob)]
    Publish --> BlobStore
    Author --> AssetCompute[Asset Compute Microservices]
```

---

## 1. Author vs. Publish Tiers

AEM separates content creation from content consumption into two distinct server topologies:

### The Author Tier
- **Purpose:** Environment where content authors, digital marketers, and asset managers create, edit, approve, and organize digital content and digital assets.
- **Topology:** Single-writer or actively managed primary cluster with read replicas in Cloud Service.
- **Access:** Restricted to authenticated internal users via Adobe Identity Management System (IMS) or enterprise IdP integrations.
- **Characteristics:** Highly dynamic, write-heavy JCR operations, workflow execution engines, and digital asset rendering pipelines.

### The Publish Tier
- **Purpose:** Environment that delivers finalized content and headless JSON payloads to public end users, consumer web apps, and external consumers.
- **Topology:** Dynamically scaled stateless compute nodes deployed behind Apache Dispatcher clusters and Edge CDNs.
- **Access:** Public or authenticated end-user access (Closed User Groups / CUGs).
- **Characteristics:** Read-heavy, heavily cached, optimized for high throughput and sub-second page delivery.

### Content Replication Dynamics (SCD)
Content moves from Author to Publish via **Sling Content Distribution (SCD)**:
1. An author initiates an activation action (`Publish Page` / `Publish Asset`).
2. The author instance packages the JCR tree delta into an SCD content event.
3. In AEMaaCS, a dedicated **Content Distribution Pipeline** asynchronously distributes packages to all active Publish pods and invalidates the edge cache tags.

> [!NOTE]
> In AEM 6.5, traditional replication agents use HTTP/HTTPS POST directly to `/bin/receive` on Publish instances. In AEMaaCS, replication is replaced by queue-backed, journaled Sling Content Distribution. See [[REPLICATION-DISTRIBUTION]] for full configuration and troubleshooting.

---

## 2. Dispatcher & CDN Caching Layers

AEM employs a multi-tiered caching topology to ensure high availability and low latency:

```mermaid
sequenceDiagram
    autonumber
    actor Client as Browser / API Consumer
    participant CDN as Cloud CDN (Fastly / Cloudflare)
    participant Disp as Apache HTTPd + Dispatcher
    participant Pub as AEM Publish Instance
    participant JCR as Oak Repository

    Client->>CDN: GET /content/dam/wknd/hero.jpg
    alt CDN Hit
        CDN-->>Client: 200 OK (Cached at Edge)
    else CDN Miss
        CDN->>Disp: GET /content/dam/wknd/hero.jpg
        alt Dispatcher Hit
            Disp-->>CDN: 200 OK (Served from DocRoot)
            CDN-->>Client: 200 OK
        else Dispatcher Miss
            Disp->>Pub: Forward Request
            Pub->>JCR: Resolve Resource & Stream
            JCR-->>Pub: Node Data / Binary Stream
            Pub-->>Disp: 200 OK + Cache Headers (Surrogate-Key)
            Disp-->>CDN: 200 OK
            CDN-->>Client: 200 OK
        end
    end
```

### Layer Breakdown
1. **Edge CDN (Fastly):** Managed automatically in AEM as a Cloud Service. Handles SSL termination, edge compression, geolocation routing, and Surrogate-Key based instant cache purging.
2. **Apache Dispatcher:** A proprietary Apache HTTP Server module acting as a security filter and document-root file cache. Evaluates:
   - `/filter` rules: Blocks sensitive JCR paths (e.g. `/apps/`, `/libs/`, `/crx/`, `/system/`).
   - `/cache` rules: Writes responses directly to disk (`docroot`) to bypass the JVM on subsequent requests.
   - `/statfileslevel`: Manages folder-level `.stat` file invalidation on activation events.

> [!IMPORTANT]
> Uncached requests (e.g. requests with authorization headers, URL parameters without explicitly configured ignore rules, or POST/PUT verbs) bypass the Dispatcher and hit the AEM Publish JVM directly. See [[TROUBLESHOOTING]] for cache-bypass traps.

---

## 3. Apache Sling Web Framework

AEM is built on **Apache Sling**, a REST-centric framework that maps HTTP URLs directly to JCR repository resources.

### URL Decomposition Principles
Sling breaks down incoming HTTP URLs into structured components:

$$\text{URL} = \underbrace{\text{/content/wknd/en/about}}_{\text{Resource Path}} \underbrace{\text{.model.tidy}}_{\text{Selectors}} \underbrace{\text{.json}}_{\text{Extension}} \underbrace{\text{/paragraph-1}}_{\text{Suffix}}$$

| Component | Example | Description |
|-----------|---------|-------------|
| **Resource Path** | `/content/wknd/en/about` | Absolute path locating the JCR node. |
| **Selectors** | `.model.tidy` | Modifiers determining how the script/servlet processes the node. |
| **Extension** | `.json` or `.html` | Target output format / response `Content-Type`. |
| **Suffix** | `/paragraph-1` | Additional path passed to the rendering script as metadata. |

### Script / Servlet Resolution
Sling locates the rendering logic by inspecting the resource's `sling:resourceType` property:
1. Sling reads `sling:resourceType` on the resolved node (e.g. `wknd/components/page`).
2. Sling searches the OSGi script paths (default: `/apps/` then `/libs/`).
3. Sling matches the most specific script matching `<resourceType>/<method>.<selector>.<extension>` (e.g., `/apps/wknd/components/page/page.model.json`).

---

## 4. Apache Jackrabbit Oak (JCR Repository)

The content hierarchy is stored in **Apache Jackrabbit Oak**, a scalable, hierarchical NoSQL datastore that implements JCR 2.0.

### Repository Architecture
- **Node Model:** Trees of nodes (`javax.jcr.Node`) containing typed properties (`javax.jcr.Property`) such as `String`, `Long`, `Boolean`, `Date`, `Binary`, or `Reference`.
- **Primary Types & Mixins:** Structural validation via `jcr:primaryType` (e.g. `cq:Page`, `dam:Asset`) and behavioral mixins (`mix:versionable`, `cq:Taggable`).
- **Storage Subsystems:**
  - **Node Storage (TarMK / DocumentMK):** In AEMaaCS, node metadata is stored in a resilient, horizontally scalable DocumentStore.
  - **DataStore (Binary Storage):** Actual asset file binaries (images, videos, PDFs) are detached from the tree and stored as content-addressable blobs in AWS S3 or Azure Blob Storage (`dam:sha1`).

---

## 5. AEMaaCS vs. AEM 6.5 Matrix

| Architectural Area | AEM 6.5 (On-Prem / AMS) | AEM as a Cloud Service (AEMaaCS) |
|--------------------|-------------------------|-----------------------------------|
| **Release Model** | Annual Service Packs / Cumulative Fixes | Continuous Delivery (automated daily/monthly updates) |
| **Asset Processing** | JVM-bound workflows (`DAM Update Asset`) | External serverless **Asset Compute Microservices** |
| **Asset Upload** | Synchronous multipart POST to Author JVM | **Direct Binary Upload** (direct-to-S3/Azure Blob) |
| **Replication** | HTTP Transport Replication Agents | Queue-backed **Sling Content Distribution (SCD)** |
| **Deployment / CI** | Manual package install / Jenkins / Bamboo | Git-driven **Cloud Manager Pipelines** |
| **Scaling** | Fixed VM instances (vertical / manual horizontal) | Dynamic pod autoscaling (Kubernetes / containerized) |
| **File System** | Mutable local disk storage | **Immutable `/apps` and `/libs`** at runtime |

---

## 6. Related Documents

- [[AUTH]]: Authentication protocols, Adobe IMS tokens, and service user mapping.
- [[VERSIONS]]: Continuous release lifecycle and version support schedule.
- [[REFERENCE]]: Sling query syntax, selectors, and QueryBuilder HTTP API.
- [[ASSETS]]: Direct Binary Upload architecture and Assets HTTP API.
- [[CONTENT-FRAGMENTS-GRAPHQL]]: Headless content delivery and GraphQL persisted queries.
- [[nodetypes/INDEX]]: Detailed schema reference for core JCR node types.
- [[../eds/OVERVIEW]]: Comparison with Adobe Edge Delivery Services.
