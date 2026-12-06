# ⚙️ RMailer Configuration Guide (`config.env`)

RMailer reads configuration cleanly across **Linux** and **Windows** with zero hardcoded vendor lock-in.

**Precedence order:** `CLI flags` > `Environment variables` > `config.env` > `Safe defaults`

---

## 1. Quick Setup (Linux & Windows)

Create your starter config file (automatically secured with `0600` permissions on Linux/macOS):

```bash
rmailer config init
```

Default config locations checked automatically (first match wins):
1. `--config <path>` flag or `RMAILER_CONFIG` env var
2. `./config.env` or `./.env` (current directory)
3. **Linux/macOS:** `$XDG_CONFIG_HOME/rmailer/config.env` or `~/.config/rmailer/config.env`
4. **Windows:** `%APPDATA%\rmailer\config.env` or `%USERPROFILE%\.config\rmailer\config.env`
5. **Linux system-wide:** `/etc/rmailer/config.env`

Verify active settings anytime (secrets are masked):

```bash
rmailer config show
rmailer test-auth
```

---

## 2. Choose Your Mail Provider

### Option A — Resend (or Resend-Compatible HTTPS API)
```env
RMAILER_PROVIDER=resend
RESEND_API_KEY="re_your_api_key_here"
RMAILER_FROM="YourApp <no-reply@yourdomain.com>"
RMAILER_BRAND="YourApp"

# Optional: point to a custom Resend-compatible endpoint
# RMAILER_API_URL="https://api.resend.com/emails"
```

### Option B — Any Custom SMTP Server (Self-Hosted, SES, Fastmail, Mailgun, etc.)
```env
RMAILER_PROVIDER=smtp
RMAILER_FROM="YourApp <no-reply@yourdomain.com>"
RMAILER_BRAND="YourApp"

SMTP_HOST="smtp.yourdomain.com"
SMTP_PORT=587
SMTP_USER="your_smtp_username"
SMTP_PASS="your_smtp_password"
SMTP_TLS=starttls   # starttls (587) | tls (465) | plain (25/local relay)
```

> With `RMAILER_PROVIDER=auto` (default), RMailer automatically uses **SMTP** if `SMTP_HOST` is set, **Resend** if `RESEND_API_KEY` is set, or **$0.00 Simulation Sandbox** if neither is set.

---

## 3. Send Without Repeating Flags

Once `config.env` is set, both the CLI and HTTP daemon pick it up automatically:

```bash
# Single-shot CLI
rmailer send-email --to user@example.com --subject "Hello" --body "It works!" --json
rmailer send-sms --carrier verizon --number 555-123-4567 --msg "Alert" --json

# Persistent HTTP daemon (reads config.env automatically)
rmailer serve --background
```

---

## 4. Multi-Device LAN Hub Setup (Optional)

Run one primary `rmailer serve` hub on your LAN so all your devices share one rate-limiter, idempotency ledger, and mail credential:

**On the Hub machine (`192.168.1.50`):**
```env
RMAILER_LISTEN="192.168.1.50:8090"
RMAILER_DAEMON_TOKEN="use-a-long-random-16plus-char-secret"
```
```bash
rmailer serve --allow-remote
```

**On Secondary Devices (laptop, workstation, etc.):**
```env
RMAILER_REMOTE_URL="http://192.168.1.50:8090"
RMAILER_DAEMON_TOKEN="use-a-long-random-16plus-char-secret"
```
Now any `rmailer send-email` / `send-sms` / `send-otp` command on the secondary device automatically forwards to your LAN hub. *(For untrusted networks outside a private LAN, place `rmailer serve` behind a TLS reverse proxy such as `propylea`.)*
