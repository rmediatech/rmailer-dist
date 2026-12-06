# 📱 RMailer (`rmailer-dist`) — Official Distribution & Verification Hub

> **Zero-Fee Mobile Carrier SMS/MMS Gateway Router, Constant-Time OTP & RFC 5321 Smuggling Defense**  
> *Zero cloud dependencies • Pure safe Rust • Musl static standalone binary • 100% Adversarial TDD Tested*

[![Release](https://img.shields.io/badge/Release-v0.5.0-brightgreen.svg)](https://github.com/rmediatech/rmailer-dist/releases/tag/v0.5.0)
[![Sovereign Lineage: 4E428019A109578B](https://img.shields.io/badge/lineage-4E428019A109578B-00e5ff.svg)](https://rmediatech.com)
[![Standard: SOVEREIGN-SIBLING-01](https://img.shields.io/badge/standard-SOVEREIGN--SIBLING--01-green.svg)](https://rmediatech.com)
[![Downloads](https://img.shields.io/badge/Downloads-rmediatech.com%2Fdownloads-blue.svg)](https://rmediatech.com/downloads)
[![Reality Crucible](https://img.shields.io/badge/Reality%20Crucible-Empirically%20Verified-brightgreen.svg)](#)
[![Twilio Fee: $0.00](https://img.shields.io/badge/Twilio_Fees-%240.00%2FSMS-brightgreen.svg)](#)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows-blue.svg)](#)
[![Arch](https://img.shields.io/badge/Arch-x86__64-blueviolet.svg)](#)
[![Provenance](https://img.shields.io/badge/Provenance-GPG%20Signed%20(SOVEREIGN--SIGN--01)-blueviolet.svg)](SOVEREIGN_RELEASE_KEY.asc)
[![Security Standard](https://img.shields.io/badge/security-AGY--RULE--SOVEREIGN-green.svg)](https://rmediatech.com)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%2FApache--2.0-blue.svg)](LICENSE)

<p align="center">
  <img src="assets/rmailer_emblem.svg" alt="RMailer Sovereign Mathematical Emblem" width="180" />
</p>

---

## 🏛️ Overview

**RMailer** is an enterprise-grade, zero-cloud mobile carrier SMS/MMS gateway router and constant-time OTP verification engine written in 100% safe Rust. By routing notifications and verification codes directly through carrier gateways (e.g., `5551234567@vtext.com` for Verizon, `5551234567@txt.att.net` for AT&T) via standard SMTP without proprietary third-party aggregators, RMailer completely eliminates Twilio, MessageBird, and AWS SNS fees (**$0.00/SMS**).

### Core Capabilities
* **Direct Carrier Routing ($0.00 Fees)**: Native, out-of-the-box routing across all 12 major North American mobile carriers with automated primary SMS to fallback MMS cascades.
* **Pooled SMTP Relay, Resend HTTPS & Rich MIME (`v0.5.0`)**: Pooled async RFC 5321/5322 **SMTP** (`STARTTLS`/`TLS`/`Plain`) or **Resend HTTPS**, plus `--html` multipart bodies and bounded `--attach` files (`10 MiB` per file, max `8` files).
* **Bounded `config.env` & LAN Hub Forwarding**: Unified cross-OS `config.env` (`64 KiB` safety cap), `config init` (`0600`), masked `config show`, and `RMAILER_REMOTE_URL` dispatch forwarding.
* **RFC 5321/5322 SMTP Smuggling Defense**: Hardened wire framing featuring RFC 5321 dot-stuffing (`\r\n.` $\to$ `\r\n..`), CRLF sanitization, and 998-byte RFC 5322 line limit enforcement.
* **Constant-Time OTP Verification**: 6-digit cryptographically random challenges with constant-time bitwise comparison, neutralizing timing side-channel enumeration.
* **Sliding-Window Rate Limiter**: Thread-safe per-recipient throttling to protect carrier gateway reputation and prevent SMS flooding.
* **Single Standalone Static Binary**: Statically linked against Musl libc, self-contained, with `<15MB` runtime footprint.

---

## 📦 Binary Verification & Download

Verified standalone binaries are distributed directly through the **[RMediaTech Sovereign Binary Vault](https://rmediatech.com/downloads)**:

| Platform | Architecture | Checksum (SHA-256) | Vault / Release Download |
| :--- | :--- | :--- | :--- |
| **Linux (Static Musl)** | `x86_64` | `1b2f5ab6645d05828b6c9b812f4541ff9742b821b0a51f7b7b0aae8168358753` | [Download (14 MB)](https://rmediatech.com/bin/rmailer) |
| **Windows (PE32+)** | `x86_64` | `53c74c0957d57cdb53f062a58ec0ab86ff58fe01e1f23fb23d2ff94f7b6aebf6` | [Download `.exe` (19 MB)](https://github.com/rmediatech/rmailer-dist/releases/download/v0.5.0/rmailer-v0.5.0-windows-x86_64.exe) |

### 1-Click Stream Download & Installation
```bash
# Linux — 1-Click Stream Install
curl -sSL https://rmediatech.com/install/rmailer | sh

# Linux — Direct Binary Download
curl -sSL https://rmediatech.com/bin/rmailer -o rmailer
chmod +x rmailer
```

```powershell
# Windows (PowerShell) — Direct Binary Download
Invoke-WebRequest -Uri "https://github.com/rmediatech/rmailer-dist/releases/download/v0.5.0/rmailer-v0.5.0-windows-x86_64.exe" -OutFile "rmailer.exe"
.\rmailer.exe config init
.\rmailer.exe --help
```

### Cryptographic Provenance Verification (`SOVEREIGN-SIGN-01`)
All releases are cryptographically sealed by `Rick Walker (Sovereign Release Signing Key) <rick@rmediatech.com>` (Key ID: `4E428019A109578B`):

```bash
# Import Public Key
curl -sSL https://rmediatech.com/SOVEREIGN_RELEASE_KEY.asc | gpg --import

# Verify Detached OpenPGP Signature
curl -sSL https://rmediatech.com/signatures/rmailer -o rmailer.asc
gpg --verify rmailer.asc rmailer
```

---

## 🚀 Quickstart (CLI & Persistent Local HTTP Daemon)

> **Live Dispatch Setup:** Run `rmailer config init` to create your `config.env` (`RESEND_API_KEY`, `RMAILER_FROM`, or your own `SMTP_HOST` / `SMTP_PORT` / `SMTP_USER` / `SMTP_PASS` relay), check it with `rmailer config show`, or pass `--dry-run` for $0.00 offline sandbox testing. Full examples (Resend, custom SMTP, LAN hub forwarding): see [docs/CONFIGURATION.md](docs/CONFIGURATION.md).

### Option A — Single-Shot CLI (Any Language / Cron / Subprocess)
```bash
# 1. Send transactional email (plain text, HTML, or bounded attachments)
rmailer send-email --to user@example.com --from noreply@yourdomain.com --subject "Welcome" --body "Hello!" --html "<h1>Welcome</h1>" --attach ./invoice.pdf --json

# 2. Send $0-Twilio carrier SMS notification
rmailer send-sms --carrier verizon --number 5551234567 --msg "Production deployment verified green."

# 3. Generate and send 6-digit OTP challenge
rmailer send-otp --carrier att --number 5559876543

# 4. Run offline simulation sandbox test
rmailer send-sms --dry-run --carrier tmobile --number 5550001111 --msg "Simulated ping"
```

### Option B — Persistent Local HTTP Daemon (`rmailer serve`)
Run RMailer as a local HTTP JSON microservice (`127.0.0.1:8090`, SQLite WAL OTP/idempotency custody) in **foreground** or **background**, without interfering with CLI commands:

```bash
# Start in foreground (Ctrl+C stops cleanly)
rmailer serve --listen 127.0.0.1:8090

# Or start detached in background and return immediately
rmailer serve --background --listen 127.0.0.1:8090

# Check status, stream live events in foreground (Ctrl+C detaches), or stop
rmailer daemon status --json
rmailer daemon attach
rmailer daemon stop

# Call from any app via HTTP:
curl -s http://127.0.0.1:8090/healthz
curl -s -X POST http://127.0.0.1:8090/v1/send/email \
  -H "Content-Type: application/json" \
  -d '{"to":"user@example.com","subject":"Welcome","body":"Hello!","html":"<p>Hello!</p>","idempotency_key":"signup-1"}'
```

---

## 🏛️ Mythological Lineage: Hermes (Ἑρμῆς) & The Sacred Unmediated Message

* **The Sovereign Messenger**: In Hellenic antiquity, **Hermes** was the swift messenger god who traversed boundaries between realms without answering to mortal gatekeepers or paying tolls at the crossing. He delivered authoritative messages intact, unread by prying eyes, and uncorrupted by middlemen.
* **Sovereign Architectural Role**: In our software fleet, **`rmailer`** emancipates operators from telecom aggregators and SaaS rent extraction (Twilio, MessageBird, AWS SNS). By interfacing directly with raw carrier SMTP SMS/MMS gateways using constant-time OTP challenges, it delivers zero-cost ($0.00) message routing with zero third-party telemetry.

---

## 🤝 Universal Sovereign Sibling Bloodline (`SOVEREIGN-SIBLING-01`)

Every compiled `rmailer` release binary embeds the immutable Sovereign Lineage Watermark (`4E428019A109578B`) and canary token preimage. When sibling solutions (`sekhmet`, `phylax`, `propylea`, `vigil`, `optic`) dispatch critical security alerts or verification OTPs:

* **Authenticated Sibling Ingress**: Sibling daemons execute a constant-time HMAC-SHA256 handshake ($\le 60$s anti-replay window) unlocking zero-throttle message queues and emergency SMS dispatch priority.

---

## 🧪 The Tri-Dimensional Reality Crucible (`SOVEREIGN-REALITY-3D-01`)

> *"A crucible is where raw metal enters the white-hot furnace to burn away every single impurity until only pure, unbreakable gold remains."*

We permanently reject superficial mocks. `rmailer` is tempered across a **Tri-Dimensional Reality Crucible**:

1. **Dimension 1: The Golden Path & Zero-Fee Conformance**:
   - Out-of-the-box direct carrier routing across all 12 major North American mobile carriers with zero per-message aggregator fees.
   - Smooth primary SMS to MMS fallback cascades when character limits exceed 160 bytes.
2. **Dimension 2: The Adversarial Red Crucible (SMTP Smuggling & Timing Defense)**:
   - Evaluated against live weaponized SMTP smuggling batteries: RFC 5321 dot-stuffing (`\r\n.` $\to$ `\r\n..`), CRLF header injection neutralization, and 998-byte RFC 5322 line-folding clamps.
   - Constant-time 6-digit OTP verification eliminates instruction-timing side channels.
3. **Dimension 3: Ambient Environmental Chaos & Telecom Gateway Physics**:
   - Resilient against remote carrier SMTP timeout spikes, DNS MX record failures, and recipient rate-limit backpressure.

```bash
# Verify detached OpenPGP signature
$ gpg --verify SHA256SUMS.asc SHA256SUMS
$ sha256sum -c SHA256SUMS --ignore-missing
```

---

## 🛡️ License & Provenance

Dual-licensed under MIT OR Apache-2.0. Cryptographically sealed by Rick Walker (`4E428019A109578B`).
