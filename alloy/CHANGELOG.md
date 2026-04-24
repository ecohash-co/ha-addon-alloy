# Changelog

## 1.1.0 - 2026-04-24

### Added
- `parse_ha_log_level` option (default `false`): extracts the Python application log level (`DEBUG`/`INFO`/`WARNING`/`ERROR`/`CRITICAL`) from Home Assistant Core and Supervisor log lines and exposes it as the `ha_level` label. Scoped via `stage.match` so other journal streams are unaffected. Opt-in to preserve backward compatibility.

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
