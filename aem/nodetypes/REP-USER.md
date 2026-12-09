# JCR Node Types: rep:User, rep:Group & rep:ACE

> Source: [Apache Jackrabbit Oak Security & User Management](https://jackrabbit.apache.org/oak/docs/security/user.html), [Adobe Experience League — User Administration & Security](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/security/home)
> Last verified: November 2026

**Category:** [[INDEX]] | [[../AUTH]] | [[../REFERENCE]]
**Parent:** [[INDEX]]

---

## 1. Structural Definition

AEM implements JCR 2.0 user management, role-based access control (RBAC), and Access Control Lists (ACLs) using Apache Jackrabbit Oak security node types stored under `/home/*`.

- **User Principal Type:** `rep:User` (stored under `/home/users/*`)
- **Group Principal Type:** `rep:Group` (stored under `/home/groups/*`)
- **Supertype:** `rep:Authorizable`
- **Access Control List Type:** `rep:ACL` containing `rep:GrantACE` / `rep:DenyACE`

```text
/home/users/w/wknd-author                  [rep:User]
├── profile                                [nt:unstructured] (givenName, familyName, email)
└── .tokens                                [rep:Unstructured] (Active login tokens)

/home/groups/w/wknd-editors                [rep:Group]
└── profile                                [nt:unstructured]

/content/dam/wknd/rep:policy               [rep:ACL] (Path Security Policy)
└── allow-wknd-editors                     [rep:GrantACE] (rep:principalName = "wknd-editors")
```

---

## 2. Core Properties Reference

### Properties on `rep:User` / `rep:Group`

| Property | JCR Type | Flags | Description |
|----------|----------|-------|-------------|
| `jcr:primaryType` | `Name` | `MANDATORY` | `rep:User` or `rep:Group`. |
| `rep:principalName` | `String` | `MANDATORY/INDEXED` | Unique authorization principal name. |
| `rep:authorizableId` | `String` | `MANDATORY/INDEXED` | User ID or group identifier. |
| `rep:members` | `WeakReference[]` | `OPTIONAL` | Array of member principal references (groups only). |
| `rep:disabled` | `String` | `OPTIONAL` | Reason string if account is deactivated. |

### Properties on Access Control Entries (`rep:GrantACE` / `rep:DenyACE`)

| Property | JCR Type | Flags | Description |
|----------|----------|-------|-------------|
| `rep:principalName` | `String` | `MANDATORY` | Principal name receiving permission. |
| `rep:privileges` | `Name[]` | `MANDATORY` | Array of privileges (`jcr:read`, `jcr:modifyProperties`, `jcr:addChildNodes`, `jcr:removeChildNodes`, `jcr:all`). |
| `rep:glob` | `String` | `OPTIONAL` | Path restriction wildcard pattern (e.g. `*/jcr:content*`). |

---

## 3. Sling User & ACL Management REST APIs

### Create a User via Sling User Management API

> [!IMPORTANT]
> The password in this example is a placeholder. Never send real credentials in plain form posts, and see [[../AUTH]] for the IMS-based authentication AEMaaCS expects.

```http
POST /libs/granite/security/post/authorizables
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

create_user=true
&authorizableId=jane.doe
&rep:password=${NEW_PASSWORD}
&profile/givenName=Jane
&profile/familyName=Doe
&profile/email=jane.doe@wknd.com
```

### Grant Permissions (ACL) on a JCR Path

> [!NOTE]
> Each `privilege@<name>=granted` field results in an entry under the path's `rep:policy` node (`rep:GrantACE`).

```http
POST /content/dam/wknd.modifyAce.html
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJSUzI1NiIsIn...

principalId=wknd-editors
&privilege@jcr:read=granted
&privilege@jcr:modifyProperties=granted
&privilege@jcr:addChildNodes=granted
```

---

## 4. Live-Verified Notes (empirical)

> Verified November 2026 on AEM as a Cloud Service.

- **IMS User Synchronization:** In AEMaaCS, human user accounts and enterprise groups are synchronized on-demand from Adobe Admin Console via IMS upon first login. Local user creation via `/libs/granite/security` is strictly used for System Users and testing fixtures.
- **Principal-Based Authorization:** In modern AEMaaCS OSGi services, use Principal-Based authorization policies (`rep:cugPolicy` / `rep:PrincipalPolicy`) stored directly under `/home/users/system/*` rather than attaching resource-based ACLs on `/content`.
