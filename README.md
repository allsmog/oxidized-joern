# Oxidized Joern

[![License Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)
[![CI](https://github.com/allsmog/oxidized-joern/actions/workflows/cpg-rs.yml/badge.svg)](https://github.com/allsmog/oxidized-joern/actions/workflows/cpg-rs.yml)
[![Release](https://img.shields.io/github/v/release/allsmog/oxidized-joern)](https://github.com/allsmog/oxidized-joern/releases)

Oxidized Joern is a Rust-native code property graph CLI for repository
analysis. The public release contains one executable, `cpg`. It can build and
save graphs, run source-to-sink analysis, produce SARIF, export graph views,
serve saved graphs, and expose an MCP server.

This independent [Joern fork](https://github.com/joernio/joern) ships one `cpg` executable with no JVM dependency. Use it for the documented C analysis workflows or to review experimental frontends.

[Get a native preview build](#install-a-preview-release) · [Read the compatibility matrix](cpg-rs/COMPATIBILITY.md)

## Release status

The `0.1.x` line has a bounded production-preview contract for its documented
C workflows. Full Joern compatibility remains incomplete.

The CLI accepts C, C++, Go, Java, JavaScript, TypeScript, Python, Ruby, Rust,
and Scala source. C's production graph path is guarded by 334/334 exact Joern
v4.0.555 corpus blocks, including 4,188/4,188 ReachingDef facts, plus pinned
zlib and Lua workflow gates and labeled scanner outcomes. Other language
frontends remain experimental and have their own shared acceptance gate, not a
Joern-parity claim.

See [`cpg-rs/COMPATIBILITY.md`](cpg-rs/COMPATIBILITY.md) for the precise
language/workflow contract and [`cpg-rs/README.md`](cpg-rs/README.md) for
commands.

## Install a preview release

Linux and macOS:

```bash
curl --fail --location --remote-name \
  https://github.com/allsmog/oxidized-joern/releases/latest/download/cpg-install.sh
sh cpg-install.sh
```

The installer selects the host archive, verifies its SHA-256 checksum, and
places `cpg` under `~/.local/bin` by default. Pass `--help` to see version and
path options. Windows users can download the release archive directly
from the repository's
[Releases](https://github.com/allsmog/oxidized-joern/releases) page.

The preview container contains the same Rust binary:

```bash
docker run --rm -v "$PWD:/workspace" -w /workspace \
  ghcr.io/allsmog/oxidized-joern:preview --version
```

## Build from source

Requirements: Rust 1.97.0 and Cargo.

```bash
git clone https://github.com/allsmog/oxidized-joern.git
cd oxidized-joern/cpg-rs
cargo fmt --all --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
cargo build --release --locked -p cpg-cli
./target/release/cpg --version
```

Build a graph and run a scan:

```bash
./target/release/cpg build ../path/to/source -o project.cpg --lang rust
./target/release/cpg scan --load project.cpg --lang rust -o findings.sarif
```

Run `./target/release/cpg --help` for the complete command list.

## Release integrity

Tagged releases publish native archives for Linux and macOS on x86-64 and
ARM64, plus Windows on x86-64. Each archive has a SHA-256 checksum and GitHub
build attestations. The multi-architecture container includes attestations and an
SBOM.

Only the Rust-native `cpg` executable is packaged. The repository also contains
standalone native AST-generator workspaces under [`astgen-rs`](astgen-rs) and a
Rust schema-validation crate under [`oxidized`](oxidized); neither introduces a
JVM runtime dependency.

## Contributing and security

Start with [`CONTRIBUTING.md`](CONTRIBUTING.md). Report vulnerabilities through
the private path in [`SECURITY.md`](SECURITY.md), not a public issue.

This fork retains upstream attribution under the Apache License 2.0. New Rust
work uses the same license. See [`LICENSE`](LICENSE) and
[`CITATION.cff`](CITATION.cff).
