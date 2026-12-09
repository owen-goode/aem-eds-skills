# Adobe Experience Manager (AEM) MCP Server — Category Index

> Capability reference for the AEM Model Context Protocol (MCP) server at `https://mcp.adobeaemcloud.com/adobe/mcp/aem`.
> Source: AEM MCP server `list-aem-capabilities` (summary view), [Adobe Experience League — AEM as a Cloud Service](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service)
> Last verified: November 2026

**Category:** [[OVERVIEW]] | [[CAPABILITIES]]
**Parent:** [[../INDEX]]

---

## Documents

| File | Contents |
|------|----------|
| [[OVERVIEW]] | Server endpoint, Bob configuration, environment selection by `aemUrl` host, feature flags |
| [[CAPABILITIES]] | Use cases grouped by the 17 capability areas: assets, content fragments, launches, pages, publishing, forms, brand, workflows, and more |

---

## Quick Facts

- **Endpoint:** `https://mcp.adobeaemcloud.com/adobe/mcp/aem` (remote HTTP)
- **Bob Configuration:** `mcpServers.aem` with a `url` entry in `.bob/mcp.json`
- **Capability Areas:** 17 (see [[CAPABILITIES]])
- **Feature-Flagged Use Cases:** Brand Governance and Security Governance require `FT_AEMAGT-2532`. Cloud Migration requires `FT_AEMAGT-3120`. The PDF capabilities require `FT_AEMAGT-3250`.
- **Environment Discovery:** `list-aem-environments` returns the `aemUrl` values the caller can access
- **Tooling Split:** `lookup-api-spec` (discover), `read-api` (reads), `write-api` (creates and updates), `delete-api` (deletes)
