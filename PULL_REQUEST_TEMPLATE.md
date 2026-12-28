## Summary

<!-- Describe what this PR changes and why -->

## Category

- [ ] Bug fix
- [ ] New feature
- [ ] Protocol / upstream compatibility
- [ ] Documentation
- [ ] Refactor / chore / CI

## Invariants & Verification

- [ ] `CGO_ENABLED=0 go build ./cmd/gemmux` succeeds (if touching `GemMux`)
- [ ] `go test -race ./... ./sdk/...` passes (if touching Go code)
- [ ] Zero-Parse Fast-Path, `thoughtSignature` isolation, and Verbatim audio lock remain intact
- [ ] Sensitive keys, credentials, or local config files are not committed

## Related Issues

<!-- Closes #... -->
