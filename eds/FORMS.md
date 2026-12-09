# EDS Forms — Spreadsheet-Based Form Authoring

> Source: [Adobe Edge Delivery Services — Forms Authoring](https://www.aem.live/docs/forms), [Spreadsheet Form Model](https://www.aem.live/docs/setup-forms)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[BLOCKS-ARCHITECTURE]] | [[COMMERCE]]
**Parent:** [[INDEX]]

---

## 1. Overview & Architecture

In Edge Delivery Services, interactive forms are authored entirely inside spreadsheets (Microsoft Excel or Google Sheets) named `form.xlsx`. The Helix pipeline compiles the spreadsheet into a structured JSON schema, which the client-side `form` block renders dynamically as accessible HTML5 form elements.

```mermaid
graph LR
    Sheet[form.xlsx Spreadsheet] --> Compiler[Helix Compiler]
    Compiler --> JSONSchema[form.json API Endpoint]
    JSONSchema --> FormBlock[form.js Client Block]
    FormBlock --> SubmitEndpoint[Submission Endpoint: App Builder / CRM / REST API]
```

---

## 2. Spreadsheet Form Schema (`form.xlsx`)

A spreadsheet form contains columns defining form fields, validation, and layout:

| Name | Type | Label | Placeholder | Mandatory | Options | Rules |
|------|------|-------|-------------|-----------|---------|-------|
| `firstName` | `text` | First Name | Enter your first name | `true` | | |
| `email` | `email` | Work Email | name@company.com | `true` | | |
| `country` | `select` | Country | Select country | `true` | `US, CA, UK, AU, DE` | |
| `interests` | `checkbox` | Topics of Interest | | `false` | `Travel, Adventure, Tech` | |
| `comments` | `textarea` | Additional Notes | How can we help? | `false` | | |
| `submit` | `submit` | Submit Request | | | | |

---

## 3. Supported Field Types

| Field Type | Rendered HTML Element | Behavior / Validation |
|------------|-----------------------|-----------------------|
| `text` | `<input type="text">` | Standard single-line text input. |
| `email` | `<input type="email">` | Native email pattern validation. |
| `number` | `<input type="number">` | Numeric inputs with min/max constraints. |
| `select` | `<select><option>...</select>` | Dropdown populated by comma-separated `Options`. |
| `radio` | `<input type="radio">` | Radio button group. |
| `checkbox` | `<input type="checkbox">` | Single checkbox or multi-select group. |
| `textarea` | `<textarea rows="4">` | Multi-line text field. |
| `file` | `<input type="file">` | File upload attachment. |
| `submit` | `<button type="submit">` | Form submission trigger button. |

> [!NOTE]
> Field `Options` are comma-separated, and `Mandatory` accepts `true` or `false`.

---

## 4. Form Submission Handling

Form blocks submit collected data via HTTP POST to a designated backend endpoint configured in the block arguments:

> [!WARNING]
> The sample serialises the form as JSON via `Object.fromEntries`, so `file` inputs are **not** transmitted as binaries. Use `multipart/form-data` for uploads.

```javascript
// /blocks/form/form.js
async function submitForm(formElement, submissionUrl) {
  const formData = new FormData(formElement);
  const payload = Object.fromEntries(formData.entries());

  const response = await fetch(submissionUrl, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload),
  });

  if (response.ok) {
    formElement.innerHTML = '<div class="form-success">Thank you! Your submission has been received.</div>';
  }
}
```

---

## 5. Live-Verified Notes (empirical)

> Verified November 2026 on Edge Delivery Services.

- **Sheet Name Requirement:** The active form definition sheet in `form.xlsx` must be named `form` or `default`.
- **CORS Requirements on Submission URL:** External submission endpoints (e.g. Adobe App Builder / Marketo / Salesforce endpoints) must return valid `Access-Control-Allow-Origin` headers matching the calling EDS domain.
