# Lychee

**Lychee** is an open-source toolkit for running LLM jobs and conversations with persistent history and dependency-injected services.

> **Coming soon.** Nothing is released yet.

- **Runner** runs jobs and keeps durable conversations, so work can be resumed and reviewed instead of re-feeding context.
- **Contract** defines how services plug in: scoped clients, typed read/write operations, and an audit trail. Writes from the model need user approval.
- **Services** (Gmail, LLM, and more) are injected into jobs and conversations.

Planned packages under the `@lychee-tools` npm scope: `@lychee-tools/runner`, `@lychee-tools/contract`, and `@lychee-tools/service-*`.

- Website: <https://lychee.tools>
- Source: [lychee-tools/lychee](https://github.com/lychee-tools/lychee)
