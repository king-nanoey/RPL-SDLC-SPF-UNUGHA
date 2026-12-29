# Learning Log

| No | Date | Phase | Finding / Issue | Decision / Resolution |
|---:|---|---|---|---|
| 1 | 2026-12-29 | Design / Export Preparation | Mockup export filenames still contain inconsistent suffixes such as `- Salin` or `1`, and the Dashboard and Analytics pages need consistent sidebar/header branding. | Preserve the exact supplied filenames as the source of truth, standardize headers and sidebar branding during implementation, and document export cleanup separately from the original filename inventory. |
| 2 | 2026-12-29 | UX / Mockup Coverage | Supporting screens already referenced by navigation are missing from the separate mockup set: QR Scanner, `Gedung & QR`, `Teknisi & User`, and Technician view. | Keep these screens in the supporting-screens list, design the complete interaction states explicitly, and do not mark the PNG inventory as complete until separate mockups are exported. |
