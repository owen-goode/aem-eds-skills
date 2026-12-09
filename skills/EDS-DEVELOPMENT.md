# Edge Delivery Services — Development Skills

> Source: `.bob/skills/plugins/aem/edge-delivery-services/skills/`, `.bob/skills/plugins/aem/edge-delivery-services-personalization/skills/`, `.bob/skills/plugins/aem/forms/edge-delivery-services/skills/`
> Last verified: November 2026

**Category:** [[INDEX]] | [[EDS-CONTENT-OPS]] | [[PROJECT-MANAGEMENT]]
**Parent:** [[INDEX]]

---

## 1. Blocks & Site Code

| Skill | Purpose |
|-------|---------|
| `building-blocks` | Block `decorate(block)`, block CSS and variants, `scripts.js` loading phases, images, fragments, LCP and performance fixes |
| `content-driven-development` | Content-first workflow for new blocks or changes to the authored structure |
| `content-modeling` | Decide what authors type for a block: table layout, variants, options, lists, forms |
| `ue-component-model` | Universal Editor component definitions, models, filters, and add-menu entries |
| `testing-blocks` | Unit and Playwright E2E tests for blocks, scripts, and styles |
| `code-review` | EDS-specific checks for pull requests, branches, and diffs |
| `aem-layout-view` | Keep block and site code editable in layout view for Experience Workspace projects |
| `aem-block-library` | Block library entries for Experience Workspace or the Sidekick Library |
| `block-collection-and-party` | Search Block Collection and Block Party for reference blocks and snippets |

---

## 2. Page Import & Migration

| Skill | Purpose |
|-------|---------|
| `page-import` | Import or migrate a single webpage from a URL into canonical EDS block format |
| `snowflake` | Convert AI-generated static HTML into an EDS page while preserving the design |
| `figma-to-content` | Turn a Figma frame into an EDS content page in Document Authoring |
| `migrate-header` | Rebuild an existing site's header as an EDS header block that matches the source |
| `brand-setup` | Apply brand colors, fonts, favicon, and logo from an existing site |
| `scrape-webpage` | Pipeline step: scrape and analyze a source page. Invoked by `page-import` |
| `identify-page-structure` | Pipeline step: identify section boundaries. Invoked by `page-import` |
| `page-decomposition` | Pipeline step: analyze content sequences per section. Invoked by `page-import` |
| `authoring-analysis` | Pipeline step: choose default content or blocks. Invoked by `page-import` |
| `generate-import-html` | Pipeline step: generate structured import HTML. Invoked by `page-import` |

---

## 3. Document Authoring & Content

| Skill | Purpose |
|-------|---------|
| `da-content` | HTML rules for pages authored in Experience Workspace / DA, and uploads to the DA Source API and Source Bus API |
| `da-auth` | Obtain, refresh, and troubleshoot Adobe IMS auth for `admin.da.live` and `api.aem.live` |
| `find-test-content` | Find real pages that use a block, for usage audits or regression tests |
| `preview-import` | Preview imported content on the local dev server |

---

## 4. Tooling & Site Setup

| Skill | Purpose |
|-------|---------|
| `aem-cli` | Local dev server (`aem up`), `aem content clone`, `aem import`, and `.env` configuration |
| `create-site` | Create a new EDS site from the boilerplate, choose a content store, and seed nav, footer, and homepage |
| `slicc-handoff` | Hand off a task to the SLICC browser agent or install a skill into SLICC |

---

## 5. Personalization

| Skill | Purpose |
|-------|---------|
| `personalize` | Personalize sections of DA pages with Section Metadata: rules, decision engine, A/B split, or Adobe Target. DA projects only |

---

## 6. Forms

| Skill | Purpose |
|-------|---------|
| `create-custom-component` | Create custom AEM Forms Edge Delivery Services (Form block) components in an `aem-boilerplate-forms` project |
