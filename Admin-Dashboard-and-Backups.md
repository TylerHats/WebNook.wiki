# Admin Dashboard, Branding & Backups

Administrators (`role === 'admin'`) manage platform branding, mail delivery, compliance policies, backups, third-party integrations, and user moderation from `/admin`.

| Admin Config, Legal & Backup Controls | User Accounts & Legal Acceptance Table |
| :---: | :---: |
| ![Admin Configuration & Backup Suite](images/admin-config.png) | ![Admin Users Table with Legal Version Status](images/admin-users-terms.png) |

---

## Compressed Backup & Safe Restore Lifecycle

```mermaid
flowchart LR
  Trigger["Manual Click or Hourly/Daily/Weekly Schedule"] -->|"Create Compressed Backup (.tar.gz)"| Ckpt["Flush SQLite WAL Checkpoint"]
  Ckpt --> Pack["Bundle webnook.db + branding/ + uploads/"]
  Pack --> Prune["Enforce Configured Retention Limit"]
  Prune --> Archive["Saved Archive (DATA_DIR/backups/*.tar.gz)"]
  Archive -->|"Authenticated Bearer Download"| Local["Offsite Administrator Snapshot"]
  Archive -->|"Pre-Validated Restore"| Scan["Verify No Traversal or Symlinks -> Unpack & Migrate"]
```

---

## Administration Tabs Reference

- **System Metrics:** Monitor total users, active Nooks, direct/group messages, upload disk utilization, and host environment health.
- **User Accounts & Announcements:**
  - Broadcast global announcements or targeted direct notifications (with automatic email dispatch when SMTP is enabled) and respond in the private Bug Reports & Support channel.
  - Inspect user **Terms** acceptance badges (`v1.1`, `v1.0 (Outdated)`, `Pending`), promote/demote roles, **Disable** / re-enable accounts (enforced immediately on existing JWT tokens and uploads), trigger **Reset Pass**, or delete accounts cleanly.
- **Config & System Suite:**
  - **Whitelabel Branding:** Update **Application Name**, **Public Site URL** (with one-click **Use Current Origin**), and upload a custom PNG/JPG/WebP/GIF logo used across the navbar, favicon, and PWA icons.
  - **SMTP Mail Engine:** Configure host, port, TLS mode, credentials, sender address, optional **Allow Self-Signed TLS Certificates** toggle for homelab/local relays, and test dispatch.
  - **Password Complexity Policy:** Enforce minimum length and uppercase/lowercase/number/special character requirements across setup, signup, and password resets.
  - **Terms & Privacy Policy Generator:** Customize operator identity, legal email, jurisdiction, minimum age, optional custom addenda, and click **Publish New Policy Version & Re-Prompt Users**.
  - **Compressed Backup & Schema-Aware Restore Suite:** Create on-demand `.tar.gz` archives or schedule automatic `hourly`, `daily`, or `weekly` backups with retention pruning (`3`, `5`, `10`, `20`, `50`, or unlimited). Downloads stream safely using `Authorization: Bearer` requests (never query tokens).
  - **Factory Reset / Wipe:** Confirms full cleanup returning an instance back to the Setup Wizard (`/setup`).
- **Integrations & API Keys:** Configure and test Spotify OAuth credentials, Steam Web API key, TMDB v3 API key, and Apple Music integration status.
- **Self-Updater:** Switch between `stable`, `beta`, and `alpha` tracks with accurate semver tag comparison for both container deployments and git-based bare-metal installs.
