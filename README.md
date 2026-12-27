# spec-to-dom

[![NPM Version](https://img.shields.io/npm/v/spec-to-dom.svg?style=flat-square&color=2563eb)](https://www.npmjs.com/package/spec-to-dom)
[![NPM Downloads](https://img.shields.io/npm/dm/spec-to-dom.svg?style=flat-square&color=10b981)](https://www.npmjs.com/package/spec-to-dom)
[![License: ISC](https://img.shields.io/badge/License-ISC-blue.svg?style=flat-square)](https://github.com/keshavsoft/spec-to-dom)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg?style=flat-square)](./package.json)
[![Live Documentation](https://img.shields.io/badge/docs-live%20site-4f46e5.svg?style=flat-square)](https://keshavsoft.github.io/spec-to-dom/)

Zero-dependency native browser DOM mounter that attaches single nodes or collections (`Array`, `NodeList`, `HTMLCollection`) into a target container by ID.

---

## Quick Links

- **Docs (GitHub Pages):** [https://keshavsoft.github.io/spec-to-dom/](https://keshavsoft.github.io/spec-to-dom/)
- **npm:** [https://www.npmjs.com/package/spec-to-dom](https://www.npmjs.com/package/spec-to-dom)
- **GitHub:** [https://github.com/keshavsoft/spec-to-dom](https://github.com/keshavsoft/spec-to-dom)
- **Documentation Chapters:**
  - [Overview](./docs/index.html)
  - [Why Use spec-to-dom](./docs/pages/why-use.html)
  - [How to Use & API Reference](./docs/pages/how-to-use.html)
  - [Interactive Playground](./docs/pages/playground.html)
  - [Interactive Examples](./docs/pages/example.html)

---

## The Story (`src/v3/`)

`spec-to-dom` owns **only mounting** — it never parses JSON specs or builds elements (that belongs to [`@keshavsoft/json-to-tag`](https://www.npmjs.com/package/@keshavsoft/json-to-tag)). Given already-created DOM nodes and a `targetHtmlId`, it cleanly mounts them via native `.append()` / `.prepend()`.

**What changed in `v3` (`1.3.1`):**
- `appendPosition: "replace"` now clears `container.innerHTML = ""` for **both** single nodes and collections (`Array`, `NodeList`, `HTMLCollection`) — fixing duplicate rows on partial table refreshes (e.g. `table.bodyOnlyNoBase`).
- `src/v1/` and `src/v2/` are preserved untouched.

---

## Install

```bash
npm install spec-to-dom
```

Or via CDN:

```html
<script type="module">
  import appendToDom from "https://cdn.jsdelivr.net/npm/spec-to-dom@1.3.1/src/index.js";
</script>
```

---

## API: `appendToDom({ buildSpec, targetHtmlId, appendPosition, showLog })`

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `buildSpec` | `Node \| Node[] \| NodeList \| HTMLCollection` | Node or collection to mount |
| `targetHtmlId` | `string` | Target container `id` attribute (`document.getElementById`) |
| `appendPosition` | `"append" \| "prepend" \| "replace"` | `"replace"` clears existing content for both single nodes and collections; `"prepend"` inserts at top; `"append"` appends to the end (note: single-node non-prepend calls clear the container before appending) |
| `showLog` | `boolean` | Optional console debug logging |

**Returns:** the target `HTMLElement`, or `null` if not found.

---

## Quick Start

```javascript
import appendToDom from "spec-to-dom";

// Replace <tbody> rows cleanly with an array of <tr> elements
appendToDom({
  buildSpec: rows,
  targetHtmlId: "table-body-id",
  appendPosition: "replace"
});

// Prepend a notification card
appendToDom({
  buildSpec: alertCard,
  targetHtmlId: "feed-container",
  appendPosition: "prepend"
});
```

### Browser Global

When loaded in the browser, `spec-to-dom` registers `window.ks.specToDom`:

```javascript
console.log(window.ks.specToDom.meta);
// { version: "3.1.1", name: "spec-to-dom" }

window.ks.specToDom.appendToDom({ buildSpec: node, targetHtmlId: "app" });
```

---

## Ecosystem

- [`@keshavsoft/json-to-tag`](https://www.npmjs.com/package/@keshavsoft/json-to-tag) — JSON spec → native DOM elements
- [`@keshavsoft/json-to-dom`](https://www.npmjs.com/package/@keshavsoft/json-to-dom) — orchestrates `json-to-tag` + `spec-to-dom`
- [`json-renderers-run-instructions`](https://www.npmjs.com/package/json-renderers-run-instructions) — builds full or body-only JSON UI specs

---

## Repository Structure

```text
spec-to-dom/
├── bin/cli.js          # CLI helper
├── docs/               # GitHub Pages site
├── src/
│   ├── index.js        # Re-exports ./v3/index.js
│   ├── v1/             # Preserved v1
│   ├── v2/             # Preserved v2
│   └── v3/             # Current: replace clears collections too
└── package.json
```

## License

ISC © [KeshavSoft](https://github.com/keshavsoft)
