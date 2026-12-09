# AEM-DOC — Knowledge Base Index

> Adobe Experience Manager (AEM) & Adobe Edge Delivery Services (EDS) Documentation Set.
> Sourced from official Adobe documentation and formatted to Obsidian Markdown standards.
> Source: [Adobe Experience League — Experience Manager as a Cloud Service](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service), [Adobe Edge Delivery Services](https://www.aem.live/docs/), [AEM Development Guidelines and Best Practices](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/introduction/dev-guidelines-bestpractices)
> Last verified: November 2026

**Category:** [[aem/INDEX]] | [[eds/INDEX]] | [[coding-standards/INDEX]]

---

## Documentation Categories

| Folder        | Contents                                                                                                                           |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| [[aem/INDEX]] | Adobe Experience Manager (AEMaaCS & AEM 6.5) — Assets HTTP API, Direct Binary Upload, GraphQL, Sling & JCR Architecture            |
| [[eds/INDEX]] | Adobe Edge Delivery Services (EDS) — Document authoring (Docs/SharePoint), Admin API, Edge CDN, Universal Editor, Block collection |
| [[mcp/INDEX]] | AEM MCP server — Capability areas and use cases (assets, content fragments, launches, pages, publishing, forms, brand, workflows), endpoint and feature flags |
| [[skills/INDEX]] | AEM workspace skills — 107 `.bob` skills grouped by Cloud Service, 6.5 LTS, Edge Delivery Services development, content operations, and project management |
| [[coding-standards/INDEX]] | AEM 6.5 coding standards — development guidelines, overlay pattern, Java/OSGi patterns, JCR best practices, HTL/clientlibs, security |

---

## Directory Layout

```text
AEM-DOC/
├── INDEX.md                        # Root Category Hub
├── aem/
│   ├── INDEX.md                    # AEM Category Index & Quick Facts
│   ├── OVERVIEW.md                 # Architecture, Author vs Publish, Dispatcher, Sling/JCR
│   ├── AUTH.md                     # Adobe IMS S2S (Developer Console), Service Users
│   ├── VERSIONS.md                 # AEMaaCS Continuous Release vs AEM 6.5 SPs
│   ├── REFERENCE.md                # Sling URL resolution, selectors, QueryBuilder HTTP API
│   ├── ASSETS.md                   # Assets HTTP API & Direct Binary Upload protocol
│   ├── CONTENT-FRAGMENTS-GRAPHQL.md # Headless delivery, GraphQL endpoints, Persisted Queries
│   ├── EXPERIENCE-FRAGMENTS.md     # Experience Fragment delivery & Target/AJO exports
│   ├── EVENTS.md                   # Adobe I/O Events for AEM (webhook registration & verification)
│   ├── REPLICATION-DISTRIBUTION.md # Sling Content Distribution (SCD) & cache flush
│   ├── PACKAGE-MANAGER.md          # CRX Package Manager HTTP API
│   ├── CLOUD-MANAGER.md            # Cloud Manager REST API & deployment triggers
│   ├── TROUBLESHOOTING.md          # Dispatcher bypass, Oak traversal warnings, JCR locks
│   └── nodetypes/
│       ├── INDEX.md                # JCR Node Types Index
│       ├── DAM-ASSET.md            # dam:Asset, dam:AssetContent, renditions
│       ├── CQ-PAGE.md              # cq:Page, cq:PageContent
│       ├── CQ-CONTENTFRAGMENT.md   # cq:ContentFragment, model definitions
│       ├── CQ-EXPERIENCEFRAGMENT.md # cq:ExperienceFragment
│       ├── CQ-TAG.md               # cq:Tag taxonomy
│       ├── CQ-WORKFLOW.md          # cq:Workflow instances & payload handling
│       └── REP-USER.md             # rep:User, rep:Group, ACLs
├── eds/
│   ├── INDEX.md                    # EDS Category Index & Quick Facts
│   ├── OVERVIEW.md                 # Helix processing pipeline & 100 PageSpeed standard
│   ├── AUTH.md                     # Admin API auth, GitHub App integration, Edge auth
│   ├── ADMIN-API.md                # Admin API v1 endpoints (/preview, /live, /status, /code)
│   ├── MOUNTPOINTS-CONFIG.md       # fstab.yaml, helix-query.yaml, redirects.xlsx, headers.xlsx
│   ├── QUERY-INDEX.md              # Indexing sheets, query-index.json generation
│   ├── BLOCKS-ARCHITECTURE.md      # DOM decoration lifecycle, CSS/JS block isolation
│   ├── UNIVERSAL-EDITOR.md         # Universal Editor instrumentation (data-aue-*)
│   ├── SIDEKICK.md                 # Sidekick configuration & custom plugins
│   ├── FORMS.md                    # EDS Form authoring (spreadsheets/JSON forms)
│   ├── COMMERCE.md                 # EDS Commerce Drop-ins & GraphQL mesh
│   └── TROUBLESHOOTING.md          # Edge cache invalidation, CORS errors, Admin API 429s
├── mcp/
│   ├── INDEX.md                    # MCP Category Index & Quick Facts
│   ├── OVERVIEW.md                 # MCP endpoint, Bob configuration, aemUrl product routing, feature flags
│   └── CAPABILITIES.md             # 17 capability areas and their use cases
├── skills/
│   ├── INDEX.md                    # AEM Workspace Skills Index
│   ├── CLOUD-SERVICE.md            # 33 AEMaaCS skills: Dispatcher, distribution, code assessment, workflows, RDE
│   ├── 6.5-LTS.md                  # 23 AEM 6.5 LTS & AMS skills: Dispatcher, replication, workflows, Oak indexes
│   ├── EDS-DEVELOPMENT.md          # EDS block development, page import, DA content, personalization, forms
│   ├── EDS-CONTENT-OPS.md          # EDS performance, SEO, accessibility, and content audits
│   └── PROJECT-MANAGEMENT.md       # EDS admin operations, handover documentation, auth
└── coding-standards/
    ├── INDEX.md                    # Coding Standards Category Index & Quick Facts
    ├── OVERVIEW.md                 # Templates & components guidelines, overlay pattern, project structure
    ├── JAVA-PATTERNS.md            # OSGi, Sling Models, ResourceResolver lifecycle, Sling Servlets
    ├── CONTENT-REPOSITORY.md       # JCR path conventions, node naming, Oak indexes, write strategies
    ├── FRONTEND-STANDARDS.md       # HTL authoring, cq:ClientLibraryFolder, CSS/JS conventions, dialogs
    └── SECURITY.md                 # XSS (XSSAPI), CSRF, session handling, service users, ACL design
```
