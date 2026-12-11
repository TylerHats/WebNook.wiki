# Welcome to the WebNook Wiki

**WebNook** is a self-hosted personal space and social platform combining nostalgic 90s/2000s profile customization (themes, custom CSS/HTML cards, playlists, anchored stickers, guestbooks) with modern security, Passkeys/2FA, real-time messaging, whitelabel branding, and single-container deployment.

![WebNook Cyberpunk Y2K Profile Showcase](images/theme-cyberpunk.png)

---

## Key Capabilities (`v3.7.3`)

| Area | Highlights | Guide |
| :--- | :--- | :--- |
| **Deployment & Upgrades** | Single Docker image (`tylerhats/webnook`), OOBE setup wizard, non-destructive SQLite schema migrations (`v17`), `ORIGIN` / `TRUST_PROXY` reverse-proxy settings | [Installation & Upgrading](Installation-and-Upgrading) |
| **Theme Engine v2** | 34 curated themes in 5 bookshelves, declarative theme modules, SVG cursors & trails, Web Audio recipes, 34 Easter Eggs, 5-channel color pickers & AST-sandboxed custom CSS | [Themes & Customization](Themes-and-Customization) · [Creating Themes](Creating-Themes) |
| **Visual Sticker Studio** | Dual-anchor coordinate engine (`Pin to Card` + `Free Canvas`), Desktop/Tablet/Mobile preview modes, Undo/Redo, custom uploads | [Visual Sticker Studio](Visual-Sticker-Studio) |
| **Dynamic Legal Compliance** | Auto-generated Terms & Conditions (`/terms`) & Privacy Policy (`/privacy`) with mandatory non-dismissible consent gate | [Legal Policies & Compliance](Legal-Policies-and-Compliance) |
| **Security & Auth** | `HttpOnly` cookie sessions with device revocation, Origin/Referer CSRF checks & CSP, Passkeys (WebAuthn), TOTP 2FA, poisoning-resistant reset links, HTML/CSS/SSRF/tar-slip guards | [Security & Authentication](Security-and-Authentication) |
| **Administration** | Whitelabel branding, SMTP engine & configurable email footer, policy version publisher, scheduled `.tar.gz` backups/restore, media storage quotas, integrations & in-app updater | [Admin Dashboard & Backups](Admin-Dashboard-and-Backups) |

---

## System Architecture Overview

```mermaid
flowchart LR
  Browser["Browser & PWA Client"] -->|"React SPA / REST + SSE (/api/events)"| Server["Express Server (Port 4000)"]
  Server --> AuthMW["JWT, Disabled-User & Legal Gate Middleware"]
  AuthMW --> Routes["API Routes (Auth, Nook, Social, Messages, Legal, Admin)"]
  Routes --> SQLite[("SQLite WAL (DATA_DIR/webnook.db)")]
  Routes --> Media["Media Service (ffmpeg + Multer Uploads)"]
  Media --> Disk["Persistent Media (/app/backend/uploads)"]
  Routes --> Backups["Compressed Archives (/app/backend/data/backups)"]
  Routes --> External["Optional Integrations (SMTP, Spotify, Steam, TMDB)"]
```

---

## Quick Start with Docker

```bash
docker run -d \
  --name webnook-app \
  --restart unless-stopped \
  -p 4000:4000 \
  -v webnook-data:/app/backend/data \
  -v webnook-uploads:/app/backend/uploads \
  -e ORIGIN=https://nook.example.com \
  tylerhats/webnook:latest
```

> Set `ORIGIN` to the public URL people use to reach your instance (password-reset and verification links are built from it or from **Admin → Config → Public Site URL**). Behind a reverse proxy, also set `TRUST_PROXY` (`1` for a single proxy hop, or the proxy's IP/CIDR). See [Installation & Upgrading](Installation-and-Upgrading#environment-variables-reference) for every variable.

Then open `http://localhost:4000` in your browser to complete the 3-step Setup Wizard.
