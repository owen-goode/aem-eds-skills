# Adobe Experience Manager (AEM) — Category Index

> Adobe Experience Manager (AEM as a Cloud Service & AEM 6.5) API knowledge base. All content verified from [Adobe Experience League](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service) and [Adobe Developer Portal](https://developer.adobe.com/experience-cloud/experience-manager-apis/).
> Source: [Adobe Experience League — AEM as a Cloud Service](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service), [Adobe Developer Portal — AEM APIs](https://developer.adobe.com/experience-cloud/experience-manager-apis/)
> Last verified: November 2026

**Category:** [[OVERVIEW]] | [[AUTH]] | [[VERSIONS]] | [[REFERENCE]] | [[nodetypes/INDEX]]
**Parent:** [[../INDEX]]

---

## Documents

| File                          | Contents                                                                                                                 |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| [[OVERVIEW]]                  | High-level architecture: Author vs Publish, Dispatcher/CDN caching, JCR/Sling fundamentals                               |
| [[AUTH]]                      | Full authentication guide — Adobe IMS Server-to-Server (`client_credentials`), User Auth, Service Users (`system-users`) |
| [[VERSIONS]]                  | AEM as a Cloud Service continuous release model vs AEM 6.5 Service Pack matrix & feature flags                           |
| [[REFERENCE]]                 | Sling REST URL anatomy, selectors, QueryBuilder HTTP API (`/bin/querybuilder.json`), pagination                          |
| [[ASSETS]]                    | Assets HTTP API & Direct Binary Upload protocol (Azure Blob / S3), folder & metadata CRUD                                |
| [[CONTENT-FRAGMENTS-GRAPHQL]] | Headless delivery, GraphQL endpoints, Persisted Queries, Content Fragment Models                                         |
| [[EXPERIENCE-FRAGMENTS]]      | Experience Fragment headless delivery, Adobe Target & Adobe Journey Optimizer exports                                    |
| [[EVENTS]]                    | Adobe I/O Events for AEM — registration, webhook challenge handshake, HMAC verification                                  |
| [[REPLICATION-DISTRIBUTION]]  | Sling Content Distribution (SCD), activation, forward replication, cache flush rules                                     |
| [[PACKAGE-MANAGER]]           | CRX Package Manager HTTP API (`/crx/packmgr/service.jsp`), filter XML rules, dry runs                                    |
| [[CLOUD-MANAGER]]             | Cloud Manager REST API — pipelines, deployment triggers, execution logs                                                  |
| [[TROUBLESHOOTING]]           | Dispatcher bypass, Oak traversal warnings (`oak:index`), JCR locks, Sling POST quirks                                    |
| [[nodetypes/INDEX]]           | JCR Node Types index — `dam:Asset`, `cq:Page`, `cq:ContentFragment`, `cq:Tag`, `rep:User`                                |

---

## Quick Facts

- **Deployment Models:** AEM as a Cloud Service (AEMaaCS), AEM 6.5 On-Premise / AMS
- **Auth:** Adobe IMS Server-to-Server (`https://ims-na1.adobelogin.com/ims/token/v3`), Bearer token header
- **Underlying Engine:** Apache Sling (RESTful web framework) + Apache Jackrabbit Oak (JCR 2.0 repository)
- **Primary Asset Upload:** Direct Binary Upload protocol (multipart upload directly to cloud blob store)
- **Headless API:** GraphQL endpoints (`/content/_cq_graphql/<endpoint>/endpoint.json`) & Persisted Queries
- **Query Engine:** Oak QueryBuilder (`/bin/querybuilder.json`) backed by Lucene/Property indexes (`/oak:index`)
