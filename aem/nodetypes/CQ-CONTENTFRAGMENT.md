# JCR Node Type: cq:ContentFragment

> Source: [Adobe Experience League — Content Fragment Structure](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/headless/graphql-api/content-fragments), [Content Fragment Models](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/assets/content-fragments/content-fragments-models)
> Last verified: November 2026

**Category:** [[INDEX]] | [[../CONTENT-FRAGMENTS-GRAPHQL]] | [[../REFERENCE]]
**Parent:** [[INDEX]]

---

## 1. Structural Definition

A **Content Fragment** is stored in the JCR repository as a specialized `dam:Asset` containing structured data elements bound to a Content Fragment Model.

- **Container Primary Type:** `dam:Asset`
- **Content Primary Type:** `dam:AssetContent`
- **Content Fragment Mixin / Flag:** `dam:Asset/jcr:content/contentFragment = true`
- **Data Root:** `jcr:content/data/master` (`nt:unstructured`)

```text
/content/dam/wknd/en/adventures/ski-touring       [dam:Asset]
└── jcr:content                                   [dam:AssetContent] (contentFragment=true)
    ├── data                                      [nt:unstructured]
    │   ├── master                                [nt:unstructured] (Master element values)
    │   │   ├── title                             (String) "Ski Touring in Whistler"
    │   │   ├── slug                              (String) "ski-touring-whistler"
    │   │   ├── difficulty                        (String) "Advanced"
    │   │   ├── price                             (Double) 450.00
    │   │   ├── description                       (String) "<p>Experience backcountry ski...</p>"
    │   │   └── description@ContentType           (String) "text/html"
    │   └── variations                            [nt:unstructured]
    │       └── short-summary                     [nt:unstructured] (Variation override)
    └── model                                     [nt:unstructured]
        └── cq:model                              (String) "/conf/wknd/settings/dam/cfm/models/adventure"
```

---

## 2. Core Properties Reference (`jcr:content/data/master`)

| Property | JCR Type | Flags | Description |
|----------|----------|-------|-------------|
| `cq:model` | `String` | `MANDATORY` | Absolute JCR path to the defining Content Fragment Model. |
| `_model` | `String` | `INDEXED` | Indexed relative model identifier. |
| `<elementName>` | `Typed` | `MANDATORY/OPT` | Raw field value matching model type (String, Long, Double, Date, Boolean). |
| `<elementName>@ContentType` | `String` | `OPTIONAL` | Required for multi-line fields: `text/html`, `text/plain`, `text/markdown`. |
| `<elementName>@LastModified` | `Date` | `SYSTEM` | Modification timestamp for individual fragment field. |

> [!IMPORTANT]
> Multi-line fields must carry the companion `<elementName>@ContentType` property (`text/html`, `text/plain` or `text/markdown`).

---

## 3. Direct REST / Sling POST Operations

### Create Content Fragment via Assets API
```http
POST /api/assets/wknd/en/adventures
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

{
  "properties": {
    "title": "Ski Touring in Whistler",
    "description": "Backcountry adventure in British Columbia",
    "cq:model": "/conf/wknd/settings/dam/cfm/models/adventure",
    "elements": {
      "title": { "value": "Ski Touring in Whistler" },
      "slug": { "value": "ski-touring-whistler" },
      "difficulty": { "value": "Advanced" },
      "price": { "value": 450.00 },
      "description": {
        "value": "<p>Experience backcountry skiing in Whistler.</p>",
        "contentType": "text/html"
      }
    }
  }
}
```

### Update Fragment Elements via Assets HTTP API
```http
PUT /api/assets/wknd/en/adventures/ski-touring
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

{
  "properties": {
    "elements": {
      "price": { "value": 499.00 },
      "difficulty": { "value": "Expert" }
    }
  }
}
```

---

## 4. GraphQL Schema Translation

When queried via GraphQL, JCR element names are automatically translated to GraphQL field names on the generated model type:

> [!NOTE]
> In production, expose fragments through persisted queries rather than ad-hoc queries; see [[../CONTENT-FRAGMENTS-GRAPHQL]].

```graphql
query getAdventure {
  adventureByPath(_path: "/content/dam/wknd/en/adventures/ski-touring") {
    item {
      title
      slug
      difficulty
      price
      description {
        html
        plaintext
      }
    }
  }
}
```

---

## 5. Live-Verified Notes (empirical)

> Verified November 2026 on AEM as a Cloud Service.

- **Content Type Companion Properties:** When writing multi-line text fields over Sling POST, always provide the companion property `<field>@ContentType=text/html`. Omitting the companion property causes GraphQL serializers to treat the field as plain unescaped text.
- **Model Publishing Prerequisite:** If a Content Fragment Model is modified, all existing Content Fragments using that model must be re-saved or re-published to update GraphQL projection tables.
