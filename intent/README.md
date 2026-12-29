# Product Intent

## Problem Statement

Campus facility damage is reported through fragmented or informal channels, making it difficult to identify the affected location, measure urgency, prevent duplicate handling, track progress, assign responsibility, and guarantee a timely response. SPF UNUGHA provides a unified mobile reporting flow for students and a controlled web administration workflow for Sarpras staff.

## Objectives

- Make campus facility reporting fast and accessible through manual entry or room QR scanning.
- Preserve enough location and evidence detail for verification and handling.
- Prevent and consolidate duplicate reports while supporting reports that affect multiple users.
- Provide transparent ticket status and communication throughout the handling process.
- Assign work, monitor workload and SLA performance, and identify frequently damaged rooms or buildings.
- Generate operational analytics and CSV exports for administrative decisions.

## Roles and Permissions

### Student / Reporter

- Register and sign in.
- Create, view, track, duplicate-support, and comment on eligible reports.
- Upload a maximum of three evidence photos.
- Submit a report anonymously to the public view.
- Cannot view internal operational notes or another reporter's real identity.

### Admin Sarpras

- View all tickets and verify incoming reports.
- Assign technicians according to specialization and active workload.
- Change ticket status and set operational handling actions.
- View the original reporter identity, including its `(Anonim di publik)` state.
- Manage buildings and room QR codes.
- Use public responses and internal notes with separate visibility.
- View analytics and export CSV data.

### Technician

- View assigned work and update ticket handling status.
- Upload `Foto Sesudah` as evidence.
- Read and add `Catatan Internal` that are not visible to public or student users.
- Cannot perform unrelated administrative actions unless role permissions explicitly allow them.

## Core Workflow

`Lapor` -> `Verifikasi & Penugasan` -> `Penanganan / Sparepart` -> `Selesai`

1. A student submits a report with location, details, optional evidence, urgency, and public anonymity preference.
2. Admin Sarpras verifies the report, checks duplicate risk, assigns a technician, and establishes the SLA target.
3. The technician handles the report, adds handling updates, and records sparepart or completion evidence where needed.
4. Admin or the technician marks the ticket complete only after required information and evidence are valid.

## MVP Feature Scope

- Mobile login and reporter navigation.
- Manual report creation and QR-assisted location prefill.
- Three-step report form: `Lokasi`, `Detail`, `Cek`.
- Duplicate detection, `+1`, ticket details, comments, and tracking.
- Admin dashboard, ticket table, Kanban board, and ticket drawer.
- Technician assignment, status changes, public responses, and internal notes.
- 48-hour SLA monitoring and overdue reporting.
- Analytics, technician performance, and CSV exports.

## Business Rules and SLA

- Ticket IDs use the format `LK-YYYY-XXXX`, for example `LK-2026-0412`.
- The handling target is 48 hours from the applicable ticket start time.
- A report may include a maximum of three `Foto Bukti` images.
- Report descriptions are limited to 500 characters.
- Duplicate reports are detected and may be linked through `+1 Saya Juga Mengalami`.
- A publicly anonymous report must not disclose the reporter's real identity in student, feed, public ticket, or public API responses.
- Admin users may view the original reporter identity and its `(Anonim di publik)` indication.
- `Balasan Publik` is visible to reporters and public ticket viewers.
- `Catatan Internal` is restricted to Admin and Technician users and must never be returned or disclosed in public/student-facing UI or API responses.
- Urgency, status, room, technician assignment, evidence, and activity log values must remain internally consistent across mobile and web views.
