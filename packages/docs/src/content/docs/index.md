---
title: Overview
description: Generate Custom Elements Manifests for component libraries quickly and extensibly.
---

`cem-generator` turns your web component source into a **Custom Elements Manifest (CEM)** — a machine-readable description of your components, properties, attributes, events, slots, and styling APIs.

It makes component-library development easier by automating the metadata work that is otherwise easy to miss or maintain by hand. The generated manifest can power documentation, editor autocomplete, validation, framework integrations, and generated type definitions from one source of truth.

You can start with the interactive CLI, use the programmatic API, or extend detection with framework plugins. JavaScript and TypeScript projects are supported.

## Get started

Set up a project interactively with the CLI:

```bash
npx @wc-toolkit/cem-generator-cli init
```

For the programmatic setup, framework plugins, and CLI options, see
[Installation](/installation/) and the [CLI](/guide/cli/) guide.

## Demo

Given a vanilla component like this:

```ts
/**
 * A simple toggle element.
 *
 * @event my-toggle - Fired when the element is toggled.
 */
export class MyElement extends HTMLElement {
  static get observedAttributes() {
    return ["disabled"];
  }

  /** Whether the element is disabled. */
  disabled = false;

  /** Toggles the element and notifies listeners. */
  toggle() {
    this.dispatchEvent(new Event("my-toggle"));
  }
}
customElements.define("my-element", MyElement);
```

`generateCem()` produces a manifest describing it (trimmed):

```json
{
  "schemaVersion": "2.1.0",
  "modules": [
    {
      "kind": "javascript-module",
      "path": "my-element.ts",
      "declarations": [
        {
          "kind": "class",
          "customElement": true,
          "name": "MyElement",
          "description": "A simple toggle element.",
          "tagName": "my-element",
          "members": [
            { "kind": "field", "name": "disabled", "type": { "text": "boolean" } },
            { "kind": "method", "name": "toggle" }
          ],
          "attributes": [{ "name": "disabled" }],
          "events": [{ "name": "my-toggle", "type": { "text": "Event" } }]
        }
      ],
      "exports": [
        {
          "kind": "custom-element-definition",
          "name": "my-element",
          "declaration": { "name": "MyElement", "module": "my-element.ts" }
        }
      ]
    }
  ]
}
```

## What it detects

Vanilla web components work out of the box — no plugin needed:

- classes extending `HTMLElement`, including `observedAttributes`, members, and `customElements.define()` tag names,
- events, slots, CSS properties and parts documented via JSDoc (`@event`/`@fires`, `@slot`, `@cssprop`, `@csspart`, …),
- inherited APIs, resolved automatically through the superclass chain.
