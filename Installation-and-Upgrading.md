# Installation & Upgrading Guide

## Docker Compose (Recommended)

WebNook is published on Docker Hub as [`tylerhats/webnook`](https://hub.docker.com/r/tylerhats/webnook).

```yaml
version: '3.8'

services:
  webnook:
    image: tylerhats/webnook:latest
    container_name: webnook-app
    restart: unless-stopped
    ports:
      - "4000:4000"
    environment:
      - PORT=4000
      - NODE_ENV=production
      # Optional: Auto-generates & persists in /app/backend/data/.jwt_secret if omitted
      # - JWT_SECRET=replace_with_strong_64_char_random_secret
      - ORIGIN=http://localhost:4000
      - RP_ID=localhost
    volumes:
      - webnook-data:/app/backend/data
      - webnook-uploads:/app/backend/uploads

volumes:
  webnook-data:
  webnook-uploads:
```

Start the stack:

```bash
docker compose up -d
```

Visit `http://localhost:4000` to launch the Out-Of-The-Box Experience (OOBE) Setup Wizard and configure your instance name, logo, and initial administrator account.

| Setup Wizard (Step 1) | Welcome Home Screen |
| :---: | :---: |
| ![OOBE Setup Wizard](images/oobe-setup.png) | ![WebNook Home Page](images/home-gallery.png) |

---

## Safe Upgrading (`v3.3.x` → `v3.4.0+`)

All persistent instance state (`webnook.db`, `.jwt_secret`, custom branding logos, `.tar.gz` backups, avatars, banners, stickers, uploaded audio tracks, and group chat icons) lives inside `/app/backend/data` and `/app/backend/uploads`.

```mermaid
flowchart LR
  Old["Running v3.3.x Container"] -->|"1. Download Snapshot"| Backup["Create Compressed Backup (.tar.gz)"]
  Backup -->|"2. Pull & Recreate"| NewImg["Start tylerhats/webnook:3.4.0"]
  NewImg -->|"3. Automatic on Boot"| Mig["Run SQLite Migration v14"]
  Mig -->|"4. Preserves Data & Stickers"| Gate["Prompt Legacy Users for Policy Consent"]
  Gate -->|"5. Accept Terms"| Ready["Active Session Ready"]
```

1. *(Recommended)* Create and download a snapshot first via **Admin → Config & System Suite → Create Compressed Backup (.tar.gz)**.
2. Pull the updated image and recreate the container while keeping the same named volumes or bind mounts:
   ```bash
   docker compose pull
   docker compose up -d
   ```
3. **Automatic Migrations:** SQLite migration **v14** adds legal acceptance columns, dual-anchor sticker columns (`anchor_type`, `anchor_id`), and 10 query performance indexes without altering or deleting existing profiles, cards, messages, media, or stickers. Legacy stickers automatically retain `anchor_type: 'container'` with their exact saved percentages.
4. **First Login Policy Prompt:** Existing accounts upgrading from pre-`v3.4.0` releases will be prompted once on next login or page load to review and accept the instance's **Terms & Conditions** and **Privacy Policy**. Choosing **Decline & Log Out** logs the session out cleanly to `/` as a guest.

---

## Bare-Metal / Linux Local Install

Requirements:
- **Node.js 18+** and **npm**
- **`ffmpeg`** installed on `PATH` (recommended for lossless WebP image processing and 44.1 kHz MP3 audio transcoding; if omitted or via custom `FFMPEG_PATH`, uploads gracefully validate and store files directly)

```bash
git clone https://github.com/TylerHats/WebNook.git
cd WebNook
./install.sh
npm start
```

---

## Environment Variables Reference

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `PORT` | `4000` | HTTP/HTTPS listener port |
| `NODE_ENV` | `production` | Express runtime mode |
| `DATA_DIR` | `/app/backend/data` (container) | Path storing `webnook.db`, `.jwt_secret`, `branding/`, and `backups/` |
| `JWT_SECRET` | Auto-generated in `DATA_DIR/.jwt_secret` | HMAC signing secret for authentication tokens |
| `ORIGIN` | *(Optional)* | Explicit allowed external origin for CORS & WebAuthn |
| `RP_ID` | *(Optional)* | WebAuthn Passkey Relying Party ID (domain without port) |
| `FFMPEG_PATH` | `/usr/bin/ffmpeg` or `ffmpeg` | Custom path to `ffmpeg` binary |
| `SSL_CERT` / `SSL_KEY` | *(Optional)* | TLS certificate and private key paths for direct HTTPS mode |
