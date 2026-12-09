# Adobe Edge Delivery Services (EDS) — Architecture & Overview

> Source: [Adobe Experience League — Edge Delivery Services Overview](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/edge-delivery/overview), [Edge Delivery Architecture](https://www.aem.live/docs/)
> Last verified: November 2026

**Category:** [[INDEX]] | [[AUTH]] | [[ADMIN-API]] | [[BLOCKS-ARCHITECTURE]]
**Parent:** [[INDEX]]

---

## 1. High-Level Architecture

**Adobe Edge Delivery Services (EDS)** (formerly Project Helix / Franklin) is a next-generation web publishing platform engineered to deliver near-instant page load speeds and achieve strict **100/100 Google Lighthouse / Core Web Vitals** scores.

Instead of heavy server-side rendering (SSR) frameworks or slow single-page application hydration, EDS combines:
1. **Document-Based Authoring:** Authoring directly in Microsoft Word / SharePoint or Google Docs / Drive, or through AEM Author via the Universal Editor.
2. **Serverless Edge Pipeline:** An edge processing engine that converts source documents into clean semantic HTML on the fly.
3. **Decentralized Edge CDN:** Global edge delivery (Fastly / Cloudflare) serving pre-rendered semantic HTML and minimal, zero-blocking ES6 JavaScript blocks.

```mermaid
graph TD
    Author([Author / Marketer]) --> Docs[Document Source: Google Drive / SharePoint / Word]
    Author -. Universal Editor .-> AEMAuthor[AEM Author Instance]
    AEMAuthor --> AdminAPI[EDS Admin API admin.hlx.page]
    Docs --> Sidekick[AEM Sidekick Extension]
    Sidekick --> AdminAPI
    AdminAPI --> Pipeline[Helix Processing & Markdown Engine]
    Pipeline --> CDNEdge[Global Edge CDN Fastly / Cloudflare]
    CDNEdge --> Preview[Preview Tier: *.hlx.page]
    CDNEdge --> Live[Live Tier: *.hlx.live]
    CDNEdge --> Prod[Production Custom Apex Domain]
    Prod --> Client([End User Browser])
```

---

## 2. Multi-Tier Domain Architecture

EDS organizes publishing environments across three distinct tiers:

| Tier | Host Pattern | Purpose & Access | Cache Model |
|------|--------------|------------------|-------------|
| **Preview Tier** | `https://{ref}--{repo}--{owner}.hlx.page/` | Internal preview of draft content. Accessible to authors via Sidekick. | Short TTL, invalidated on `POST /preview`. |
| **Live Tier** | `https://{ref}--{repo}--{owner}.hlx.live/` | Pre-production stage for published content. | Fastly Edge CDN, purged on `POST /live`. |
| **Production Tier** | `https://www.mycompany.com/` | Custom Apex/CNAME production domain pointed at the Edge CDN. | Global edge caching with Surrogate-Key instant invalidation. |

---

## 3. The 100 PageSpeed & Zero-Blocking Core Standard

Traditional CMS architectures suffer from heavy DOMs, excessive JavaScript bundles, and render-blocking scripts. EDS enforces architectural constraints:

$$\text{Total Blocking Time (TBT)} = 0\text{ ms} \quad \Big| \quad \text{Largest Contentful Paint (LCP)} < 1.0\text{ s} \quad \Big| \quad \text{Cumulative Layout Shift (CLS)} = 0$$

### Key Architectural Pillars
- **No Build Step Runtime:** ES6 modules loaded natively in the browser without Webpack/Vite bundlers at runtime.
- **Strict CSS & JS Isolation:** Each UI component (called a **Block**) lives in its own folder (`blocks/<block-name>/<block-name>.js` and `.css`) and is loaded asynchronously on demand only if present in the page DOM.
- **LCP Optimization:** Hero sections and primary above-the-fold images are decorated immediately in the **Eager** loading phase before secondary blocks.

> [!TIP]
> Keep the hero/LCP block lightweight so it can be decorated in the **Eager** phase; see [[BLOCKS-ARCHITECTURE]].

---

## 4. Content Flow & Publishing Pipeline

1. **Authoring:** An author writes text and creates tables in Google Docs or Word.
2. **Preview (Sidekick):** Author clicks *Preview* in Sidekick. The Admin API fetches the `.docx` / Google Doc via Microsoft Graph or Google Drive API, parses it to Markdown, compiles semantic HTML, and pushes it to `.hlx.page`.
3. **Publish (Sidekick):** Author clicks *Publish*. The Admin API publishes the snapshot to `.hlx.live` and purges the production Edge CDN cache tags.

> [!NOTE]
> Preview and Live are separate tiers. A document that has only been previewed is not visible on the production domain.

---

## 5. Related Documents

- [[AUTH]]: Admin API tokens, Microsoft Graph / Google Drive permissions, and Edge Auth.
- [[ADMIN-API]]: Reference for `/preview`, `/live`, `/status`, and `/code` endpoints.
- [[MOUNTPOINTS-CONFIG]]: `fstab.yaml`, `helix-query.yaml`, `redirects.xlsx`, and `headers.xlsx`.
- [[BLOCKS-ARCHITECTURE]]: Eager, Lazy, Delayed loading lifecycle and block decoration.
- [[UNIVERSAL-EDITOR]]: Instrumentation and WYSIWYG authoring on EDS.
- [[SIDEKICK]]: Sidekick browser extension configuration and plugins.
- [[../aem/OVERVIEW]]: Comparison with traditional AEMaaCS architecture.
