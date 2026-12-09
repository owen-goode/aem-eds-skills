# JCR Node Type: cq:Tag

> Source: [Adobe Experience League — AEM Tagging Framework](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/developing/introduction/tagging-framework), [Tagging APIs](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/platform/tagging/framework)
> Last verified: November 2026

**Category:** [[INDEX]] | [[../REFERENCE]] | [[../ASSETS]]
**Parent:** [[INDEX]]

---

## 1. Structural Definition

`cq:Tag` is the JCR node type representing taxonomies, categories, and classification tags stored under `/content/cq:tags/*`.

- **Primary Type:** `cq:Tag`
- **Supertype:** `nt:hierarchyNode`
- **Standard Storage Root:** `/content/cq:tags`

```text
/content/cq:tags/wknd                             [cq:Tag] (Namespace Root)
└── activities                                   [cq:Tag] (Tag Container)
    ├── hiking                                   [cq:Tag] (Tag ID: wknd:activities/hiking)
    │   └── jcr:content                          [nt:unstructured] (Localized metadata)
    └── skiing                                   [cq:Tag] (Tag ID: wknd:activities/skiing)
```

---

## 2. Tag ID Resolution Syntax

Tags are referenced across AEM using compact **Tag IDs**:

$$\text{Tag ID Syntax: } \mathbf{\langle namespace\rangle:\langle path/to/tag\rangle}$$

- **Namespace Tag:** `wknd:` points to `/content/cq:tags/wknd`
- **Nested Tag:** `wknd:activities/hiking` points to `/content/cq:tags/wknd/activities/hiking`
- **Default Namespace:** `:travel` points to `/content/cq:tags/default/travel`

> [!NOTE]
> Tag **IDs** (not JCR paths) are what get stored in `cq:tags` properties on pages and assets.

---

## 3. Core Properties Reference (`cq:Tag`)

| Property | JCR Type | Flags | Description |
|----------|----------|-------|-------------|
| `jcr:primaryType` | `Name` | `MANDATORY` | Value: `cq:Tag` |
| `jcr:title` | `String` | `INDEXED` | Default English tag title. |
| `jcr:title.<locale>` | `String` | `OPTIONAL` | Localized title (e.g. `jcr:title.fr = "Randonnée"`, `jcr:title.de = "Wandern"`). |
| `jcr:description` | `String` | `OPTIONAL` | Taxonomy tag definition / purpose. |
| `sling:resourceType` | `String` | `SYSTEM` | Value: `cq/tagging/components/tag`. |

---

## 4. Direct REST / Sling POST Operations

### Create a New Tag via Sling POST
```http
POST /content/cq:tags/wknd/activities
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

./jcr:primaryType=cq:Tag
&./jcr:title=Hiking
&./jcr:title.fr=Randonnée
&./jcr:title.de=Wandern
&:name=hiking
&:status=browser
```

### Search Assets by Tag ID via QueryBuilder

> [!TIP]
> `tagid.property` must name the property that holds the tags: `jcr:content/metadata/cq:tags` for assets, `jcr:content/cq:tags` for pages.

```http
POST /bin/querybuilder.json
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

path=/content/dam/wknd
&type=dam:Asset
&tagid=wknd:activities/hiking
&tagid.property=jcr:content/metadata/cq:tags
&p.limit=10
```

---

## 5. Live-Verified Notes (empirical)

> Verified November 2026 on AEM as a Cloud Service.

- **Tag Deletion Cascade:** Deleting a `cq:Tag` node does not automatically remove the tag ID string from assets or pages where it was previously assigned. Use the AEM Tagging Console to execute clean merges or deletes.
- **Tag Namespace ACLs:** Access permissions can be placed on namespace roots (e.g. `/content/cq:tags/wknd`) to restrict which user groups can author or assign specific tag taxonomies.
