# Contributing to GemMux

Thank you for contributing to the **GemMux** organization!

## Repository Responsibilities

- **`GemMux/GemMux`** (`Apache-2.0`): Main zero-CGO Go gateway, SQLite WAL governance plane, Files/Audio/Live engines, `wazero` WASM host, embedded React WebUI, and isolated `desktop/` Wails wrapper.
- **`GemMux/cpa-translator`** (`MIT`): Pruned Google-only protocol translator fork of `router-for-me/CLIProxyAPI`.
- **`GemMux/gemmux-site`** (`Apache-2.0`): Bilingual VitePress documentation hosted on Cloudflare Workers Static Assets (`gemmux.ellery.me`).
- **`GemMux/gemmux-sdk`** & **`GemMux/gemmux-plugins`** (`MIT`, planned `v1.0`): Standalone zero-dependency Go codecs and community WASM plugin registry.

## Architectural Guardrails (Please Read Before Opening a PR)

Before proposing changes to `GemMux/GemMux`, review [`AGENTS.md`](https://github.com/GemMux/GemMux/blob/main/AGENTS.md) and ensure your PR respects these invariants:

1. **Zero-CGO Server Build**: `CGO_ENABLED=0 go build ./cmd/gemmux` must pass without C compilers or native bindings in root `go.mod`.
2. **Zero-Parse Fast-Path**: Never introduce unconditional JSON decode/re-marshal on native Google routes—preserving Gemini 4's 95% implicit prefix cache is mandatory.
3. **Strict Isolation**: Never allow `thoughtSignature` requests to fail over across `AI Studio <-> Vertex AI`, and never allow custom `base_url` on Vertex AI channels.
4. **Verbatim Audio Lock**: `/v1/audio/transcriptions` and `/v1/audio/translations` must remain locked to `mode: verbatim` with `diarization_mode: "none"`.
5. **WASM Sandbox Safety**: Binary Files streams and Live PCM frames must bypass `wazero` WASM plugins, and outbound HTTP calls must remain strictly host-allowlisted.

## Local Verification Checklist

For `GemMux/GemMux`:

```bash
cd web && bun install && bun run build && cd ..
go test -race ./... ./sdk/...
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o bin/gemmux ./cmd/gemmux
```

For `GemMux/gemmux-site`:

```bash
pnpm install
pnpm run build
```

## Pull Request Process

1. Fork the target repository and create a focused branch (`feat/...`, `fix/...`, `docs/...`).
2. Add or update unit/integration tests covering your change.
3. Keep commit messages concise and conventional (`feat:`, `fix:`, `docs:`, `chore:`).
4. Ensure all local checks pass and fill out the Pull Request template clearly.

By contributing to any GemMux repository, you agree that your contributions will be licensed under that repository's respective open-source license (`Apache-2.0` for `GemMux` / `gemmux-site`, `MIT` for `cpa-translator` / `gemmux-sdk` / `gemmux-plugins`).
