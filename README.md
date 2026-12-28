# Custom Elements Manifest (CEM) Generator

`cem-generator` generates a [Custom Elements Manifest (CEM)](https://github.com/webcomponents/custom-elements-manifest) from your web component source. The manifest is a JSON description of your components' properties, attributes, events, slots, CSS custom properties, and shadow parts, and it is the input that documentation sites, editors, and framework tooling use to understand a component library.

You write the component and its JSDoc once. `cem-generator` derives the manifest from that source, so the public API and its documentation stay in sync without a second file to maintain.

It is a stable, production-ready alternative to `@custom-elements-manifest/analyzer`, built around a plugin system for framework-specific detection.

## Why use it

### For component authors

- **Write components, not metadata.** Properties, methods, attributes, events, and `customElements.define()` tag names are discovered from the code you already have.
- **Document in place.** Standard JSDoc and CEM tags (`@event`, `@slot`, `@cssprop`, `@csspart`, `@attr`, and others) become manifest documentation next to the API they describe.
- **Inheritance just works.** APIs inherited through multi-level superclass chains are included automatically. Use JSDoc omit tags to hide inherited members that are not part of a component's public surface.
- **Catch mistakes before publishing.** Generation validates the manifest, so broken declaration references and invalid public type exposure fail the build instead of reaching your docs or consumers.
- **Works with your existing TypeScript setup.** Your `tsconfig.json` (paths, `include`, `exclude`) is respected, so the generator sees your project the way the compiler does.
- **Works with your framework.** Vanilla `HTMLElement` components need no plugin. Lit, FAST, Stencil, Preact, Vue, Solid, Svelte, LWC, and Effect UI components are supported through opt-in plugins, and CSS-only element stylesheets are supported too.

### For consumers

- **Accurate editor support.** Tools that read the manifest, such as IDE autocomplete and linters, can show the real attributes, properties, events, and slots of a component.
- **Reliable documentation.** Docs generated from the manifest reflect the current code rather than a hand-written API page that drifted.
- **Predictable output.** Deterministic sorting keeps manifests stable, so changes show up as clean, reviewable diffs.
- **Typed integrations.** The manifest carries type information that downstream tools can use to generate framework wrappers and type definitions from one source of truth.

## Quick start

Requires Node.js 22.22.2, 24.15.0, or 26.0.0 or later.

The fastest route is the interactive CLI, which creates a config file and can install the plugins you need:

```sh
npx @wc-toolkit/cem-generator-cli init
cem generate
```

Or install the core package and use it programmatically:

```sh
npm install -D @wc-toolkit/cem-generator
```

```ts
import { generateCem } from "@wc-toolkit/cem-generator";

const manifest = generateCem();
```

Pass framework plugins to opt in to framework-specific detection:

```ts
import { generateCem } from "@wc-toolkit/cem-generator";
import { litPlugin } from "@wc-toolkit/cem-generator-lit";

const manifest = generateCem({
  plugins: [litPlugin()],
});
```

### Example

Given a vanilla component:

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

`generateCem()` produces a declaration for it (trimmed):

```json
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
```

## Integrations

- **CLI** (`@wc-toolkit/cem-generator-cli`): `cem init` sets up a project, and `cem generate` writes the manifest. The default output is `./custom-elements.json`. See the [CLI reference](packages/cli/README.md).
- **Build tools** (`@wc-toolkit/cem-generator-bundler`): Vite, Rollup, Rolldown, and Webpack plugins generate the manifest as part of your build.
- **Programmatic API** (`@wc-toolkit/cem-generator`): call `generateCem()` from scripts or custom tooling.

## Framework plugins

Vanilla detection is always on. Add a plugin when your components are authored using a library or framework:

| Framework | Package |
| --- | --- |
| Lit | `@wc-toolkit/cem-generator-lit` |
| FAST | `@wc-toolkit/cem-generator-fast` |
| Stencil | `@wc-toolkit/cem-generator-stencil` |
| Preact | `@wc-toolkit/cem-generator-preact` |
| Vue | `@wc-toolkit/cem-generator-vue` |
| Solid | `@wc-toolkit/cem-generator-solid` |
| Svelte | `@wc-toolkit/cem-generator-svelte` |
| LWC | `@wc-toolkit/cem-generator-lwc` |
| Effect UI | `@wc-toolkit/cem-generator-effect-ui` |

Plugins are independent packages, so a project installs only what it uses.

## Extending

Custom detection is a first-class use case. The pipeline has two extension points:

- **Detectors** run per file and return isolated fragments of the manifest. They do not depend on each other or share mutable state.
- **Annotators** run once after the manifest is assembled and may only add fields. They are the place for cross-cutting enrichment.

See the [plugin authoring guide](packages/docs/src/content/docs/plugins/creating-plugins.md) for the contracts and examples.

## Documentation

The full documentation site lives in `packages/docs`:

- [Overview and installation](packages/docs/src/content/docs/index.md)
- [Configuration](packages/docs/src/content/docs/guide/configuration.md)
- [Bundler integrations](packages/docs/src/content/docs/guide/bundler.md)
- [Programmatic API](packages/docs/src/content/docs/guide/programmatic-api.md)
- [Inheritance](packages/docs/src/content/docs/guide/features/inheritance.md) and [validation](packages/docs/src/content/docs/guide/features/validation.md)
- [Migrating from v1](packages/docs/src/content/docs/migration/v1.md)

Architecture and lifecycle are described in [`docs/architecture.md`](docs/architecture.md).

## Contributing

This is a pnpm monorepo. Install and build from the root:

```sh
pnpm install
pnpm build
```

Run the narrowest test suite that covers your change:

```sh
pnpm test:core
pnpm test:cli
pnpm test:bundler
pnpm test:plugins
pnpm docs:build
```

Run `pnpm test` for changes that span packages. Generated output such as `custom-elements.json`, `dist/`, and `examples/` manifests should be regenerated, not edited by hand.

Local demos:

- `pnpm example` generates the manifest for the fixture components in `examples/`.
- `pnpm demo:core` runs the vanilla-only demo; `pnpm demo:all` runs every package demo.
- `pnpm docs:dev` starts the documentation site locally.

Each package has its own README and, where applicable, its own `AGENTS.md` with more specific rules.

## License

MIT
