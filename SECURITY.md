# Security Policy

## Supported Versions

Security fixes are backported to the latest minor release line of `GemMux/GemMux` and `GemMux/cpa-translator`.

| Version | Supported |
| :--- | :--- |
| Latest (`main` / latest tag) | Yes |
| Older snapshots | Best-effort; please upgrade to latest |

## Reporting a Vulnerability

**Please do not report security vulnerabilities via public GitHub Issues or Pull Requests.**

Instead, please report suspected vulnerabilities privately using **GitHub Security Advisories** ("Report a vulnerability" under the **Security** tab of the affected repository under `github.com/GemMux`).

Please include as much of the following as possible:
- Affected repository, version/commit SHA, and deployment configuration (Docker, binary, proxy setup, WASM plugins enabled)
- Step-by-step reproduction steps or minimal proof-of-concept
- Potential impact (e.g. credential leakage, budget bypass, WASM sandbox escape, SSRF/proxy bypass, file validation bypass)

We aim to acknowledge reports within **72 hours** and coordinate remediation and responsible disclosure promptly.

## Security Boundaries Worth Knowing

- Never expose `server.admin_secret` or bind GemMux directly to the public internet without TLS and access controls.
- Keep `config.yaml` and `service-account.json` readable only by the GemMux service user (`chmod 600`).
- Only load `.wasm` plugins from trusted sources and verify SHA-256 checksums before enabling `allow_http` / `allowed_hosts`.
