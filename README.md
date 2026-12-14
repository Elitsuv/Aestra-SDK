<h1 align="center">aestra-sdk</h1>

<p align="center">
  <strong>Official TypeScript &amp; Node.js SDK for <a href="https://github.com/Elitsuv/Aestra">Aestra</a>.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License" /></a>
  <img src="https://img.shields.io/badge/status-coming%20soon-orange.svg" alt="Status: Coming Soon" />
  <img src="https://img.shields.io/badge/typescript-5.x-3178c6.svg" alt="TypeScript 5.x" />
  <img src="https://img.shields.io/badge/node-18%2B-brightgreen.svg" alt="Node.js 18+" />
</p>

---

> **Coming Soon:** This SDK is currently in active development. The package and source code will be published shortly. In the meantime, see the core [Aestra](https://github.com/Elitsuv/Aestra) CLI and Python SDK.

`aestra-sdk` brings [Aestra](https://github.com/Elitsuv/Aestra)'s deterministic local judging, concurrent fuzzing, and kernel-level telemetry to TypeScript and JavaScript environments — built for Node.js tooling, CI pipelines, desktop wrappers, and editor extensions.

## Planned Scope

- **Typed Verdict & Telemetry Contracts**: Strict TypeScript definitions for execution verdicts, resource telemetry, batch test reports, and environment diagnostics.
- **Batch Judging & Fuzzing Workflows**: Programmatic interfaces for running local test suites, differential fuzzing, and counterexample minimization.
- **Cross-Runtime Compatibility**: Designed for Node.js 18+, Bun, Electron, and VS Code extensions with zero heavy runtime dependencies.
- **Process Safety & Cancellation**: Clean process lifecycle control and cancellation support for long-running local evaluations.

## Prerequisites

- **Aestra CLI (`v0.2.1+`)** installed locally
- **Node.js 18+** (or Bun 1.0+)

## Related

- **[Aestra](https://github.com/Elitsuv/Aestra)** — Core CLI, Rust POSIX sandbox, Windows kernel fallback, and Python SDK
- **[Aestra User Guide](https://github.com/Elitsuv/Aestra/blob/main/docs/USER_GUIDE.md)** — Setup, testcases, comparison modes, and fuzzing guide

## License

[MIT License](LICENSE)

This software is provided "as is", without warranties or conditions of any kind, as set out in the license.
