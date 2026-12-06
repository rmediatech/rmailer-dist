# 📋 Changelog (`rmailer`)

All notable changes to **RMailer** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.5.0] - 2026-12-05

### Pooled SMTP, Rich MIME (HTML + Attachments), OJP Split & Diagonal Crucible
- **Rich Email (`--html` & `--attach`)**: Added MIME HTML + plain-text multipart bodies and bounded file attachments (`MAX_ATTACHMENT_BYTES = 10 MiB`, `MAX_ATTACHMENTS = 8`) across both Resend HTTPS (`base64`) and native SMTP (`lettre`), plus `html` JSON support on `/v1/send/email`.
- **Pooled Async SMTP (`rmailer-smtp`)**: Switched `AsyncSmtpTransport` to connection pooling (`lettre` `pool` + `tokio1-rustls-tls`) so repeated dispatches reuse live TLS sessions instead of re-handshaking per message.
- **Bounded Config Loader & OJP Modularity (`rmailer-cli` / `rmailer-smtp`)**: Split monolithic files into focused One-Job-Principle modules (`dispatcher.rs`, `smtp_driver.rs`, `config_loader.rs`, `config_cmd.rs`, `daemon_http.rs`, `daemon_routes_send.rs`) and enforced a `64 KiB` (`MAX_CONFIG_BYTES`) allocation-bomb cap on `config.env`.
- **Diagonal Cross-OS Forwarding Fix (`handlers.rs`)**: Fixed `RMAILER_REMOTE_URL` forwarding so client nodes only send `--from` when explicitly supplied, preserving the Hub's authoritative `RMAILER_FROM` across Windows-to-Linux dispatches.

---

## [0.4.0] - 2026-12-05

### Plug-and-Play Multi-Provider Architecture & Zero-Hardcoding Rebuild
- **Unified Cross-OS `config.env` Loader (`rmailer-cli`)**: Replaced legacy hardcoded defaults and personal paths with a unified `config_loader` shared by both single-shot CLI commands and `rmailer serve` (`CLI flag > env var > config.env > neutral default`) across Linux (`~/.config/rmailer/config.env`) and Windows (`%APPDATA%\rmailer\config.env`).
- **Bring-Your-Own Mail Provider (`rmailer-smtp`)**: Added native async RFC 5321/5322 **SMTP Relay** transport (`STARTTLS`, `TLS`, `Plain` via `lettre` + `rustls`) alongside **Resend-compatible HTTPS** (`RESEND_API_KEY` + custom `RMAILER_API_URL`) and `$0.00` simulation sandbox.
- **New `config init` & `config show` Commands**: Generates a `0600`-permission starter `config.env` and inspects effective settings with all secrets masked.
- **Explicit LAN Hub Forwarding (`RMAILER_REMOTE_URL` / `--remote`)**: Lets secondary devices on a LAN forward CLI dispatches through a primary `rmailer serve` hub authenticated with `RMAILER_DAEMON_TOKEN`.

---

## [0.3.0] - 2026-12-05

### Persistent Local HTTP Daemon & Windows Support
- Added `rmailer serve` (foreground & `--background`) with loopback-by-default bind, optional `--allow-remote` + constant-time `RMAILER_DAEMON_TOKEN` auth, SQLite WAL OTP/idempotency custody, `daemon status|attach|stop`, CLI `--json`, and Windows PE32+ (`x86_64`) support.

---

## [0.2.0] - 2026-11-07

### Architectural Ground-Floor Rebuild (`SOVEREIGN-CHANGELOG-E2E-01`)

- **`[Protocol]` & `[Crucible/TDD]` RFC 5321/5322 SMTP Smuggling Defense, Dot-Stuffed Wire Serializer, Constant-Time OTP Verification & Carrier Failover Cascade (`rmailer-smtp`, `rmailer-core`)**:
  - **Root Cause Dissection**: In `v0.1.0`, `Envelope::email` checked only the `to` address for `\r`, `\n`, and `\0`, leaving `subject` and `from` headers in `Envelope::sms`, `Envelope::mms`, and `Envelope::email` vulnerable to CRLF header smuggling (`Bcc:`/`Cc:`/`Content-Type:` injection), Unicode Line/Paragraph Separators (`\u{2028}`/`\u{2029}`), and RFC 5322 `> 998` byte line overflows. Furthermore, `OtpChallenge::verify` used standard string equality (`==`) susceptible to byte-by-byte timing side-channels.
  - **Architectural & Mathematical Resolution**:
    1. Engineered `validate_smtp_header_value` in `rmailer-smtp::envelope` enforcing the RFC 5322 998-byte ceiling, rejecting all ASCII control bytes, `\r`, `\n`, `\0`, Unicode `\u{2028}`/`\u{2029}`, and injected `Bcc:`/`Cc:`/`Content-Type:` directives across `from`, `to_address`, and `subject`.
    2. Implemented `Envelope::to_rfc5322_wire_message()` performing RFC 5321 dot-stuffing (`\r\n.` $\to$ `\r\n..`) so untrusted message bodies cannot prematurely terminate an SMTP `DATA` block (`SOVEREIGN-SMTP-SMUGGLE-DEFENSE-01`).
    3. Upgraded `OtpChallenge::verify` to execute a constant-time bitwise XOR accumulator over candidate and expected OTP bytes, eliminating timing enumeration.
    4. Added `Carrier::failover_gateway_addresses` returning deduplicated `[primary_sms_gateway, fallback_mms_gateway]` cascades across all 12 North American carriers.
  - **Empirical Verification**: Verified via `crates/rmailer-smtp/tests/test_adversarial_smtp_smuggling.rs` and the 6-Tier Red-Team Crucible.

---

## [0.1.0] - 2026-09-13

### Added
- Initial sovereign release of `rmailer` supporting 12 North American carrier SMS/MMS gateways, 6-digit OTP challenges, sliding-window rate limiting, and `$0.00` offline simulation sandboxing.
