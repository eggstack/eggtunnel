# Transport support

## Protocol compatibility

| Client | Server | Negotiated extensions | Behavior |
|---|---|---|---|
| 1.0 (published 0.2.0 line) | 1.0 | none | baseline: serial registration, generic `Error`, local-only drain timing |
| 1.1 (this implementation) | 1.0 | none | baseline; serial registration fallback |
| 1.0 | 1.1 | none | baseline |
| 1.1 | 1.1 | intersection | correlated registration (cap 1) and/or drain deadline (cap 2) as negotiated |

Wire major stays 1; minor 1 is advertised with capability intersection as
the only extension gate (ADR-0002, `docs/PROTOCOL.md`). No configuration
migration is required. The crate version remains independent of the wire
version.

## Transport support

| Profile | Library selection | Network path | Server trust | mTLS | Status |
|---|---|---|---|---|---|
| TCP/TLS | Default `client` + `tls`, and optional `server` | TCP control connection plus one TCP/TLS data connection per external TCP connection | System roots or configured custom CA; SNI verified | Supported with the `mtls` feature and explicitly provisioned client CA | Implemented and locally qualified |
| QUIC | Optional `quic` feature; CLI `transport = "quic"` | One UDP QUIC connection per Session, one control stream and one bidirectional stream per external TCP connection | Platform roots; SNI verified | Not supported by the current Eggress adapter | Implemented and locally qualified; no custom CA option; transport-specific wrong-session, stale-session, replay, saturation, and half-close cases qualified |
| WebSocket/WSS | Optional `websocket` feature; CLI `transport = "websocket_tls"` | Separate TLS+WebSocket control and data connections | Configured or system roots; SNI verified | Not supported by current Eggtunnel WebSocket profile | Implemented; local end-to-end session/data test; close-during-relay and bounded backpressure cases qualified |
| Outbound proxy traversal | Optional `outbound-proxy` feature; CLI `outbound_proxy_env` | Listener-free Eggress connector dials before Eggtunnel TLS | Eggtunnel TLS remains end-to-end with configured roots and SNI | Proxy+mTLS unsupported | Single-hop HTTP CONNECT and SOCKS5 locally qualified; Basic auth and SOCKS5 username/password auth success/failure qualified; multi-hop chains supported through `__`-separated pproxy URI syntax with one two-hop SOCKS5+HTTP CONNECT end-to-end test; refusal, handshake timeout, and cancellation cases qualified |

QUIC and WebSocket do not change Service, authorization, TargetConnector, or ConnectionId
semantics. The CLI rejects custom CA and mTLS settings with QUIC rather than
silently dropping them. Service listeners remain TCP even when the control
Session uses QUIC over UDP. WebSocket uses WSS and rejects mTLS. Outbound proxy
credentials come from an environment variable; proxy+QUIC and proxy+mTLS are
rejected. WebSocket half-close behavior is limited by WebSocket full-connection
close semantics and is not qualified as TCP half-close equivalent. Proxy
credentials placed in the environment variable are redacted from Eggtunnel
diagnostics and the public `Snapshot` view; failures are recorded only as typed
termination categories.

## Known transport limitations

Remaining narrow gaps after transport qualification:

- WebSocket is still not qualified as TCP half-close equivalent because
  WebSocket's protocol-level close closes the entire connection. Qualification
  confirmed Eggtunnel's relay and the Eggress WebSocket adapter both close the
  underlying TCP connection promptly when the WebSocket peer closes, but the
  application relay does not observe a TCP-style write-half-close.
- Multi-hop chains are qualified through one SOCKS5+HTTP CONNECT integration
  test that covers the canonical `__`-separated pproxy URI syntax. Additional
  protocol combinations are unverified beyond the Eggress 1.0.14 public API's
  typed compatibility layer.

No other correctness or security gaps remain open against the
optional transport profiles.

## Release target evidence

| Target | Current evidence | Claim |
|---|---|---|
| `x86_64-unknown-linux-gnu` | Hosted release build, SHA-256 manifest, per-runner install/version smoke; local cross-check | Supported (build + install/version smoke) |
| `aarch64-unknown-linux-gnu` | Hosted release build, SHA-256 manifest, per-runner install/version smoke; local cross-check | Supported (build + install/version smoke) |
| `x86_64-apple-darwin` | Hosted release build, SHA-256 manifest, per-runner install/version smoke; local cross-check | Supported (build + install/version smoke) |
| `aarch64-apple-darwin` | Hosted release build, SHA-256 manifest, per-runner install/version smoke; independent consumer-side download/checksum/install/version verification | Supported (build + install/version smoke) |
| Windows, musl, armv7, Raspberry Pi/Le Potato variants | No release runner evidence; local check-only cross-compiles exist for `x86_64-pc-windows-gnu` and `armv7-unknown-linux-gnueabihf` but neither is installed, smoked, or released | Unsupported/unevaluated |

The release workflow produces archives, SHA-256 manifests, and build
attestations for the four supported targets. Rust crates `eggtunnel-proto`
and `eggtunnel` are published at `0.2.0` (see
[distribution](DISTRIBUTION.md)); downstream registry consumption is
qualified with a registry-dependent consumer build.
