# JCR Node Type: cq:Page

> Source: [Adobe Experience League — Page Components & Templates](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/developing/components/overview), [Apache Jackrabbit Oak Documentation](https://jackrabbit.apache.org/oak/docs/)
> Last verified: November 2026

**Category:** [[INDEX]] | [[../OVERVIEW]] | [[../REFERENCE]]
**Parent:** [[INDEX]]

---

## 1. Structural Definition

`cq:Page` is the foundational content container node representing an authorable web page within AEM Sites under `/content/*`.

- **Primary Type:** `cq:Page`
- **Supertype:** `nt:hierarchyNode`
- **Primary Content Child Node:** `jcr:content` (`cq:PageContent`)
- **Standard Mixins on `jcr:content`:** `mix:versionable`, `mix:lockable`, `cq:Taggable`, `cq:ReplicationStatus`

```text
/content/wknd/us/en/about                 [cq:Page]
└── jcr:content                           [cq:PageContent]
    ├── root                              [wknd/components/container] (Layout container)
    │   ├── header                        [wknd/components/title]
    │   ├── text                          [wknd/components/text]
    │   └── image                         [wknd/components/image]
    └── image                             [nt:unstructured] (Page feature image)
```

---

## 2. Core Properties Reference (`jcr:content`)

| Property | JCR Type | Flags | Description |
|----------|----------|-------|-------------|
| `jcr:primaryType` | `Name` | `MANDATORY` | Value: `cq:PageContent` |
| `jcr:title` | `String` | `INDEXED` | Page Title displayed in browser tabs and site navigation. |
| `pageTitle` | `String` | `OPTIONAL` | Alternative explicit SEO `<title>` tag value. |
| `navTitle` | `String` | `OPTIONAL` | Compact navigation label used in breadcrumbs/menus. |
| `jcr:description` | `String` | `OPTIONAL` | Meta description for search engines. |
| `sling:resourceType` | `String` | `MANDATORY` | Relative path to page rendering component (e.g. `wknd/components/page`). |
| `cq:template` | `String` | `MANDATORY` | Absolute path to editable template (e.g. `/conf/wknd/settings/wcm/templates/article-page`). |
| `cq:tags` | `String[]` | `INDEXED` | Array of assigned `cq:Tag` IDs (e.g. `wknd:activities/hiking`). |
| `hideInNav` | `Boolean` | `OPTIONAL` | When `true`, hides page from automated navigation menus. |
| `cq:lastModified` | `Date` | `AUTOLOAD` | Last modified timestamp on Author. |
| `cq:lastModifiedBy` | `String` | `READ_ONLY` | Author user ID who last modified the page. |
| `cq:lastReplicationAction` | `String` | `SYSTEM` | Replication status (`Activate` / `Deactivate`). |
| `cq:lastReplicated` | `Date` | `SYSTEM` | Timestamp when page was published to Publish tier. |
| `cq:cugEnabled` | `Boolean` | `SECURITY` | When `true`, enables Closed User Group (CUG) authentication. |
| `cq:cugPrincipals` | `String[]` | `SECURITY` | Array of authorized user group names allowed to access page. |

> [!IMPORTANT]
> The `cq:cugEnabled` and `cq:cugPrincipals` properties are security-sensitive: once enabled, only the listed principals can access the page. Review them before publishing.

---

## 3. Direct REST / Sling POST Operations

### Create a New Page via Sling POST
```http
POST /content/wknd/us/en
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

./jcr:primaryType=cq:Page
&./jcr:content/jcr:primaryType=cq:PageContent
&./jcr:content/jcr:title=Press%20Releases
&./jcr:content/sling:resourceType=wknd/components/page
&./jcr:content/cq:template=/conf/wknd/settings/wcm/templates/content-page
&:name=press-releases
&:status=browser
```

### Update Page Properties
```http
POST /content/wknd/us/en/press-releases/_jcr_content
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

jcr:title=Latest%20Press%20Releases&hideInNav=false&:status=browser
```

### Delete a Page
```http
POST /content/wknd/us/en/press-releases
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

:operation=delete
```

---

## 4. QueryBuilder Predicates & Indexing

Pages are indexed by the default Oak Lucene index at `/oak:index/cqPageLucene`.

> [!TIP]
> Use `p.hits=selective` with `p.properties` to return only the properties you need, and always bound results with `p.limit`.

```http
POST /bin/querybuilder.json
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

path=/content/wknd/us/en
&type=cq:Page
&1_property=jcr:content/cq:template
&1_property.value=/conf/wknd/settings/wcm/templates/article-page
&p.hits=selective
&p.properties=jcr:path%20jcr:content/jcr:title%20jcr:content/cq:lastModified
&p.limit=25
```

---

## 5. Live-Verified Notes (empirical)

> Verified November 2026 on AEM as a Cloud Service.

- **Page Deletion Guard:** Deleting a `cq:Page` on Author without unpublishing it leaves orphaned pages on Publish instances. Always execute an unpublish action (SCD `DELETE`) prior to deleting the node on Author.
- **Editable Template Inheritance:** Modifying components on the page's parent editable template (`/conf/.../structure`) dynamically updates page rendering without requiring modifications to the individual `cq:Page` content node.
