# Security Policy: MicroShift

**MicroShift** by **MicroStudios (MicroStudiosUK Limited)** is a UK rota and gross-to-net pay tracker built for shift workers across Android, Wear OS, iOS, and watchOS. Every storage, cloud backup, network, and build boundary is designed around **OWASP MASVS** and **UK GDPR / Data Protection Act 2018 (DPA 2018)** privacy-by-default principles.

---

## Supported Scope

| Surface | Platform Scope | Security Updates |
| :--- | :--- | :--- |
| **MicroShift Mobile &amp; Watch** | Android (`:app`), Wear OS (`:wear`), iOS, watchOS | Actively maintained |
| **MicroShift Web** | `https://microshift.uk/` | Actively maintained |
| **Optional Cloud Backup** | `firestore.rules` (`users/{userId}/backup/state`) | Actively maintained |

---

## Security Architecture

### 1. Local-First On-Device Storage
- **No Account Required:** All core features (rota paint calendar, pattern generation, gross-to-net PAYE/NI/Student Loan/Pension estimates, NHS AfC Band 2-8 unsocial hour presets, WTR fatigue and flip warnings, and `.json`/`.csv`/`.ics` export) operate locally on your device by default.
- **Native Platform Persistence:**
  - **iOS &amp; watchOS:** Native `SwiftData` local persistence protected by iOS Data Protection.
  - **Android &amp; Wear OS:** Offline-first local SQLite database and `DataStore` preferences protected by private app sandboxing and OS encryption.

### 2. Opt-In Cloud Backup Boundary (`firestore.rules`)
- **Strictly Opt-In:** Cloud backup only runs if you explicitly authenticate and enable backup.
- **Publicly Auditable Firestore Rules:** The exact rules governing cloud backup are published in [`firestore.rules`](firestore.rules):
  - Default-deny (`allow read, write: if false`) on all paths except `users/{userId}/backup/state`.
  - Authenticated owner-only (`request.auth.uid == userId`) read, create, update, and delete on the single `state` document.
  - Strict field whitelist (`hasOnly` and `hasRequired` for `payloadJson`, `updatedAtEpochMs`, `appVersion`, `schemaVersion`) and a `900000` character cap on `payloadJson`, enforced on both `create` and `update`.
  - The parent `users/{userId}` document remains denied by the default-deny rule.

### 3. Transport, Code Hygiene &amp; Build Integrity
- **Strict TLS &amp; Zero Hardcoded Secrets:** All network calls enforce HTTPS / TLS 1.2+ with zero cleartext HTTP traffic and zero hardcoded API keys or embedded credentials.
- **Static Safety &amp; Release Log Hygiene:** Engineering rules enforce zero force-unwraps (`!!` in Kotlin, `!` in Swift) and zero release `Log.d` or `print()` leaks of shift, pay, or personal tax data.
- **Input &amp; Export Sanitization:** Shift imports, dates, times, and exported `.json`, `.csv`, and `.ics` files are validated to guard against malformed schemas and formula injection.

### 4. UK GDPR Data Portability &amp; Permanent Erasure
- **Full Data Export:** Export your rota and shift records anytime in `.json`, `.csv`, or RFC 5545 `.ics` calendar format.
- **Permanent Erase:** One-tap permanent local erase clears all on-device shift history, pay profiles, and tax settings, and removes your `users/{userId}/backup/state` document if opt-in cloud backup was used.

---

## Reporting a Vulnerability

Please **do not** disclose suspected security or privacy vulnerabilities in public GitHub issues, pull requests, or Discord channels.

1. **Coordinated Email Disclosure:**
   - Primary MicroShift contact: [contact@microshift.uk](mailto:contact@microshift.uk)
   - Parent studio contact: [contact@microstudio.uk](mailto:contact@microstudio.uk)
2. **What to Include:**
   - Target surface (Android, Wear OS, iOS, watchOS, `microshift.uk`, or `firestore.rules`)
   - Step-by-step reproduction steps or proof-of-concept
   - Estimated impact (local storage isolation, cloud backup rules, transport security, or export parsing)
3. **Response &amp; Remediation Targets:**
   - **Acknowledgement:** Within **72 hours**
   - **Triage &amp; Assessment:** Within **7 days**
   - **Coordinated Disclosure:** Please allow reasonable time for investigation and remediation before any public disclosure.

---

Copyright &copy; 2026 MicroStudiosUK Limited (trading as MicroStudios). All rights reserved.
