# Contributing to SimpleGo Server

Thank you for considering contributing to SimpleGo Server!

---

## Code of Conduct

This project is governed by our Code of Conduct (CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

---

## Getting Started

### Before You Start

1. Check existing issues - Your idea might already be discussed
2. Read the documentation - Familiarize yourself with the README and the upstream documentation at https://github.com/simplex-chat/simplexmq
3. Discuss first - For significant changes, open an issue before coding
4. Upstream first - A fix for code we have not changed belongs upstream as well; see SECURITY.md for vulnerabilities

### Types of Contributions

| Contribution | Description |
|--------------|-------------|
| Bug Reports | Found a bug? Let us know! |
| Feature Requests | Have an idea? We would love to hear it! |
| Documentation | Typos, clarifications, examples |
| Code | Bug fixes, hardened defaults, removal of parts the suite does not need |
| Testing | Run the relays on Debian 13 behind Tor and report what you find |

---

## Development Setup

SimpleGo Server is written in Haskell and is built the same way as upstream SimpleXMQ: GHC and cabal, installed with ghcup.

### Prerequisites

The versions below are read from upstream's `cabal.project`, `Dockerfile.build` and `.github/workflows/build.yml` at our base commit.

| Component | Version |
|-----------|---------|
| GHC | 9.6.3 (upstream CI also builds with 8.10.7) |
| cabal | 3.14.1.1 |
| Hackage index state | 2023-12-12T00:00:00Z (pinned in `cabal.project`) |
| Upstream CI systems | Ubuntu 22.04 and 24.04, x86_64 and aarch64 |
| Our target system | Debian 13 (trixie) |
| System libraries | as installed in `Dockerfile.build` (OpenSSL, GMP, zlib, SQLite, libpq, LLVM, libnuma) |

### Build

```bash
cabal update
cabal build exe:smp-server exe:xftp-server
```

On our own machines, builds and caches go to the `D:\` drive (for example `D:\SimpleGo\`), never into the source folder.

The upstream contribution notes in [`contributing/`](contributing/) describe the code style (fourmolu), the project structure and the tests.

---

## Rules for Changes

1. **Only what the suite needs.** Do not add features the SimpleGo suite does not use.
2. **Secure by default.** Hardening belongs in the defaults, not in a manual step.
3. **Keep upstream notices.** Never remove an upstream copyright header or change the upstream `LICENSE`.
4. **No secrets.** Never commit server or onion addresses of real servers, fingerprints, keys, passwords or personal data.
5. **English.** Code, comments, commits and documentation are in English.

### Commit Messages

Conventional Commits, one topic per commit:

```
feat(config): harden the default server settings
fix(xftp): reject a malformed file description
docs(readme): describe the status
```

### Pull Requests

- Open pull requests against `main`
- One topic per pull request
- Describe what you tested and on which system
