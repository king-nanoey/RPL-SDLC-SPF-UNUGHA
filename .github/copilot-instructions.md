# GitHub Copilot Project Instructions

## Project

SPF UNUGHA is the Final Project for Rekayasa Perangkat Lunak (IF3A), Kelompok Kelas #5, for **Tugas Pertemuan 13: AI SDLC Initialization**.

Build the service using Next.js with TypeScript, Tailwind CSS, and Supabase. Support Student/Reporter, Admin Sarpras, and Technician workflows.

## Mandatory Reading

- Read `intent/README.md` before proposing or implementing any feature.
- Read `design/README.md` and available PNG files in `design/` before changing UI or flows.
- Preserve the exact English directory names `design/` and `intent/`.
- Use `README.md` for project metadata and repository structure.

## Product and Privacy Constraints

- Never display a Reporter's real identity for a publicly anonymous report in Student, feed, public ticket, or public API surfaces.
- Keep `Balasan Publik` and `Catatan Internal` separate.
- Never expose `Catatan Internal` to Student/Reporter users.
- Enforce authentication and RBAC for all privileged operations.
- Preserve the `LK-YYYY-XXXX` ticket format, 48-hour SLA target, duplicate/`+1` behavior, three-photo limit, and 500-character description limit.

## Implementation Conventions

- Keep code modular and follow Next.js, TypeScript, Tailwind CSS, and Supabase patterns.
- Validate inputs and separate public projections from privileged data.
- Preserve exact mockup filenames and UI labels supplied by the project.
- Write documentation in clear English; UI labels remain in their original Indonesian wording.
- Do not commit secrets, temporary editor files, build output, or `.DS_Store`.

## Completion

- Check applicable items in `REVIEW.md` after every change.
- Record significant decisions or unresolved findings in `lessons.md`.
