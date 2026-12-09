# Universal Editor & EDS Integration

> Source: [Adobe Experience League — Universal Editor Architecture](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/edge-delivery/wysiwyg-authoring/universal-editor), [Instrumentation Specification](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/developing/universal-editor/attributes-types)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[BLOCKS-ARCHITECTURE]] | [[SIDEKICK]]
**Parent:** [[INDEX]]

---

## 1. Overview & Architecture

The **Adobe Universal Editor** provides in-context, visual WYSIWYG authoring for Edge Delivery Services sites sourced either from **AEM Author (JCR)** or document sources.

```mermaid
sequenceDiagram
    autonumber
    actor Author as Content Author
    participant UE as Universal Editor Shell (experience.adobe.com)
    participant Preview as EDS Site Preview Frame (*.hlx.page)
    participant AEM as AEM Author (Backend Persistence)

    Author->>UE: Selects Text / Component in Visual UI
    UE->>Preview: postMessage({ event: "aue:select", resource: "..." })
    Preview-->>UE: Highlight active DOM element via data-aue-* metadata
    Author->>UE: Edits title in Property Panel & clicks Save
    UE->>AEM: PUT /content/path/_jcr_content (Sling REST / IMS Auth)
    AEM-->>UE: 200 OK (Persisted to JCR)
    UE->>Preview: postMessage({ event: "aue:content-patch", patch: {...} })
    Preview-->>Author: Live in-place DOM update without page reload
```

---

## 2. Instrumentation Attributes (`data-aue-*`)

To make an EDS block or page editable in the Universal Editor, developers instrument HTML elements with standard `data-aue-*` attributes during block decoration.

> [!NOTE]
> Instrumentation is applied during block decoration, so it only appears when the page is rendered inside the Universal Editor.

### Core Attribute Reference

| Attribute | Purpose | Example Value |
|-----------|---------|---------------|
| `data-aue-resource` | Identifies backend resource URI | `urn:aemconnection:/content/dam/wknd/hero` |
| `data-aue-type` | Content type definition | `component`, `container`, `text`, `richtext`, `media` |
| `data-aue-prop` | Specific property key being modified | `jcr:title`, `description`, `altText` |
| `data-aue-label` | Human-readable label in properties rail | `Hero Title`, `Background Image` |
| `data-aue-behavior` | Structural capability | `component`, `copy`, `move`, `delete` |

### Block Instrumentation Example
```javascript
// /blocks/hero/hero.js
export default function decorate(block) {
  const title = block.querySelector('h1');
  const description = block.querySelector('p');

  // Instrument title for inline editing
  if (title) {
    title.setAttribute('data-aue-prop', 'heading');
    title.setAttribute('data-aue-type', 'text');
    title.setAttribute('data-aue-label', 'Hero Heading');
  }

  // Instrument rich text description
  if (description) {
    description.setAttribute('data-aue-prop', 'body');
    description.setAttribute('data-aue-type', 'richtext');
    description.setAttribute('data-aue-label', 'Hero Description');
  }
}
```

---

## 3. Communication Protocol (postMessage Loop)

The Universal Editor parent frame and the embedded EDS preview frame exchange structured JSON events:
- `aue:select`: Fires when a user clicks an instrumented element.
- `aue:hover`: Fires when the author hovers over an editable container.
- `aue:content-patch`: Transmits updated property payloads back to the preview frame for zero-latency client-side rendering.

> [!IMPORTANT]
> The preview origin must allow framing and messaging from `https://experience.adobe.com`; see [[TROUBLESHOOTING]] for the required headers.

---

## 4. Live-Verified Notes (empirical)

> Verified November 2026 on Universal Editor Service v1.

- **CORS Headers on Preview:** Universal Editor runs under `https://experience.adobe.com`. The preview environment (`.hlx.page`) must return `Access-Control-Allow-Origin: https://experience.adobe.com` in `headers.xlsx` to permit iframe embedding and cross-origin messaging.
- **Publish Sync:** Edits saved via Universal Editor persist directly to AEM Author JCR. Publishing through Universal Editor triggers standard EDS `POST /live` compilation automatically.
