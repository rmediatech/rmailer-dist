# 📱 RMailer (`rmailer-dist`) — Official Distribution & Verification Hub

> **Zero-Fee Mobile Carrier SMS/MMS Gateway Router, Constant-Time OTP & RFC 5321 Smuggling Defense**  
> *Zero cloud dependencies • Pure safe Rust • Musl static standalone binary • 100% Adversarial TDD Tested*

[![Release](https://img.shields.io/badge/Release-v0.2.0-brightgreen.svg)](https://github.com/rmediatech/rmailer-dist/releases/tag/v0.2.0)
[![Downloads](https://img.shields.io/badge/Downloads-rmediatech.com%2Fdownloads-blue.svg)](https://rmediatech.com/downloads)
[![Twilio Fee: $0.00](https://img.shields.io/badge/Twilio_Fees-%240.00%2FSMS-brightgreen.svg)](#)
[![Platform](https://img.shields.io/badge/Platform-Linux%20(Musl%20Static)-blue.svg)](#)
[![Arch](https://img.shields.io/badge/Arch-x86__64%20%7C%20aarch64-blueviolet.svg)](#)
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
* **RFC 5321/5322 SMTP Smuggling Defense**: Hardened wire framing featuring RFC 5321 dot-stuffing (`\r\n.` $\to$ `\r\n..`), CRLF sanitization, and 998-byte RFC 5322 line limit enforcement.
* **Constant-Time OTP Verification**: 6-digit cryptographically random challenges with constant-time bitwise comparison, neutralizing timing side-channel enumeration.
* **Sliding-Window Rate Limiter**: Thread-safe per-recipient throttling to protect carrier gateway reputation and prevent SMS flooding.
* **Single Standalone Static Binary**: Statically linked against Musl libc, self-contained, with $<15\text{MB}$ memory footprint.

---

## 📦 Binary Verification & Download

Verified standalone binaries are distributed directly through the **[RMediaTech Sovereign Binary Vault](https://rmediatech.com/downloads)**:

| Platform | Architecture | Checksum (SHA-256) | Vault Download |
| :--- | :--- | :--- | :--- |
| **Linux (Static Musl)** | `x86_64` | `925951ae9f7da8936b3934c56ec4738a6689e52b3abce1b580243dd6277e77dc` | [Download (8.5 MB)](https://rmediatech.com/bin/rmailer) |

### 1-Click Stream Download & Installation
```bash
# 1-Click Stream Install
curl -sSL https://rmediatech.com/install/rmailer | sh

# Or Direct Binary Download
curl -sSL https://rmediatech.com/bin/rmailer -o rmailer
chmod +x rmailer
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

## 🚀 Quickstart

```bash
# Send carrier SMS notification
rmailer send-sms --carrier verizon --number 5551234567 --msg "Production deployment verified green."

# Generate and send 6-digit OTP challenge
rmailer otp issue --carrier att --number 5559876543

# Run offline simulation sandbox test
rmailer send-sms --dry-run --carrier tmobile --number 5550001111 --msg "Simulated ping"
```

---

## 🛡️ License & Provenance

Dual-licensed under MIT OR Apache-2.0. Cryptographically sealed by Rick Walker (`4E428019A109578B`).
