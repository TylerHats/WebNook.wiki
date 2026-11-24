# Dynamic Legal Policies & Compliance

WebNook includes a built-in dynamic legal document engine serving **Terms & Conditions** (`/terms`) and **Privacy Policy** (`/privacy`) pages tailored automatically to each instance's configuration, backed by mandatory signup and existing-user re-consent enforcement.

| Dynamic Branded Policy View (`/privacy`) | Mandatory Non-Dismissible Gate Modal |
| :---: | :---: |
| ![Dynamic Privacy Policy Page](images/legal-dynamic-pages.png) | ![Mandatory Terms Acceptance Gate](images/legal-mandatory-gate.png) |

---

## Mandatory Consent & Versioning Lifecycle

```mermaid
flowchart TD
  SignUp["New User Registration (/register)"] -->|"Checkbox + Preview Modal"| AcceptNew["POST /api/auth/register (accepted_terms: true)"]
  LegacyOrBump["Existing User Logs In After Upgrade or Policy Bump"] --> CheckVer{"user.terms_accepted_version == current legal_version?"}
  CheckVer -->|"Yes"| Allow["Full Platform Access Granted"]
  CheckVer -->|"No"| Gate["Block Protected APIs (403 TERMS_ACCEPTANCE_REQUIRED) & Mount TermsAcceptanceGate"]
  Gate --> Choice{"User Decision"}
  Choice -->|"Accept & Continue"| Record["POST /api/auth/accept-terms -> Stamps Version & Timestamp"]
  Record --> Allow
  Choice -->|"Decline & Log Out"| Guest["Clear JWT & Cookie -> Redirect to / as Guest"]
```

---

## Dynamic Per-Instance Generation (`GET /api/legal/documents`)

Every time `/terms`, `/privacy`, registration previews, or the consent modal load, WebNook dynamically generates structured legal sections incorporating:

1. **Instance Branding & URL:** Populates configured `app_name`, custom `logo_url`, and canonical `site_url` (with smart proxy-header detection if unset).
2. **Operator & Compliance Metadata:** Displays **Operator / Organization Name**, clickable **Legal / Privacy Contact Email** (`mailto:`), **Governing Jurisdiction**, and **Minimum Age Requirement** (default `13+`).
3. **Live Feature & Integration Disclosures:** Automatically includes sections only for features active on the server (e.g., local SQLite/filesystem storage, scheduled backups, SMTP email delivery, Spotify OAuth search, Steam API, TMDB search, Apple Music embeds).
4. **Optional Custom Addenda:** Append community-specific guidelines via **Custom Terms Addendum** and hosting/retention disclosures via **Custom Privacy Addendum**.

---

## Admin Controls & Version Publishing

Configure all legal fields under **Admin → Config & System Suite → Terms & Privacy Policy Generator**:

- **Save Legal Settings:** Updates operator details and custom addenda immediately across `/terms` and `/privacy`.
- **Publish New Policy Version & Re-Prompt Users (`POST /api/admin/legal/bump-version`):** Atomically increments the instance policy version (e.g., `v1.0` → `v1.1`), stamps today's effective date, records the publishing admin's own consent so their session continues uninterrupted, and immediately requires all other users to accept the updated terms before accessing `/nook/*` editing, `/messages`, `/friends`, `/settings`, or `/admin`.
- **Audit Per-User Status:** The **User Accounts** tab shows green current-version badges (`v1.1`), amber outdated badges (`v1.0 (Outdated)`), or `Pending` status per account.
