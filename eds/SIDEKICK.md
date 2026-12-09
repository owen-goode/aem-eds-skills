# AEM Sidekick — Configuration & Plugins

> Source: [Adobe Edge Delivery Services — AEM Sidekick Documentation](https://www.aem.live/docs/sidekick), [Sidekick Configuration Reference](https://www.aem.live/docs/setup-sidekick)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[ADMIN-API]] | [[UNIVERSAL-EDITOR]]
**Parent:** [[INDEX]]

---

## 1. Overview & Architecture

The **AEM Sidekick** is a browser extension and in-page toolbar that connects content authors working in Microsoft Word, Google Docs, or on live websites directly to the EDS Admin API.

```mermaid
graph LR
    User([Content Author in Word / Docs]) --> SidekickBar[Sidekick Extension]
    SidekickBar --> PreviewAction[1. Preview Button]
    SidekickBar --> PublishAction[2. Publish Button]
    SidekickBar --> CustomPlugin[3. Custom Tools / Plugins]
    PreviewAction --> AdminAPI[Admin API /preview]
    PublishAction --> AdminAPI[Admin API /live]
```

---

## 2. Configuration (`tools/sidekick/config.json`)

Sidekick behavior is customized via `tools/sidekick/config.json` in the code repository:

> [!NOTE]
> The config lives in the code repository. Setting `"override": true` on a plugin replaces the built-in action with the same `id`.

```json
{
  "project": "WKND Global Website",
  "host": "www.wknd.com",
  "plugins": [
    {
      "id": "publish",
      "title": "Publish Page",
      "override": true
    },
    {
      "id": "seo-checker",
      "title": "Validate SEO",
      "url": "https://tools.mycompany.com/seo-validator",
      "isPalette": true
    }
  ]
}
```

---

## 3. Built-In Actions Reference

| Action | Admin API Endpoint | Description |
|--------|--------------------|-------------|
| **Preview** | `POST /preview/...` | Compiles doc and opens `.hlx.page` preview in a new tab. |
| **Publish** | `POST /live/...` | Publishes active preview to `.hlx.live` and purges edge CDN caches. |
| **Delete** | `DELETE /live/...` | Deletes the page from preview and live environments. |
| **Switch Env** | — | Toggles between Word/Docs source, Preview (`.hlx.page`), and Production. |

> [!WARNING]
> **Publish** purges edge CDN caches and **Delete** removes the page from both preview and live. Use them deliberately.

---

## 4. Custom Plugin Architecture

Developers can create custom Sidekick plugins (such as automated translation triggers, accessibility checkers, or DAM asset pickers):

```javascript
// /tools/sidekick/plugins/asset-picker.js
export default function init(sidekick) {
  sidekick.addEventListener('custom:asset-picker', async () => {
    const selectedAsset = await openDamModal();
    navigator.clipboard.writeText(selectedAsset.url);
    sidekick.notify('Asset URL copied to clipboard!');
  });
}
```

---

## 5. Live-Verified Notes (empirical)

> Verified November 2026 on AEM Sidekick v2.

- **URL Mapping Resolution:** Sidekick resolves document source IDs automatically by checking the active browser tab against the `fstab.yaml` mountpoint definition.
- **Admin API Consent:** If an author encounters permission errors when clicking *Publish*, verify that the user's Microsoft 365 or Google Workspace account belongs to the authorized authoring group configured in Adobe Admin Console.
