# EDS Blocks Architecture & Lifecycle

> Source: [Adobe Edge Delivery Services — Anatomy of a Project](https://www.aem.live/docs/anatomy), [Block Collection & Styling](https://www.aem.live/docs/block-collection)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[QUERY-INDEX]] | [[UNIVERSAL-EDITOR]]
**Parent:** [[INDEX]]

---

## 1. Overview & Block Isolation

In Edge Delivery Services, UI components are called **Blocks**. A block is a discrete JavaScript and CSS bundle responsible for transforming plain semantic HTML tables (rendered from Word / Google Docs) into interactive UI elements.

```text
/blocks/
├── hero/
│   ├── hero.js       # Exported decorate(block) function
│   └── hero.css      # Isolated component CSS
├── cards/
│   ├── cards.js
│   └── cards.css
└── carousel/
    ├── carousel.js
    └── carousel.css
```

---

## 2. The Three-Phase Loading Lifecycle

EDS splits page loading into three phases to guarantee zero Total Blocking Time (TBT) and fast Largest Contentful Paint (LCP):

```mermaid
sequenceDiagram
    autonumber
    actor Browser as User Browser
    participant Eager as 1. Eager Phase (loadEager)
    participant Lazy as 2. Lazy Phase (loadLazy)
    participant Delayed as 3. Delayed Phase (loadDelayed)

    Browser->>Eager: DOMContentLoaded / Initial HTML Parsed
    Eager->>Eager: Set LCP element priority & decorate Hero block
    Eager-->>Browser: Hero Rendered (LCP < 1.0s)
    
    Browser->>Lazy: Post-LCP / Background Execution
    Lazy->>Lazy: Decorate body blocks, loadHeader(), loadFooter(), load fonts
    Lazy-->>Browser: Full Interactive Page Complete (TBT = 0ms)

    Browser->>Delayed: 3 Seconds Idle or First User Interaction
    Delayed->>Delayed: Load Analytics, Adobe Launch, Marketing Tags, Tracking Pixels
```

### 1. Eager Phase (`loadEager`)
- Decorates the first visible block (typically Hero / Banner).
- Sets `fetchpriority="high"` and removes `loading="lazy"` on the LCP image.
- Inlines critical CSS for above-the-fold content.

### 2. Lazy Phase (`loadLazy`)
- Loads remaining blocks below the fold asynchronously.
- Fetches and decorates `header.js` and `footer.js`.
- Downloads web fonts and applies global typography styles.

### 3. Delayed Phase (`loadDelayed`)
- Executed strictly after a **3-second timeout** or on first user scroll/touch.
- Loads non-critical third-party trackers (Adobe Launch, Google Analytics, Hotjar, chat widgets) so third-party scripts cannot degrade Core Web Vitals.

> [!WARNING]
> Do not load analytics, tag managers or chat widgets in the Eager or Lazy phases. Doing so degrades LCP and TBT.

---

## 3. Block Structure & Decorate Function

Every block exports a default `decorate` function:

> [!NOTE]
> `decorate(block)` receives the DOM produced from the authored table (one child per row, one per cell) and rewrites it in place.

```javascript
// /blocks/hero/hero.js
export default function decorate(block) {
  // Extract table rows/cells produced by document compiler
  const [imageRow, textRow] = [...block.children];

  const picture = imageRow.querySelector('picture');
  const content = textRow.querySelector('div');

  // Restructure DOM cleanly
  const heroWrapper = document.createElement('div');
  heroWrapper.className = 'hero-content';
  heroWrapper.appendChild(content);

  block.textContent = '';
  if (picture) block.appendChild(picture);
  block.appendChild(heroWrapper);
}
```

---

## 4. Section Metadata & Variants

Authors apply styling and layout variations using **Section Metadata** tables in Word/Docs:

| Section Metadata | |
|---|---|
| **Style** | `dark`, `two-column`, `highlight` |
| **Background** | `https://.../bg.jpg` |

The compiler automatically applies these values as CSS classes on the parent `<div class="section dark two-column highlight">` wrapper.

---

## 5. Live-Verified Notes (empirical)

> Verified November 2026 on Edge Delivery Services.

- **No Framework Overheads:** EDS blocks use vanilla browser DOM APIs. Do not import React, Vue, or Angular runtimes into blocks; doing so degrades PageSpeed scores below the 100/100 threshold.
- **Dynamic Imports:** Helper utilities and heavy third-party libraries (e.g. video players, charts) should be loaded inside `decorate()` using `await import('./lib.js')` so they are only fetched on pages where that block actually exists.
