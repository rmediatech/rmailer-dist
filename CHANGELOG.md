# 📋 Changelog (`rmailer`)

All notable changes to **RMailer** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
