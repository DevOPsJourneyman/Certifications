# Apple Certified IT Professional

**Exams:** SUP-2026 (Apple Certified Support Professional) + DEP-2026 (Apple Certified IT Professional — Deployment and Management)
**Provider:** Apple

## Exam Breakdown

| Exam | Objectives |
|------|-----------|
| SUP-2026 — Device Support | Based on iOS 26 / iPadOS 26 / macOS Tahoe. Hardware, setup/backup/recovery, device management, updates, networking, privacy/security, diagnostics — see the [official course](https://it-training.apple.com/tutorials/support) for the full chapter list. |
| DEP-2026 — Deployment & Management | ABM, ADE, supervision, enrollment types, config profiles, DDM, VPP |

Apple doesn't publish domain weightings like Microsoft does — objectives are per-article, not percentage-scored.

## Build approach

Built **2 weeks at a time**, no fixed weekly schedule ahead of time — see [`week-01.md`](./week-01.md) onward. Each pair of weeks maps to consecutive chapters of the official [Apple Device Support course](https://it-training.apple.com/tutorials/support). No Anki.

| Weeks | Course chapters | Cert |
|---|---|---|
| 1–2 | Ch. 2–3 (Platform Fundamentals, Device Management/Managed Apple Accounts/iCloud) / Ch. 4–5 (Setup/Backup/Recovery: iPhone/iPad, then Mac) | SUP-2026 |
| next build | TBD when weeks 1–2 land (Ch. 6–9: updates, networking/cellular, privacy/security, diagnostics) | SUP-2026, then DEP-2026 |

Old material (built on a fixed weekly schedule whose week boundaries had drifted from the course's own chapter order, plus Anki drilling) is archived, not deleted — see [`archive/`](./archive/) if you need to cross-reference.

## Lab environment

Kambi manages Macs and iPads via Microsoft Intune (not Jamf) with an active ABM/DEP enrollment requirement — this is the real lab for DEP-2026 content, used read-only. Personal test hardware: 2× Apple Silicon MacBook Pro; one is a spare already assigned in Kambi's ABM, awaiting deployment, used for SUP-2026 hands-on labs and to observe the live ADE flow when it enrolls.

## Resources

- [Apple Device Support course](https://it-training.apple.com/tutorials/support)
- [Preparing for the Exam](https://it-training.apple.com/support/tutorials/course/sup020)
