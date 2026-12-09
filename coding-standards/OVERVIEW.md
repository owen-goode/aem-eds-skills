# AEM Coding Standards — Overview & Development Guidelines

> Source: [AEM Development — Guidelines and Best Practices](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/introduction/dev-guidelines-bestpractices), [AEM Components Basics](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/components/components-basics), [Using Overlays](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/platform/overlays)
> Last verified: November 2026

**Category:** [[INDEX]] | [[JAVA-PATTERNS]] | [[CONTENT-REPOSITORY]] | [[FRONTEND-STANDARDS]] | [[SECURITY]]
**Parent:** [[INDEX]]

---

## 1. Core Philosophy

AEM development is built around three interlocking principles that govern every customisation decision:

1. **Content-centric:** Apache Sling maps HTTP URLs directly to JCR repository nodes. Code must respect this contract — resource types drive rendering, not URL routing tables.
2. **Overlay, never modify `/libs/`:** All out-of-the-box content, scripts, and configurations live under `/libs/`. That path is owned by Adobe and **overwritten on every upgrade, hotfix, or feature pack**. All customisations go into `/apps/`.
3. **Separation of concerns:** Rendering markup (HTL) is decoupled from business logic (Java Sling Use classes / Use-API). Never embed complex logic in template files.

---

## 2. Templates and Components

### 2.1 Template Design Rules

| Rule | Rationale |
|------|-----------|
| Keep the total number of templates low | A template should correspond to a fundamentally different **page structure**, not to a content variation. Use component configuration for content variations. |
| Use Editable Templates (AEM 6.2+) over Static Templates | Editable Templates allow authors to self-manage allowed components, initial content, and layout policies without developer intervention. |
| Always restrict allowed components in a paragraph system | Use the page policy or design dialog to whitelist only the components relevant to that template's purpose. |
| Define Design Mode ACLs | Only administrators should be able to change parsys design. Restrict via ACL on the design node under `/etc/designs/<project>/`. |

### 2.2 Component Design Rules

```
/apps/<project>/components/
├── content/
│   ├── text/           # Text component (resourceType: <project>/components/content/text)
│   └── image/          # Image component
├── structure/
│   ├── header/         # Page header
│   └── footer/         # Page footer
└── form/
    └── button/         # Form button
```

- **Provide flexibility through configuration, not proliferation.** A single component with a dialog that controls its variants (e.g., display mode, layout) is preferred over multiple narrowly-scoped components.
- **Maximise use of the paragraph system** (`parsys` / `iparsys`). Do not hardcode component slots in page templates when a parsys can serve.
- **Keep content logic and rendering markup separate.** Use Sling Models or Use classes for logic; keep HTL files as pure presentation templates.

### 2.3 Resource Type Hierarchy

AEM resolves rendering scripts by traversing the `sling:resourceSuperType` chain:

```mermaid
graph LR
    A[sling:resourceType = project/components/content/richtext] -->|sling:resourceSuperType| B[core/wcm/components/text/v2/text]
    B -->|sling:resourceSuperType| C[wcm/foundation/components/text]
    C -->|sling:resourceSuperType| D[sling/servlet/default]
```

Declaring a `sling:resourceSuperType` on a component means:
- The child component inherits all scripts from the parent.
- Only the scripts that differ need to be overridden in the child.
- Prevents duplication and ensures upgrades to parent components propagate automatically.

---

## 3. The Overlay Pattern

Overlays are the **only approved mechanism** for modifying AEM out-of-the-box behaviour.

### 3.1 Procedure

1. Identify the original path under `/libs/` (e.g., `/libs/foundation/components/text`).
2. **Mirror** the same path under `/apps/` (e.g., `/apps/foundation/components/text`).
3. Copy only the nodes or files that need changing — do **not** copy the entire subtree unless necessary.
4. Modify the copied artefacts under `/apps/` to meet requirements.

> [!CAUTION]
> **Never modify `/libs/` directly.** Its contents are overwritten when you upgrade your AEM instance, apply a hotfix, or install a feature pack. Any direct modification is silently lost.

### 3.2 Sling Resource Merger

For Touch UI (Granite / Coral) overlays, the **Sling Resource Merger** automatically merges properties from `/libs/` and `/apps/`. This means you only need to store the *differences* in `/apps/` — identical properties are inherited from `/libs/` without copying them.

```
# To hide a node that exists in /libs/ from being merged, set:
# sling:hideResource = true  on the /apps/ mirror node

# To hide a property:
# sling:hideProperties = [<property-name>, ...]
```

> [!NOTE]
> The Sling Resource Merger applies **only to Granite UI / Touch-Enabled UI** overlays. For Classic UI overlays, copy the entire node tree and modify directly.

### 3.3 Search Path Order

The OSGi `org.apache.sling.jcr.resource.internal.JcrResourceResolverFactoryImpl` search path governs resolution priority:

```
/apps  →  /libs
```

A resource at `/apps/myproject/components/text` shadows `/libs/foundation/components/text` because `/apps` appears first. Configure additional search paths cautiously — inserting `/etc` before `/libs` affects all resource resolution.

### 3.4 Common Overlay Targets

| Target in `/libs/` | Purpose |
|--------------------|---------|
| `/libs/foundation/components/` | Foundation component scripts |
| `/libs/wcm/foundation/components/` | WCM Foundation components (AEM 6.5+) |
| `/libs/sling/servlet/errorhandler/` | Custom HTTP error pages (403, 404, 500) |
| `/libs/cq/gui/components/authoring/` | Author UI customisations (dialogs, field widgets) |
| `/libs/settings/wcm/template-types/` | Custom template type scaffolding |

---

## 4. JCR Query Usage Rules

JCR queries execute against the Oak index subsystem. Misuse is a primary cause of performance regressions.

### 4.1 When to Use Queries

✅ **Appropriate use cases:**

- Full-text search driven by explicit end-user input (search pages, typeahead).
- Administrative tools that need to find content across the entire repository.
- Background jobs (workflow steps, scheduled tasks) triggered outside the render path.
- Cache invalidation listeners that need to discover affected pages.

### 4.2 When NOT to Use Queries

❌ **Never query in the render path:**

| Anti-pattern | Correct Alternative |
|--------------|---------------------|
| Rendering a navigation menu via SQL2/XPath | Traverse the page tree via `PageManager` and `Page.listChildren()` |
| Displaying "10 latest news items" on a component | Use the List component with path-based traversal or a pre-built index feed |
| Counting child pages | Traverse using `Resource.listChildren()` and count |
| Looking up a known path at render time | Resolve directly via `ResourceResolver.getResource(path)` |

> [!IMPORTANT]
> Even the QueryBuilder API (`/bin/querybuilder.json`) generates JCR queries under the hood. The rendering-path rule applies equally to QueryBuilder, SQL2, and XPath.

### 4.3 Query Performance Requirements

- All production queries **must be backed by an Oak index**. Traversal-based queries (no index match) produce `oak:index` traversal warnings in logs and degrade author/publish performance under load.
- Use `EXPLAIN` in AEM's `/system/console/jcrresolver` or `QueryHelper` to verify an index is used before deploying.
- Prefer **property indexes** (`oak:QueryIndexDefinition` type `property`) for equality lookups.
- Use **Lucene full-text indexes** only for free-text search scenarios.

---

## 5. Project Structure

AEM Maven projects (using the Filevault Content Package structure) should follow this layout:

```
<project-root>/
├── pom.xml                          # Reactor POM
├── all/                             # Uber package (bundles + content)
├── core/                            # OSGi bundle (Java code)
│   └── src/main/java/
│       └── com/<company>/<project>/
│           ├── models/              # Sling Models
│           ├── services/            # OSGi services
│           └── servlets/            # Sling Servlets
├── ui.apps/                         # /apps content (components, templates, clientlibs)
│   └── src/main/content/jcr_root/
│       └── apps/<project>/
│           ├── components/
│           ├── templates/
│           └── clientlibs/
├── ui.content/                      # /content and /conf mutable content
│   └── src/main/content/jcr_root/
│       ├── conf/<project>/          # Editable template configs
│       └── content/<project>/       # Sample / initial content
└── ui.config/                       # OSGi configurations (runmode-aware)
    └── src/main/content/jcr_root/
        └── apps/<project>/osgiconfig/
            ├── config/              # All runmodes
            ├── config.author/       # Author-only
            └── config.publish/      # Publish-only
```

> [!NOTE]
> The `all` package must depend on `core`, `ui.apps`, `ui.content`, and `ui.config` to guarantee correct installation order. Never deploy individual sub-packages to production outside the `all` umbrella.

---

## 6. Error Page Customisation

Always customise AEM error pages to prevent Sling stack traces from leaking internal paths and implementation details to end users.

**Overlay target:** `/libs/sling/servlet/errorhandler/`

| File to overlay | Purpose |
|-----------------|---------|
| `404.html` | Page not found |
| `403.html` | Access denied |
| `500.html` | Internal server error |

Place customised versions at `/apps/sling/servlet/errorhandler/<code>.html`.

---

## 7. Open File Handles

AEM accesses many files during operation. The JVM's default open-file-handle limit may be too low for production workloads.

- Configure the OS-level `ulimit -n` for the AEM process user (recommended minimum: **20,000** on Linux).
- Development code must ensure all opened `InputStream`/`OutputStream`/`Session` resources are closed in a `finally` block or via try-with-resources.

---

## 8. Related Documents

- [[JAVA-PATTERNS]]: OSGi component, Sling Model, ResourceResolver, and servlet coding patterns.
- [[CONTENT-REPOSITORY]]: JCR path conventions, node naming, Oak index definitions.
- [[FRONTEND-STANDARDS]]: HTL authoring, `cq:ClientLibraryFolder` setup, CSS/JS conventions.
- [[SECURITY]]: XSS, CSRF, session handling, service users, ACL design.
- [[../aem/OVERVIEW]]: Sling architecture, URL decomposition, JCR fundamentals.
- [[../aem/REFERENCE]]: QueryBuilder HTTP API and Sling URL selectors.
