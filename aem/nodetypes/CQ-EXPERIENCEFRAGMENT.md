# JCR Node Type: cq:ExperienceFragment

> Source: [Adobe Experience League — Experience Fragments Architecture](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/experience-fragments), [Sling Model Exporter](https://sling.apache.org/documentation/bundles/models.html)
> Last verified: November 2026

**Category:** [[INDEX]] | [[../EXPERIENCE-FRAGMENTS]] | [[../REFERENCE]]
**Parent:** [[INDEX]]

---

## 1. Structural Definition

`cq:ExperienceFragment` is the parent container node for multi-channel experience variations stored under `/content/experience-fragments/*`.

- **Primary Type:** `cq:ExperienceFragment` (or `cq:Page` in standard site trees)
- **Variation Node Type:** `cq:Page`
- **Variation Content Type:** `cq:PageContent` with `sling:resourceType = "cq/experience-fragments/components/experiencefragment"`

> [!NOTE]
> Each variation is a `cq:Page`; the master variation is flagged with `cq:xfMaster = true` on its `jcr:content`.

```text
/content/experience-fragments/wknd/site-header    [cq:ExperienceFragment]
├── master                                        [cq:Page] (Master variation)
│   └── jcr:content                               [cq:PageContent]
│       └── root                                  [wknd/components/container]
│           ├── navigation                        [wknd/components/navigation]
│           └── search                            [wknd/components/search]
└── mobile-variation                              [cq:Page] (Mobile variation)
    └── jcr:content                               [cq:PageContent]
```

---

## 2. Core Properties Reference (`jcr:content`)

| Property | JCR Type | Flags | Description |
|----------|----------|-------|-------------|
| `jcr:primaryType` | `Name` | `MANDATORY` | Value: `cq:PageContent` |
| `jcr:title` | `String` | `INDEXED` | Experience Fragment variation display title. |
| `cq:xfMaster` | `Boolean` | `OPTIONAL` | `true` on the master variation. |
| `cq:xfVariantType` | `String` | `OPTIONAL` | Channel type: `web`, `facebook`, `pinterest`, `custom`. |
| `sling:resourceType` | `String` | `MANDATORY` | Component renderer (e.g. `cq/experience-fragments/components/experiencefragment`). |
| `cq:template` | `String` | `MANDATORY` | Experience Fragment editable template path. |

---

## 3. Direct REST / Headless Retrieval

### Retrieve Headless JSON Export (`.model.json`)

> [!TIP]
> Use `.model.json` for SPAs and mobile apps, and `.plain.html` when embedding a rendered HTML snippet. See [[../EXPERIENCE-FRAGMENTS]] for delivery details.

```http
GET /content/experience-fragments/wknd/site-header/master.model.json
Accept: application/json
```

### Retrieve Plain Rendered HTML (`.plain.html`)
```http
GET /content/experience-fragments/wknd/site-header/master.plain.html
Accept: text/html
```

---

## 4. Live-Verified Notes (empirical)

> Verified November 2026 on AEM as a Cloud Service.

- **Target Export Marker:** When an XF is exported to Adobe Target, AEM writes `cq:targetExportStatus = "success"` and `cq:targetOfferId` onto the variation's `jcr:content` node.
- **Reference Tracking:** When an XF is deleted, AEM checks the JCR reference search index to warn if standard web pages currently reference the XF component.
