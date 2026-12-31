# Ops, Tooling, Distribution — Review Deep Dive

Parent index: [architecture/overview.md](overview.md) §7. This file is the
review-oriented map of everything that turns the workspace into a shippable,
auditable artifact: repo layout, CI gates, release pipeline, supply chain,
docs system, plans/evidence system, and fixtures. Code behavior itself lives in
the sibling dives (proto / client / server / transports / CLI).

## 0. Scope and claim boundary

- Workspace `0.2.0` is the current published line (`Cargo.toml:6`, proto pin
  `0.2.0`); crates.io packages, tag `v0.2.0`, and GitHub release are `0.2.0`
  — `docs/DISTRIBUTION.md:5-9`,
  `plans/closure/reverse-session/012-status.md` (qualification) +
  `plans/closure/reverse-session/013-status.md` (publication event).
  (Older `0.1.0`-only historical quotes are marked as such.)
- Wire protocol is v1.1 with 1.0 fallback; crate version is independent.
- M001–M016 closed, corrective addendum archived (`plans/registry.md`);
  `scripts/test-install.sh` pins `0.2.0`.
- "Supported" in this repo means **hosted build + checksum + per-runner
  install/version smoke for that archive** — `docs/DISTRIBUTION.md:24-28`,
  `docs/SUPPORT.md:41-47`. It does **not** mean interactive tunnel runtime
  evidence on the runner; that lives only in the local loopback suite
  (`plans/closure/reverse-session/006-status.md:74-75`).
- Four release targets only. Everything else is unsupported/unevaluated even if
  `rustc` knows the triple (`docs/DISTRIBUTION.md:27-28`,
  `docs/SUPPORT.md:47`).

## 1. Repo layout map

Top level (`/`, see directory read):

| Path | What it owns | Key review anchor |
|---|---|---|
| `Cargo.toml` | Workspace root: resolver 2, 3 members, shared `[workspace.package]` + `[workspace.dependencies]` | `Cargo.toml:1-35` |
| `Cargo.lock` | Locked graph (339 packages including unselected optional dependencies); exact Eggress checksums | `Cargo.lock` (eg. `eggress-transport-tls 1.0.14` checksum block) |
| `crates/eggtunnel-proto/` | Runtime-neutral wire DTOs + codec; published to crates.io | `crates/eggtunnel-proto/Cargo.toml:1-19` |
| `crates/eggtunnel/` | Embeddable library; feature-gated client/server/transports; published to crates.io | `crates/eggtunnel/Cargo.toml:1-48` |
| `crates/eggtunnel-cli/` | Private binary (`publish = false`); all-features consumer of the library | `crates/eggtunnel-cli/Cargo.toml:1-22` |
| `docs/` | 9 user-facing guides (see §5) | `docs/` directory listing |
| `plans/` | Canonical spec + roadmaps + ADRs + implementation/closure evidence (see §6) | `plans/registry.md:1-128` |
| `architecture/` | Review layer: `overview.md` index + per-module deep dives (proto, core, client, server, transports, CLI, this file) | `architecture/overview.md:1-338` (module index table at `:47-57`) |
| `examples/` | `client.toml`, `server.toml` starter configs | `examples/` |
| `fixtures/embedder/` | Downstream-shaped embedder proof (see §7); own `Cargo.toml` + `Cargo.lock`, excluded from workspace via `[workspace]` empty table | `fixtures/embedder/Cargo.toml:1-12`, `fixtures/embedder/src/main.rs:1-70` |
| `scripts/` | `generate-third-party-notices.py`, `test-install.sh` only | `scripts/` |
| `install.sh` | Install-only bootstrap script shipped as a release asset | `install.sh:1-60` |
| `.github/workflows/` | `ci.yml` (per-push/PR gates), `release.yml` (tag-triggered 4-target build) | `.github/workflows/ci.yml:1-25`, `.github/workflows/release.yml:1-91` |
| `.agents/skills/` (+ `.opencode/skills/` symlinks) | Agent skills in per-skill `SKILL.md` dirs; canonical files under `.agents/`, relative symlinks under `.opencode/` for dual discovery. Four skills: `verify` (CI gate + expected counts), `plan` (registry/roadmap/milestone/closure workflow + status rules), `docs-sync` (doc ownership + cross-file sync points), `release` (tag/archive/publish order) | `.agents/skills/*/SKILL.md` |
| `deny.toml` | `cargo-deny` license policy + 4 `clarify` exceptions | `deny.toml:1-58` |
| `target/` | **Build cache, never committed.** `.gitignore:1-4` ignores `/target`, `target/`, `**/target/`. At review time it contained cross-check outputs (`aarch64-unknown-linux-gnu`, `armv7-unknown-linux-gnueabihf`, `x86_64-pc-windows-gnu`, `x86_64-unknown-linux-gnu`, `x86_64-apple-darwin`, `debug`, `release`, `doc`) — these are local `cargo check` artifacts, not release evidence (cf. `plans/closure/reverse-session/006-status.md:37-41`). Do not review `target/` contents as source. |
| `LICENSE-MIT`, `THIRD_PARTY_NOTICES.md` (generated) | License + per-release dependency inventory staged into every archive | `docs/DISTRIBUTION.md:32-33`, `scripts/generate-third-party-notices.py:40-52` |

Workspace membership and shared metadata:

- Members declared at `Cargo.toml:3`: `crates/eggtunnel-proto`,
  `crates/eggtunnel`, `crates/eggtunnel-cli`.
- Shared version/edition/MSRV/license at `Cargo.toml:5-10`: version `0.2.0`
  (current published crates.io line per §0),
  edition `2024`, `rust-version = "1.89"`, `license = "MIT"`. The library's
  versioned dependency on the proto crate pins the same line
  (`crates/eggtunnel/Cargo.toml:35`: `eggtunnel-proto ... version = "0.2.0"`).
- `fixtures/embedder` is deliberately **not** a workspace member
  (`fixtures/embedder/Cargo.toml:7` empty `[workspace]` severs membership), so
  CI checks it separately as a downstream stand-in
  (`.github/workflows/ci.yml:20`).

## 2. CI — `.github/workflows/ci.yml`

CI runs a main qualification job plus a supported feature-slice matrix, a Rust
1.89 MSRV job, and a minimal-client dependency guard. All jobs run on
`ubuntu-latest`; distribution still has separate release-runner evidence.

| Job | Qualification |
|---|---|
| `check` | fmt, workspace check/test/clippy, rustdoc with `-D warnings`, downstream embedder check, audit, license deny |
| `feature-slices` | Locked compile and test for 14 combos (TCP/TLS roles, mTLS, QUIC incl. `quic-client`/`quic-server` role slices, WebSocket incl. role slices, outbound proxy, WebSocket+proxy) |
| `msrv` | Rust 1.89 checks for proto, minimal client, and client+server TLS |
| `minimal-dependencies` | Asserts `client,tls` excludes QUIC, WebSocket, outbound proxy, and Eggress reverse protocol crates |

The matrix is library-profile qualification, not an OS support claim. The
full all-features run remains required alongside the slices.

Provenance: M007 introduced the seven-slice matrix, the Rust 1.89 MSRV job,
and the minimal-client dependency guard, and replaced direct `rustls-pemfile`
use with Rustls pki-types PEM parsing
(`plans/closure/reverse-session/007-status.md`; `plans/registry.md:54`).
M010 kept the same CI shape while modularizing the client runtime
(`plans/closure/reverse-session/010-status.md`; `plans/registry.md:50`).
M011 added the separate, developer-invoked sustained qualification path
documented in `docs/OPERATIONS.md` — a standalone `fuzz/` decoder workspace,
a fixed-seed Service-state sequence, and ignored TCP/TLS, QUIC-stream, and
WSS churn runs — and re-passed exact-head hosted CI
(`plans/closure/reverse-session/011-status.md`; `plans/registry.md:51`).
M012 re-ran the full gate (fmt, workspace check/test/clippy, rustdoc
`-D warnings`, embedder check, audit, deny, all 14 feature slices, MSRV,
dependency guard) locally on the `0.2.0` candidate plus exact-head hosted CI
run `36012640890` (`plans/closure/reverse-session/012-status.md:21,36-38,43`).
M013 captured the publication event (tag `v0.2.0`, hosted release run
`36058175606`, crates.io `eggtunnel-proto 0.2.0` then `eggtunnel 0.2.0`,
clean registry consumer) at `plans/closure/reverse-session/013-status.md`.
These sustained runs do not add latency to every-push CI and their
host-specific timings are informational rather than release correctness
thresholds.

## 3. Release / distribution

### 3.1 Trigger and version gate (`release.yml`)

- Trigger: pushes of tags `v*` only (`release.yml:3-6`).
- Top-level permission is `contents: read` (`release.yml:8-9`); only
  `publish-release` escalates to `contents: write + id-token: write +
  attestations: write + artifact-metadata: write` (`release.yml:69-74`).
- Version gate (`release.yml:29-34`): strips `v` from `GITHUB_REF_NAME` and
  compares against the first `version = "..."` line of root `Cargo.toml` via
  `sed`. Mismatch fails the job. Review note: the `sed | head -n 1` picks the
  first version line in the file — today that is the `[workspace.package]`
  version, but it is position-sensitive rather than TOML-aware.

### 3.2 Build matrix — supported targets and qualification state

`release.yml:13-24`:

| Target | Runner | Qualification state (per `docs/DISTRIBUTION.md:11-21`, `docs/SUPPORT.md:38-47`, `plans/closure/reverse-session/006-status.md:31-41` for the published `0.1.0` line, `plans/closure/reverse-session/012-status.md:45-54` + `plans/closure/reverse-session/013-status.md` for the published `0.2.0` line) |
|---|---|---|
| `x86_64-unknown-linux-gnu` | `ubuntu-latest` | Supported (build + install/version smoke). Published-line release runs: `35804871876` for `0.1.0`; `36058175606` for `0.2.0` (recorded in `013-status.md`) |
| `aarch64-unknown-linux-gnu` | `ubuntu-24.04-arm` | Supported (build + install/version smoke). `0.2.0` evidence in `013-status.md` |
| `x86_64-apple-darwin` | `macos-15-intel` | Supported (build + install/version smoke). `0.2.0` evidence in `013-status.md` |
| `aarch64-apple-darwin` | `macos-15` | Supported (build + install/version smoke) **plus** independent consumer-side download/checksum/install/version verification at `0.1.0` (closure `006-status.md:22,36`), and native archive/install/version + checksum-rejection smoke at `0.2.0` (`012-status.md:42` + `013-status.md`). Only target with off-runner consumer evidence |

Hosted CI evidence for the published `0.2.0` line: exact-head hosted CI run
`36012640890` passed all standard jobs, all 14 feature slices, MSRV, and
the minimal-dependency guard on the `0.2.0` candidate SHA
(`012-status.md:21,43`). The `v0.2.0` tag, four-target release workflow
(`36058175606`), GitHub release assets, crates.io publication, and clean
registry consumer are recorded in `013-status.md`.

Unqualified / unsupported (explicitly called out so reviewers do not infer
support from toolchain availability):

| Target | Evidence | Claim |
|---|---|---|
| `x86_64-pc-windows-gnu` | Local `cargo check` via mingw only | Unsupported (informational) |
| `armv7-unknown-linux-gnueabihf` | Local `cargo check` via zig-cc only | Unsupported (informational) |
| `*-pc-windows-msvc`, musl, Raspberry Pi / Le Potato variants | No toolchain or runner evidence | Unsupported/unevaluated |
| Any other triple `install.sh` rejects | `install.sh:32-35` allowlist | Installer refuses |

`fail-fast: false` (`release.yml:14`) — one target failing does not cancel the
others; each uploads its own `release-<target>` artifact with 7-day retention
(`release.yml:60-65`).

### 3.3 Per-target packaging (`release.yml:35-59`)

1. `cargo build --locked --release -p eggtunnel-cli` (`release.yml:36`).
2. `python3 scripts/generate-third-party-notices.py` (`release.yml:38`) — see
   §3.5. Writes `THIRD_PARTY_NOTICES.md` into the workspace root.
3. Stage (`release.yml:41-50`): copy `target/release/eggtunnel`,
   `LICENSE-MIT`, `THIRD_PARTY_NOTICES.md` into `$RUNNER_TEMP/eggtunnel-release`;
   write bare version (no `v`) to `VERSION`; tar to
   `eggtunnel-<tag>-<target>.tar.gz`.
4. Per-runner smoke (`release.yml:50-57`): per-target `SHA256SUMS` written in a
   local `file://` staging dir, then `./install.sh <tag> <tempdir>` with
   `EGGTUNNEL_RELEASE_BASE_URL=file://...` + `EGGTUNNEL_TARGET=<matrix.target>`,
   then `<tempdir>/eggtunnel version`. Archive path exported via `GITHUB_OUTPUT`
   (`release.yml:58`).

### 3.4 Publish (`release.yml:67-91`)

- Downloads all `release-*` artifacts into `dist/` (`release.yml:77-81`).
- Recomputes a **global** `SHA256SUMS` with `LC_ALL=C sha256sum *.tar.gz`
  (`release.yml:83`) — note this differs from the per-runner
  `shasum -a 256 <single-archive>` manifest used for the smoke test; the
  published manifest covers all four archives.
- `actions/attest@v4` build-provenance attestations over `dist/*.tar.gz`
  (`release.yml:84-87`).
- `gh release create <tag> dist/*.tar.gz dist/SHA256SUMS install.sh
  --verify-tag --generate-notes` (`release.yml:88-91`): publishes archives +
  manifest + the installer itself, with **auto-generated** notes. The M006
  closure explicitly records "no manual release narrative was written.
  Acceptable for 0.1.0" (`plans/closure/reverse-session/006-status.md:73`).

Published crate order (not GitHub assets): `eggtunnel-proto` first, then
`eggtunnel` once the proto line is resolvable from the registry, because the
library has a versioned dependency on the proto crate
(`crates/eggtunnel/Cargo.toml:26` pins `0.2.0`; `docs/DISTRIBUTION.md:62-69`).
The M006 closure records the ordering proof for the published `0.1.0` line
as historical evidence: dry-run publish of the library before the proto
crate failed with `no matching package named eggtunnel-proto found`
(`plans/closure/reverse-session/006-status.md:50`); M012 re-confirmed the
same ordering constraint for the candidate via a command-scoped local proto
patch, which is qualification-only and absent from package metadata
(`012-status.md:34`). The publication event (tag workflow run
`36058175606`, crates.io `eggtunnel-proto 0.2.0` then `eggtunnel 0.2.0`,
clean registry consumer with both checksums recorded) is captured in
`013-status.md`.
`eggtunnel-cli` stays `publish = false` and ships only inside the binary
archive (`crates/eggtunnel-cli/Cargo.toml:10`, `docs/DISTRIBUTION.md:9-11`).

### 3.5 Third-party notices generation

`scripts/generate-third-party-notices.py:1-57`:

- Runs `cargo metadata --locked --format-version 1`
  (`generate-third-party-notices.py:12-14`) — locked graph, reproducible.
- Finds the single `eggtunnel-cli` package, walks `resolve.nodes[].deps`
  transitively (`:22-29`), sorts by `(name, version)` (`:32`), skips the root
  itself (`:34-35`).
- Each row: `` `name` | `version` | <SPDX-or-fallback> | <repository-or-homepage> ``
  (`:38`). Missing license metadata renders literally as
  `License metadata unavailable` rather than failing.
- Header disclaimer (`:42-46`): inventory does not replace license texts; exact
  graph is in `Cargo.lock`. Output defaults to `./THIRD_PARTY_NOTICES.md`,
  overridable by `argv[1]` (`:40`).

Review properties: deterministic given a lockfile; CLI-reachable closure only
(library-only deps not reachable from the CLI binary are out of scope by
design); no license-text embedding — texts come from the crates themselves via
the archive's `LICENSE-MIT` plus upstream package metadata.

### 3.6 `install.sh` verification and `scripts/test-install.sh`

`install.sh:1-60`:

| Line | Behavior |
|---|---|
| `install.sh:10-17` | Arity 1–3 (`<version> [destination] [target]`); version must match `vMAJOR.MINOR.PATCH` or exit 2 |
| `install.sh:19-31` | Target resolution: explicit `$3`/`EGGTUNNEL_TARGET` wins; else `uname -s`/`uname -m` mapped for Linux/Darwin x86_64/aarch64 (incl. `arm64` aliases). Anything else → `unsupported target` exit 1 |
| `install.sh:32-35` | Allowlist of exactly the 4 release triples; anything else → `unsupported target triple` exit 1 |
| `install.sh:37-44` | `EGGTUNNEL_RELEASE_BASE_URL` (default GitHub releases download) + `curl --fail --location --silent --show-error` fetch of `<archive>` and `SHA256SUMS` into a private `mktemp -d` |
| `install.sh:45-51` | `awk`-extracted expected hash for the archive name; `shasum -a 256` on Darwin else `sha256sum`; mismatch → `checksum verification failed` exit 1. Missing entry → `checksum entry missing` exit 1 |
| `install.sh:53-57` | Unpack to `$tmp/unpacked`; require executable `eggtunnel`, `VERSION` file, and `VERSION == ${version#v}` |
| `install.sh:58-60` | `mkdir -p destination` (default `$EGGTUNNEL_INSTALL_DIR` or `$HOME/.local/bin`), `install -m 755`. No root required, no service-manager update, no self-update (`docs/DISTRIBUTION.md:40-42`) |

`scripts/test-install.sh:1-37` is the local installer qualification harness
(not run in CI):

- Pins `version=0.2.0` (`test-install.sh:5`) and defaults
  `EGGTUNNEL_TEST_TARGET=aarch64-apple-darwin` (`:6`) — both drift candidates
  when the version bumps or when run on Linux (caller must override the env).
- Builds the release binary `--locked`, regenerates notices, stages
  `eggtunnel + LICENSE-MIT + THIRD_PARTY_NOTICES.md + VERSION` into a tarball,
  writes a `SHA256SUMS` with `shasum` (`:11-20`), then installs via
   `file://` base URL and asserts `eggtunnel version` prints the workspace
   version (`eggtunnel 0.2.0` at the current published line)
  (`:22-25`).
- Negative cases: appends a byte to the archive and asserts the installer
  **rejects** it (`:27-32`); asserts `unsupported-target` is rejected
  (`:34-37`).
- Cleanup trap removes `$tmp` **and** `$root/THIRD_PARTY_NOTICES.md`
  (`test-install.sh:8`) — the generated file is a build artifact, not to be
  left behind (or committed) after the test.

## 4. Supply chain

### 4.1 `Cargo.lock`

- 230 locked dependencies at review time; every Eggress crate pinned to
  `1.0.14` with registry checksums (eg. `eggress-transport-tls 1.0.14`).
- CI and release both build with `--locked` (`ci.yml:16-20`,
  `release.yml:36`), so a lockfile drift fails loudly rather than resolving
  silently.
- `cargo audit` runs on every push/PR (`ci.yml:24`). Current published-line
  outcome (per `docs/DISTRIBUTION.md:73-77` and
  `plans/closure/reverse-session/012-status.md:39` + `013-status.md`):
  **0 vulnerabilities, 1 informational `unmaintained` warning** —
  `atomic-polyfill 1.0.3` (RUSTSEC-2023-0089, transitive via
  `postcard`/`heapless`, only compiled on targets without native atomics).
  M007 removed the direct `rustls-pemfile` dependency in favor of Rustls
  pki-types PEM parsing. Historical note only: the M006 closure at that
  head recorded **0 vulnerabilities and 2 `unmaintained` warnings** — the
  same `atomic-polyfill` finding plus `rustls-pemfile 2.2.0`
  (RUSTSEC-2025-0134, then a direct `mtls` PEM-parsing dependency)
  (`plans/closure/reverse-session/006-status.md:66`); plain `cargo audit`
  exits 0 while `--deny warnings` exits 1 on those findings.

### 4.2 `deny.toml` policy

Header comment states the policy plainly (`deny.toml:1-7`): every third-party
dependency must be permissive; anything not in `allow` is denied, **including
GPL/AGPL/LGPL as a sole license**.

- `allow` list (`deny.toml:10-21`): `Apache-2.0`,
  `Apache-2.0 WITH LLVM-exception`, `BSD-2-Clause`, `BSD-3-Clause`,
  `CDLA-Permissive-2.0`, `ISC`, `MIT`, `Unicode-3.0`, `Unlicense`, `Zlib`.
- Four `[[licenses.clarify]]` exceptions (`deny.toml:28-58`) for crates whose
  legacy `/`-separated metadata is not a valid SPDX expression. Each pins the
  SPDX equivalent with license-file hashes (first 32 bits of file SHA-256):

| Crate | Clarified expression | Files/hashes |
|---|---|---|
| `fnv` | `Apache-2.0 OR MIT` | `LICENSE-APACHE 0xa60eea81`, `LICENSE-MIT 0x65fdb6c7` |
| `same-file` | `Unlicense OR MIT` | `UNLICENSE 0x7e12e5df`, `LICENSE-MIT 0xcb3c929a` |
| `version_check` | `Apache-2.0 OR MIT` | `LICENSE-APACHE 0xa60eea81`, `LICENSE-MIT 0xb7e650f3` |
| `walkdir` | `Unlicense OR MIT` | `UNLICENSE 0x7e12e5df`, `LICENSE-MIT 0x0f96a838` |

- CI enforces `cargo deny check licenses` (`ci.yml:25`); M006 records `licenses
  ok` (`plans/closure/reverse-session/006-status.md:67`); M012 re-passed the
  same check on the candidate (`012-status.md:36,39`) and the M013
  documentation gate confirmed it on the publication commit
  (`013-status.md`). Verified against `deny.toml:1-58`: 10-entry `allow`
  list plus exactly the four `[[licenses.clarify]]` blocks tabulated above,
  no other exceptions. Note the
  gap: only the `licenses` check runs — `advisories`, `bans`, and `sources` are not
  invoked (advisory coverage comes from `cargo audit` instead).

### 4.3 Eggress `=1.0.14` pinning rationale

Root pins (`Cargo.toml:22-27`):

```toml
eggress-core = "=1.0.14"
eggress-relay = "=1.0.14"
eggress-transport-tls = "=1.0.14"
eggress-transport-quic = { version = "=1.0.14", default-features = false }
eggress-protocol-websocket = { version = "=1.0.14", default-features = false }
eggress-outbound = { version = "=1.0.14", default-features = false, features = ["pproxy-compat"] }
```

Why exact (`=`) rather than caret:

- The subsystem roadmap records `1.0.8` as the original inspected integration baseline:
  "The TLS, relay, and core stream APIs were inspected before adding
  dependencies" (`plans/subsystems/reverse-session-roadmap.md:103`), and the
  registry restates the direction — Eggtunnel is a thin reverse-session layer,
  generic byte relay uses the Eggress boundary, optional components stay
  feature-gated, `eggress-embed` is not the boundary, Synvoid/i2pr are
  references only (`plans/registry.md:71-77`).
- `SECURITY.md` documents the current boundary: the ordinary TLS profile
  selects a local classical ring provider. Eggress exposes explicit hybrid
  APIs, but Eggtunnel has not enabled them or exposed the custom QUIC TLS
  override; its configured trust and supported transport combinations remain
  unchanged. Exact pinning makes such inherited behavior changes
  explicit upgrades rather than silent semver drift.
- Narrow crates + `default-features = false` where it matters
  (`Cargo.toml:25-27`, `crates/eggtunnel/Cargo.toml:29-34`) plus the M006
  feature-slice check (`cargo tree ... | quic|websocket|outbound` → no matches
  for the minimal slice, `plans/closure/reverse-session/006-status.md:61`)
  enforce the "no dependency leakage" mitigation from roadmap §17
  (`plans/subsystems/reverse-session-roadmap.md:434-439`).
- Cost: every Eggress upgrade (even patch) requires an intentional lockfile +
  manifest edit and re-qualification; Dependabot-style range updates cannot
  sneak in.

## 5. Docs system — what each `docs/*.md` owns

| Doc | Owns | Review anchor |
|---|---|---|
| `ARCHITECTURE.md` | One-paragraph ownership thesis: Eggtunnel = reverse-session behavior; Eggress = generic relay/transport; proto = runtime-neutral bounded DTOs/framing | `docs/ARCHITECTURE.md:1-23` |
| `PROTOCOL.md` | Wire v1.1 (15 stable IDs) with 1.0 fallback: 14-byte header table, 1 MiB cap, exact-consumption decoding, field bounds, crate-vs-wire version split (current crate line `0.2.0`, wire `1.1`) | `docs/PROTOCOL.md:1-80` |
| `CONFIGURATION.md` | CLI TOML reference for client+server, `token_env` indirection, proxy URI/`__`-chain syntax, per-profile rejection rules, `eggtunnel check` scope, **server certificate requirements** (end-entity `CA:FALSE` cert, PKCS#8-only key, SAN/`tls_server_name` match) at `:57-124` | `docs/CONFIGURATION.md:1-150` |
| `SECURITY.md` | Threat-relevant claims: TLS-before-auth, constant-time token compare, bind policy, ConnectionId lifecycle, handshake/auth throttle numbers, mTLS principal binding, per-transport caveats (QUIC pre-session admission, WSS close semantics, proxy redaction/no-fallback) | `docs/SECURITY.md:1-120` |
| `SUPPORT.md` | Transport matrix (TCP/TLS, QUIC, WSS, outbound-proxy) + **release-target evidence table** (the qualification half of the support claim) + inherited M004/M005 gaps | `docs/SUPPORT.md:1-68` |
| `OPERATIONS.md` | Runtime operator view: start/stop, Drain, snapshot counters, retry/backoff, file-permission hygiene, resource ceilings (64 handshakes / 128 sessions / 64 services / 128 pending+active / 128 open tasks+queues), proxy env wiring, **client-connect troubleshooting** (silent-retry behaviour and why `--json`/`RUST_LOG` cannot explain a pre-Session failure) at `:37-114` | `docs/OPERATIONS.md:1-156` |
| `DISTRIBUTION.md` | Release state (**published `0.2.0`** at `docs/DISTRIBUTION.md:5-9` + historical `0.1.0` line at `:14-16`), 4-target table, archive contents/integrity semantics, installer scope, Eggpack deferral rationale (no released/adopted end-to-end CI orchestration interface), publication order, audit/license outcomes | `docs/DISTRIBUTION.md:1-94` |
| `API.md` | Crate roles + publication intent, recommended `default-features = false` dependency lines, client/server surface pointers, semver warning (breaking changes allowed pre-1.0) | `docs/API.md:1-80` |
| `EMBEDDING.md` | Caller-owned runtime/tracing/config/connector recipe, `start_with_connector` variants, per-transport entry points, secret-store guidance | `docs/EMBEDDING.md:1-86` |

Cross-links: the `README.md` docs table (`README.md:111-122`) indexes all nine
guides; `overview.md` §7 ("Ops, tooling, distribution") summarizes this whole
ops layer. The README is quickstart-first (install → 5-step runnable tunnel →
library pointer) and deliberately carries no detail that belongs in a guide.
The `architecture/` review layer and the `plans/` control surface are
internal and deliberately not linked from the public README.

Doc-vs-code consistency risks (check these first in any behavior change):

1. **Numeric ceilings** are stated in three places: code constants,
   `OPERATIONS.md`/`SECURITY.md`, and plan invariants. Any limit change must
   update all three plus tests.
2. **Transport rejection matrix** (QUIC+custom-CA/mTLS/proxy, WSS+mTLS,
   proxy+mTLS, server+proxy) is enforced by `eggtunnel check` and repeated in
   CONFIGURATION + SECURITY + SUPPORT + API. A new allowed combination needs a
   code change, a `check` change, and four doc edits.
3. **Eggress version** appears in `Cargo.toml`, `Cargo.lock`, CONFIGURATION
   (`1.0.14` URI families), SECURITY (adapter limits), and roadmap §3. Pin bump
   = update all five.
4. **Release target table** is duplicated in DISTRIBUTION and SUPPORT with
   different emphasis (policy vs evidence). M006 kept them in sync via the
   closure record; future target changes must edit both plus `install.sh` and
   `release.yml`.
5. **Wire-vs-crate versioning** (PROTOCOL + API + roadmap §13): the "no 1.x
   guarantee" disclaimer must survive any copy-edit; deleting it would imply a
   stability promise the code does not keep. Wire stays `1.1` (with `1.0` fallback) while the crate
   line is `0.2.0` — never conflate the two numbers.
6. **Published language** (`docs/DISTRIBUTION.md:5-9`, `docs/SUPPORT.md:48-51`,
   `CHANGELOG.md:41-98`, `plans/closure/reverse-session/012-status.md:5-22`):
   the current published line is `0.2.0`. Any edit that reverts to "candidate
   only" / "do not use as a dependency / do not tag" guards or claims `0.1.0`
   as the current published release is stale.
7. **Server certificate + silent-client-failure facts** (`README.md` quickstart
   step 1 and its callout, `docs/CONFIGURATION.md:57-124`,
   `docs/OPERATIONS.md:37-114`, `AGENTS.md` gotchas). Verified by running a
   real tunnel on 2026-10-05, and the sharpest user-facing trap in the repo:
   the server certificate must be an **end-entity** cert (`CA:FALSE`) because
   rustls rejects a presented `CA:TRUE` cert, and `openssl req -x509` emits
   `CA:TRUE` by default; the private key must be **PKCS#8**, and
   `openssl ecparam -genkey` writes the rejected SEC1 form. Either mistake
   produces an **invisible** failure — the client retries forever printing only
   `client started; waiting for authenticated session`, because the CLI
   installs no tracing subscriber (`RUST_LOG` is inert) and `--json` emits no
   `session_lost` before a Session exists. If a future change adds a tracing
   subscriber or a pre-Session error event, update all four files together.

## 6. Plans system — how planning and evidence flow

Governance: `plans/003-planning-process.md:1-60` separates long-term planning
(product identity, invariants) from interim planning (executable work vs a
baseline). Implementation difficulty never silently weakens the long-term
contract (`003:16`).

| Layer | Files | Role |
|---|---|---|
| Canonical direction | `plans/000-long-term-specification.md`, `plans/001-terminology-and-domain-model.md`, `plans/002-long-term-roadmap.md`, `plans/003-planning-process.md` | Normative MUST/SHOULD end-state, vocabulary, phase order, handoff rules. Amendable only on direction change, contradiction, ADR, or explicit user direction (`003:27-34`) |
| ADRs | `plans/adrs/ADR-0001-session-transport-and-egress-boundary.md`, `plans/adrs/ADR-0002-capability-negotiated-minor-protocol-evolution.md` | Required for protocol/API/dependency/transport/trust/storage/security/release/non-goal changes (`003:38-50`); must carry status, context, alternatives, decision, consequences (`003:52-60`). ADR-0002 is load-bearing in code: it defines the capability-1 `RegisterReject` and capability-2 `Drain` deadline extensions behind `CAPABILITY_REGISTER_REJECT`/`CAPABILITY_DRAIN_DEADLINE` (`crates/eggtunnel-proto/src/lib.rs:28,32`). Accepted ADR history stays visible; a later ADR supersedes rather than rewrites (`003:63`) |
| Control surface | `plans/registry.md` (128 lines) | Compact status table: canonical refs + status vocabulary (`:11-27`), active subsystem roadmaps (`:29-33`), dependency-ready plans (`:35-39`), closed plans (`:41-61`), closure narrative (`:63-100`), architecture constraints (`:101-118`), blocked/deferred work (`:119-128`). Reviewers start here |
| Subsystem roadmaps | `plans/subsystems/reverse-session-roadmap.md` (M001–M020, §§1–19), `plans/subsystems/reverse-session-post-closure-corrective-addendum.md` (C001, archived) | Own invariants (§2: protocol/correlation/listener/runtime/embedding), dependency graph (§5: M001→M002→M003→{M004,M005}→M006→M007→…→M016→M017→{M018,M020}+M019), per-milestone objectives/exit criteria (§§6–11+ and the post-0.1 §"Post-0.1 maintenance and evolution" M007–M020 block), risks (§17), deferred work (§18), status table (§19). Header line 3 carries the authoritative current-status line |
| Implementation plans | `plans/implementation/reverse-session/001..012-*.md` + `014..020-*.md` + `plans/implementation/reverse-session-post-closure-corrective/001-*.md` | Bounded executable work vs a named baseline (eg. M006 baseline `448c615`, `006-*.md:9-11`; M012 baseline `0c8830e`, candidate `7aa3064`). **There is no `013-*.md`**: M013 was a publication *event* recorded against plan `012` (`registry.md:48`), so the numbering gap is intentional, not a missing document |
| Closure records | `plans/closure/reverse-session/001..016-status.md` + `plans/closure/reverse-session-post-closure-corrective/001-status.md` | Evidence that exit criteria held: requirement tables, platform tables, verification command logs, dependency/license evidence, findings disposition. M006 (`006-status.md:1-82`) is the `0.1.0` release qualification record; M012 (`012-status.md:1-87`) is the `0.2.0` candidate qualification record; M013 (`013-status.md`) is the `0.2.0` publication event; M016 (`016-status.md`) closes the wire-1.1 capability evolution. C001 supplements M004/M005 without rewriting their historical closures (`registry.md:65-70`) |

Flow: canonical spec → roadmap milestone → implementation plan (baseline-pinned)
→ code+tests → closure record (commands + hashes + tables) → `registry.md`
status flip. Statuses use the fixed vocabulary at `registry.md:19-27`
(proposed/ready/active/blocked/closing/closed/conditionally closed/superseded/
archived). Today: M001–M016 and C001 closed; **M017 is `ready`**; M018
(Eggress 1.0.11), M019 (WebSocket dependency closure, also cross-repo gated),
and M020 (standalone RuntimePolicy/BindPolicy TOML) are `blocked`
(`registry.md:29-39,119-128`; roadmap header `:3`). Landing code moves a
milestone to `closing`, not `closed` (`003:18`). Registry and roadmap status
tables are duplicated and **must be flipped together** or the control surface
lies. The qualification/publish flow for `0.2.0` ended at
`plans/closure/reverse-session/013-status.md`, which captures tag, four-target
tag workflow, proto-then-library publication, clean registry consumer, and a
documentation closure commit with rerun CI.

## 7. Fixtures — `fixtures/embedder`

Purpose: downstream-shaped **compile/run proof that the public embedding API
suffices without the CLI, default features, or a library-owned runtime**
(`docs/API.md:51-53`, `docs/EMBEDDING.md:36-38`).

- `fixtures/embedder/Cargo.toml:1-12`: package `eggtunnel-embedder-fixture`
  (`publish = false`), own `[workspace]` (decoupled), deps pinned to
  `eggtunnel = { path = "../../crates/eggtunnel", default-features = false,
  features = ["client", "tls"] }` plus caller-owned `tokio` and `tracing`.
  Mirrors the recommended downstream line in `docs/API.md:19` and
  `docs/EMBEDDING.md:9`.
- `fixtures/embedder/src/main.rs:1-70`: public-imports-only client
  (`eggtunnel::{ClientBuilder, ClientConfig, ClientService, RuntimePolicy,
  SecretToken, ...}` + `proto::{...}`), in-process echo
  `TargetConnector` over `tokio::io::duplex(16 KiB)` (`:11-23`), programmatic
  `ClientConfig` with `SecretToken` (`:25-40`), builder-assembled start with
  caller-owned connector and runtime policy (`:42-49`), dynamic
  `register_service` (`:50-59`), caller-built multi-thread
  runtime (`:65-70`), `client.shutdown().await` join (`:61`).
- Qualification: `cargo check --locked --manifest-path
  fixtures/embedder/Cargo.toml` in CI (`ci.yml:20`) and again on the M012
  candidate (`012-status.md:35-36`); the M006 registry-consumption variant
  (published `eggtunnel = "0.1"` from crates.io, lockfile `07edbb9a…`)
  compiled and ran (`006-status.md:23`) and remains the frozen historical
  record for the `0.1.0` line. The clean post-publication registry consumer
  for the `0.2.0` line resolved `eggtunnel = "0.2"` from crates.io
  (`4e3dc4f7…` for `eggtunnel-proto 0.2.0`, `5cb7ea8c…` for
  `eggtunnel 0.2.0`) and ran (`013-status.md`). Own
  `fixtures/embedder/Cargo.lock` proves the downstream resolution
  independently of the workspace lockfile; the path-based fixture uses the
  workspace crate directly and does not pin a registry version.

## 8. Review checklist — gaps, drift, and stale-state risks

### A. Unqualified targets (do not accept support claims beyond the table)

- [ ] Windows (`-gnu` check-only, `-msvc` no evidence), musl, armv7 (check-only),
  Raspberry Pi / Le Potato — all unsupported/unevaluated per
  `docs/SUPPORT.md:46` and historical `006-status.md:37-41`. A `cargo check`
  log is not install/smoke evidence.
- [ ] Interactive relay on runners beyond install/version smoke: recorded scope
  boundary, not a defect (historical `006-status.md:74`; restated for the
  candidate at `012-status.md:45-54`). Full behavior coverage rests on
  the local loopback suite — verify the suite actually ran for the head under
  review (historical `006-status.md:56`: 39 lib + 8 proto tests; candidate
  `012-status.md:36-37`: 91 passed, 3 ignored workspace-wide plus the
  14-slice matrix counts). Current tree: library **131** passed + 3 ignored
  (opt-in soak/fuzz), CLI bin **16**, CLI integration **7**, proto **11** —
  the closure-record figures above are immutable history, not a live ceiling.
- [ ] Checksums detect corruption against a trusted manifest; they are not
  signatures or authenticity proofs (`docs/DISTRIBUTION.md:41-45`).
  Attestations are build provenance, not independent code review.

### B. Release-process gaps

- [ ] GitHub release notes are `--generate-notes` auto-text; no curated
  narrative is attached to the tag release (`release.yml:91`,
  `006-status.md:73`). The user-facing release narrative lives in
  `CHANGELOG.md:41-98` (M012 requirement evidence, `012-status.md:31`,
  publication event in `013-status.md`); confirm a process owner
  promotes/curates it at publication time rather than treating auto-notes
  as the changelog.
- [ ] `install.sh` requires `curl` + `shasum`/`sha256sum` + `install(1)` and
  supports exactly 4 triples (`install.sh:32-35`, `006-status.md:75`). No
  self-update, no service-manager integration by design
  (`docs/DISTRIBUTION.md:47-60`). Any "update" request reopens the Eggup
  deferral decision — needs an ADR, not a script patch.
- [ ] Post-tag tree discipline (M012/M013 gate): after the authorized tag,
  confirm no production, dependency, workflow, or packaging input changed
  after the tag the way M006 did (diff tag commit vs closure tree;
  `006-status.md:12`). The M013 record requires the documentation-to-published-state
  closure commit plus rerun CI (`013-status.md`; `012-status.md:61-62`).

### C. Script drift

- [x] `scripts/test-install.sh:5` hardcoded `version=0.1.0` — resolved:
  now `version=0.2.0` tracking the workspace candidate (keep parameterized
  with every release). Default test target
  `aarch64-apple-darwin` (`:6`) mismatches Linux CI hosts unless
  `EGGTUNNEL_TEST_TARGET` is overridden.
- [ ] `test-install.sh` is not invoked by CI or `release.yml`; the release
  smoke is inline in `release.yml:50-57`. Changes to one harness do not
  propagate to the other — keep archive layout (`eggtunnel/VERSION/LICENSE/
  NOTICES`), negative cases (corruption, bad target), and `VERSION`-exactness
  checks in sync across both.
- [ ] `release.yml:33` version extraction (`sed | head -n 1`) is
  position-sensitive; adding a `version` line above `[workspace.package]` (or a
  comment matching the pattern) silently changes what is compared.
- [ ] Per-runner (`shasum`, single-file) vs published (`sha256sum`, all-files,
  `LC_ALL=C`) manifest paths differ (`release.yml:53` vs `:83`). Both are
  correct for their context, but a checksum-tooling change must touch both.
- [ ] `generate-third-party-notices.py` falls back to the literal string
  `License metadata unavailable` (`:36`) and emits repository-or-empty
  (`:37`) — a new dependency without license metadata passes generation while
  failing `cargo deny`. Treat a fallback string in a release diff as a
  stop-and-investigate signal.

### D. `deny.toml` exceptions (re-verify on every bump)

- [ ] Four `clarify` blocks (`deny.toml:28-58`) pin license-file hashes. Any
  upstream re-licensing, re-formatting, or file rename in
  `fnv / same-file / version_check / walkdir` breaks `cargo deny` until hashes
  are re-attested — verify hash updates against actual license texts, not just
  CI output.
- [ ] Only `check licenses` is enforced (`ci.yml:25`). New `allow` entries
  widen the policy permanently; each addition should cite the crate(s) that
  require it and confirm no copyleft-only license slipped in via dual-license
  clarification.
- [ ] `cargo audit` vs `cargo deny advisories`: audit covers RustSec DB on
  every push (`ci.yml:24`), but bare `cargo audit` tolerates the recorded
  informational `unmaintained` finding. Current policy is permissive for the
  single `atomic-polyfill` warning; the former `rustls-pemfile` finding was
  resolved by the M007 PEM-parser replacement. If policy ever hardens to
  `--deny warnings`, the `atomic-polyfill` finding (still present at the M012
  candidate) becomes a blocker — re-attest then, do not silently filter it.

### E. Stale docs / plans sweep (run before any release)

- [x] `README.md:25-26` said "candidate release targets and qualification
  state" — fixed to "supported release targets" to match DISTRIBUTION/SUPPORT
  after M006 qualification.
- [ ] `plans/registry.md:41-61`: M001–M016 and C001 read `closed`; the
  corrective addendum is `archived`. Any new corrective work needs a fresh
  plan/ADR rather than reopening the archived addendum or rewriting a closed
  milestone's historical closure. Watch for prose that re-freezes a snapshot of
  the table: a leftover "no executable milestone is pending" sentence once sat
  in the §"Closure work" narrative while M017 was already registered `ready`
  (`registry.md:79-82`), so a reader landing in the narrative rather than the
  table concluded there was no work to pick up.
- [ ] Roadmap §19 milestone table duplicates `registry.md:29-39` (active) and
  `registry.md:41-61` (closed). Status flips must land in roadmap, registry, and
  closure record together or the control surface lies.
- [ ] **`architecture/*.md` numeric drift (recurring, highest-yield class).**
  The deep dives quote `N lines` and `file:line` anchors for code that refactors
  silently. A full audit on 2026-10-05 found *every* `docs/*.md` line range in
  §5 stale, the CLI described as 1407 lines (actual 1548), `server.rs` as 324
  (actual 353), `common.rs` as 706 (actual 714), and the `Cargo.lock` package
  count as 225 (actual 230). The prose sections drifted while the summary tables
  were updated, so **a green-looking table does not prove the prose below it**.
  Re-derive counts with `wc -l` and open every anchor rather than trusting a
  sibling table.
- [ ] **One policy field, three consumers (QUIC stream ceiling).**
  `active_connections_per_session` (default 128) feeds three different sites
  with three different results: the QUIC transport knob is
  `active_connections_per_session.saturating_add(1)` → **129**
  (`server.rs:253-261`); the per-session data-stream semaphore is the raw
  **128** (`server/accept.rs:176`); and the TCP `connection_admission`
  semaphore is also **128** (`server/control.rs:152`). The client separately
  passes `client_open_tasks` (128) as its QUIC `max_concurrent_streams`, so the
  two sides are deliberately **not** symmetric. When grepping for one of these,
  search the whole of `server.rs` as well as `server/` — scoping the search to
  `server/accept.rs` and `server/control.rs` alone finds only the two 128s and
  produces a false "the +1 is wrong" conclusion.
- [ ] The 3 ignored library tests are the opt-in soak/fuzz targets from
  `docs/OPERATIONS.md`, not dead tests. A reviewer seeing "3 ignored" should
  confirm they are the intended ignored set and not a silently skipped
  qualification.
- [ ] `target/` cross-check triples observed on disk
  (`aarch64-unknown-linux-gnu`, `armv7-...`, `x86_64-pc-windows-gnu`, ...) are
  consistent with `006-status.md:37-41` build-only claims today — if new triple
  directories appear, confirm they are check-only experiments and not nascent
  support claims.
- [ ] Published-vs-previous sweep (run before any release): `docs/DISTRIBUTION.md:5-9`
  (current published `0.2.0` vs `0.1.0` historical line + Eggpack no-interface line),
  `docs/SUPPORT.md:48-51` (crates published at `0.2.0`),
  `docs/PROTOCOL.md:3-6` (crate `0.2.0` / wire `1.1` with `1.0` fallback),
  `docs/API.md:19,68-73` + `docs/EMBEDDING.md:9` (snippets pinned at `0.2`),
  `CHANGELOG.md:41-98` (released entry), and
  `plans/closure/reverse-session/013-status.md` (tag, GitHub release,
  crates.io publication, clean registry consumer) must all agree on the
  current published line. Re-flip them together plus rerun CI if any future
  release rewinds state. Never write crate `0.2.0` where wire `1.1` is
  meant (see §5 sync-point #5).
- [ ] Eggpack re-validation (`plans/registry.md:116`, `012-status.md:32`):
  Eggpack `main` at `4d673b90` has manifest/ReleasePlan/bootstrap foundations
  but CI orchestration is plan-only and adoption is blocked — no end-to-end
  interface adopted. Re-inspect Eggpack before citing it for the next release;
  a released downloader/bootstrap/CI interface since would reopen the
  installer-vs-shared-updater decision (which currently needs an ADR, not a
  script patch).
- [ ] **A release requires a version bump, and the bump is not one file.**
  `v0.1.0` and `v0.2.0` are already tagged and on crates.io, while the root
  `Cargo.toml:6` still reads `version = "0.2.0"` — so the tag gate in §3.1
  passes for a version that cannot be published again. Bump
  `Cargo.toml:6` **and** `scripts/test-install.sh:5`, which hardcodes
  `version=0.2.0` and exposes only `EGGTUNNEL_TEST_TARGET` (no version
  override). Miss the second file and the local install smoke test builds and
  `grep -F`-asserts the *previous* version string, so it still goes green
  (`scripts/test-install.sh:5,17,25`). Grep the tree for the literal `0.2.0`
  before tagging rather than trusting the manifest.
- [ ] **Crate line vs wire version in release notes.** The published `0.2.0`
  artifact shipped wire `1.0`; this source implements wire `1.1` (M016). A new
  release therefore changes what the same-version-shaped tree does on the wire,
  and `docs/PROTOCOL.md:13-15` says so explicitly. State the shipped wire
  version in the changelog — the crate number does not identify it.
