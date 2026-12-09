# Experience Fragments — Architecture & Delivery

> Source: [Adobe Experience League — Experience Fragments](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/experience-fragments), [Exporting Experience Fragments to Adobe Target](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/sites/integrations/integrating-with-adobe-target)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[AUTH]] | [[REFERENCE]]
**Parent:** [[INDEX]]

---

## 1. Overview & Concept

An **Experience Fragment (XF)** is a modular, self-contained grouping of one or more AEM components with structure, styling, and behavior that can be authored once and rendered across multiple channels:
- Embedded inside traditional AEM Sites web pages.
- Delivered headlessly as JSON to single-page applications (SPAs) or mobile apps.
- Exported as raw HTML snippets to **Adobe Target** for personalized offer delivery.
- Synchronized with **Adobe Journey Optimizer (AJO)** as reusable email and push notification content blocks.

---

## 2. Experience Fragment Structural Hierarchy

Experience Fragments reside in the JCR under `/content/experience-fragments/`:

```text
/content/experience-fragments/
└── wknd/
    └── us/
        └── en/
            └── site-header/                [cq:ExperienceFragment]
                ├── master/                 [cq:Page] (Master Variation)
                │   └── jcr:content/        [cq:PageContent] (Components)
                ├── mobile-variation/       [cq:Page] (Mobile View)
                └── target-offer-variation/ [cq:Page] (Adobe Target Offer)
```

---

## 3. Headless Delivery Endpoints

Experience Fragments expose dual endpoints for headless consumption:

> [!NOTE]
> `.model.json` is produced by the Sling Model Exporter. `.plain.html` returns rendered HTML without the outer page wrapper scripts, so the consuming application is responsible for loading any CSS/JS it needs.

### 1. JSON Model Delivery (`.model.json`)
Consumes the XF using the Sling Model Exporter:

```http
GET /content/experience-fragments/wknd/us/en/site-header/master.model.json
Accept: application/json
```

#### JSON Response Schema
```json
{
  ":type": "wknd/components/experiencefragment",
  "id": "experiencefragment-master",
  ":items": {
    "root": {
      ":type": "wknd/components/container",
      ":items": {
        "navigation": {
          ":type": "wknd/components/navigation",
          "items": [
            { "id": "nav-home", "title": "Home", "url": "/content/wknd/us/en.html" },
            { "id": "nav-adventures", "title": "Adventures", "url": "/content/wknd/us/en/adventures.html" }
          ]
        },
        "search": {
          ":type": "wknd/components/search",
          "searchRoot": "/content/wknd/us/en"
        }
      }
    }
  }
}
```

### 2. Plain HTML Delivery (`.plain.html`)
Retrieves rendered HTML without outer page wrapper scripts:

```http
GET /content/experience-fragments/wknd/us/en/site-header/master.plain.html
Accept: text/html
```

---

## 4. Third-Party & Adobe Experience Cloud Integrations

### Adobe Target Integration
1. XFs configured with an Adobe Target cloud configuration can be synchronized directly to Adobe Target Workspace as HTML offers.
2. In Target, the synchronized XF appears as an offer under `/Offers/Code Offers/AEM-Experience-Fragments/...`.
3. Changes to the XF in AEM update Target offers automatically upon re-publication.

> [!NOTE]
> Target offers are refreshed on **re-publication** of the Experience Fragment, not when it is merely saved on Author.

### Adobe Journey Optimizer (AJO) Integration
- AEMaaCS natively links XFs into AJO asset selectors, allowing email designers to drag-and-drop live header/footer XFs into journey communication templates.

---

## 5. Live-Verified Notes (empirical)

> Verified November 2026 on AEM as a Cloud Service.

- **Dispatcher Cache Tagging:** Experience Fragments embedded in Sites pages generate nested cache dependency tags. When an XF is updated and published, all Sites pages referencing that XF have their CDN cache invalidated automatically via Surrogate-Key purging.
- **Clientlib Inlining:** When retrieving `.plain.html`, referenced component clientlibs (CSS/JS) are not inlined in the response. The consuming application must ensure base design tokens or component CSS are loaded.
