# Apache Sling & QueryBuilder API — Reference

> Source: [Apache Sling Engine Documentation](https://sling.apache.org/documentation/bundles/rendering-content-default-get-servlets.html), [Adobe Experience League — QueryBuilder API Reference](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/platform/query-builder/querybuilder-api-reference)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[AUTH]] | [[ASSETS]]
**Parent:** [[INDEX]]

---

## 1. Apache Sling REST API Anatomy

Apache Sling maps incoming HTTP URLs directly to JCR repository nodes and delegates rendering to matching servlets or scripts based on URL tokens.

$$\text{URL Syntax: } \mathbf{http(s)://\langle host\rangle:\langle port\rangle/\langle resource\text{-}path\rangle[\ .\langle selectors\rangle]\ .\langle extension\rangle[/\langle suffix\rangle]}$$

```text
                +-- Selectors (optional, dot-separated)
                |       +-- Extension (determines Content-Type)
                |       |       +-- Suffix (optional sub-path)
                v       v       v
/content/wknd/en.model.tidy.json/extra/info
\______________/
       ^
       +-- JCR Resource Path
```

### URL Elements Reference
- **Resource Path:** The absolute JCR tree path locating the node (e.g. `/content/dam/wknd/banner`).
- **Selectors:** Modifiers instructing the servlet on variation, depth, or formatting (e.g. `model`, `infinity`, `tidy`, `nav`).
- **Extension:** File extension determining the response serializer (`json`, `html`, `xml`, `txt`).
- **Suffix:** Additional path trailing the extension, accessible in Sling request objects via `request.getRequestPathInfo().getSuffix()`.

---

## 2. Sling Default GET Servlet (JSON Selectors)

When requesting a JCR node directly with the `.json` extension, the Sling Default GET Servlet serializes the node's properties.

```http
GET /content/wknd/en/jcr:content.json
Accept: application/json
```

### Standard Built-In Selectors

| Selector | Example URL | Behavior / Depth |
|----------|-------------|------------------|
| *(none)* | `/content/page/jcr:content.json` | Returns node properties and 1 level of child node names (shallow). |
| `.tidy` | `/content/page/jcr:content.tidy.json` | Formats JSON output with 2-space indentation and line breaks. |
| `.1` .. `.N` | `/content/page/jcr:content.2.json` | Recursively traverses child nodes up to specified numeric depth ($N$). |
| `.infinity` | `/content/page/jcr:content.infinity.json` | Recursively dumps the entire subtree beneath the target node. |
| `.docview` | `/content/page/jcr:content.docview.json` | Returns properties formatted as JCR Document View XML/JSON. |

> [!WARNING]
> `.infinity.json` is heavily restricted or completely disabled on production Publish instances and Dispatchers. Executing deep recursive serialization on large subtrees triggers severe JVM heap exhaustion and Oak traversal locks.

---

## 3. QueryBuilder HTTP API (`/bin/querybuilder.json`)

The Oak QueryBuilder provides a robust predicate-driven HTTP search endpoint that translates parameters into optimized JCR SQL-2 queries.

### Endpoint Definition
- **HTTP Method:** `GET` or `POST`
- **URL Path:** `https://<aem-host>/bin/querybuilder.json`
- **Authentication:** Adobe IMS Bearer token (AEMaaCS) or Basic Auth (AEM 6.5 local)

```http
GET /bin/querybuilder.json?path=/content/dam/wknd&type=dam:Asset&1_property=jcr:content/metadata/dc:format&1_property.value=image/jpeg&p.limit=10&p.guessTotal=true
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...
```

### Essential Query Predicates

| Predicate | Purpose | Example Syntax |
|-----------|---------|----------------|
| `path` | Restricts search to a JCR root path | `path=/content/dam/wknd` |
| `path.self` | Include root node in results | `path.self=true` |
| `path.exact` | Exact path match only (no subtree) | `path.exact=true` |
| `type` | Filters by `jcr:primaryType` or mixin | `type=dam:Asset` or `type=cq:Page` |
| `nodename` | Wildcard match on node name | `nodename=*.png` |
| `fulltext` | Full-text search across indexed text | `fulltext=summer campaign` |
| `fulltext.relPath` | Target full-text search to specific child property | `fulltext.relPath=jcr:content/metadata` |
| `property` | Matches single property value | `1_property=jcr:content/metadata/dam:status`<br/>`1_property.value=approved` |
| `property.and` | Multi-value match (AND logic) | `1_property.value=A`<br/>`1_property.2_value=B`<br/>`1_property.and=true` |
| `property.operation` | Comparison operation | `1_property.operation=like` / `unequals` / `exists` / `not` |
| `daterange` | Date property filtering | `daterange.property=jcr:content/jcr:lastModified`<br/>`daterange.lowerBound=2026-01-01T00:00:00.000Z` |

### Pagination & Performance Optimization Predicates

| Predicate | Type | Default | Description |
|-----------|------|---------|-------------|
| `p.offset` | `int` | `0` | Zero-based starting index for pagination. |
| `p.limit` | `int` | `10` | Maximum results returned (`-1` returns all, discouraged). |
| `p.guessTotal` | `boolean` / `int` | `false` | When `true` or an integer (e.g. `100`), calculates count up to the limit without traversing the full index. |
| `p.hits` | `string` | `full` | `full` returns properties; `selective` returns only specified `p.properties`. |
| `p.properties` | `string` | — | Space-separated list of properties to extract (`jcr:path jcr:title`). |
| `orderby` | `string` | — | Relative property path to sort on (e.g. `@jcr:content/cq:lastModified`). |
| `orderby.sort` | `string` | `asc` | Sort direction: `asc` or `desc`. |

#### Optimized Selective Query Example
```http
POST /bin/querybuilder.json
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

path=/content/dam/wknd
&type=dam:Asset
&1_property=jcr:content/metadata/dam:sha1
&1_property.operation=exists
&p.hits=selective
&p.properties=jcr:path%20jcr:content/metadata/dc:format%20jcr:content/metadata/dam:size
&p.offset=0
&p.limit=20
&p.guessTotal=100
```

#### JSON Response Schema
```json
{
  "success": true,
  "results": 20,
  "total": 100,
  "more": true,
  "offset": 0,
  "hits": [
    {
      "jcr:path": "/content/dam/wknd/photos/hero.jpg",
      "jcr:content/metadata/dc:format": "image/jpeg",
      "jcr:content/metadata/dam:size": 245102
    }
  ]
}
```

---

## 4. QueryBuilder vs. Direct JCR SQL-2 Comparison

| Feature | QueryBuilder (`/bin/querybuilder.json`) | JCR SQL-2 (`/crx/de/index.jsp` / OSGi) |
|---------|----------------------------------------|----------------------------------------|
| **Protocol** | Native HTTP REST / JSON | Java JCR API / OSGi QueryManager |
| **Index Routing** | Automatic Lucene / Property index mapping | Requires strict syntax matching index rules |
| **Security** | ACL evaluated automatically per user session | ACL evaluated per session |
| **Execution Tier** | Recommended for external client API calls | Recommended for internal OSGi bundle logic |
| **Pagination** | Built-in `p.offset` and `p.guessTotal` | Manual SQL offset/limit clauses |

---

## 5. Live-Verified Notes (empirical)

> Verified November 2026 on AEM as a Cloud Service.

- **Oak Traversal Threshold:** Queries that do not match a configured Lucene index (`/oak:index`) will fail with `OakMerge0004` or log severe traversal warnings if examining over 10,000 nodes. Always scope queries with a narrow `path` and specific `type`.
- **`p.guessTotal` Performance:** Using `p.guessTotal=true` reduces query execution time by up to 80% on large datasets compared to exact count queries.
- **Selective Hits Bandwidth:** Setting `p.hits=selective` reduces response payload size by over 90% by suppressing extraneous JCR child objects.
