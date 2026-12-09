# AEM MCP Server — Overview & Configuration

> Source: AEM MCP server `list-aem-capabilities` output; [Using MCP with AEM as a Cloud Service](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/mcp-support/using-mcp-with-aem-as-a-cloud-service); [Using AEM MCP Server Cloud Migration Capabilities](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/migration-journey/cloud-migration-skill/using-cloud-migration-mcp); [Using the AEM Cloud Migration Skill](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/migration-journey/cloud-migration-skill/using-cloud-migration-skill)
> Last verified: November 2026
>
> Adobe last updated these pages on October 29, 2026.

**Category:** [[INDEX]] | [[CAPABILITIES]]
**Parent:** [[INDEX]]

---

## 1. Endpoint & Transport

The AEM MCP server is a remote MCP server reached over HTTP.

- **URL:** `https://mcp.adobeaemcloud.com/adobe/mcp/aem`
- **Bob Entry:** `url` only (no `command` or `args`)

```json
{
  "mcpServers": {
    "aem": {
      "url": "https://mcp.adobeaemcloud.com/adobe/mcp/aem"
    }
  }
}
```

> [!NOTE]
> The entry above sets no headers. If the endpoint requires credentials, reference them as `${env:NAME}` in `headers` and never write token values into the file.

---

## 2. Choosing the Right Product by `aemUrl`

The `aemUrl` host determines which AEM product a call targets. Several capability areas describe this distinction.

| `aemUrl` Host | Product | Capability Area |
|---------------|---------|-----------------|
| `da.live`, `admin.hlx.page`, `api.aem.live` | AEM Experience Workspace (document-based authoring) | Experience Workspace |
| `author-p<program>-e<env>.adobeaemcloud.com` | AEM Authoring (traditional or with Edge Delivery Services) | Assets, Content Fragments, Launches, Page Lifecycle, Page Content, Publishing, Sites, and others |

> [!WARNING]
> Do not send Experience Workspace (`da.live`) URLs to the traditional authoring capabilities, or the reverse.

---

## 3. Feature Flags

Some use cases are available only when the AEM environment has the listed feature flag enabled.

| Feature Flag | Capability Areas Affected |
|--------------|---------------------------|
| `FT_AEMAGT-2532` | Brand Governance (9 use cases), Security Governance (2 use cases) |
| `FT_AEMAGT-3120` | Cloud Migration (BPA Findings) |
| `FT_AEMAGT-3250` | PDF to Interactive Communication, PDF Field Overlays & Ground Truth |

---

## 4. Experimental Use Cases

The server marks some use cases as **Experimental**. These include Delete Folders, Delete Tag, Manage Folders, Manage Tags, Move Assets, Search Assets (Experimental), and Publish Assets. Treat their behavior as subject to change.

---

## 5. Server Categories

The AEM MCP Server groups its tools by category. Adobe's page lists the default and read/write behavior for each.

| Category | Description | On by Default | Read-Write | Read-Only |
|----------|-------------|---------------|------------|-----------|
| Content | CRUD for pages and content fragments, asset import and search (minimum AEM release 26309), asset upload, download, move, copy, delete, publish, unpublish, metadata, references, unused assets, and on-the-fly renditions with Dynamic Media | Yes | Yes (default) | Yes |
| Experience Governance | Evaluate text, images, and pages against brand governance rules, and list brand configurations and checks. Requires an agents trial or paid license | Yes, but see note | – | Yes (default) |
| Cloud Manager | Manage programs, environments, repositories, and pipelines, and trigger pipelines | Yes | Yes (default) | Yes |
| Cloud Migration | Fetch BPA findings from CAM by pattern or severity. See [CAPABILITIES](CAPABILITIES.md) section 14 | Yes | – | Yes (default) |

The AEM MCP Server is also used by the AEM Claude Connector and AEM ChatGPT Plugin.

> [!NOTE]
> An MCP server for AEM Guides as a Cloud Service also exists. It covers topics, maps, and baselines, and is outside this document.

To list the server's capabilities, ask the client `List AEM capabilities with the AEM MCP Server`. This lists high-level capabilities, not the raw tool list.

---

## 6. Supported Clients

Adobe supports these MCP client applications. Each user configures the client and signs in with an Adobe ID.

- **Chat:** Anthropic Claude, Microsoft 365 Copilot, OpenAI ChatGPT
- **Developer tools:** Claude Code, Augment Code, Cline, Cursor, GitHub Copilot (JetBrains, VS Code), Kiro, OpenAI Codex, Snowflake CoCo, Windsurf
- **Enterprise:** Amazon Quick, Microsoft Copilot Studio, Snowflake CoWork, Workfront Fusion

Adobe's guides cover Claude, ChatGPT, Cursor, JetBrains with GitHub Copilot, and Microsoft Copilot Studio. Some clients need Developer Mode before they accept remote servers.

> [!NOTE]
> Adobe states that the domain-specific MCP servers are deprecated. Use the AEM MCP Server only.

---

## 7. Access Control & Restrictions

- **Permissions:** Users authenticate with their Adobe ID through OAuth. MCP tools enforce the user's existing AEM permissions, so a user can only do what they could do manually in AEM.
- **Client allowlist:** All supported clients are allowed by default. Administrators can disable specific clients at the organization level.
- **Server restrictions:** Adobe support can disable the server or categories, or change read-write and read-only behavior by category. Restrictions apply at the organization level by default, or can be scoped to a program, environment, or environment type (RDE, dev, stage, prod). Send requests to `aemcs-mcp-feedback@adobe.com`.
- **Restriction inheritance:** The AEM MCP Server inherits restrictions set on the deprecated domain-specific servers.

### IP-Restricted Environments

If an environment restricts access by IP address, AEM MCP Server requests are blocked by default. Do not add MCP IP addresses to an allowlist. Adobe identifies these requests with the `clientService` property `adobe/aemmcp`. Add this rule to `cdn.yaml` and deploy it with a config pipeline:

```yaml
kind: "CDN"
version: "1"
data:
  trafficFilters:
    rules:
      - name: allow-aemmcp
        when: { reqProperty: clientService, equals: "adobe/aemmcp" }
        action: bypass
```

The `bypass` action exempts matching requests from traffic filter rules and Cloud Manager IP allowlists. It applies to all tiers and paths. The rule grants no extra permissions, because requests still run under the user's identity. All other traffic stays subject to your existing allowlists.

---

## 8. Setup & Authentication

1. Add the `aem` entry from section 1 to your IDE's or Bob's MCP configuration.
2. Save or activate the configuration so the client connects to the server.
3. When prompted, sign in with your Adobe ID. Authentication is interactive.
4. After sign-in, the client discovers the available tools.

> [!NOTE]
> Sign in with the Adobe ID that has access to your CAM projects. An authorization error usually means the account lacks CAM permissions.

> [!WARNING]
> The domain-specific endpoint `https://mcp.adobeaemcloud.com/adobe/mcp/cloud-migration` is deprecated. Replace it with `https://mcp.adobeaemcloud.com/adobe/mcp/aem`.

---

## 9. Troubleshooting

| Symptom | Action |
|---------|--------|
| Client cannot connect | Confirm the URL matches section 1 exactly, with no trailing slash. Restart the client after saving the configuration |
| Authentication fails | Sign in with the Adobe ID that has access to the CAM project |
| No BPA report found | Upload a BPA report to the CAM project. See [Using Best Practices Analyzer](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/migration-journey/cloud-migration-skill/using-cloud-migration-mcp) |

---

## 10. Write & Delete Guidance

- Calls that create, update, or publish content require a fresh read to obtain the ETag. The server's `write-api` tool enforces this.
- Publishing and deletion are immediate. Confirm the target before running these operations.
- Use `list-aem-environments` to find the `aemUrl` before calling content operations.
