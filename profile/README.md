<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GemMux/GemMux/main/assets/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/GemMux/GemMux/main/assets/logo-light.svg">
    <img alt="GemMux" src="https://raw.githubusercontent.com/GemMux/GemMux/main/assets/logo.png" width="96" height="96">
  </picture>

  # GemMux

  **Zero-CGO, Multi-Protocol, Bill-Shock-Proof API Gateway & Protocol Tooling for Google AI Studio and Google Cloud Vertex AI.**

  *专为 Google AI Studio 与 Google Cloud Vertex AI 打造的零 CGO 多协议防天价账单网关与原生协议工具链*

  [![License: Apache-2.0 / MIT](https://img.shields.io/badge/License-Apache--2.0%20%2F%20MIT-2563EB?style=flat-square)](https://github.com/GemMux/GemMux/blob/main/LICENSE)
  [![Docs](https://img.shields.io/badge/Docs-gemmux.ellery.me-06B6D4?style=flat-square)](https://gemmux.ellery.me)

  [Documentation (gemmux.ellery.me)](https://gemmux.ellery.me) · [简体中文文档](https://gemmux.ellery.me/zh/) · [Main Repository](https://github.com/GemMux/GemMux) · [English README](https://github.com/GemMux/GemMux/blob/main/README.md) · [简体中文 README](https://github.com/GemMux/GemMux/blob/main/README.zh-CN.md) · [Changelog](https://github.com/GemMux/GemMux/blob/main/CHANGELOG.md) · [Contributing](https://github.com/GemMux/.github/blob/main/CONTRIBUTING.md)
</div>

---

## What Is GemMux?

**GemMux** focuses 100% on official **Google AI Studio** and **Google Cloud Vertex AI** infrastructure—eliminating the cache-breaking JSON re-serialization, stateful `404` polling failures, missing Vertex GCS `mimeType` errors, and concurrent budget overruns common in generic multi-vendor relays:

1. **Zero-Parse Fast-Path & 95% Prefix Cache Preservation** — Clean root-domain native routes for `google-genai` SDKs and Google's official `gemini-api` CLI (`--server-url`) stream unmodified bytes past the JSON parser whenever no overrides, virtual files, or mutating WASM plugins apply.
2. **Smart Dual-Mode OpenAI & Anthropic Bridges** — Passes `/v1/chat/completions`, `/v1/embeddings`, and `/v1/images/*` straight to Google's official `/v1beta/openai/*` cloud layer by default, seamlessly switching to [`GemMux/cpa-translator`](https://github.com/GemMux/cpa-translator) for virtual files, overrides, `/v1/responses`, and `/v1/messages`.
3. **55-Day Stateful Affinity & Bill-Shock-Proof Deposits** — Sharded Memory-LRU + SQLite WAL (or optional PostgreSQL + Redis Lua) pins Interactions, background Deep Research jobs, Context Caches, Batches, Agents, Voices, FileSearchStores, Operations, and Webhooks to their originating project, enforces strict `thoughtSignature` family isolation (`AI Studio <-> Vertex AI` forbidden), and pairs lock-free fixed-tier concurrency deposits with passive `429` RPM / Pacific-Midnight RPD recovery.
4. **First-Class Audio, Files, Dual-Gen Live & WASM Plugins** — Strictly locked `verbatim` Whisper/TTS, hardened Store-and-Forward Files with 4 KB magic-byte sniffing and 48 h multi-region GCS GC, dual-generation Live WebSockets (`WSS /v1beta/interactions/live` + `BidiGenerateContent`) with 15 s spend pulses and unexpected-disconnect `interaction.complete` stop-loss, plus a zero-CGO `wazero` WASM plugin sandbox.

---

## Core Architecture Layers

| Layer | Repository / Packages | License | Responsibility |
| :--- | :--- | :--- | :--- |
| **Gateway Core & Console** | [`GemMux/GemMux`](https://github.com/GemMux/GemMux) (`cmd/gemmux`, `pkg/server`, `internal/*`, `web/`, `desktop/`) | `Apache-2.0` | Zero-CGO HTTP/WS gateway, SQLite WAL / PostgreSQL ledger & Redis Lua deposit gate, OpenTelemetry & Prometheus `/metrics`, Files/Audio/Live engines, `wazero` WASM host, embedded React console, Wails desktop & CLI injector. |
| **Protocol Translation Bridge** | [`GemMux/cpa-translator`](https://github.com/GemMux/cpa-translator) | `MIT` | Pruned Google-only translator fork of [`router-for-me/CLIProxyAPI`](https://github.com/router-for-me/CLIProxyAPI) (`OpenAI Chat/Responses <-> Gemini/Interactions`, `Anthropic Messages <-> Gemini`) + external affinity hook. |
| **Zero-Dep Wire Codecs** | [`GemMux/gemmux-sdk`](https://github.com/GemMux/gemmux-sdk) (`v1.0.1`) | `MIT` | Pure-stdlib Go codecs (`vertexnorm`, `resumable`, `audio`, `live`) with zero external dependencies, including Vertex multi-region `.rep.googleapis.com` Decisions routing. |
| **WASM Plugin Ecosystem** | [`GemMux/gemmux-plugins`](https://github.com/GemMux/gemmux-plugins) (`v1.0.0`) | `MIT` | Community & official `.wasm` plugins (`dlp-mask`, `hotwords`, `billing-webhook`) with SHA-256 verified registry manifests (`index.json`). |

---

## Repositories

| Repository | License | Description | Links |
| :--- | :--- | :--- | :--- |
| **[`GemMux/GemMux`](https://github.com/GemMux/GemMux)** | `Apache-2.0` | Main zero-CGO Go gateway, SQLite WAL / PostgreSQL + Redis governance plane, OpenTelemetry observability, Files/Audio/Live engines, `wazero` WASM sandbox, embedded React console, and isolated Wails desktop wrapper. | [README](https://github.com/GemMux/GemMux/blob/main/README.md) · [简体中文](https://github.com/GemMux/GemMux/blob/main/README.zh-CN.md) · [AGENTS.md](https://github.com/GemMux/GemMux/blob/main/AGENTS.md) · [Changelog](https://github.com/GemMux/GemMux/blob/main/CHANGELOG.md) |
| **[`GemMux/cpa-translator`](https://github.com/GemMux/cpa-translator)** | `MIT` | Slim, upstream-trackable Google protocol translator library pruned from `CLIProxyAPI`. | [Repository](https://github.com/GemMux/cpa-translator) |
| **[`GemMux/gemmux-sdk`](https://github.com/GemMux/gemmux-sdk)** | `MIT` | Standalone zero-dependency Go wire codecs (`vertexnorm`, `resumable`, `audio`, `live`) for Google AI Studio & Vertex AI. | [Repository](https://github.com/GemMux/gemmux-sdk) · [v1.0.1](https://github.com/GemMux/gemmux-sdk/releases/tag/v1.0.1) |
| **[`GemMux/gemmux-plugins`](https://github.com/GemMux/gemmux-plugins)** | `MIT` | Official & community WASI `.wasm` plugin registry with SHA-256 checksummed `index.json` for 1-click WebUI installation. | [Repository](https://github.com/GemMux/gemmux-plugins) · [index.json](https://github.com/GemMux/gemmux-plugins/blob/main/index.json) |
| **[`GemMux/gemmux-site`](https://github.com/GemMux/gemmux-site)** | `Apache-2.0` | Bilingual VitePress documentation portal deployed as 0-function Cloudflare Workers Static Assets at **[gemmux.ellery.me](https://gemmux.ellery.me)**. | [English Docs](https://gemmux.ellery.me) · [简体中文文档](https://gemmux.ellery.me/zh/) · [gemini-api CLI Guide](https://gemmux.ellery.me/clients/gemini-api-cli) · [Release RSS](https://gemmux.ellery.me/feed.xml) |
| **[`GemMux/.github`](https://github.com/GemMux/.github)** | `Apache-2.0` | Organization profile, contribution guide, security policy, code of conduct, and issue/PR templates (SHA-256 Git repository). | [Contributing](https://github.com/GemMux/.github/blob/main/CONTRIBUTING.md) · [Security](https://github.com/GemMux/.github/blob/main/SECURITY.md) |

---

## Quick Start

```bash
docker run -d \
  --name gemmux \
  --restart unless-stopped \
  -p 8080:8080 \
  -v "$(pwd)/config.yaml:/app/config.yaml" \
  -v "$(pwd)/data:/app/data" \
  -v "$(pwd)/plugins:/app/plugins" \
  elleryhe/gemmux:latest
```

Explore full guides at **[gemmux.ellery.me](https://gemmux.ellery.me)** ([Quick Start](https://gemmux.ellery.me/guide/quick-start) · [`gemini-api` CLI Setup](https://gemmux.ellery.me/clients/gemini-api-cli) · [简体中文](https://gemmux.ellery.me/zh/guide/quick-start)).

---

## Open-Source Compliance & Attribution

- **`GemMux/GemMux`** and **`GemMux/gemmux-site`** are licensed under the **[Apache License, Version 2.0](https://github.com/GemMux/GemMux/blob/main/LICENSE)** with full third-party notices preserved in [`NOTICE`](https://github.com/GemMux/GemMux/blob/main/NOTICE).
- **`GemMux/cpa-translator`**, **`GemMux/gemmux-sdk`**, and **`GemMux/gemmux-plugins`** are licensed under the **MIT License**, preserving upstream copyright notices from [`router-for-me/CLIProxyAPI`](https://github.com/router-for-me/CLIProxyAPI).
- GemMux is built strictly for official Google AI Studio and Google Cloud Vertex AI credentials and is not affiliated with or endorsed by Google.
