# Changelog

## 1.1.0 - 2026-05-20

### Added
- `journal_priority_as_level` option (default `true`). Setting it to `false` skips the journal-priority → `level` label relabel rule, which lets Loki's `discover_log_levels` pick up the level from structured (e.g. JSON) log content instead of the fixed priority Docker's `journald` driver assigns per stream.

## 1.0.0 - 2026-02-21

### Added
- Initial release
- Grafana Alloy v1.13.1
- Systemd journal log shipping to Loki
- Journal field relabeling (unit, hostname, syslog_identifier, transport, container_name, level)
- Debug UI on port 12345
- Configurable Loki URL, log level, and additional config
- Watchdog health check via Alloy's `/-/ready` endpoint
- Support for amd64 and aarch64 architectures
