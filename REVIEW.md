# AI SDLC Review Checklist

Run this checklist after every implementation change and before finalizing work.

## Design Conformance

- [ ] The Figma link and exported PNG inventory in `design/README.md` match the implementation.
- [ ] Mobile layouts follow the listed mockups and preserve exact UI labels and PNG filenames.
- [ ] Admin layouts match the Dashboard, Ticket, and Analytics visual intent.
- [ ] Mobile bottom navigation remains `Beranda`, `Feed`, `Lacak`, `Tentang`.
- [ ] Admin sidebar remains `Dashboard`, `Daftar Tiket`, `Gedung & QR`, `Teknisi & User`, `Analitik`.
- [ ] Unimplemented supporting screens are identified and are not presented as complete mockups.

## Intent Conformance

- [ ] Implemented features are covered by `intent/README.md`.
- [ ] The core workflow follows `Lapor` -> `Verifikasi & Penugasan` -> `Penanganan / Sparepart` -> `Selesai`.
- [ ] Reporter, Admin Sarpras, and Technician capabilities match their role permissions.
- [ ] Out-of-MVP features are not added without team approval.

## Business Rule Validation

- [ ] Ticket IDs follow `LK-YYYY-XXXX`.
- [ ] The SLA target is 48 hours and overdue calculations are correct.
- [ ] Duplicate detection and `+1 Saya Juga Mengalami` behavior is consistent.
- [ ] Report submission accepts no more than three photos.
- [ ] Report descriptions enforce the 500-character maximum.
- [ ] QR-assisted location prefill does not bypass required location validation.

## Privacy and Security

- [ ] Publicly anonymous reports do not expose the real reporter identity in UI or API responses.
- [ ] Admin views may show the original identity with `(Anonim di publik)` where authorized.
- [ ] `Balasan Publik` is separate from `Catatan Internal`.
- [ ] `Catatan Internal` is inaccessible to Student/Reporter users and is absent from public APIs.
- [ ] Authentication is required for protected resources.
- [ ] RBAC prevents Student, Admin Sarpras, and Technician privilege escalation.
- [ ] Supabase Storage and database policies enforce the same role boundaries as application APIs.
- [ ] Error messages do not reveal sensitive records or credentials.
- [ ] Secrets and environment variables are never committed.

## Code Quality

- [ ] Changes follow existing Next.js, TypeScript, and Tailwind conventions.
- [ ] Code is modular and responsibilities are separated clearly.
- [ ] Public data projections exclude internal fields.
- [ ] Validation and error handling are consistent and testable.
- [ ] Temporary files, editor files, `.DS_Store`, logs, and build outputs are excluded.
- [ ] Main flows are tested and findings are recorded where relevant.
