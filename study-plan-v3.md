# Study Plan v3 — Certs + DevOps + German (Unified)

**Created:** 2026-07-10 · **Start:** Sat 2026-07-11 (Week 1, Day 1)
**Supersedes:** v2 (cert-only, 9-week). Cert exam dates unchanged.
**Two versions, one plan.** Both exist; execution decides which one any given week runs at. v3.1 is the guaranteed floor — it alone hits every deadline. v3.2 is the same plan with more fuel.

---

## Hard constraints

- **All 3 certs by end of August 2026. Full stop.** Hours flex, dates never.
- Week runs **Sat → Fri**. Sat/Sun/Mon = non-work days. Tue = WFH. Wed–Fri = office.
- **Monday = big study day. Saturday = lightest day** (movement, reflection, socializing).
- DevOps is always the shock absorber — cert hours never flex downward.

## Exam calendar

| Week | Dates | Exam |
|---|---|---|
| Wk 3 | Jul 25–31 | Apple paid practice exam (SUP booking gate) |
| Wk 4 | Aug 1–7 | **SUP-2026** (end of week) |
| Wk 6 | Aug 15–21 | **MD-102** (target Aug 18–19) |
| Wk 7 | Aug 22–28 | Apple paid practice exam (DEP booking gate) |
| Wk 8 | Aug 29–Sep 4 | **DEP-2026** |

All Pearson VUE / OnVUE. Apple practice exams are paid, one-shot, 7-day retake lock — sit once, prepared, as booking gates.

## MD-102 assessment milestones

Baseline: ≤10/50 on official free practice assessment (measured Jul 2026).
Content is built and studied 2 weeks at a time — see [`md-102/`](./md-102/) for the current build, no fixed weekly domain schedule. Retake only after a 2-week build is covered, not on a fixed calendar:

- After each 2-week build lands: retake the free official practice assessment — score vs baseline
- **Wk 6:** real exam

These are study sessions, not rituals. Study methods: YouTube, official Microsoft Learn modules, hands-on labs.

---

## v3.1 — Standard (26h/wk)

MD-102 ≈ 12h · ACIT ≈ 7h · DevOps ≈ 7h

| Day | Hours | Content |
|---|---|---|
| **Sat** (light) | 3 | ACIT light reading 1.5h · Anki 0.5h · week reflect + plan 1h |
| **Sun** | 5 | **Homelab — DevOps 4.5h** deep block + 0.5h log |
| **Mon** (big day) | 7 | MD-102 4.5h (domain + deep lab) · ACIT 2.5h |
| **Tue** (WFH) | 4.5 | MD-102 3h (HP Autopilot/Intune labs) · ACIT 1.5h |
| **Wed** | 2.5 | MD-102 2h · Numbers Deck 0.5h |
| **Thu** | 2.5 | DevOps theory 1.5h · ACIT 1h |
| **Fri** | 2.5 | MD-102 2h · Anki/Brainscape 0.5h |

## v3.2 — Aggressive (35h/wk)

MD-102 ≈ 14h · ACIT ≈ 8h · DevOps ≈ 12.5h
Same exam dates — extra hours buy cert buffer + double-speed DevOps, not compressed dates.

| Day | Hours | Content |
|---|---|---|
| **Sat** (light) | 4 | ACIT 3h (reading/scenario drills, low-intensity) · reflect + plan 1h |
| **Sun** | 7 | **Homelab #1 — DevOps 6.5h** deep build + 0.5h log |
| **Mon** (big day) | 9 | MD-102 5h (domain + deep lab) · **Homelab #2 — DevOps 3h** (verify/document Sunday's build) · ACIT 1h |
| **Tue** (WFH) | 6 | MD-102 3.5h (HP labs) · ACIT 2.5h |
| **Wed** | 3 | MD-102 2.5h · Numbers Deck 0.5h |
| **Thu** | 3 | DevOps theory 2h · ACIT 1h |
| **Fri** | 3 | MD-102 2.5h · Anki/Brainscape 0.5h |

### Switching between versions

- Judgment call, any week. v3.2 Monday (9h) is the make-or-break day — if Mondays consistently overrun, drop to v3.1.
- Two consecutive weeks feeling cooked → v3.1. No shame, no renegotiation.
- Exam weeks (4, 6, 8): DevOps throttles to 2h (v3.1) / 4h (v3.2) maintenance; freed hours go to final cert review.

---

## Track content by week

| Wk | MD-102 | ACIT | DevOps (v3.1 pace / v3.2 pace) |
|---|---|---|---|
| 1 | see [`md-102/`](./md-102/) — build 1 (weeks 1–2 of content) | see [`apple-acit/`](./apple-acit/) — build 1 (weeks 1–2 of content) | K8s rebuild-or-defer decision + Ansible setup, first playbooks |
| 2 | see `md-102/` — build 1 (weeks 1–2 of content) | see `apple-acit/` — build 1 (weeks 1–2 of content) | Ansible provisioning (0008–0009) / Ansible complete (0008–0010) |
| 3 | see `md-102/` — build 2 · **assessment retake #1** | see `apple-acit/` — build 2 · **paid practice booking gate still applies, timing TBD against new pace** | Ansible finish (0010) / Terraform Proxmox provider (0011) |
| 4 | see `md-102/` — build 2 (light) | **SUP-2026 EXAM target** | *maintenance only* |
| 5 | see `md-102/` — build 3 · **retake #2** | DEP: ABM, ADE vs User Enrollment | Terraform provider (0011) / fleet-as-code (0012, 0014) |
| 6 | **MD-102 EXAM Aug 18–19** | DEP: config profiles, supervision | *maintenance only* |
| 7 | — (hours flow to ACIT/DevOps) | DEP: Managed Apple IDs, Apps & Books, remote commands · **paid practice** | Terraform fleet (0012, 0014) / Prometheus + Grafana (0015) + capstone spec |
| 8 | — | **DEP-2026 EXAM** | *maintenance* / capstone scaffold |

**Note (T091 audit done 2026-07-11, homelab CC):** k3s cluster is **gone** — zeus01–03 + kali01 VMs were destroyed during the Atlaspool migration; confirmed across all 4 PVE nodes, so there is nothing to decay-check. Wk 1 Sunday therefore opens with a decision, not review: **rebuild k3s** (~20 min per wiki runbook: Ubuntu VM + k3s install script) **vs go Ansible-first** on the live LXC fleet (0008–0010) and rebuild k3s when K8s content actually returns. Rest of the lab is healthy: 4-node PVE cluster quorate; atlas04 is now a dedicated inference node (RTX 3090 → Astro VM, Qwen3.5-27B at 192.168.0.25:8080 serving Ramon). Bonus for wk 7 (0015): GPU metrics exporter can go on Astro any time — Prometheus scrapes it later.

## September onward (post-certs)

Full study budget (26h or 35h) flows to DevOps:

- **v3.1 pace:** Sep wks 1–2 Terraform finish → Prometheus/Grafana → capstone Oct → done ~end Oct
- **v3.2 pace:** capstone done ~mid-Sep → Terraform Associate exam late Sep

**Capstone (0035):** zero-touch fleet pipeline — Terraform provisions Proxmox VM → Ansible configures → Prometheus monitors → GitHub Actions drives. Doubles as portfolio piece + Kambi Mac Platform Engineer pitch demo (T078).

## Cert ladder

| Cert | Cost | When | Why |
|---|---|---|---|
| MD-102 + SUP-2026 + DEP-2026 | funded/planned | Aug 2026 | Floor — Modern Workplace/EUC credential |
| **Terraform Associate (003)** | ~$70 | Oct (v3.1) / late Sep (v3.2) | Best-value DevOps cert: cheapest, prep = wk-8 module + capstone, hard keyword in job filters |
| **AZ-104** | $165 | Dec 2026 | Completes MS story (AZ-900 → MD-102 → AZ-104), Kambi-relevant, prerequisite for AZ-400 |
| **Goethe-Zertifikat B1/B2** | ~€200–255 | 2027 | DACH market proof — recruiters treat Goethe B2 as real, "conversational" as noise |

Skipped: LFCS (lab is the Linux proof), CKA (premature — revisit post-capstone if platform path solidifies), GH-200 (weak recognition).

## German track (daily, outside study blocks)

Fluency = door opener for remote-EU dream role. Job-scout already collects de_DE + de_CH markets. B2 = threshold where doors open.

- **20–30 min daily:** Anki/Brainscape vocab + comprehensible input (Nicos Weg A1–B1, Easy German)
- **Dead time = German time:** podcasts on Sat movement day + Wed–Fri commutes (~3–4h/wk, zero study-block cost)
- **Post-Aug:** structured level push toward Goethe B2

## GitHub cadence — every session ends with a push

Rule: no study session closes without committing its artifact. ~5 min/session, zero extra study hours. Contribution graph stays green daily through the exact application window (Aug–Nov).

| Day | Push to |
|---|---|
| Sat | Certifications — week reflection/plan note |
| Sun | atlas-lab — playbooks, Terraform configs, lab log |
| Mon | Certifications — MD-102 lab notes (+ atlas-lab verify commit in v3.2) |
| Tue | Certifications — HP Autopilot/Intune lab notes and configs |
| Wed–Fri | Certifications — study notes, Numbers Deck additions |
| Sep+ | atlas-lab — capstone commits daily |

Portfolio curation (job-scout publish, README rewrites, pins) is separate — tracked as T092, done outside study hours, deadline before MD-102 week.

## Lab hardware

- 2–3 spare HP laptops — Windows Autopilot/Intune enrollment labs
- Spare M2 MBP — Apple/Mac labs (ABM-enrolled)
- Kambi ABM read-only — DEP reference
- Home lab: Proxmox (Atlas04), Newton (M2), Sparx (Pi) — DevOps substrate
- iPhone/iPad for SUP iOS labs — **still unconfirmed; labs conditional**
