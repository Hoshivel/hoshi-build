<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg">
    <img alt="hoshi-build — Deterministic Go & npm Build, Verification, and Dev CLI" src="docs/assets/banner-light.svg" width="100%">
  </picture>

  <p>
    <a href="README.md">繁體中文</a> ·
    <strong>English</strong> ·
    <a href="README.zh-CN.md">简体中文</a> ·
    <a href="README.ja.md">日本語</a>
  </p>

  <p>
    <a href="https://github.com/Hoshivel/hoshi-build/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/Hoshivel/hoshi-build/ci.yml?branch=main&label=CI&style=flat-square&color=10b981" alt="CI Status"></a>
    <a href="https://github.com/Hoshivel/hoshi-build/releases/latest"><img src="https://img.shields.io/github/v/release/Hoshivel/hoshi-build?style=flat-square&color=d97706&label=Release" alt="Latest Release"></a>
    <img src="https://img.shields.io/badge/Build-CGO__ENABLED%3D0-1e242c?style=flat-square" alt="CGO_ENABLED=0">
    <img src="https://img.shields.io/badge/Targets-Linux%20%C2%B7%20macOS%20%C2%B7%20Windows-0e7490?style=flat-square" alt="Linux macOS Windows">
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-363f4a?style=flat-square" alt="Apache-2.0 License"></a>
  </p>

  <p>
    <strong>A deterministic build, verification, release provenance, and multi-process dev CLI for Go, Go + npm, and static frontend repositories.</strong><br>
    Declare project differences in one strict <code>.hoshi-build.yaml</code>; let <code>hoshi</code> enforce static linking, VCS provenance, SHA-256 release descriptors, unified tests, and clean process-tree lifecycle.
  </p>
</div>

---

## Quick Start

```sh
hoshi setup                                      # Download Go modules & install npm dependencies
hoshi check                                      # Validate config schema, paths & .gitignore
hoshi test                                       # gofmt → go vet → go build → go test → npm scripts
hoshi build                                      # Build local target + .release.json descriptor
hoshi build -package                             # Create release archive (zip / tar.gz)
hoshi build -target linux/amd64,windows/amd64    # Cross-compile multiple static targets
hoshi dev -open                                  # Start foreground dev processes & open when ready
hoshi run [name]                                 # List or run named commands from .hoshi-build.yaml
```

Minimal `.hoshi-build.yaml`:

```yaml
name: my-service
type: go
output: dist/
```

`test` and `dev` behaviors are inferred automatically from `type`. Full schema reference: [`docs/config.md`](docs/config.md).

---

## Live CLI Output

All captures below come directly from executing the compiled `hoshi` binary:

### 1. Config Validation & Full Test Pipeline (`hoshi check` · `hoshi test`)

![hoshi check and hoshi test live terminal output](docs/screenshots/cli-check-test.png)

### 2. Multi-Platform Static Build & `hoshi.release/v1` Descriptor (`hoshi build`)

![hoshi build multi-target static build and .release.json provenance](docs/screenshots/cli-build-provenance.png)

### 3. Named Commands & Multi-Process Dev Runner (`hoshi run` · `hoshi dev`)

![hoshi run and hoshi dev aligned multi-process output](docs/screenshots/cli-dev-run.png)

---

## Commands

| Command | Purpose |
|---|---|
| `hoshi build` | Build static binaries/directories and `<artifact>.release.json` (default subcommand) |
| `hoshi test` | Run `gofmt -l`, `go vet`, `go build`, `go test -race`, npm scripts, and custom commands |
| `hoshi dev` | Run foreground dev processes with aligned color prefixes and full process-tree teardown |
| `hoshi run [name]` | List or execute standalone commands declared under `commands:` |
| `hoshi env path` | Inspect or update Windows user `PATH` (`status` / `add` / `remove`) safely via SID mutex |
| `hoshi fmt` | Format Go code (`gofmt -w`); pass `-check` for read-only verification |
| `hoshi clean` | Clean build outputs (`-deps` includes `node_modules`, `-caches` Go cache, `-all` everything) |
| `hoshi setup` | Force-install Go modules (`go mod download`) and npm packages (`npm ci`) |
| `hoshi check` | Validate `.hoshi-build.{yaml,yml,json}`, repository layout, and `.gitignore` rules |
| `hoshi init` | Generate an initial `.hoshi-build.yaml` from the current repository layout |

---

## Project Types & Artifacts

| `type` | Use Case | Default Artifact | Provenance Descriptor |
|---|---|---|---|
| `go` | Backend service / CLI | `dist/<name>-<os>-<arch>` (directory if `include` is set) | `<artifact>.release.json` |
| `go-npm` | Go backend + bundled web UI | `dist/<name>-<os>-<arch>/` (binary + `web/`) | `<dir>.release.json` |
| `npm` | Frontend / static site | `dist/` static files | Not emitted |

Every Go / `go-npm` build emits a sibling `<artifact>.release.json` (`hoshi.release/v1`) recording the full 40-character Git commit, `dirty` state, verified compiler toolchain, artifact SHA-256 hash, and linked protocol contracts — enabling deployment gates to verify exact artifact identity before rollout.

---

## Non-Negotiable Build Guarantees

- **Enforced Static Go Flags**: Every Go build hardcodes `CGO_ENABLED=0`, `-mod=readonly`, `-buildvcs=true`, `-trimpath`, and `-ldflags "-s -w"`. `go.ldflags` may only append.
- **Pinned Release Compiler**: `internal/toolchain/policy.json` pins the release Go toolchain per build subprocess and verifies the compiler metadata embedded in every output binary before writing descriptors.
- **Strict VCS Provenance Verification**: Captures Git commit and tree state before building, then reads back `vcs.revision` and `vcs.modified` from each assembled binary; mismatches or mid-build source mutations fail the build.
- **Linux ELF Static Verification**: Inspects compiled Linux ELF binaries to ensure zero `PT_INTERP` dynamic linker dependency.
- **Honest Race Detection & Formatting**: Any `gofmt -l` output fails `hoshi test`. If C toolchain support for `-race` is absent, `hoshi` explicitly downgrades to `-count 2` without falsely claiming race coverage.
- **Strict Schema Validation**: Unknown keys in YAML or JSON fail immediately with exact config paths and line numbers.
- **Minimal Dependency Surface**: Single compiled binary with only one third-party Go dependency (`gopkg.in/yaml.v3`).

---

## Installation

### Linux / macOS

Prebuilt single binaries are published for `linux/amd64`, `linux/arm64`, `darwin/amd64`, `darwin/arm64`, and `windows/amd64`:

```sh
curl -fsSLO https://github.com/Hoshivel/hoshi-build/releases/latest/download/hoshi-linux-amd64
sudo install -m 0755 hoshi-linux-amd64 /usr/local/bin/hoshi
hoshi version
```

### Windows (PowerShell with SHA-256 Verification)

See the verified one-liner installer block in [`README.md`](README.md#windows複製貼上安裝powershell) (continuously tested by `cmd/hoshi/installer_windows_test.go`).

### Bootstrap from Source

```sh
git clone https://github.com/Hoshivel/hoshi-build.git
cd hoshi-build
go build -o hoshi ./cmd/hoshi
sudo install -m 0755 hoshi /usr/local/bin/
```

## License

Released under the [Apache License 2.0](LICENSE).
