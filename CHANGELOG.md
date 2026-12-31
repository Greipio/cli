# Changelog

## 3.0.3 — 2026-12-31

### Changed

- Updated dependencies: axios 1.22.0 → 1.23.0, commander 12.0.0 → 15.1.0, eslint-plugin-import 2.29.1 → 2.32.0.
- Migrated the CLI to ESM for commander 15 compatibility.
- Dependabot PRs now routed to maintainers; scheduled version updates disabled (security updates only).

## 3.0.0 — 2026-03-19

### Breaking

- CLI targets **Greip API v2** (`https://v2.greipapi.com`) with **Bearer** auth after `ggip login`.
- Updated paths for lookup, IP score (`threats`), bulk, country, ASN, BIN, IBAN, email, phone, and POST profanity.
- JSON output reflects v2 `data` field shapes.

### Added

- Live Jest integration tests (`GREIP_TOKEN` required).
