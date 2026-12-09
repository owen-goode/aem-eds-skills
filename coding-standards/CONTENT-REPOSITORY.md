# AEM Coding Standards — Content Repository (JCR) Best Practices

> Source: [AEM Development — Guidelines and Best Practices](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/introduction/dev-guidelines-bestpractices), [AEM Sling Basics](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/introduction/the-basics), [Apache Jackrabbit Oak Documentation](https://jackrabbit.apache.org/oak/docs/)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[JAVA-PATTERNS]] | [[FRONTEND-STANDARDS]] | [[SECURITY]]
**Parent:** [[INDEX]]

---

## 1. JCR Path Conventions

### 1.1 Standard Repository Paths

| Path | Purpose | Mutability |
|------|---------|-----------|
| `/apps/<project>/` | Custom code: components, templates, clientlibs, OSGi scripts | Immutable at publish runtime; deployed via package |
| `/libs/` | AEM out-of-the-box code — **never modify directly** | Owned by Adobe; overwritten on upgrade |
| `/content/<site>/` | Authored page and content tree | Mutable; authored via Author tier |
| `/content/dam/<project>/` | Digital asset hierarchy | Mutable; managed via Assets UI |
| `/conf/<project>/` | Editable template policies, context-aware configurations | Mutable; managed via Templates editor |
| `/etc/designs/<project>/` | Static template design configurations (legacy) | Mutable; managed via Design mode |
| `/var/` | Generated / transient data: audit logs, workflow instances | Highly mutable; not for authored content |
| `/tmp/` | Temporary computation data | Ephemeral; not persisted across restarts |

### 1.2 Node Naming Rules

JCR node names are part of the URL in Sling. Poor naming creates unmappable URLs and XSS exposure vectors.

| Rule | Example |
|------|---------|
| Lowercase only | `my-component` ✅ / `MyComponent` ❌ |
| Hyphens as word separators | `hero-banner` ✅ / `hero_banner` ⚠️ |
| No spaces | `hero-banner` ✅ / `hero banner` ❌ |
| No special characters except hyphen | `text-v2` ✅ / `text@v2` ❌ |
| Keep names short and semantic | `header` ✅ / `headerComponentForPageTop` ❌ |
| Do not use `jcr:` prefix in custom property names | `myProject:title` ✅ / `jcr:myTitle` ❌ |

> [!NOTE]
> Node names become path segments in Sling URLs. Special characters must be URL-encoded, which creates unwieldy links and can confuse Dispatcher cache-key generation.

### 1.3 Property Naming

Custom properties must use a **namespace prefix** to avoid collisions with standard JCR, Sling, and CQ properties:

```
# Standard namespaces (do not reuse for custom properties)
jcr:   — JCR specification properties (jcr:title, jcr:primaryType)
sling: — Sling framework properties (sling:resourceType, sling:resourceSuperType)
cq:    — Adobe CQ/AEM properties (cq:tags, cq:allowedTemplates)

# Custom project namespace (define in CND or use string prefix)
myproject:customProp = "value"
```

---

## 2. Node Type Selection

### 2.1 Choosing the Right Primary Type

| Node type | When to use |
|-----------|------------|
| `cq:Page` | Authored web pages (always contains a `cq:PageContent` child) |
| `cq:PageContent` | Content node (immediate child of `cq:Page`); holds page properties |
| `nt:unstructured` | Flexible component content nodes; no schema enforcement — use for component dialog data |
| `sling:Folder` | Organisational folders under `/apps/` or `/content/` |
| `sling:OrderedFolder` | Ordered folder where child sequence matters (navigation roots) |
| `dam:Asset` | DAM asset root node |
| `nt:file` / `nt:resource` | Binary file storage (scripts, static assets in `/apps/`) |

### 2.2 Avoid Over-Structuring with Custom Node Types

Custom CND node types add schema-enforcement complexity without meaningful benefit for most component content. Use `nt:unstructured` for component data nodes and enforce structure via dialog validation and Sling Model null-checks.

---

## 3. Reading Content

### 3.1 Navigational Access (Preferred for Render Path)

For rendering navigation menus, breadcrumbs, or component children, **traverse the tree** rather than querying:

```java
// ✅ Correct — traverse children in the render path
Page currentPage = request.adaptTo(Page.class);
Iterator<Page> children = currentPage.listChildren(new PageFilter(), true);
while (children.hasNext()) {
    Page child = children.next();
    // render nav item
}

// ❌ Wrong — query for navigation items
String query = "SELECT * FROM [cq:Page] AS s WHERE ISDESCENDANTNODE(s, '/content/mysite/en')";
```

### 3.2 `ValueMap` for Property Access

Always read component properties through `ValueMap` rather than the raw JCR `Node` API. `ValueMap` handles type coercion and null-safety:

```java
// ✅ Correct — ValueMap with type coercion and default
ValueMap props = resource.getValueMap();
String title    = props.get("jcr:title", "Default Title");
boolean enabled = props.get("enabled", false);
long count      = props.get("count", Long.class, 0L);

// ❌ Avoid — raw Node API; requires exception handling and type casting
Node node = resource.adaptTo(Node.class);
String title = node.hasProperty("jcr:title")
    ? node.getProperty("jcr:title").getString()
    : "Default Title";
```

### 3.3 Inherited Properties (`PageManager` / `InheritanceValueMap`)

Use `InheritanceValueMap` when a property should be resolved from the current page or inherited from an ancestor:

```java
InheritanceValueMap ivm = resource.adaptTo(InheritanceValueMap.class);
String brandColor = ivm.getInherited("brandColor", "#000000");
```

---

## 4. Writing Content

### 4.1 Preferred Write Path: Sling POST Servlet

For author-initiated mutations (dialog submissions), rely on the **Sling POST Servlet**. It is the battle-tested standard and handles:

- Property creation and updates (`@TypeHint`, `@Delete`, `@MoveFrom`)
- Node ordering
- Node creation with `./nodeName`

The dialog's form action points to the resource path, and Sling handles the write automatically without custom servlet code.

### 4.2 Programmatic Writes (OSGi Services)

When a service must write to the repository:

```java
try (ResourceResolver resolver = resourceResolverFactory.getServiceResourceResolver(params)) {
    Resource parent = resolver.getResource("/content/mysite/en/news");
    if (parent == null) {
        throw new IllegalStateException("Parent resource not found");
    }

    Map<String, Object> properties = new HashMap<>();
    properties.put(JcrConstants.JCR_PRIMARYTYPE, "cq:Page");

    Resource newPage = resolver.create(parent, "my-new-page", properties);
    // Create jcr:content child
    Map<String, Object> contentProps = new HashMap<>();
    contentProps.put(JcrConstants.JCR_PRIMARYTYPE, "cq:PageContent");
    contentProps.put("jcr:title", "My New Page");
    contentProps.put("sling:resourceType", "myproject/components/page/content");
    resolver.create(newPage, JcrConstants.JCR_CONTENT, contentProps);

    resolver.commit();
}
```

### 4.3 Avoiding Large Write Transactions

- **Batch commits:** When writing many nodes (e.g., bulk import), commit every 100–500 nodes to avoid holding an oversized JCR transaction in memory.
- **Never write in the render path.** A GET request must never produce a write to the repository. Write-on-read is a primary cause of cache-poisoning and unpredictable author performance.

---

## 5. Oak Index Management

### 5.1 Index Types

| Type | Use case | Performance characteristic |
|------|----------|--------------------------|
| `property` | Exact equality lookups on a known property | Fast, low memory footprint |
| `ordered` | Range queries and ORDER BY on a property | Requires ordered index definition |
| `lucene` | Full-text search, complex multi-property queries | Higher build time; needed for `CONTAINS` |
| `counter` | Approximate node count | Very fast COUNT(*) queries |

### 5.2 Defining a Custom Property Index

```xml
<!-- /apps/myproject/oak:index/myCustomIndex/.content.xml -->
<jcr:root xmlns:oak="http://jackrabbit.apache.org/oak/ns/1.0"
          jcr:primaryType="oak:QueryIndexDefinition"
          type="property"
          propertyNames="[myproject:status]"
          declaringNodeTypes="[cq:Page]"
          reindex="{Boolean}true"/>
```

> [!IMPORTANT]
> Setting `reindex=true` triggers an asynchronous repository-wide reindex. Never deploy this to production without scheduling maintenance window coordination. Remove or set to `false` after the first deployment to prevent repeated reindexing.

### 5.3 Identifying Missing Indexes

A missing index produces an `oak:index` traversal warning:

```
*WARN* ... OakQueryIndexDefinition Traversed ... nodes/properties for query...
```

Use the AEM Web Console query tool at `/system/console/jcrresolver` or the `QueryHelper` OSGi service to run `EXPLAIN` on queries during development. All queries must resolve to an index path in the explain output.

---

## 6. Session Handling

> See [[SECURITY]] for the security implications. The technical rules are:

1. **Use the request session** (via `slingRequest.getResourceResolver()`) in request-scoped code.
2. **Use service user sessions** (via `ResourceResolverFactory.getServiceResourceResolver()`) in background services.
3. **Never use the administrative session** (`getAdministrativeResourceResolver()`).
4. Close all sessions/resolvers — JCR sessions are not garbage-collected promptly.

---

## 7. Version Handling

AEM stores page versions in `/jcr:system/jcr:versionStorage`. Version creation is automatic on page activation. Developer guidelines:

- Do **not** call `VersionManager.checkpoint()` or `VersionManager.checkin()` manually in component code.
- If a service must create a version programmatically (e.g., bulk migration), do so sparingly and always via `PageManager.trigger()` or `Revision` APIs rather than raw JCR `VersionManager`.
- Purge old versions via the **Version Purge maintenance task** in AEM's Operations Dashboard (`/libs/granite/operations/content/maintenance.html`).

---

## 8. Related Documents

- [[JAVA-PATTERNS]]: ResourceResolver lifecycle, service user binding, `adaptTo()`.
- [[OVERVIEW]]: JCR query usage rules, overlay pattern.
- [[SECURITY]]: Session security, ACL design, service user principal mapping.
- [[../aem/REFERENCE]]: QueryBuilder HTTP API, Sling URL selectors.
- [[../aem/nodetypes/CQ-PAGE]]: Full `cq:Page` / `cq:PageContent` node type schema.
- [[../aem/nodetypes/DAM-ASSET]]: Full `dam:Asset` schema and rendition structure.
