<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GemMux/GemMux/main/assets/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/GemMux/GemMux/main/assets/logo-light.svg">
    <img alt="GemMux" src="https://raw.githubusercontent.com/GemMux/GemMux/main/assets/logo.png" width="96" height="96">
  </picture>

  # GemMux

  **Zero-CGO, Multi-Protocol, Bill-Shock-Proof API Gateway & Protocol Tooling for Google AI Studio (Gemini Developer API) and Google Cloud Gemini platform (formerly Vertex AI).**

  *专为 Google AI Studio（Gemini Developer API）与 Google Cloud Gemini 平台（原 Vertex AI）打造的零 CGO 多协议防天价账单网关与原生协议工具链*

  [![License: Apache-2.0 / MIT](https://img.shields.io/badge/License-Apache--2.0%20%2F%20MIT-2563EB?style=flat-square)](https://github.com/GemMux/GemMux/blob/main/LICENSE)
  [![Docs](https://img.shields.io/badge/Docs-Online-06B6D4?style=flat-square)](https://gemmux.ellery.me)
  [![Docker Hub](https://img.shields.io/badge/Docker%20Hub-elleryhe%2Fgemmux-099CEC?style=flat-square&logo=docker&logoColor=white)](https://hub.docker.com/r/elleryhe/gemmux)

  [Documentation](https://gemmux.ellery.me) · [简体中文文档](https://gemmux.ellery.me/zh/) · [Main Repository](https://github.com/GemMux/GemMux) · [Changelog](https://github.com/GemMux/GemMux/blob/main/CHANGELOG.md) · [Contributing](https://github.com/GemMux/.github/blob/main/CONTRIBUTING.md)
</div>

---

## Why GemMux?

**GemMux** is purpose-built for official **Google AI Studio (Gemini Developer API)** and **Google Cloud Gemini platform (formerly Vertex AI)** APIs—packaged as a single zero-CGO Go binary with an embedded browser console:

- **Zero-Parse Fast-Path & 95% Prefix Cache** — Native root-domain routes for Google's `gemini-api` CLI and official GenAI SDKs stream unmodified bytes past the JSON parser whenever no rewrites apply.
- **Multi-Protocol Bridges (`Native` / `OpenAI` / `Anthropic`)** — Smart Dual-Mode routing combines Google's official `/v1beta/openai/*` cloud pass-through with [`GemMux/cpa-translator`](https://github.com/GemMux/cpa-translator) for Claude Code, Codex CLI, and `/v1/responses`.
- **Hard Budget Caps & 55-Day Stateful Affinity** — Lock-free concurrency deposits, multi-tier billing (`Flex` / `Standard` / `Priority`), passive `429` RPM/RPD recovery, restart-safe project pinning, and strict `thoughtSignature` family isolation.
- **Audio, Large Files, Live Voice & WASM Plugins** — Verbatim Whisper/TTS, 2 GiB Store-and-Forward Files with multi-region Vertex GCS GC, dual-generation Live WebSockets with disconnect stop-loss, and a zero-CGO `wazero` WASM plugin sandbox.

---

## Ecosystem & Repositories

| Repository | License | Role | Links |
| :--- | :--- | :--- | :--- |
| **[`GemMux/GemMux`](https://github.com/GemMux/GemMux)** | `Apache-2.0` | Zero-CGO gateway core, ledger & affinity (SQLite WAL / PostgreSQL + Redis), Files/Audio/Live engines, `wazero` WASM host, WebUI console, and isolated Wails desktop app. | [README](https://github.com/GemMux/GemMux/blob/main/README.md) · [Changelog](https://github.com/GemMux/GemMux/blob/main/CHANGELOG.md) · [AGENTS.md](https://github.com/GemMux/GemMux/blob/main/AGENTS.md) |
| **[`GemMux/gemmux-sdk`](https://github.com/GemMux/gemmux-sdk)** | `MIT` | Standalone zero-dependency Go wire codecs (`vertexnorm`, `resumable`, `audio`, `live`) for Google AI Studio & Google Cloud Gemini platform (formerly Vertex AI). | [v1.0.1](https://github.com/GemMux/gemmux-sdk/releases/tag/v1.0.1) |
| **[`GemMux/cpa-translator`](https://github.com/GemMux/cpa-translator)** | `MIT` | Pruned Google-only protocol translator forked from [`router-for-me/CLIProxyAPI`](https://github.com/router-for-me/CLIProxyAPI) (`OpenAI` & `Anthropic` ↔ `Gemini` / `Interactions`). | [v0.1.0](https://github.com/GemMux/cpa-translator/releases/tag/v0.1.0) |
| **[`GemMux/gemmux-plugins`](https://github.com/GemMux/gemmux-plugins)** | `MIT` | Official WASI `.wasm` plugin registry (`dlp-mask`, `hotwords`, `billing-webhook`) with SHA-256 verified `index.json`. | [v1.0.1](https://github.com/GemMux/gemmux-plugins/releases/tag/v1.0.1) · [index.json](https://github.com/GemMux/gemmux-plugins/blob/main/index.json) |
| **[`GemMux/gemmux-site`](https://github.com/GemMux/gemmux-site)** | `Apache-2.0` | Bilingual VitePress user guide & architecture manual deployed as 0-function Cloudflare Workers Static Assets. | [Docs](https://gemmux.ellery.me) · [简体中文](https://gemmux.ellery.me/zh/) · [RSS](https://gemmux.ellery.me/feed.xml) |
| **[`GemMux/.github`](https://github.com/GemMux/.github)** | `Apache-2.0` | Organization profile, contribution guide, security policy, and community templates (SHA-256 Git repo). | [Contributing](https://github.com/GemMux/.github/blob/main/CONTRIBUTING.md) · [Security](https://github.com/GemMux/.github/blob/main/SECURITY.md) |

---

## Quick Start

```bash
# 1. Run GemMux via Docker Hub
docker run -d \
  --name gemmux \
  --restart unless-stopped \
  -p 8080:8080 \
  -v "$(pwd)/config.yaml:/app/config.yaml" \
  -v "$(pwd)/data:/app/data" \
  -v "$(pwd)/plugins:/app/plugins" \
  elleryhe/gemmux:latest

# 2. Connect Google's official gemini-api CLI
gemini-api configure --server-url http://127.0.0.1:8080 --api-key gm-sk-local-dev
gemini-api generate --model gemini-4-neon "Hello from GemMux!"
```

Read the full guides: [Quick Start](https://gemmux.ellery.me/guide/quick-start) · [`gemini-api` CLI Setup](https://gemmux.ellery.me/clients/gemini-api-cli) · [快速开始（中文）](https://gemmux.ellery.me/zh/guide/quick-start)

---

## Licensing & Compliance

- **`GemMux/GemMux`** and **`GemMux/gemmux-site`** are licensed under **[Apache-2.0](https://github.com/GemMux/GemMux/blob/main/LICENSE)** (third-party notices in [`NOTICE`](https://github.com/GemMux/GemMux/blob/main/NOTICE)).
- **`GemMux/gemmux-sdk`**, **`GemMux/cpa-translator`**, and **`GemMux/gemmux-plugins`** are licensed under **MIT**.
- Built strictly for official Google AI Studio API keys and official Google Cloud Gemini platform (formerly Vertex AI) credentials; GemMux is an independent open-source project not affiliated with or endorsed by Google.
