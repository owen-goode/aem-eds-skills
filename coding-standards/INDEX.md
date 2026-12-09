# AEM Coding Standards — Category Index

> Development guidelines, best practices, and coding standards for Adobe Experience Manager 6.5.
> Source: [Adobe Experience League — AEM Development Guidelines and Best Practices](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/introduction/dev-guidelines-bestpractices), [AEM Components Basics](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/components/components-basics), [Using Overlays](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/platform/overlays), [Client-Side Libraries](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/introduction/clientlibs)
> Last verified: November 2026

**Category:** [[OVERVIEW]] | [[JAVA-PATTERNS]] | [[CONTENT-REPOSITORY]] | [[FRONTEND-STANDARDS]] | [[SECURITY]]
**Parent:** [[../INDEX]]

---

## Documents

| File                        | Contents                                                                                                               |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| [[OVERVIEW]]                | Templates & components guidelines, overlay/customisation pattern, JCR query rules, project structure                  |
| [[JAVA-PATTERNS]]           | OSGi service patterns, Sling Models, ResourceResolver lifecycle, Sling Servlet registration, adaptTo() usage          |
| [[CONTENT-REPOSITORY]]      | JCR node naming, path conventions, query best practices, Oak index usage, write strategies                            |
| [[FRONTEND-STANDARDS]]      | HTL authoring rules, client library (`cq:ClientLibraryFolder`) structure and proxy, CSS/JS conventions                |
| [[SECURITY]]                | XSS prevention (XSSAPI), CSRF protection, session handling, ACL/service-user model, SSL/confidential-data transport   |

---

## Quick Facts

- **Target Version:** AEM 6.5 LTS (compatible with AEM 6.5 Service Packs 1–23+)
- **UI Standard:** Touch-Enabled UI (Coral UI / Granite UI); Classic UI deprecated since AEM 6.4
- **Preferred Template Language:** HTL (HTML Template Language) — supersedes JSP for all new components
- **Custom Code Root:** `/apps/<project>/` — never modify `/libs/`
- **Overlay Pattern:** Copy from `/libs/` → `/apps/<project>/`, modify in `/apps/` only
- **Client Libraries:** Stored under `/apps/`, exposed via proxy at `/etc.clientlibs/`
- **JCR Query Rule:** Never query for pure rendering; use navigational tree access instead

---

## Applies To

| AEM Version | Support Status |
|-------------|----------------|
| AEM 6.5 LTS | ✅ Primary target |
| AEM 6.5 SP1–SP23 | ✅ Fully applicable |
| AEM as a Cloud Service | ⚠️ Mostly applicable; see [[../aem/VERSIONS]] for differences |
