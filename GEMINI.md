# Gemini AI Agent Initialization

## Project Context

This repository belongs to the SPF UNUGHA Final Project for **Rekayasa Perangkat Lunak (IF3A), Kelompok Kelas #5**, under **Tugas Pertemuan 13: AI SDLC Initialization**.

Project summary: a mobile and web service for campus facility reporting. The Next.js, TypeScript, Tailwind CSS, and Supabase implementation must serve Students/Reporters, Admin Sarpras, and Technicians.

Team:

- YUNAN ESKA RISKI (255211020)
- FAIZ SYAFIQUL ALBAB (265221001)
- RACHMAT HERMANSYAH (255211019)

## Repository References

- Read `intent/README.md` before implementing or changing product features.
- Read `design/README.md` before implementing or changing UI or user flows.
- Inspect the PNG mockups in `design/` when they are available.
- Use `README.md` for project metadata and repository structure.
- Maintain the English folder names `design/` and `intent/`.

## Required Initialization Behavior

- Treat the intent and design documents as the source of requirements.
- Do not invent or change business rules that are not stated or approved.
- Preserve exact supplied mockup filenames and exact in-application UI labels.
- Write repository documentation in clear English.
- Keep implementation modular and consistent with Next.js, TypeScript, Tailwind CSS, and Supabase.

## Privacy and Security Rules

- Never expose a Reporter or Student's real identity for a report marked anonymous in public, mobile feed, public detail, or public API responses.
- Never expose `Catatan Internal` to Student/Reporter users.
- Keep `Balasan Publik` and `Catatan Internal` in separate fields, policies, projections, and UI surfaces.
- Apply authentication and role-based authorization for Reporter, Admin Sarpras, and Technician operations.
- Never commit credentials, environment secrets, personal data fixtures, or `.DS_Store` files.

## Code Conventions

- Prefer small, reusable components and focused server/data modules.
- Separate public projections from privileged administrative/technician data.
- Validate inputs on both client and server boundaries.
- Keep ticket status, urgency, SLA, assignment, and photo behavior consistent across surfaces.

## Completion Requirement

- Check every applicable item in `REVIEW.md` after completing a change.
- Record significant design decisions and recurring findings in `lessons.md`.
