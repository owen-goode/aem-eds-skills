# AEM Coding Standards — Java, OSGi & Sling Patterns

> Source: [AEM Development — Guidelines and Best Practices](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/introduction/dev-guidelines-bestpractices), [AEM Sling Basics](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/introduction/the-basics), [OSGi Bundles](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/introduction/osgi-bundles)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[CONTENT-REPOSITORY]] | [[FRONTEND-STANDARDS]] | [[SECURITY]]
**Parent:** [[INDEX]]

---

## 1. OSGi Bundle & Component Patterns

### 1.1 OSGi Annotations (DS 1.4 / Felix SCR)

AEM 6.5 uses **OSGi Declarative Services (DS) 1.4** annotations. All new Java code must use `org.osgi.service.component.annotations.*` — never use the deprecated Felix SCR annotations (`@org.apache.felix.scr.annotations.*`).

```java
import org.osgi.service.component.annotations.Activate;
import org.osgi.service.component.annotations.Component;
import org.osgi.service.component.annotations.Deactivate;
import org.osgi.service.component.annotations.Modified;
import org.osgi.service.component.annotations.Reference;

@Component(
    service = MyService.class,
    immediate = false           // lazy activation — preferred for most services
)
public class MyServiceImpl implements MyService {

    @Reference
    private ResourceResolverFactory resourceResolverFactory;

    @Activate
    protected void activate(ComponentContext context) {
        // initialise; called once when this component is registered
    }

    @Modified
    protected void modified(ComponentContext context) {
        // called when OSGi configuration changes without full restart
    }

    @Deactivate
    protected void deactivate() {
        // clean up resources
    }
}
```

### 1.2 OSGi Configuration with Metatype

Use `@ObjectClassDefinition` and `@AttributeDefinition` to expose configurable properties via the Felix Web Console and runmode-aware `.cfg.json` files:

```java
import org.osgi.service.metatype.annotations.AttributeDefinition;
import org.osgi.service.metatype.annotations.ObjectClassDefinition;

@ObjectClassDefinition(
    name = "My Service Configuration",
    description = "Configures the behaviour of MyService"
)
public @interface MyServiceConfig {

    @AttributeDefinition(
        name = "Service Enabled",
        description = "Toggle the service on or off"
    )
    boolean enabled() default true;

    @AttributeDefinition(
        name = "API Endpoint",
        description = "Base URL of the downstream API"
    )
    String apiEndpoint() default "https://api.example.com";
}
```

Configuration files go in `ui.config/src/main/content/jcr_root/apps/<project>/osgiconfig/config/`:

```json
// com.example.project.services.impl.MyServiceImpl.cfg.json
{
  "enabled": true,
  "apiEndpoint": "https://api.example.com"
}
```

---

## 2. Sling Models

Sling Models are the standard pattern for binding JCR resource data to Java POJOs for use in HTL templates. They replace AdaptableBase, WCMUse, and legacy scripthelper usage.

### 2.1 Basic Sling Model

```java
import com.adobe.cq.export.json.ExporterConstants;
import org.apache.sling.api.SlingHttpServletRequest;
import org.apache.sling.api.resource.Resource;
import org.apache.sling.models.annotations.Default;
import org.apache.sling.models.annotations.Model;
import org.apache.sling.models.annotations.injectorspecific.InjectionStrategy;
import org.apache.sling.models.annotations.injectorspecific.ValueMapValue;

import javax.annotation.PostConstruct;

@Model(
    adaptables = { SlingHttpServletRequest.class, Resource.class },
    defaultInjectionStrategy = DefaultInjectionStrategy.OPTIONAL
)
public class MyComponentModel {

    @ValueMapValue
    private String title;

    @ValueMapValue
    @Default(values = "Default Description")
    private String description;

    @PostConstruct
    protected void init() {
        // post-injection initialisation; prefer over constructor injection side effects
        if (title == null) {
            title = "Untitled";
        }
    }

    public String getTitle() {
        return title;
    }

    public String getDescription() {
        return description;
    }
}
```

### 2.2 Sling Model Injection Strategies

| Annotation | Injects from | Use when |
|------------|-------------|---------|
| `@ValueMapValue` | Current resource `ValueMap` | Component JCR properties |
| `@SlingObject` | Sling API objects | `ResourceResolver`, `Resource`, `SlingHttpServletRequest` |
| `@ScriptVariable` | Sling script bindings | `currentPage`, `currentNode`, `pageProperties` |
| `@ChildResource` | Child resource of current resource | Nested content structures |
| `@RequestAttribute` | HTTP request attributes | Cross-component communication via `sling:include` |
| `@OSGiService` | OSGi service registry | Calling an OSGi service from a model |

### 2.3 Adapting Resources in Services

When adapting resources inside an OSGi service (outside a request context), always use a **service user ResourceResolver**, not an administrative session:

```java
// ✅ Correct — service user resolver
Map<String, Object> params = new HashMap<>();
params.put(ResourceResolverFactory.SUBSERVICE, "my-service-user");
try (ResourceResolver resolver = resourceResolverFactory.getServiceResourceResolver(params)) {
    Resource resource = resolver.getResource("/content/mysite/en");
    // ... work with resource
} catch (LoginException e) {
    LOG.error("Failed to obtain service resource resolver", e);
}

// ❌ Wrong — admin session, never use in production code
ResourceResolver resolver = resourceResolverFactory.getAdministrativeResourceResolver(null);
```

> [!CAUTION]
> `ResourceResolverFactory.getAdministrativeResourceResolver()` bypasses all ACL checks and is disabled by default in production AEM instances. It must never appear in production code.

---

## 3. ResourceResolver Lifecycle

The `ResourceResolver` holds an open JCR session. Unclosed resolvers cause **session leaks** that exhaust the JCR session pool.

### 3.1 Rules

1. **Always close the resolver** in a `finally` block or use try-with-resources (ResourceResolver implements `Closeable`).
2. **Never store a ResourceResolver as an instance variable** in a singleton OSGi service.
3. When using a Sling Model adapted from `SlingHttpServletRequest`, the resolver is managed by the request lifecycle — do not close it manually.

```java
// ✅ Correct — try-with-resources ensures close() is always called
try (ResourceResolver resolver = resourceResolverFactory.getServiceResourceResolver(params)) {
    // use resolver
}

// ✅ Correct in a Sling Model — resolver is request-scoped, do not close
@SlingObject
private ResourceResolver resourceResolver;  // lifecycle managed by Sling

// ❌ Wrong — resolver leaks if an exception is thrown before close()
ResourceResolver resolver = resourceResolverFactory.getServiceResourceResolver(params);
// ... (exception may be thrown here)
resolver.close();
```

### 3.2 Committing Changes

When a service-user resolver is used for **write operations**, always commit explicitly and handle rollback:

```java
try (ResourceResolver resolver = resourceResolverFactory.getServiceResourceResolver(params)) {
    Resource parent = resolver.getResource("/content/mysite/en");
    resolver.create(parent, "new-page", properties);
    resolver.commit();
} catch (PersistenceException e) {
    LOG.error("Failed to persist changes", e);
    // resolver.revert() is called implicitly on close()
}
```

---

## 4. Sling Servlet Registration

### 4.1 Resource-Type Servlet (Preferred)

Bind servlets to a `sling:resourceType` and optionally a selector/extension:

```java
import org.apache.sling.api.SlingHttpServletRequest;
import org.apache.sling.api.SlingHttpServletResponse;
import org.apache.sling.api.servlets.SlingSafeMethodsServlet;
import org.apache.sling.servlets.annotations.SlingServletResourceTypes;

@Component(service = Servlet.class)
@SlingServletResourceTypes(
    resourceTypes = "myproject/components/content/text",
    methods = { "GET" },
    selectors = { "data" },
    extensions = { "json" }
)
public class TextDataServlet extends SlingSafeMethodsServlet {

    @Override
    protected void doGet(SlingHttpServletRequest request, SlingHttpServletResponse response)
            throws IOException {
        response.setContentType("application/json;charset=UTF-8");
        // ... write response
    }
}
```

### 4.2 Path-Bound Servlet (Use Sparingly)

Path-bound servlets (`paths = "/bin/myservice"`) bypass Sling's resource resolution and should be avoided unless exposing a true API endpoint that is explicitly secured via Dispatcher rules.

```java
@Component(service = Servlet.class)
@SlingServletPaths("/bin/myproject/api/search")
public class SearchApiServlet extends SlingAllMethodsServlet {
    // Requires explicit Dispatcher /filter allow rule for /bin/myproject/*
}
```

> [!IMPORTANT]
> Path-bound servlets under `/bin/` require an explicit Dispatcher `allow` filter rule. Without it, they are blocked on the publish tier (which is the correct default). Never allow `/bin/` globally.

### 4.3 Extending vs Overriding the SlingPostServlet

Use `@SlingServletResourceTypes` with `methods = "POST"` to handle POST requests on a component resource type. Do **not** override the `SlingPostServlet` itself (`POST /content/*`) unless building a CRX-level tool.

---

## 5. `adaptTo()` Usage

`adaptTo()` returns `null` when the adaptation is not supported. Always null-check the result.

```java
// ✅ Correct
Page page = resource.adaptTo(Page.class);
if (page != null) {
    String title = page.getTitle();
}

// ❌ Wrong — NullPointerException if adaptTo returns null
String title = resource.adaptTo(Page.class).getTitle();
```

Common adaptations:

| Source | Target | Purpose |
|--------|--------|---------|
| `Resource` | `Page` | Access WCM page metadata |
| `Resource` | `Asset` | Access DAM asset metadata |
| `Resource` | `ValueMap` | Read JCR properties as a map |
| `Resource` | `Node` | Direct JCR Node access (use sparingly) |
| `SlingHttpServletRequest` | `Session` | Obtain request-scoped JCR session |

---

## 6. Logging

Use **SLF4J** via `org.slf4j.LoggerFactory`. Never use `System.out` or `java.util.logging`.

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class MyService {
    private static final Logger LOG = LoggerFactory.getLogger(MyService.class);

    public void doWork(String input) {
        LOG.debug("Processing input: {}", input);  // parameterised — no string concat
        try {
            // ...
        } catch (Exception e) {
            LOG.error("Failed to process input: {}", input, e);
        }
    }
}
```

**Log level guidance:**

| Level | When to use |
|-------|-------------|
| `ERROR` | Unrecoverable failures; operator attention required |
| `WARN` | Unexpected state that is handled gracefully |
| `INFO` | Significant lifecycle events (service start/stop, major operations) |
| `DEBUG` | Diagnostic detail for developers; must be off in production by default |
| `TRACE` | Fine-grained tracing; only enabled during local debugging |

---

## 7. Package and Class Naming

| Artefact | Convention | Example |
|----------|-----------|---------|
| OSGi bundle `Bundle-SymbolicName` | Reverse-domain dot notation | `com.example.myproject.core` |
| Java package root | Match symbolic name | `com.example.myproject.core` |
| Sling Models | `<Name>Model` | `HeroModel`, `NavigationModel` |
| OSGi services | Interface + `Impl` suffix | `SearchService` / `SearchServiceImpl` |
| Sling Servlets | `<Purpose>Servlet` | `AssetDataServlet` |
| OSGi configurations | `<ServiceImpl>.cfg.json` | `MyServiceImpl.cfg.json` |

---

## 8. Related Documents

- [[OVERVIEW]]: Templates, overlay pattern, and project structure.
- [[CONTENT-REPOSITORY]]: JCR path conventions, Oak indexes, write strategies.
- [[SECURITY]]: Session handling, service users, XSS/CSRF protection.
- [[../aem/OVERVIEW]]: Sling request processing and JCR fundamentals.
- [[../aem/AUTH]]: Service user creation and principal mapping.
