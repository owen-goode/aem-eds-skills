# AEM Coding Standards — Security Best Practices

> Source: [AEM Development — Security Considerations](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/introduction/dev-guidelines-bestpractices#security-considerations), [AEM Security Checklist](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/security/security-checklist), [AEM Security for Developers](https://experienceleague.adobe.com/en/docs/experience-manager-65/content/implementing/developing/introduction/security), [Sling Referrer Filter](https://sling.apache.org/documentation/the-sling-engine/csrf-protection.html)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[JAVA-PATTERNS]] | [[CONTENT-REPOSITORY]] | [[FRONTEND-STANDARDS]]
**Parent:** [[INDEX]]

---

## 1. Cross-Site Scripting (XSS) Prevention

XSS is the highest-priority security concern in AEM development. It allows attackers to inject malicious scripts into pages viewed by other users.

### 1.1 AEM's Defence Mechanism

AEM applies **context-aware output escaping** as the primary defence. This is built into HTL automatically — the templating language escapes all output based on the HTML context in which the expression appears.

**Failure modes:**
- Using `context='unsafe'` or `context='html'` on user-supplied data without prior sanitisation.
- Building HTML strings in Java/JSP and writing them without escaping.
- Rendering raw request parameters or JCR properties directly in JSP scriptlets.

### 1.2 HTL Auto-Escaping (Primary Defence)

HTL prevents XSS by default for all standard expression contexts:

```html
<!-- ✅ Safe — HTL HTML-escapes the property value -->
<p>${properties.userComment}</p>

<!-- ✅ Safe — HTL attribute-escapes the href -->
<a href="${properties.linkUrl}">Click here</a>

<!-- ⚠️ Requires care — only use 'html' context on pre-sanitised content -->
<div>${properties.richTextBody @ context='html'}</div>

<!-- ❌ Never — 'unsafe' outputs raw string; use only in exceptional cases with fully trusted, server-generated data -->
<div>${properties.trustedHtml @ context='unsafe'}</div>
```

### 1.3 XSSAPI (Java Layer)

When generating HTML in Java code (servlets, Sling Models returning HTML strings), use the `XSSAPI` OSGi service:

```java
import com.adobe.granite.xss.XSSAPI;

@Reference
private XSSAPI xssApi;

// Encode for HTML text context
String safeText = xssApi.encodeForHTML(userInput);

// Encode for HTML attribute value
String safeAttr = xssApi.encodeForHTMLAttr(userInput);

// Encode for a URI / href attribute
String safeUri  = xssApi.getValidHref(userInput);

// Filter HTML — strips disallowed tags/attributes, keeps safe markup
String safeHtml = xssApi.filterHTML(richTextInput);
```

> [!IMPORTANT]
> The XSSAPI `filterHTML()` method applies an allowlist of safe HTML tags and attributes. It is the correct method to call before rendering user-authored rich text via `context='html'` in HTL.

### 1.4 Web Application Firewall

A WAF (e.g., Apache `mod_security`) provides a defence-in-depth layer against XSS attacks that bypass application-level escaping. AEM example code snippets do not themselves guarantee XSS safety — they rely on the WAF being in place.

---

## 2. Cross-Site Request Forgery (CSRF) Prevention

AEM implements CSRF protection via the **Sling Referrer Filter** and the **Adobe Granite CSRF Protection Framework**.

### 2.1 Sling Referrer Filter

The Referrer Filter checks the `Referer` HTTP header on all state-changing requests (POST, PUT, DELETE, PATCH). Requests that originate from an unexpected origin are rejected.

Configuration (`org.apache.sling.security.impl.ReferrerFilter.cfg.json`):

```json
{
    "allow.empty": false,
    "allow.hosts": [],
    "allow.hosts.regexp": [],
    "filter.methods": ["POST", "PUT", "DELETE", "PATCH", "COPY", "MOVE"]
}
```

Do **not** set `allow.empty=true` in production — that permits CSRF attacks from pages with no `Referer` header (e.g., HTTPS → HTTP transitions).

### 2.2 CSRF Token (Forms and AJAX)

For custom forms or AJAX POST calls from JavaScript, obtain and submit the CSRF token:

```javascript
// Retrieve the CSRF token from the Granite token endpoint
$.get('/libs/granite/csrf/token.json', function (data) {
    var token = data.token;

    $.ajax({
        url: '/bin/myproject/api/submit',
        method: 'POST',
        headers: {
            'CSRF-Token': token
        },
        data: formData
    });
});
```

For server-side forms rendered in HTL, use the hidden input provided by the CSRF protection framework:

```html
<form action="${resource.path}" method="post">
    <input type="hidden" name="_charset_" value="UTF-8"/>
    <!-- CSRF token injected automatically by Granite foundation form -->
    <sly data-sly-include="/libs/granite/csrf/form.html"/>
    <!-- form fields -->
</form>
```

---

## 3. JCR Session Security

### 3.1 Use the Request Session — Not an Administrative Session

The request's JCR session runs under the credentials of the **authenticated user**. It enforces ACLs. Using it means AEM's access control model automatically prevents unauthorised reads and writes.

```java
// ✅ Correct — user session; ACLs enforced
Session session = slingRequest.getResourceResolver().adaptTo(Session.class);

// ❌ Wrong — admin session; bypasses all ACLs; disabled in production
Session adminSession = repository.loginAdministrative(null);
```

### 3.2 Service Users for Background Tasks

When an OSGi service or workflow step requires repository access outside a user request, use a **service user** with the minimum required ACLs:

1. **Define the principal mapping** in `org.apache.sling.serviceusermapping.impl.ServiceUserMapperImpl.amended-<project>.cfg.json`:

```json
{
    "user.mapping": [
        "com.example.project.core:my-service-user=my-service-system-user"
    ]
}
```

2. **Create the system user** in the repository under `/home/users/system/<project>/my-service-system-user`.
3. **Grant minimum ACLs** via the Security section in CRXDE or via a `rep:ACL` node in a content package.
4. **Request the resolver** using the sub-service name:

```java
Map<String, Object> params = Collections.singletonMap(
    ResourceResolverFactory.SUBSERVICE, "my-service-user"
);
try (ResourceResolver resolver = resourceResolverFactory.getServiceResourceResolver(params)) {
    // ... work
}
```

> [!CAUTION]
> Service users must have only the ACLs they strictly need. Broad `jcr:all` grants on `/content` or `/apps` for a service user are a security deficiency — if that service is compromised, the entire repository is exposed.

---

## 4. SSL / Confidential Information

All traffic involving confidential data must be transmitted over SSL/TLS. This applies to:

- Configuration data (OSGi console, Cloud Service integrations).
- Administrative access (Author tier, `/system/console/`).
- Personal user data processed anywhere in the pipeline.

Additional rules:
- Use **HTTP POST** (not GET) when submitting sensitive data — GET requests log parameters in access logs and browser history.
- Never log tokens, passwords, or personal data at any log level.
- Store secrets in AEM's **CryptoSupport** OSGi service or in the secret manager of your cloud provider — never in a `.cfg.json` file committed to version control.

```java
// Encrypting a value via CryptoSupport (OSGi service)
@Reference
private CryptoSupport cryptoSupport;

String encrypted = cryptoSupport.protect(plainTextSecret);
String decrypted = cryptoSupport.unprotect(encrypted);
```

---

## 5. ACL Design Principles

### 5.1 Principle of Least Privilege

Grant users and groups only the specific permissions they need for their role:

| Role | Recommended ACL scope |
|------|----------------------|
| Content authors | `jcr:read`, `jcr:write` on `/content/<site>/` only |
| Template editors | `jcr:read`, `jcr:write` on `/conf/<site>/` and `/content/<site>/` |
| DAM users | `jcr:read`, `jcr:write` on `/content/dam/<project>/` |
| Replication agents | `crx:replicate` on `/content/` |
| Service users | Minimum path-specific permissions (see §3.2) |
| Administrators | `jcr:all` on repository root (CRX Admin only) |

### 5.2 Closed User Groups (CUGs)

Protect secure areas of the publish tier with **Closed User Groups**:

```
# Apply a CUG to a page tree via the page properties Permissions tab,
# or programmatically via the CugPolicy API:
CugPolicy cug = accessControlManager.getPolicies(path)...
```

CUGs must be paired with an **authentication requirement** (`granite:AuthenticationRequired` mixin) to ensure the publish tier redirects unauthenticated users to login rather than returning a 403.

### 5.3 Cloud Service Configuration ACLs

Cloud Service integrations store API keys and configuration under `/etc/cloudservices/`. Default permissions (read for `contributors` on Author, read for `everyone` on Publish) may expose credentials to logged-in users. Review and restrict ACLs:

```
# Recommended: restrict /etc/cloudservices/<integration>/ to administrators only
deny  jcr:read  for  everyone   on  /etc/cloudservices/<integration>/
allow jcr:read  for  administrators
```

---

## 6. Sensitive Path Protection (Dispatcher)

The Dispatcher must block access to sensitive AEM paths on the publish tier. The following paths must never be accessible from the public internet:

| Path pattern | Why it must be blocked |
|-------------|------------------------|
| `/admin` | CRX Admin console |
| `/system/console` | Felix OSGi Web Console |
| `/crx/de` | CRXDE Lite |
| `/crx/explorer` | CRX Explorer |
| `/bin/querybuilder.json` | Query endpoint (content traversal) |
| `/etc/replication` | Replication agent configuration |
| `/etc/cloudservices` | Third-party integration credentials |
| `/libs/granite/security` | Security API endpoints |
| `/apps`, `/libs` | Source code paths |

Configure explicit Dispatcher `/filter` rules:

```apache
# Allow only known safe paths
/filter {
    /0001 { /type "deny"  /url "*" }
    /0002 { /type "allow" /url "/content/*" }
    /0003 { /type "allow" /url "/etc.clientlibs/*" }
    /0004 { /type "allow" /url "/libs/wcm/core/content/siteadmin*" }
    # ... add additional allows for required paths
}
```

---

## 7. Error Page Security

Customise AEM error pages to avoid leaking Sling stack traces and internal path information:

```
# Overlay target
/libs/sling/servlet/errorhandler/

# Custom pages
/apps/sling/servlet/errorhandler/404.html
/apps/sling/servlet/errorhandler/500.html
```

A production 500 error page must display only a user-friendly message — never the exception message, stack trace, or repository path.

---

## 8. Security Checklist Summary

| Item | Status indicator |
|------|-----------------|
| HTL auto-escaping used for all output | ✅ Enforced by using HTL |
| XSSAPI used in all Java-generated HTML | Must audit each servlet/service |
| Sling Referrer Filter `allow.empty=false` | Verify via `/system/console/configMgr` |
| CSRF token submitted on all AJAX POSTs | Must audit all custom JS |
| No `getAdministrativeResourceResolver()` calls | Must audit Java code |
| Service users have minimum ACLs | Must review service user ACL nodes |
| Secrets stored via CryptoSupport, not in config | Must audit `.cfg.json` files |
| All admin paths blocked in Dispatcher `/filter` | Must audit `dispatcher.any` |
| Custom error pages hide stack traces | Must verify 404/500 responses |
| Cloud Service ACLs reviewed | Must review `/etc/cloudservices/` |

---

## 9. Related Documents

- [[JAVA-PATTERNS]]: Service user resolver, session lifecycle.
- [[FRONTEND-STANDARDS]]: HTL context-aware escaping, XSSAPI in templates.
- [[CONTENT-REPOSITORY]]: ACL design, JCR session handling.
- [[OVERVIEW]]: Overlay pattern, error page customisation.
- [[../aem/AUTH]]: Adobe IMS authentication, service user mapping.
- [[../aem/TROUBLESHOOTING]]: Dispatcher bypass debugging.
