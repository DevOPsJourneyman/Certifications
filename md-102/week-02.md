# Week 2 — Manage and maintain devices, part 1

**Course learning path:** [Manage and maintain devices using Microsoft Intune](https://learn.microsoft.com/en-us/training/paths/manage-maintain-devices-intune/) (4 modules)
**Exam domain:** Manage and maintain devices (25–30% of MD-102 — largest domain)

No day/hour breakdown — work through in whatever order/pace makes sense. No Anki.

## Modules

1. **Configure device profiles and policy management using Microsoft Intune** — configuration profiles, compliance policies, groups/filters for targeting, Group Policy analytics migration
2. **Monitor and maintain devices using Microsoft Intune** — Endpoint Analytics, proactive remediations, compliance/device reporting, PowerShell automation basics
3. **Manage Windows updates and lifecycle using Microsoft Intune** — servicing models, update rings, feature updates, Hotpatch, Autopatch
4. **Troubleshoot device and policy issues using Microsoft Intune** — enrollment/compliance failure triage, diagnostics, Troubleshooting blade, automated remediation

**Gap flag:** the official exam outline also files **Windows 365 Cloud PC provisioning** and the **Intune Suite add-ons** (Endpoint Privilege Management, Cloud PKI, Tunnel for MAM, Enterprise App Catalog, Remote Help, Advanced Analytics) under this same exam domain. This course learning path doesn't cover them — they live in the "Automate and optimize" and "Extend endpoint capabilities using Intune Suite" learning paths. Not built this pass — needs its own 2-week block alongside the new automation/Security Copilot domain.

## Lab tasks (dev tenant + HP hardware)

- Build a Windows config profile + compliance policy, target via group/filter
- Run Group Policy analytics against a sample GPO backup, note unsupported settings
- Build an update ring (deferral + deadline), assign, check compliance report
- Use the Intune Troubleshooting blade against a device with a deliberate enrollment/compliance failure

## Video resources

- [MD-102 - Microsoft 365 Endpoint Administrator playlist](https://www.youtube.com/watch?v=V8dMppM66-U&list=PLc6LqxQFwub9ADifGodGkgW3MvSZf8QHB) — same playlist as week 1, continue through.
- [John Savill's Technical Training](https://www.youtube.com/channel/UCpIn7ox7j7bH_OFj7tYouOQ) — general supplement, not MD-102-specific.
