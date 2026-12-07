<a href="https://execkernel.org/"><img src="./execkernel-avatar.png" alt="ExecKernel" width="64" /></a>

# ExecKernel

**Define the flow. Control the execution.**

ExecKernel is an open-source PHP engine for guided processes and deterministic graph execution. Define nodes, transitions and rules; let the engine evaluate the available paths and preserve execution state while your application controls the interaction.

[Website](https://execkernel.org/) · [Documentation](https://docs.execkernel.org/) · [Showcase](https://showcase.execkernel.org/)

[Web en español](https://execkernel.org/es/) · [Documentación en español](https://docs.execkernel.org/es/) · [Showcase en español](https://showcase.execkernel.org/?lang=es)

## Components

| Component | Purpose | Distribution |
| --- | --- | --- |
| [ExecKernel](https://github.com/exec-kernel/execkernel) | Embeddable PHP graph execution engine, PHP SDK and CLI | [Packagist](https://packagist.org/packages/execkernel/execkernel) |
| [ExecKernel API](https://github.com/exec-kernel/execkernel-api) | Optional HTTP service with SQLite-backed sessions | [Packagist](https://packagist.org/packages/execkernel/execkernel-api) · [Docker Hub](https://hub.docker.com/u/execkernel) |
| [JavaScript SDK](https://github.com/exec-kernel/execkernel/tree/main/Application/sdk/js) | JavaScript and TypeScript client for the HTTP API | [npm](https://www.npmjs.com/package/@execkernel/sdk) |

## Get started

Embed the PHP engine in your application:

```bash
composer require execkernel/execkernel
```

Or connect a JavaScript or TypeScript application to an ExecKernel HTTP API instance:

```bash
npm install @execkernel/sdk
```

For remote execution, deploy the [HTTP API](https://github.com/exec-kernel/execkernel-api) using its documented configuration and published [Docker images](https://hub.docker.com/u/execkernel).

## Explore the engine

- Graphs, contextual and temporal rules, and explicit transitions.
- Execution state, session persistence, history and terminal outputs.
- Local PHP integration or remote integration through the HTTP API.
- Extension points, plugins, webhooks and developer tools.

The [interactive Showcase](https://showcase.execkernel.org/) includes twelve demos, from basic graph concepts to complete example applications.

## License and issues

The engine and SDKs are distributed under the MIT license. Report defects and discuss improvements in the [Core issues](https://github.com/exec-kernel/execkernel/issues) or [API issues](https://github.com/exec-kernel/execkernel-api/issues), depending on the component.
