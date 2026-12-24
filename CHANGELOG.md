# Changelog

[简体中文](CHANGELOG.zh-CN.md)

Notable changes, grouped by version. Dates are release dates (UTC+8). Downloads and validation notes are on [GitHub Releases](https://github.com/sihuangtech/probelune-node/releases).

## [0.1.2] - 2026-12-25

### Changed

- Container build uses Go 1.27.5 (previously 1.27.3).
- Container runtime uses Alpine 3.25.1 (previously 3.24.3).
- Go modules updated, including `github.com/miekg/dns` 1.1.74 and `golang.org/x/net` 0.65.0.

## [0.1.1] - 2026-11-03

The v0.1.1 source snapshot was refreshed on 2026-11-04.

### Added

- UDP checks with bounded text or hex requests and response-content assertions. Success requires a non-empty reply; a timeout does not prove that a port is closed.

### Changed

- TCP and UDP share policy-checked address resolution, pinned connections, deadlines and cancellation.
- One executor registry drives both task dispatch and advertised capabilities.
- Contracts dependency updated to `v0.1.1`.

### Fixed

- Crash while sorting the offline result queue when temporary files were renamed during reconnects.

## [0.1.0] - 2026-11-03

### Added

- Outbound-only registration, heartbeat and expiring task leases.
- HTTP/HTTPS, TCP, ICMP and DNS checks, plus bounded MTR and traceroute diagnostics when those tools are installed.
- CIDR access policy, pinned DNS dialing, explicit TLS behavior and validated process arguments.
- Idempotent results, persistent offline buffering, cancellation and credential revocation.
- Container and systemd deployment with English and Simplified Chinese documentation.

### Fixed

- Certificate-lifetime assertions now fail when the response did not use TLS.

[0.1.2]: https://github.com/sihuangtech/probelune-node/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/sihuangtech/probelune-node/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/sihuangtech/probelune-node/releases/tag/v0.1.0
