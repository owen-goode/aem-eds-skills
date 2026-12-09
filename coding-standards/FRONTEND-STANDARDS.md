# AEM Coding Standards — Frontend: HTL, Client Libraries & CSS/JS

> Source: [AEM Components Basics](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/components/components-basics), [Using Client-Side Libraries](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/introduction/clientlibs), [HTML Template Language (HTL) Specification](https://github.com/adobe/htl-spec)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[JAVA-PATTERNS]] | [[CONTENT-REPOSITORY]] | [[SECURITY]]
**Parent:** [[INDEX]]

---

## 1. HTML Template Language (HTL)

HTL (formerly Sightly) is the **mandatory templating language** for all new AEM 6.5 component markup. JSP must not be used for new component scripts; it remains supported only for legacy Foundation components and Granite UI form fields.

### 1.1 Why HTL

| Feature | HTL | JSP |
|---------|-----|-----|
| XSS context-aware auto-escaping | ✅ Built-in | ❌ Manual |
| Separation of logic and markup | ✅ Enforced | ❌ Optional |
| Server-side rendering without scriptlets | ✅ | ❌ |
| Compilable, IDEable | ✅ | ✅ |
| Recommended by Adobe | ✅ Since AEM 6.0 | ❌ Deprecated |

### 1.2 HTL File Naming

HTL scripts must follow Sling's script resolution naming conventions:

```
/apps/<project>/components/content/text/
├── text.html          # Default GET rendering script (matches all requests)
├── text.print.html    # Selector-specific: text.print.html
├── text.POST.html     # Method-specific POST handler
└── text.model.json    # Selector+extension: data model endpoint
```

The script name is derived from: `<componentNodeName>.<selector>.<extension>`.

### 1.3 Core HTL Attributes

| Attribute | Purpose | Example |
|-----------|---------|---------|
| `data-sly-use` | Load a Use object (Sling Model or Use class) | `<div data-sly-use.model="com.example.TextModel">` |
| `data-sly-text` | Set element text content (auto-escaped) | `<p data-sly-text="${model.title}"></p>` |
| `data-sly-attribute` | Set an attribute value | `<a data-sly-attribute.href="${model.linkUrl}">` |
| `data-sly-element` | Change the element tag name | `<div data-sly-element="${model.headingLevel}">` |
| `data-sly-test` | Conditional rendering | `<div data-sly-test="${model.isVisible}">` |
| `data-sly-list` | Iterate over a collection | `<li data-sly-list="${model.items}">${item.title}</li>` |
| `data-sly-include` | Include another HTL/HTML script | `<div data-sly-include="header.html"/>` |
| `data-sly-resource` | Include a child resource by path | `<div data-sly-resource="${'header' @ resourceType='project/header'}"/>` |
| `data-sly-call` | Call a reusable HTL template | `<div data-sly-call="${link.render @ text=item.title}"/>` |
| `data-sly-template` | Define a reusable template | `<template data-sly-template.render="${@ text}">` |
| `data-sly-unwrap` | Render children without the wrapper element | `<div data-sly-unwrap></div>` |

### 1.4 Context-Aware Escaping

HTL auto-escapes output based on the context in which the expression appears. Never override a stricter context unless you are certain about the source:

```html
<!-- HTML text context — HTML-entity escaped (default) -->
<p>${properties.description}</p>

<!-- HTML attribute context — attribute-escaped -->
<a href="${properties.linkHref}">Link</a>

<!-- URI context — URL-encoded -->
<a href="${properties.linkHref @ context='uri'}">Link</a>

<!-- Script context (inline JS) — JS-escaped -->
<script>var title = "${properties.title @ context='scriptString'}";</script>

<!-- Style context — CSS-escaped -->
<style>color: ${properties.color @ context='styleToken'};</style>

<!-- Unsafe raw output — only use for pre-sanitised, trusted HTML -->
<div>${properties.richText @ context='html'}</div>
```

> [!CAUTION]
> Using `context='unsafe'` or `context='html'` on user-supplied content bypasses all escaping. Only use these contexts with output that has already been sanitised through the XSSAPI (see [[SECURITY]]).

### 1.5 HTL Use Objects

Prefer **Sling Models** (via `data-sly-use` with a fully qualified class name) over HTL Use classes. Use the Java Use API only for backward compatibility.

```html
<!-- Sling Model (preferred) -->
<div data-sly-use.model="com.example.project.models.HeroModel">
    <h1 data-sly-text="${model.title}"></h1>
    <p  data-sly-text="${model.description}"></p>
</div>

<!-- JavaScript Use class (acceptable for simple logic) -->
<div data-sly-use.helper="helper.js">
    <span data-sly-text="${helper.formattedDate}"></span>
</div>
```

---

## 2. Component Structure

```
/apps/<project>/components/content/<component-name>/
├── .content.xml           # Component node definition (cq:Component)
├── <component-name>.html  # HTL rendering script
├── _cq_dialog/            # Author dialog (Granite/Coral UI)
│   └── .content.xml
├── _cq_design_dialog/     # Design dialog (template policy, legacy)
│   └── .content.xml
├── _cq_editConfig.xml     # Edit bar configuration (in-place editing, dropzones)
└── clientlib/             # Component-specific client library (optional)
    ├── .content.xml       # cq:ClientLibraryFolder node
    ├── css.txt
    ├── css/
    ├── js.txt
    └── js/
```

### Component Node Definition

```xml
<!-- /apps/myproject/components/content/hero/.content.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<jcr:root xmlns:cq="http://www.day.com/jcr/cq/1.0"
          xmlns:jcr="http://www.jcp.org/jcr/1.0"
          jcr:primaryType="cq:Component"
          jcr:title="Hero Banner"
          jcr:description="Full-width hero banner with headline and CTA"
          sling:resourceSuperType="core/wcm/components/image/v3/image"
          componentGroup="My Project — Content"/>
```

| Property | Required | Description |
|----------|----------|-------------|
| `jcr:primaryType` | ✅ | Must be `cq:Component` |
| `jcr:title` | ✅ | Display name in component browser |
| `componentGroup` | ✅ | Group in component browser; prefix with project name |
| `sling:resourceSuperType` | Recommended | Parent component for script inheritance |
| `jcr:description` | Recommended | Tooltip in component browser |

---

## 3. Client-Side Libraries

### 3.1 `cq:ClientLibraryFolder` Node

```xml
<!-- /apps/myproject/clientlibs/site/.content.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<jcr:root xmlns:cq="http://www.day.com/jcr/cq/1.0"
          xmlns:jcr="http://www.jcp.org/jcr/1.0"
          jcr:primaryType="cq:ClientLibraryFolder"
          categories="[myproject.site]"
          dependencies="[cq.jquery, granite.utils]"
          allowProxy="{Boolean}true"/>
```

| Property | Description |
|----------|-------------|
| `categories` | Multi-value string array; used as the identifier when including the library |
| `dependencies` | Libraries that must load before this one |
| `embed` | Inline other library categories' files into this library's output |
| `allowProxy` | **Required** when the clientlib is under `/apps/`; exposes it via `/etc.clientlibs/` |

### 3.2 File Manifests

`js.txt` and `css.txt` list source files in load order:

```
#base=js
site.js
components/hero/hero.js
components/navigation/navigation.js
```

The `#base=` directive sets the base directory relative to the clientlib folder.

### 3.3 Client Library Location

| Location | Usage | Proxy required |
|----------|-------|---------------|
| `/apps/<project>/clientlibs/` | Project client libraries | Yes (`allowProxy=true`) |
| `/etc/clientlibs/<project>/` | Legacy location; still supported | No |

> [!NOTE]
> Place all new client libraries under `/apps/` and set `allowProxy=true`. Access them on publish via `/etc.clientlibs/<project>/clientlibs/site.css`. Never expose `/apps/` paths directly — Dispatcher blocks that path by default.

### 3.4 Including Client Libraries in HTL

```html
<!-- In the page template HTL, load via clientlib helper template -->
<sly data-sly-use.clientlib="/libs/granite/sightly/templates/clientlib.html">
    <!-- CSS in <head> -->
    <sly data-sly-call="${clientlib.css @ categories='myproject.site'}"/>
</sly>

<!-- JS before </body> -->
<sly data-sly-use.clientlib="/libs/granite/sightly/templates/clientlib.html">
    <sly data-sly-call="${clientlib.js @ categories='myproject.site'}"/>
</sly>
```

### 3.5 Overriding `/libs/` Client Libraries

Libraries under `/apps/` take precedence over `/libs/` when they share the same `categories` value. To extend (not replace) a library, use `dependencies` and add your library to the same category:

```xml
<!-- /apps/myproject/clientlibs/cq-collab-override/.content.xml -->
<jcr:root ...
    jcr:primaryType="cq:ClientLibraryFolder"
    categories="[cq.collab.comments]"
    dependencies="[cq.collab.comments.base]"/>
```

> [!CAUTION]
> Overriding system client library categories can break unrelated author UI functionality. Test thoroughly against the AEM authoring UI after any such override.

---

## 4. CSS Conventions

### 4.1 Naming

- Use **BEM (Block Element Modifier)** naming: `block__element--modifier`.
- Component CSS must be **scoped to the component root class** to prevent leaking styles across components.

```css
/* Component root: cmp-hero */
.cmp-hero { }
.cmp-hero__headline { }
.cmp-hero__description { }
.cmp-hero__cta { }
.cmp-hero__cta--primary { }
.cmp-hero__cta--secondary { }
```

### 4.2 CSS Formatting

- Separate component CSS formatting from component definitions: **never use inline styles** in HTL.
- CSS files should not embed logic or data fetching; they are purely presentational.
- Do not use `!important` unless overriding a third-party library's specificity; flag any usage with a comment.
- Always define responsive breakpoints using CSS custom properties or project-defined mixins (if using a preprocessor).

### 4.3 Core WCM Components CSS Integration

When extending Core WCM Components, style hooks use the `cmp-` prefix. Extend via CSS rules rather than modifying Core WCM CSS:

```css
/* Extend Core WCM Image component */
.cmp-image__image {
    border-radius: 4px;
}
```

---

## 5. JavaScript Conventions

### 5.1 Module Pattern

Scope all JavaScript to avoid polluting the global namespace:

```javascript
// Self-executing function module
(function (window, document, $) {
    'use strict';

    var HeroComponent = {
        init: function (element) {
            var $hero = $(element);
            // ... component initialisation
        }
    };

    // Initialise on DOM ready
    $(document).ready(function () {
        $('[data-component="hero"]').each(function () {
            HeroComponent.init(this);
        });
    });

}(window, document, jQuery));
```

### 5.2 Author Mode Detection

JavaScript that should not run in the AEM authoring environment must check for the edit/preview layer:

```javascript
// Detect authoring mode — Granite.author is defined in the author UI
if (typeof Granite === 'undefined' || typeof Granite.author === 'undefined') {
    // Safe to run component JS — we are in publish or preview
    HeroComponent.init(document.querySelector('[data-component="hero"]'));
}
```

### 5.3 jQuery Usage

AEM bundles jQuery under the `cq.jquery` client library category. When declaring your library's `dependencies`, include `cq.jquery`:

```xml
<dependencies>[cq.jquery]</dependencies>
```

Do **not** include a second copy of jQuery in your project's client library — this causes version conflicts with the AEM author UI.

---

## 6. Dialog Development (Coral UI / Granite UI)

### 6.1 Touch UI Dialog Structure

```xml
<!-- /apps/myproject/components/content/hero/_cq_dialog/.content.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<jcr:root xmlns:cq="http://www.day.com/jcr/cq/1.0"
          xmlns:nt="http://www.jcp.org/jcr/nt/1.0"
          xmlns:sling="http://sling.apache.org/jcr/sling/1.0"
          xmlns:granite="http://www.adobe.com/jcr/granite/1.0"
          jcr:primaryType="nt:unstructured"
          jcr:title="Hero Banner"
          sling:resourceType="cq/gui/components/authoring/dialog">
    <content
        jcr:primaryType="nt:unstructured"
        sling:resourceType="granite/ui/components/coral/foundation/container">
        <items jcr:primaryType="nt:unstructured">
            <tabs
                jcr:primaryType="nt:unstructured"
                sling:resourceType="granite/ui/components/coral/foundation/tabs">
                <items jcr:primaryType="nt:unstructured">
                    <text
                        jcr:primaryType="nt:unstructured"
                        jcr:title="Text"
                        sling:resourceType="granite/ui/components/coral/foundation/container">
                        <items jcr:primaryType="nt:unstructured">
                            <title
                                jcr:primaryType="nt:unstructured"
                                sling:resourceType="granite/ui/components/coral/foundation/form/textfield"
                                fieldLabel="Headline"
                                name="./headline"
                                required="{Boolean}true"/>
                        </items>
                    </text>
                </items>
            </tabs>
        </items>
    </content>
</jcr:root>
```

### 6.2 Dialog Best Practices

| Practice | Rationale |
|----------|-----------|
| Always use `name="./<propertyName>"` with a leading `./` | Relative path saves the property on the component content node, not the dialog node |
| Use `required="{Boolean}true"` for mandatory fields | Author-time validation prevents broken components reaching publish |
| Group related fields in tabs | Improves author UX for components with many configurable options |
| Provide sensible default values in the Sling Model | Prevents empty renders when authors skip optional fields |
| Do not store derived or computed values in the dialog | Store only author inputs; compute derived values in the Sling Model |

---

## 7. Related Documents

- [[OVERVIEW]]: Component and template design principles, overlay pattern.
- [[JAVA-PATTERNS]]: Sling Models backing HTL templates.
- [[SECURITY]]: XSS context-aware escaping, XSSAPI.
- [[../aem/OVERVIEW]]: Sling script resolution, URL decomposition.
