# Licences: MicroShift

## Proprietary Software Notice

Copyright (c) 2026 MicroStudiosUK Limited. All rights reserved.

The MicroShift applications (Android, Wear OS, iOS, watchOS), website (`https://microshift.uk/`), visual assets (including the Two-hook interlocking diamond `S` mark), branding, documentation, and compiled binaries are proprietary intellectual property of **MicroStudiosUK Limited** (trading as **MicroStudios**).

Official builds and packages are licensed strictly for personal, non-commercial shift rota and pay planning use. Reverse-engineering, redistribution, commercial resale, or unauthorised modification of compiled binaries or brand assets is prohibited unless expressly permitted in writing by MicroStudiosUK Limited or mandatory statutory law.

---

## Third-Party Open Data & Font Licences

### 1. UK Bank Holidays (`OGL v3.0`)
- **Publisher:** UK Government (GOV.UK)
- **Usage in MicroShift:** Regional UK bank holiday markers for England & Wales, Scotland, and Northern Ireland in the Rota Calendar and unsocial hours calculations.
- **Licence:** Contains public sector information licensed under the **Open Government Licence v3.0 (`OGL v3.0`)**.
- **Licence URL:** [https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/)

### 2. Google Sans Flex (`OFL 1.1`)
- **Usage in MicroShift:** Self-hosted variable display and UI typeface on web surfaces (zero external font CDN requests in production).
- **Licence:** **SIL Open Font License 1.1 (`OFL`)**.
- **Licence URL:** [https://scripts.sil.org/OFL](https://scripts.sil.org/OFL)

---

## Public Repository Files

- [`README.md`](README.md): Overview, verified pillars, platforms, and legal notices.
- [`SECURITY.md`](SECURITY.md): Security architecture and coordinated vulnerability disclosure policy.
- [`TRANSPARENCY.md`](TRANSPARENCY.md): Local-first storage, opt-in cloud backup, data portability, and UK GDPR transparency.
- [`firestore.rules`](firestore.rules): Publicly auditable Cloud Firestore security rules for optional opt-in cloud backup.
