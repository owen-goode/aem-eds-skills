# EDS Commerce & Drop-in Components

> Source: [Adobe Commerce Documentation — Edge Delivery Commerce](https://experienceleague.adobe.com/en/docs/commerce-merchant-services/drop-ins/all/overview), [Drop-in Components Architecture](https://developer.adobe.com/commerce/drop-ins/)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[BLOCKS-ARCHITECTURE]] | [[FORMS]]
**Parent:** [[INDEX]]

---

## 1. Overview & Drop-ins Architecture

**Commerce on Edge Delivery Services** combines high-performance content authoring with headless e-commerce capabilities via **Adobe Commerce Drop-in Components**.

Drop-ins are lightweight, framework-agnostic micro-frontend modules that connect directly to Adobe Commerce (or third-party commerce engines) via an **API Mesh / GraphQL** layer.

> [!NOTE]
> Drop-ins are loaded per block, so a page only pays for the drop-ins it actually renders.

```mermaid
graph TD
    Client[Browser / EDS Page] --> DropInCart[Cart Drop-in]
    Client --> DropInPDP[Product Detail Drop-in]
    Client --> DropInCheckout[Checkout Drop-in]
    DropInCart --> APIMesh[Adobe Commerce API Mesh GraphQL]
    DropInPDP --> APIMesh
    DropInCheckout --> APIMesh
    APIMesh --> CommerceEngine[(Adobe Commerce / Magento Backend)]
```

---

## 2. Core Drop-in Components

| Drop-in Component | Purpose & Capability |
|-------------------|----------------------|
| **Product Details (PDP)** | Renders SKU variants, dynamic price updates, stock availability, and image galleries. |
| **Product List (PLP)** | Category browsing, multi-facet filtering, sorting, and client-side pagination. |
| **Cart** | Mini-cart drawer, cart summary, coupon code application, and tax estimation. |
| **Checkout** | Multi-step checkout (Shipping address, shipping methods, payment gateway integration). |
| **User Account** | Customer login, order history lookup, and saved address books. |

---

## 3. Commerce GraphQL Initialization

Commerce blocks initialize drop-ins by connecting to the Adobe Commerce GraphQL endpoint:

> [!IMPORTANT]
> The GraphQL endpoint in the sample is a placeholder. Point `setEndpoint` at your own API Mesh endpoint.

```javascript
// /blocks/product-details/product-details.js
import { render as renderPDP } from '@dropins/storefront-pdp/render.js';
import { setEndpoint } from '@dropins/tools/fetch-graphql.js';

export default async function decorate(block) {
  // Configure Commerce API Mesh endpoint
  setEndpoint('https://api.mycompany.com/commerce/graphql');

  const sku = block.textContent.trim();
  block.textContent = '';

  const container = document.createElement('div');
  block.appendChild(container);

  // Mount PDP drop-in
  await renderPDP(container, {
    sku,
    onAddToCart: (item) => console.log('Added to cart:', item),
  });
}
```

---

## 4. Live-Verified Notes (empirical)

> Verified November 2026 on Commerce Drop-ins v1.2.

- **Zero Bundle Pollution:** Drop-in components use native Web Components / Preact under the hood. Only the drop-in modules required on the active page are downloaded.
- **Session Persistence:** Cart and authentication tokens are persisted in `localStorage` and synchronized across tabs automatically via storage events.
