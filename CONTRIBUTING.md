# Contributing to GemMux

Thank you for contributing to the **GemMux** organization!

## Repository Responsibilities

- **`GemMux/GemMux`** (`Apache-2.0`): Main zero-CGO Go gateway, SQLite WAL / PostgreSQL governance plane, Files/Audio/Live engines, `wazero` WASM host, embedded React WebUI, and isolated `desktop/` Wails wrapper.
- **`GemMux/cpa-translator`** (`MIT`): Pruned Google-only protocol translator fork of `router-for-me/CLIProxyAPI`.
- **`GemMux/gemmux-sdk`** (`MIT`): Zero-dependency pure Go standard-library Google wire codecs (`vertexnorm`, `resumable`, `audio`, `live`).
- **`GemMux/gemmux-plugins`** (`MIT`): Official & community zero-dependency WASI WebAssembly plugin registry (`index.json`).
- **`GemMux/gemmux-site`** (`Apache-2.0`): Bilingual VitePress documentation hosted on Cloudflare Workers Static Assets (`gemmux.ellery.me`).

## Branching & Release Workflow

- **Code repositories (`GemMux`, `gemmux-sdk`, `gemmux-plugins`, `cpa-translator`)**:
  - **Target `develop` for all pull requests**: Feature, bugfix, documentation, and dependency PRs must branch from and target `develop` (never `main`).
  - **`main` is release-only**: `main` accepts only release promotions from `develop` via Squash & Merge, keeping one clean commit per release version (`VERSION`-driven automated tags & GitHub Releases).
  - After every merge to `main`, `sync-main-to-develop.yml` automatically back-merges `main` into `develop` to prevent Squash merge-base drift without rewriting history.
- **Documentation site (`GemMux/gemmux-site`)**:
  - Single-branch `main` workflow: all PRs target `main`, pass `pnpm run build` CI, and deploy to Cloudflare Workers Static Assets on merge.

## Architectural Guardrails (Please Read Before Opening a PR)

Before proposing changes to `GemMux/GemMux`, review [`AGENTS.md`](https://github.com/GemMux/GemMux/blob/main/AGENTS.md) and ensure your PR respects these invariants:

1. **Zero-CGO Server Build**: `CGO_ENABLED=0 go build ./cmd/gemmux` must pass without C compilers or native bindings in root `go.mod`.
2. **Zero-Dependency SDK & Plugins**: `gemmux-sdk` and `gemmux-plugins` must keep zero external `require` entries in `go.mod`.
3. **Zero-Parse Fast-Path**: Never introduce unconditional JSON decode/re-marshal on native Google routes—preserving Gemini 4's 95% implicit prefix cache is mandatory.
4. **Strict Isolation**: Never allow `thoughtSignature` requests to fail over across `AI Studio <-> Google Cloud Gemini platform (Vertex AI)`, and never allow custom `base_url` on Vertex AI channels.
5. **Verbatim Audio Lock**: `/v1/audio/transcriptions` and `/v1/audio/translations` must remain locked to `mode: verbatim` with `diarization_mode: "none"`.
6. **WASM Sandbox Safety**: Binary Files streams and Live PCM frames must bypass `wazero` WASM plugins, and outbound HTTP calls must remain strictly host-allowlisted.

## Local Verification Checklist

For `GemMux/GemMux`:

```bash
cd web && bun install && bun run build && cd ..
go test -race -count=1 ./...
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o bin/gemmux ./cmd/gemmux
```

For `GemMux/gemmux-sdk` and `GemMux/cpa-translator`:

```bash
go vet ./...
go test -race -count=1 ./...
```

For `GemMux/gemmux-plugins`:

```bash
./scripts/build-index.sh
```

For `GemMux/gemmux-site`:

```bash
pnpm install --frozen-lockfile
pnpm run build
```

## Pull Request Process

1. Fork the target repository and create a focused branch from `develop` (`main` for `gemmux-site`) named `feat/...`, `fix/...`, or `docs/...`.
2. Add or update unit/integration tests covering your change.
3. Keep commit messages concise and conventional (`feat:`, `fix:`, `docs:`, `chore:`).
4. Ensure all local checks pass and fill out the Pull Request template clearly.

By contributing to any GemMux repository, you agree that your contributions will be licensed under that repository's respective open-source license (`Apache-2.0` for `GemMux` / `gemmux-site`, `MIT` for `cpa-translator` / `gemmux-sdk` / `gemmux-plugins`).
