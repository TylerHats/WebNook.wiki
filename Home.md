# Welcome to the WebNook Wiki

**WebNook** is a self-hosted personal space and social platform combining nostalgic 90s/2000s profile customization (themes, custom CSS/HTML cards, playlists, anchored stickers, guestbooks) with modern security, Passkeys/2FA, real-time messaging, whitelabel branding, and single-container deployment.

![WebNook Cyberpunk Y2K Profile Showcase](images/theme-cyberpunk.png)

---

## Key Capabilities (`v3.4.0`)

| Area | Highlights | Guide |
| :--- | :--- | :--- |
| **Deployment & Upgrades** | Single Docker image (`tylerhats/webnook`), OOBE setup wizard, non-destructive SQLite schema migrations (`v14`) | [Installation & Upgrading](Installation-and-Upgrading) |
| **Theme Engine** | 23 curated themes in 5 collapsible bookshelves, 5-channel color pickers, Style & Pop overrides, Sound FX & ambient overlays | [Themes & Customization](Themes-and-Customization) |
| **Visual Sticker Studio** | Dual-anchor coordinate engine (`Pin to Card` + `Free Canvas`), Desktop/Tablet/Mobile preview modes, Undo/Redo, custom uploads | [Visual Sticker Studio](Visual-Sticker-Studio) |
| **Dynamic Legal Compliance** | Auto-generated Terms & Conditions (`/terms`) & Privacy Policy (`/privacy`) with mandatory non-dismissible consent gate | [Legal Policies & Compliance](Legal-Policies-and-Compliance) |
| **Security & Auth** | Auto-generated `.jwt_secret`, Passkeys (WebAuthn), TOTP 2FA verification, password reset flow, HTML/CSS/SSRF/tar-slip guards | [Security & Authentication](Security-and-Authentication) |
| **Administration** | Whitelabel branding, SMTP engine, policy version publisher, compressed `.tar.gz` backups/restore, integrations & self-updater | [Admin Dashboard & Backups](Admin-Dashboard-and-Backups) |

---

## System Architecture Overview

```mermaid
flowchart LR
  Browser["Browser & PWA Client"] -->|"React SPA / Socket.IO"| Server["Express + Socket.IO Server (Port 4000)"]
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
  tylerhats/webnook:latest
```

Then open `http://localhost:4000` in your browser to complete the 3-step Setup Wizard.
