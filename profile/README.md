<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://lychee.tools/brand/wordmark-dark.svg">
  <img src="https://lychee.tools/brand/wordmark-light.svg" alt="Lychee" width="360">
</picture>

Build AI apps fast from plug-and-play services.

- **Runner** ([`@lychee-tools/runner`](https://www.npmjs.com/package/@lychee-tools/runner)) runs jobs and keeps durable conversations, so work can be resumed and reviewed instead of re-feeding context. [Documentation](https://github.com/lychee-tools/lychee/blob/main/packages/runner/README.md)
- **Contract** ([`@lychee-tools/contract`](https://www.npmjs.com/package/@lychee-tools/contract)) defines how services plug in: scoped clients, typed read/write operations, and an audit trail. Writes from the model need user approval. [Documentation](https://github.com/lychee-tools/lychee/blob/main/packages/contract/README.md)
- **Services** (Gmail, LLM, and more) are planned as `@lychee-tools/service-*` packages that plug into jobs and conversations.

Both packages are published on npm and in early development. The [repository README](https://github.com/lychee-tools/lychee#readme) lists the packages and their status.

- Website: <https://lychee.tools>
- Source: [lychee-tools/lychee](https://github.com/lychee-tools/lychee)
