# Changelog

## 1.0.1 - 2026-07-26

### Fixed
- Container log lines no longer inherit the journal priority as their `level`
  label. dockerd logs container stdout at priority "info" and stderr at "err"
  regardless of message content, so add-ons logging to stderr had every line
  labelled `level=error`. The level is now parsed from the log line itself;
  lines without a recognisable level token are left unlevelled so Loki's own
  level detection applies.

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
