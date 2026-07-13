# Week 1 — Prepare infrastructure for devices

**Course learning path:** [Prepare infrastructure for devices using Microsoft Intune and Microsoft Entra ID](https://learn.microsoft.com/en-us/training/paths/prepare-infrastructure-devices-intune-microsoft-entra-id/) (5 modules)
**Exam domain:** Prepare infrastructure for devices (20–25% of MD-102, effective July 24, 2026)

No day/hour breakdown — work through in whatever order/pace makes sense. No Anki.

## Modules

1. **Understand endpoint management strategies and Microsoft Intune** — management models, Intune's role, MDM capabilities for cloud-based device management
2. **Configure Microsoft Entra ID for device and policy management** — users, groups, roles, device registration settings for policy targeting
3. **Administer device identity and authentication using Microsoft Entra ID** — registration vs. Entra join vs. hybrid join; device-based auth/trust; Conditional Access implications
4. **Plan and implement device enrollment using Microsoft Intune** — Windows, iOS/iPadOS, macOS, Android enrollment; enrollment restrictions; troubleshooting failures
5. **Deploy Windows devices using Windows Autopilot** — register devices, deployment profiles, pre-provisioning, assign/monitor/troubleshoot deployments

## Lab tasks (dev tenant + HP hardware)

- Configure Entra ID groups/roles for device policy targeting
- Compare device join types on real/test devices — Registered vs. Entra Joined vs. Hybrid Entra Joined
- Run enrollment restrictions (platform, personally-owned block) and confirm they apply
- Full Autopilot run on an HP laptop: extract hardware hash, register device, build a deployment profile (user-driven, skip EULA/privacy), build an ESP profile, boot through OOBE end-to-end and watch it enroll

## Video resources

- [MD-102 - Microsoft 365 Endpoint Administrator playlist](https://www.youtube.com/watch?v=V8dMppM66-U&list=PLc6LqxQFwub9ADifGodGkgW3MvSZf8QHB) — primary course walkthrough. Check the description's upload date before trusting any domain/weighting claim against the July 24, 2026 restructure — treat the official study guide as the source of truth for exam scope, this video for console mechanics.
- [John Savill's Technical Training](https://www.youtube.com/channel/UCpIn7ox7j7bH_OFj7tYouOQ) — not MD-102-specific, but a solid general Entra ID/Conditional Access deep-dive channel, relevant to module 3 above.
