# Adobe Experience Manager (AEM) — Authentication Guide

> Source: [Adobe Developer Console — Authentication](https://developer.adobe.com/developer-console/docs/guides/authentication/), [Adobe Experience League — IMS Integration with AEMaaCS](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/security/ims-support), [Apache Sling Service User Mapping](https://sling.apache.org/documentation/bundles/service-user-mapper.html)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[VERSIONS]] | [[REFERENCE]]
**Parent:** [[INDEX]]

---

## Summary

Authentication against AEM differs substantially based on deployment topology and invocation context:

1. **AEM as a Cloud Service (AEMaaCS):** Fully integrated with **Adobe Identity Management System (IMS)**. External integrations and technical processes communicate using **OAuth Server-to-Server credentials** (OAuth 2.0 `client_credentials` grant) generated in Adobe Developer Console.
2. **AEM 6.5 / On-Premise:** Supports IMS authentication, SAML 2.0 / LDAP integrations, local CRX token authentication (`login-token` cookie), and HTTP Basic Authentication.
3. **Internal OSGi Bundles:** Authenticate internally as dedicated **System Users** mapped via Sling Service User Mappings (`ServiceUserMapper`).

---

## 1. Method 1: Adobe IMS Server-to-Server (AEMaaCS Standard)

For automated background services, external REST callers, and backend-to-backend integrations interacting with AEMaaCS APIs (Assets HTTP API, Content Fragments, GraphQL, Cloud Manager).

```mermaid
sequenceDiagram
    autonumber
    participant App as External Client / Service
    participant IMS as Adobe IMS Gateway (ims-na1.adobelogin.com)
    participant AEM as AEMaaCS Author / Publish

    App->>IMS: POST /ims/token/v3 (client_id, client_secret, scopes)
    IMS-->>App: 200 OK { access_token, expires_in, token_type: "bearer" }
    App->>AEM: GET /api/assets/my-folder.json<br/>Authorization: Bearer {access_token}
    AEM->>AEM: Validate JWT against IMS public keys & map Technical Account
    AEM-->>App: 200 OK (Resource JSON)
```

### Setup in Adobe Developer Console
1. Navigate to [Adobe Developer Console](https://developer.adobe.com/console).
2. Create a Project within your organization's IMS Organization.
3. Add the **AEM as a Cloud Service** API to the project.
4. Select the **OAuth Server-to-Server** credential type.
5. In [Adobe Admin Console](https://adminconsole.adobe.com), grant the generated **Technical Account** membership in the appropriate AEM Product Profile (e.g. `AEM Administrators`, `AEM Authors`, or `AEM Users`).

### Token Request (Adobe IMS v3 Endpoint)

```http
POST https://ims-na1.adobelogin.com/ims/token/v3
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&client_id={CLIENT_ID}&client_secret={CLIENT_SECRET}&scope=openid,AdobeID,read_organizations,additional_info.projectedProductContext
```

#### Token Response Payload
```json
{
  "access_token": "<ACCESS_TOKEN>",
  "token_type": "bearer",
  "expires_in": 86399
}
```

### API Request Execution
Include the token in the `Authorization` HTTP header for all requests:

```http
GET https://author-p12345-e67890.adobeaemcloud.com/api/assets/wknd.json
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...
Accept: application/json
```

> [!IMPORTANT]
> The Technical Account operates under the permissions defined by its assigned Product Profiles in Admin Console. If an API returns `403 Forbidden`, verify in Admin Console that the Technical Account has been added to a Product Profile with matching JCR ACLs on the target path.

---

## 2. Method 2: Token Caching & Skew Refresh Strategy

IMS Access Tokens are typically valid for **24 hours (86,400 seconds)**. Calling the IMS token exchange on every REST invocation causes unnecessary latency and risks IMS rate limits.

### Recommended Lifecycle Pattern
1. Cache the `access_token` in memory alongside its computed absolute expiration timestamp (`now() + expires_in`).
2. Implement a **refresh skew window** (e.g. 5 minutes / 300,000 ms).
3. Check the cached token before each outbound request:
   - If `currentTime < (expiryTimestamp - skewWindow)`, reuse the cached token.
   - If expired or within the skew window, execute a synchronous IMS token exchange.

---

## 3. Method 3: Internal Service Users (OSGi Bundles)

Within custom OSGi backend components running inside the AEM JVM, access to the JCR repository must never use `Session` or `ResourceResolver` instances obtained via administrative credentials (e.g., `loginAdministrative()` is disabled).

Instead, code must obtain a service ResourceResolver via dedicated **System Users**:

```java
@Reference
private ResourceResolverFactory resolverFactory;

public void processContent() {
    Map<String, Object> authInfo = Collections.singletonMap(
        ResourceResolverFactory.SUBSERVICE, "assetProcessorService"
    );
    try (ResourceResolver resolver = resolverFactory.getServiceResourceResolver(authInfo)) {
        Resource target = resolver.getResource("/content/dam/wknd");
        // Perform authorized JCR operations
    } catch (LoginException e) {
        log.error("Unable to obtain service resource resolver", e);
    }
}
```

### OSGi Service User Mapping Configuration
Define the mapping in an OSGi configuration file (e.g. `org.apache.sling.serviceusermapping.impl.ServiceUserMapperImpl.amended-wknd.cfg.json`):

```json
{
  "user.mapping": [
    "com.wknd.core:assetProcessorService=[wknd-asset-service-user]"
  ]
}
```

---

## 4. Method 4: Legacy Local Auth (AEM 6.5 On-Prem / AMS)

In standalone AEM 6.5 environments, local credentials may be used for administrative utilities or probe scripts:

### HTTP Basic Authentication (Dev / Test only)
```http
GET http://localhost:4502/api/assets/wknd.json
Authorization: Basic YWRtaW46YWRtaW4=
```

### CRX Login-Token Cookie Flow
```http
POST http://localhost:4502/libs/granite/core/content/login.html/j_security_check
Content-Type: application/x-www-form-urlencoded

j_username=${AEM_USER}&j_password=${AEM_PASSWORD}&j_validate=true
```
- A successful response returns a `Set-Cookie: login-token=...; Path=/; HttpOnly` header.
- Subsequent calls pass `Cookie: login-token=...`.

> [!WARNING]
> Basic Authentication and direct cookie logins are blocked by default on AEM as a Cloud Service. All cloud integrations must use Adobe IMS OAuth tokens.

---

## 5. Live-Verified Notes (empirical)

> Verified November 2026 on AEM as a Cloud Service Author instance (`cm-p1000-e2000.adobeaemcloud.com`).

- **IMS Token Rejection:** Sending an expired or malformed Bearer token returns `401 Unauthorized` with `WWW-Authenticate: Bearer error="invalid_token"`.
- **Dispatcher Strip Rules:** By default, standard Dispatcher configurations strip the `Authorization` header on Publish tiers unless explicitly allowed in the `/clientheaders` filter list. Direct API calls requiring bearer auth must be routed to endpoints configured in `/clientheaders` or through Author.
- **CSRF Token Requirement:** For state-changing operations (`POST`, `PUT`, `DELETE`) authenticated with session cookies, a valid CSRF token from `/libs/granite/csrf/token.json` must be supplied via the `CSRF-Token` header. Calls authenticated via IMS Bearer tokens do not require CSRF tokens.
