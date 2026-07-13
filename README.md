# Certifications

Structured study notes and progress tracking for active certification pursuits.

## Status

| Cert | Domain | Progress | Target |
|------|--------|----------|--------|
| MD-102 Endpoint Administrator | Microsoft | 🔄 In progress — weeks 1–2 built | Aug 18–19, 2026 |
| SUP-2026 (Apple Device Support) | Apple | 🔄 In progress — weeks 1–2 built | End of August 2026 |
| DEP-2026 (Apple Deployment & Management) | Apple | ⏳ Not started | End of August 2026 |

Goal: all 3 passed by end of August 2026. **Non-negotiable — hours flex, dates don't.** Beyond that, no fixed weekly schedule — each cert builds 2 weeks of content at a time; exact pacing is a live decision, not a pre-committed calendar.

## Structure

No fixed weekly calendar — each cert builds 2 weeks of content at a time; its own `README.md` + week files are the source of truth for what's built and what's next.

- [`md-102/`](./md-102/) — Microsoft Intune Endpoint Administrator — see [`md-102/README.md`](./md-102/README.md)
- [`apple-acit/`](./apple-acit/) — Apple SUP-2026 (Device Support) + DEP-2026 (Deployment & Management) — see [`apple-acit/README.md`](./apple-acit/README.md)

Superseded: the old 9-week fixed-date plan (weeks tied to specific calendar dates, Anki "numbers deck," a single linear domain sequence). Replaced because both cert exams restructured or drifted from the plan's assumptions — see the per-cert READMEs and each `archive/` folder for what changed.

## Lab environment

- **Windows/Intune:** dev tenant (personal) + **2–3 spare HP laptops** for real enrollment labs — hardware-hash Autopilot import, ESP observation, compliance/CA testing, Win32 app deployment on physical hardware
- **Apple hardware:** 2× Apple Silicon MacBook Pro (M1/M2). One is a production AI server — not used for hands-on OS-level labs (no reboot/recovery/DFU testing on it). The other is a spare unit, already assigned in Kambi's Apple Business Manager (ABM), awaiting deployment — used for SUP-2026 Mac labs (Recovery, FileVault, Diagnostics) and to observe the real DEP-2026 ADE enrollment flow live when it deploys.
- **iPhone/iPad:** personal iPhone if available for SUP-2026 iOS labs (all non-destructive); otherwise iOS content is exam-knowledge via course articles
- **Apple MDM:** Kambi manages Macs and iPads via Microsoft Intune (not Jamf) and has an active requirement to DEP/ADE-enroll all Mac devices. DEP-2026 conceptual content is cross-checked against this live tenant — read-only observation, no destructive testing against production-assigned devices.

## Exam delivery

- **MD-102:** Pearson VUE (OnVUE online proctored or test centre)
- **SUP-2026 + DEP-2026:** Pearson VUE / OnVUE — Apple moved off Kryterion; practice exams are paid, via ACRS → Pearson VUE
