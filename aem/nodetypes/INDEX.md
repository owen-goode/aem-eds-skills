# AEM JCR Node Types — Index

> Primary JCR Node Types and Resource Types reference for AEM as a Cloud Service and AEM 6.5.
> Verified from [Adobe Experience League — JCR & Sling Architecture](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/developing/introduction/tagging-framework).
> Source: [Adobe Experience League — Tagging Framework & JCR Structure](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/developing/introduction/tagging-framework), [Apache Jackrabbit Oak Documentation](https://jackrabbit.apache.org/oak/docs/)
> Last verified: November 2026

**Category:** [[DAM-ASSET]] | [[CQ-PAGE]] | [[CQ-CONTENTFRAGMENT]] | [[REP-USER]]
**Parent:** [[../INDEX]]

---

## Core JCR Node Types

| Node Type | Description | Child Node / Content Root | Standard Mixins | Reference |
|-----------|-------------|---------------------------|-----------------|-----------|
| `dam:Asset` | Digital asset container (images, videos, PDFs) | `jcr:content` (`dam:AssetContent`) | `mix:versionable`, `mix:lockable` | [[DAM-ASSET]] |
| `cq:Page` | Content page container | `jcr:content` (`cq:PageContent`) | `mix:versionable`, `cq:Taggable` | [[CQ-PAGE]] |
| `cq:ContentFragment` | Structured headless content fragment | `data/master`, `data/model` | `mix:versionable`, `dam:Asset` | [[CQ-CONTENTFRAGMENT]] |
| `cq:ExperienceFragment` | Reusable channel-agnostic experience variant | `jcr:content` (`cq:PageContent`) | `cq:Taggable` | [[CQ-EXPERIENCEFRAGMENT]] |
| `cq:Tag` | Taxonomy tag definition | `jcr:content` | `mix:versionable` | [[CQ-TAG]] |
| `cq:Workflow` | Active/completed workflow instance | `data/payload` | `mix:lockable` | [[CQ-WORKFLOW]] |
| `rep:User` | Security principal (User account) | `.tokens`, `profiles` | `rep:Authorizable` | [[REP-USER]] |
| `rep:Group` | Security group principal | `rep:members` | `rep:Authorizable` | [[REP-USER]] |
