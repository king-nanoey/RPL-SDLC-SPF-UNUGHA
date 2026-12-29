# SPF UNUGHA

## Course Context

**Tugas Pertemuan 13: AI SDLC Initialization - Rekayasa Perangkat Lunak (IF3A), Sesi #13**
**Team:** Kelompok Kelas #5

Reference repository: [nrahmatd/final-project-rpl-ai-sdlc](https://github.com/nrahmatd/final-project-rpl-ai-sdlc)

## Project Summary

SPF UNUGHA (Sistem Pelaporan Fasilitas Kampus UNUGHA) is a campus facility reporting service for mobile reporters and web administrators. Students can submit reports manually or by scanning a room QR code, track ticket status, and support similar reports with `+1`. Sarpras administrators verify tickets, assign technicians, monitor the 48-hour SLA target, and export reporting analytics.

## Figma Mockup

[Untitled Figma design](https://www.figma.com/design/z7YKGWxlX5JeZyxKHqmpaE/Untitled?node-id=47-277&t=bmifR33aJT9QAVp3-0)

## Team Members

| No. | Name | Student ID |
|---:|---|---|
| 1 | YUNAN ESKA RISKI | 255211020 |
| 2 | FAIZ SYAFIQUL ALBAB | 265221001 |
| 3 | RACHMAT HERMANSYAH | 255211019 |

## Tech Stack

- Next.js with TypeScript
- Tailwind CSS
- Supabase (PostgreSQL, Auth, and Storage)

## Feature Summary

### Mobile Application

- Campus email/NIM and Google Campus login
- Manual reporting and room QR scanning
- Building, floor, room, category, urgency, description, and photo evidence
- Duplicate detection and `+1 Saya Juga Mengalami`
- Public ticket tracking and detailed ticket activity
- Public anonymity option and student comments

### Web Admin Panel

- Dashboard KPIs and facility analytics
- Ticket table and Kanban management
- Technician assignment and workload visibility
- Ticket status, SLA monitoring, public responses, and internal notes
- CSV exports and technician performance reporting

## Repository Structure

```text
.
├── design/
│   └── README.md
├── intent/
│   └── README.md
├── .github/
│   └── copilot-instructions.md
├── .gitignore
├── GEMINI.md
├── README.md
├── REVIEW.md
└── lessons.md
```

- `design/` stores the Figma link and the exported PNG mockup inventory.
- `intent/` defines the product problem, objectives, roles, workflow, MVP scope, and business rules.
- `.github/copilot-instructions.md` provides repository-specific instructions for GitHub Copilot.
- `GEMINI.md` provides repository-specific instructions for Gemini and compatible AI agents.
- `REVIEW.md` is the AI SDLC implementation review checklist.
- `lessons.md` records findings and decisions made during the project.

## Next Steps

1. Upload the 10 exported PNG mockups manually to `design/` on GitHub.
2. Validate UI and flows against the Figma screens and `design/README.md`.
3. Implement the MVP according to `intent/README.md`.
4. Run the checklist in `REVIEW.md` after each implementation change and record significant decisions in `lessons.md`.
