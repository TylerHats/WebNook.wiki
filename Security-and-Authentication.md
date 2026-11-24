# Security & Authentication

WebNook is built for trusted self-hosted communities and applies layered backend and frontend protections by default.

| Login, Passkeys & Recovery (`/login`) | Account Settings & Release Verification |
| :---: | :---: |
| ![Login & Passkey Authentication](images/auth-login.png) | ![Account Settings About WebNook Modal](images/settings-about.png) |

---

## Defense-in-Depth Request & Media Pipeline

```mermaid
flowchart LR
  Req["Incoming HTTP / WS Request"] --> RL["Per-IP Rate Limiters (Auth & Reset)"]
  RL --> Auth["Header / Cookie JWT Verification (No ?token= Queries)"]
  Auth --> Disabled{"is_disabled?"}
  Disabled -->|"1"| Block403["Reject 403 ACCOUNT_DISABLED"]
  Disabled -->|"0"| Legal{"Legal Version Match?"}
  Legal -->|"Outdated"| Terms403["Reject 403 TERMS_ACCEPTANCE_REQUIRED"]
  Legal -->|"Current"| Guards["Handler Security Guards"]
  Guards --> XSS["HTML / CSS / URL Sanitizers"]
  Guards --> SSRF["External Fetch SSRF & Size Guards"]
  Guards --> Upload["Multer Extension + MIME Allowlist + Media ACL"]
  Guards --> Archive["tar Pre-Validation (Reject Traversal & Symlinks)"]
```

---

## Authentication, MFA & Password Recovery

- **Persistent Auto-Generated `JWT_SECRET`:** When `JWT_SECRET` is omitted from environment variables, WebNook generates a cryptographically random 64-byte hex key on startup and persists it with restrictive file permissions (`0600`) at `DATA_DIR/.jwt_secret`. Bearer headers (`Authorization: Bearer <token>`) and HTTP cookies handle auth everywhere — query-string `?token=` authentication is disabled across downloads, media, and WebSockets.
- **Passkeys (WebAuthn / FIDO2):** Sign in using hardware security keys or platform biometrics (`TouchID`, `FaceID`, `Windows Hello`) bound to `RP_ID` / `ORIGIN` (with automatic 5-minute TTL pruning of pending challenges).
- **TOTP 2FA with Confirmed Disable:** Manage authenticator codes under **Account Settings**. Disabling TOTP 2FA (`POST /api/mfa/totp/disable`) requires confirming either your current account password or a valid 6-digit authenticator code.
- **Self-Service Password Reset (`/forgot-password`, `/reset-password`):** Requires **SMTP** and canonical **Public Site URL** under **Admin → Config & System Suite**. Reset links never expose raw `reset_token` secrets in API JSON responses and expire after 1 hour or single use (`GET /api/auth/reset-password/validate`).

---

## Input Sanitization, SSRF & Media Isolation

- **Zero-Trust Content Sanitization:** Custom HTML cards (`sanitizeHtml`), custom CSS overrides (`sanitizeCss`), Markdown links/images (`isSafeUrl`), notification targets, and outbound HTML email templates strip dangerous elements, event handlers, `@import` rules, and non-HTTP(S) schemes.
- **Strict Media Pipeline & Serving:**
  - Image uploads (`PNG`, `JPG`, `WebP`, `GIF`, max `25 MB`) and audio uploads (`MP3`, `WAV`, `OGG`, `FLAC`, `M4A`, `AAC`, `OPUS`, `WEBM`, max `50 MB`) validate both MIME type and extension before disk write or `ffmpeg` processing.
  - `/uploads/*` and `/branding/*` enforce strict path containment, verify active user status & Nook privacy/friendship visibility ACLs, and serve `X-Content-Type-Options: nosniff` alongside restrictive sandbox headers.
- **SSRF & Archive Protection:** Outbound Spotify/Steam/TMDB requests enforce protocol validation, private/loopback IP blocking, short timeouts, and capped redirects/payload sizes. `.tar.gz` backup restores pre-scan entries before extraction to reject path traversal (`..`), absolute paths, and symbolic/hard links.
