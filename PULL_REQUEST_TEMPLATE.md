> [!IMPORTANT]
> **Target `develop` (not `main`)** for code repositories (`GemMux`, `gemmux-sdk`, `gemmux-plugins`, `cpa-translator`). Only `gemmux-site` uses single-branch `main`.
> **代码仓库请将目标分支设为 `develop`（而非 `main`）**，`main` 仅用于从 `develop` 合并发布正式版本（仅 `gemmux-site` 为单 `main` 分支）。

## Summary

<!-- Describe what this PR changes and why -->

## Category

- [ ] Bug fix
- [ ] New feature
- [ ] Protocol / upstream compatibility
- [ ] Documentation
- [ ] Refactor / chore / CI

## Invariants & Verification

- [ ] Target branch is set to `develop` (or `main` for `gemmux-site`)
- [ ] `CGO_ENABLED=0 go build ./cmd/gemmux` succeeds (if touching `GemMux`)
- [ ] `go test -race -count=1 ./...` passes (if touching Go code)
- [ ] Zero-Parse Fast-Path, `thoughtSignature` isolation, and Verbatim audio lock remain intact
- [ ] Sensitive keys, credentials, or local config files are not committed

## Related Issues

<!-- Closes #... -->
