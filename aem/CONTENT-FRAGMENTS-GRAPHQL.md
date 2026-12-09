# Content Fragments & GraphQL Headless API

> Source: [Adobe Experience League — AEM Headless GraphQL API](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/headless/graphql-api/content-fragments), [Managing Persisted Queries](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/headless/graphql-api/persisted-queries)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[AUTH]] | [[REFERENCE]]
**Parent:** [[INDEX]]

---

## 1. Overview & Architecture

AEM Headless delivers structured content modeled as **Content Fragments (CFs)** to any front-end framework, mobile application, or downstream system via a high-performance **GraphQL API**.

```mermaid
graph LR
    Model[Content Fragment Model] --> Authoring[Content Authors / CF Editor]
    Authoring --> JCR[(Oak JCR Repository)]
    JCR --> GraphQL[GraphQL Engine]
    GraphQL --> PersistedQueries[Persisted Queries Gateway]
    PersistedQueries --> EdgeCDN[Edge CDN / Fastly]
    EdgeCDN --> ClientApp([React / Next.js / iOS / Consumer App])
```

---

## 2. Content Fragment Models (CFMs)

Content Fragment Models define structured schemas stored under `/conf/<config-name>/settings/dam/cfm/models/*`.

### Supported Data Types
- **Single line text:** String with regex validation and unique constraints.
- **Multi line text:** Rich Text (HTML), Markdown, or Plain Text.
- **Number:** Integer, Float, or Currency.
- **Boolean:** True/False toggle.
- **Date and time:** ISO 8601 timestamps.
- **Enumeration:** Dropdown / checkbox lists.
- **Tags:** Taxonomy mapping to `cq:Tag`.
- **Content Reference:** Links to DAM assets (`dam:Asset`).
- **Fragment Reference:** Nested references to other Content Fragments (parent-child relationships).
- **JSON Object:** Arbitrary un-modeled JSON payload.

---

## 3. Persisted Queries (Production Standard)

In AEM as a Cloud Service, ad-hoc GraphQL `POST` requests are discouraged on Publish instances because POST requests bypass Edge CDNs and Dispatcher caches.

**Persisted Queries** convert complex GraphQL queries into immutable GET endpoints that can be cached globally at the Edge CDN.

> [!IMPORTANT]
> On Publish, avoid ad-hoc GraphQL `POST` requests: they bypass the Edge CDN and Dispatcher caches. Use persisted queries executed via `GET`.

### Step 1: Create / Save a Persisted Query
Publish the query definition to AEM using a `PUT` request:

```http
PUT /graphql/persist.json/wknd-shared/article-by-slug
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

{
  "query": "query getArticle($slug: String!) { articleList(filter: { slug: { _expressions: [{ value: $slug, _operator: EQUALS }] } }) { items { _path title slug excerpt author { fullName bio } heroImage { ... on ImageRef { _path mimeType width height } } } } }"
}
```

### Step 2: Execute Persisted Query via HTTP GET
Execute the cached query with URL-encoded query variables:

> [!TIP]
> Query variables are passed as semicolon-delimited path parameters (e.g. `;slug=western-australia-adventure`), so every variable combination is a distinct, cacheable URL.

```http
GET /graphql/execute.json/wknd-shared/article-by-slug;slug=western-australia-adventure
Accept: application/json
```

#### JSON Response Schema
```json
{
  "data": {
    "articleList": {
      "items": [
        {
          "_path": "/content/dam/wknd/en/magazine/western-australia",
          "title": "Western Australia Adventure",
          "slug": "western-australia-adventure",
          "excerpt": "Exploring the vast wilderness of the Australian outback.",
          "author": {
            "fullName": "Jane Doe",
            "bio": "Travel writer and landscape photographer."
          },
          "heroImage": {
            "_path": "/content/dam/wknd/photos/wa-outback.jpg",
            "mimeType": "image/jpeg",
            "width": 1920,
            "height": 1080
          }
        }
      ]
    }
  }
}
```

---

## 4. GraphQL Filtering Syntax & Operators

AEM GraphQL provides structured filter predicates (`_expressions` and `_logOp`).

### Supported Filter Operators

| Operator | Meaning | Example Filter |
|----------|---------|----------------|
| `EQUALS` | Exact match | `{ slug: { _expressions: [{ value: "home", _operator: EQUALS }] } }` |
| `EQUALS_NOT` | Negation | `{ status: { _expressions: [{ value: "draft", _operator: EQUALS_NOT }] } }` |
| `CONTAINS` | Substring match | `{ title: { _expressions: [{ value: "Summer", _operator: CONTAINS }] } }` |
| `STARTS_WITH` | Prefix match | `{ title: { _expressions: [{ value: "2026", _operator: STARTS_WITH }] } }` |
| `GREATER` / `GREATER_EQUAL` | Numeric / Date > | `{ rating: { _expressions: [{ value: 4.5, _operator: GREATER_EQUAL }] } }` |
| `LESS` / `LESS_EQUAL` | Numeric / Date < | `{ price: { _expressions: [{ value: 100, _operator: LESS }] } }` |

### Logical Combinations (`_logOp`)
```graphql
{
  articleList(
    filter: {
      _logOp: AND
      category: { _expressions: [{ value: "travel", _operator: EQUALS }] }
      rating: { _expressions: [{ value: 4, _operator: GREATER }] }
    }
    sort: "publishDate DESC"
    limit: 10
    offset: 0
  ) {
    items {
      title
      publishDate
    }
  }
}
```

---

## 5. Live-Verified Notes (empirical)

> Verified November 2026 on AEM as a Cloud Service.

- **Persisted Query Caching:** Persisted query responses return `Cache-Control: max-age=...` and `Surrogate-Control: max-age=...` headers automatically. Any modification to a Content Fragment in AEM invalidates the matching Surrogate-Key at the Edge CDN.
- **Max Query Depth Limit:** AEM enforces a default query nesting depth limit of 7 levels to prevent cyclic reference DOS attacks.
- **Model Publishing Requirement:** A Content Fragment cannot be queried via GraphQL on Publish instances until both the **Content Fragment Model** and the **Content Fragment instance** have been published.
