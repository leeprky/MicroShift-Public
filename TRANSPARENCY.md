# MicroShift Architecture &amp; Data-Flow Transparency

**MicroShift** by **MicroStudios (MicroStudiosUK Limited)** is engineered to be **local-first, privacy-respecting, and independently auditable**. This document explains how your shift patterns, pay profiles, and tax settings are stored, backed up, exported, and deleted under **UK GDPR** and the **Data Protection Act 2018 (DPA 2018)**.

---

## 1. Local-First Encrypted Storage (Default)

- **No Account Required:** Every core feature runs 100% locally on your device without creating an account:
  - 1-Tap Rota Paint Mode &amp; pattern generation (`4-on / 4-off`, `Panama 2-2-3`, `Continental`, `3-Week NHS Rota`)
  - Gross-to-Net UK Take-Home Pay estimates (PAYE, Class 1 NI, Student Loan, Pension)
  - NHS AfC Band 2-8 unsocial hour presets
  - WTR fatigue &amp; night-to-day flip warnings
- **On-Device Storage:**
  - **iOS &amp; watchOS:** Native `SwiftData` local persistence protected by iOS Data Protection.
  - **Android &amp; Wear OS:** Offline-first local SQLite database and `DataStore` preferences protected by OS app sandboxing and device encryption.

---

## 2. Strictly Opt-In Cloud Backup (`firestore.rules`)

If you choose to sign in and enable optional cloud backup, your serialised backup state is stored solely at `users/{userId}/backup/state` under the rules published verbatim in [`firestore.rules`](firestore.rules):

- **Default-Deny Architecture:** Every other Firestore collection and document path (including the parent `users/{userId}` document) is explicitly denied (`allow read, write: if false`).
- **Owner-Only Access:** Only the authenticated owner (`request.auth != null && request.auth.uid == userId`) can read, create, update, or delete `users/{userId}/backup/state`.
- **Strict Schema &amp; Size Validation:** Both `create` and `update` enforce `hasOnly` and `hasAll` checks across exactly four fields:
  - `payloadJson` (string, max `900000` characters)
  - `updatedAtEpochMs` (integer Unix epoch timestamp in milliseconds)
  - `appVersion` (string, max `32` characters)
  - `schemaVersion` (integer, `>= 1`)

---

## 3. Data Portability &amp; Permanent Erasure (UK GDPR / DPA 2018)

- **1-Tap Full Export (UK GDPR Art. 20):** Export your rota and shift data directly from **Settings** in three open formats:
  - `.json` (structured archive)
  - `.csv` (spreadsheet-ready shift and pay record)
  - `.ics` (RFC 5545 calendar feed)
- **Permanent 1-Tap Erase (UK GDPR Art. 17):** Triggering permanent erase in **Settings** removes your local shift templates, entries, rota patterns, pay profile, and tax configuration from the device, and deletes your `users/{userId}/backup/state` backup document if cloud backup was enabled.

---

## 4. Third-Party Data Sources &amp; Zero Telemetry

- **UK Bank Holidays:** Sourced under the **Open Government Licence v3.0 (`OGL v3.0`)**.
- **Self-Hosted Fonts:** Web surfaces self-host `Google Sans Flex` (`OFL 1.1`) with zero third-party font CDN requests.
- **Zero Data Selling &amp; Zero Screen-Recording Analytics:** MicroStudios does not sell, rent, or broker user rota, pay, or personal tax data, and operates zero screen-recording analytics.

---

## 5. Tax &amp; Pay Estimation Disclaimer

> PAYE, NI, Student Loan and Pension figures are estimates for personal planning only, not official HMRC payroll advice.

---

## 6. Legal &amp; Contact

- **Privacy Policy (UK GDPR / DPA 2018 / PECR):** [https://microshift.uk/privacy.html](https://microshift.uk/privacy.html)
- **Accessibility Statement:** [https://microshift.uk/accessibility](https://microshift.uk/accessibility)
- **Testing Hub:** [https://microshift.uk/testing](https://microshift.uk/testing)
- **Security Policy:** [`SECURITY.md`](SECURITY.md)
- **Licences:** [`LICENSES.md`](LICENSES.md)
- **Contact:** [contact@microshift.uk](mailto:contact@microshift.uk) · [contact@microstudio.uk](mailto:contact@microstudio.uk)
