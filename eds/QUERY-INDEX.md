# EDS Query Indexing & query-index.json

> Source: [Adobe Edge Delivery Services — Indexing Content](https://www.aem.live/docs/indexing), [helix-query.yaml Specification](https://www.aem.live/docs/setup-indexing)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[MOUNTPOINTS-CONFIG]] | [[BLOCKS-ARCHITECTURE]]
**Parent:** [[INDEX]]

---

## 1. Overview & Architecture

Because Edge Delivery Services does not use a traditional relational database or backend search server, dynamic collections (e.g., article feeds, product lists, search filters) are powered by **Query Indexes**.

The Helix pipeline crawls published documents, extracts structured metadata, and compiles lightweight JSON index feeds at `/query-index.json`.

> [!NOTE]
> There is no search server: indexes are static JSON served from the edge, and all filtering and sorting happens client-side.

```mermaid
graph LR
    Documents[Word / Google Docs] --> Pipeline[Helix Indexer Engine]
    Config[helix-query.yaml] --> Pipeline
    Pipeline --> JSONFeed[query-index.json at Edge CDN]
    JSONFeed --> ClientBlock[Client-side UI Blocks: Cards / Search / Blog]
```

---

## 2. Configuration (`helix-query.yaml`)

Define index extraction rules in `helix-query.yaml` at the repository root:

```yaml
version: 1
indices:
  articles:
    target: /magazine-index.json
    include:
      - /en/magazine/**
    exclude:
      - /en/magazine/archive/**
    properties:
      title:
        select: head > meta[property="og:title"]
        value: attribute(el, 'content')
      description:
        select: head > meta[name="description"]
        value: attribute(el, 'content')
      image:
        select: head > meta[property="og:image"]
        value: attribute(el, 'content')
      date:
        select: head > meta[name="publication-date"]
        value: date(attribute(el, 'content'), 'yyyy-MM-dd')
      tags:
        select: head > meta[property="article:tag"]
        values: attribute(el, 'content')
```

---

## 3. Querying the Index in JavaScript Blocks

Client-side UI blocks (such as `cards.js` or `search.js`) fetch and filter the index feed directly:

```javascript
export default async function decorate(block) {
  const resp = await fetch('/magazine-index.json');
  const json = await resp.json();
  
  // Client-side filtering and sorting
  const activeArticles = json.data
    .filter((article) => !article.robots?.includes('noindex'))
    .sort((a, b) => new Date(b.date) - new Date(a.date))
    .slice(0, 6);

  const container = document.createElement('div');
  container.className = 'cards-grid';
  
  activeArticles.forEach((article) => {
    const card = document.createElement('div');
    card.className = 'card-item';
    card.innerHTML = `
      <img src="${article.image}" alt="${article.title}" loading="lazy" />
      <h3><a href="${article.path}">${article.title}</a></h3>
      <p>${article.description}</p>
      <span class="card-date">${article.date}</span>
    `;
    container.appendChild(card);
  });

  block.textContent = '';
  block.appendChild(container);
}
```

---

## 4. Multi-Sheet & Paginated Index Feeds

For repositories with thousands of records, indexes can be split into sheets or chunked:

> [!TIP]
> Extract only the fields needed for list and card rendering to keep each feed small.

- **Sheet Target:** `/query-index.json?sheet=articles` or `/query-index.json?sheet=products`.
- **Feed Schema:**
  ```json
  {
    "total": 142,
    "offset": 0,
    "limit": 142,
    "data": [
      {
        "path": "/en/magazine/western-australia",
        "title": "Western Australia Adventure",
        "date": "2026-11-10",
        "image": "/en/magazine/media_1234.png"
      }
    ]
  }
  ```

---

## 5. Live-Verified Notes (empirical)

> Verified November 2026 on Edge Delivery Services.

- **Auto-Reindexing on Publish:** Publishing a document via `POST /live` automatically updates its entry in `query-index.json` in real time.
- **Index Payload Size Budget:** Keep `query-index.json` files under **500 KB** compressed for optimal mobile Core Web Vitals. Extract only fields essential for list/card rendering.
