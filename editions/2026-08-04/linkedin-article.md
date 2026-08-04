# Intune Weekly - Edition 15
_Covering July 28 - August 3, 2026_

KB5101684 required, DHA failures spike, 26H2 approaches, and MDE Controlled Config enters preview.

**[Subscribe on LinkedIn →](https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7454605096895746048)** to get the next edition every Tuesday

---

## On the radar this week

- **[KB5101684 required to fully remediate IT1431577](https://mc.merill.net/message/MC1441767)** _(Microsoft - Message Center)_: The Intune service-side mitigation alone leaves affected Windows devices partially exposed until KB5101684 is deployed as a cumulative update.
- **[Device Health Attestation failures since July 22](https://www.reddit.com/r/Intune/comments/1v932f8/compliance_policies_device_health_attestation/)** _(Reddit)_: Windows 11 devices are going non-compliant for BitLocker, Secure Boot, and Code Integrity due to TPM attestation certificate retrieval failures, and a Service Health notification with mitigation guidance is live in the Intune admin center.
- **[Windows 11 26H2 compatibility validation window open](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/get-ready-for-windows-11-version-26h2/ba-p/4529367)** _(Blog - Windows IT Pro)_: 26H2 is already in Insider builds and will reach general availability soon, so validating app catalogs and Autopilot profiles against preview builds now prevents last-minute breakage at release.
- **[MDE Controlled Configuration preview overrides GPO and scripts](https://www.reddit.com/r/DefenderATP/comments/1vbniyz/controlled_configuration_for_microsoft_defender/)** _(Reddit)_: Enabling Controlled Configuration makes Intune and Defender security policies authoritative over Group Policy and PowerShell for AV, ASR, and local admin merge settings, so any environment with overlapping management channels needs a pilot test before broad rollout.
- **[OneDrive Photos app pushed silently to Windows 11 Enterprise](https://www.reddit.com/r/Intune/comments/1van1vt/microsoft_is_rolling_out_onedrive_photos_app_to/)** _(Reddit)_: Microsoft deployed the beta OneDrive Photos app to Enterprise devices without advance notice, and admins need to check whether it has appeared in their fleet and remove it if security baselines or acceptable-use policy require it.

---

## In this edition

**Landing in your tenant soon**

**[Windows 11 26H2 Is Approaching: Start Your Compatibility Validation Now](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/get-ready-for-windows-11-version-26h2/ba-p/4529367)** _(Microsoft - Blog: Windows IT Pro)_

Windows 11 version 26H2 is already available to Windows Insiders and is heading toward general availability. Microsoft describes it as a low-disruption update for devices already on recent Windows 11 builds, using the same servicing approach as prior releases. Begin validating your app catalog and Autopilot profiles against 26H2 preview builds now, before the release hits your update rings.

**[AD FS DKM Container ACL Hardening Moves to Enforcement in October](https://support.microsoft.com/servicing/os/windows/docs/2026/07/kb5121391-cve-2026-56155-ad-fs-dkm-container-acl-hardening)** _(Microsoft - Release Health)_

October 2026 Windows security updates will enforce ACL hardening on the AD FS Distributed Key Manager container, addressing CVE-2026-56155. Audit mode is available now to identify permission misconfigurations before enforcement lands. Windows Server 2012 and 2012 R2 require manual remediation and will not be automatically fixed during Enforcement mode. If your tenant relies on AD FS for federation, review DKM container ACLs and complete remediation before the October cumulative update drops.

**Action required**

**[Install KB5101684 to Fully Remediate the Intune Recommended Update Incident](https://mc.merill.net/message/MC1441767)** _(Microsoft - Message Center)_

Microsoft mitigated incident IT1431577 through a service-side fix, but full remediation requires a client-side Windows update. KB5101684 Preview is now available and contains the platform-level fix. Deploy KB5101684 broadly to Windows devices that were affected by the incident. Organizations relying solely on the Intune-side mitigation remain partially exposed until the cumulative update is installed.

**What shipped**

**[July Intune Release: Registry Inventory, Sync Visibility, and More](https://techcommunity.microsoft.com/t5/microsoft-intune-blog/what-s-new-in-microsoft-intune-july/ba-p/4537392)** _(Blog - Intune)_

The July (2607) Intune release shipped several concrete improvements. Registry Inventory lets admins query up to 100 specific registry keys across the fleet directly from Device Inventory, replacing the custom remediation scripts most shops have been running for this. A new sync visibility feature also landed, giving admins real-time progress tracking for device syncs rather than a spinning wheel and IME log archaeology. Review the full What's New post and identify which registry keys matter most to your compliance and troubleshooting workflows, then configure your first inventory queries.

**[On-Demand Device Sync Now Routes IME Workloads Over IC3](https://www.reddit.com/r/Intune/comments/1vdf0wt/intune_device_sync_just_changed_again_this_time/)** _(Reddit - r/Intune)_

[MS-ACK] [CONFIRMED] Microsoft has changed how the remote Device Sync triggers IME workloads. Previously, a second WNS notification kicked off Win32 apps, PowerShell scripts, and Proactive Remediations. Now those workloads route through the existing IC3 and Trouter connection, with WNS handling Windows MDM only. The practical result is that all IME workloads fire within seconds of triggering a sync. If you have runbooks or troubleshooting steps that reference waiting for a second WNS push, update them.

**[Edge 151 Stable Fixes Third-Party Extensions and Drops Translation on Pre-136 Versions](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnote-stable-channel)** _(Microsoft - Edge)_

Edge Stable version 151.0.4129.59 shipped July 31 with security fixes for 15 CVEs, fixes for third-party extension breakage, and a hard cutoff for Microsoft Translator on any Edge version earlier than 136. Devices still pinned below version 136 lost translation functionality on July 30. Verify your managed Edge version via Intune device reports and push the update to any devices still below 136.

**[MDE Controlled Configuration Enters Preview: Cloud Policy Wins Over GPO and Scripts](https://www.reddit.com/r/DefenderATP/comments/1vbniyz/controlled_configuration_for_microsoft_defender/)** _(Reddit - r/DefenderATP)_

Microsoft has introduced Controlled Configuration for Defender for Endpoint in preview. When enabled, Intune and Defender security settings management policies take precedence over Group Policy, ConfigMgr, PowerShell, and local admin changes for supported settings including Defender AV configuration, ASR rules, and local admin merge behavior. This is the mechanism that finally closes configuration drift in environments where Defender has been managed through overlapping channels. Test in a pilot group before enabling broadly, and plan to retire any GPOs that duplicate settings now managed through Intune.

**From the field**

**[OneDrive Photos App Silently Installed on Windows 11 Enterprise, Removal Scripts Available](https://www.reddit.com/r/Intune/comments/1van1vt/microsoft_is_rolling_out_onedrive_photos_app_to/)** _(Reddit - r/Intune)_

Microsoft began pushing a beta OneDrive Photos app to Windows 11 Enterprise devices without prior notice or roadmap entry. Multiple admins confirmed the app appeared across their fleets. Two community-built removal approaches are circulating: a Proactive Remediation script covering both the binary location and shortcut, and a blog post walking through a clean uninstall via Intune. Check whether the app has appeared in your environment and evaluate whether your acceptable-use or security baseline warrants removal before users start interacting with it.

**[Device Health Attestation Failures Leaving Windows 11 Devices Non-Compliant](https://www.reddit.com/r/Intune/comments/1v932f8/compliance_policies_device_health_attestation/)** _(Reddit - r/Intune)_

Multiple admins are reporting Windows 11 devices going non-compliant for BitLocker, Secure Boot, and Code Integrity even when all three are genuinely enabled. The root cause is a failure to retrieve the Device Health Attestation certificate: the TPM health attestation status sits at 65535 and the TpmHASCertRetr task fails. Reports trace onset to around July 22, with Dell Latitude 5530s specifically called out, though the issue appears broader. One community comment references a Service Health notification in the Intune admin center with mitigation guidance. Check your tenant's Service Health dashboard under Tenant Administration and cross-reference non-compliant device counts against check-in dates after July 22.

**[Hybrid Entra Join to Entra Join Migrations via PPKG Break Token Protection](https://www.reddit.com/r/entra/comments/1vazr7o/hybrid_entra_join_to_entra_join_migration_dont/)** _(Reddit - r/entra)_

Third-party migration tools that use PPKG-based bulk enrollment to move devices from Hybrid Entra Join to Entra Join can leave devices appearing fully joined, managed, and compliant while failing Conditional Access Token Protection with status code 1003. The limitation affects native applications covered by Token Protection enforcement. If your org is mid-migration or planning one, validate Token Protection sign-in logs for migrated devices before expanding the rollout or enabling Token Protection enforcement on that population.

**[MgGraphCommunity Module Offers WAM-Free Drop-in for Connect-MgGraph](https://www.reddit.com/r/Intune/comments/1vaupr6/i_built_mggraphcommunity_an_opensource_wamfree/)** _(Reddit - r/Intune)_

Since Microsoft.Graph v2.34.0 made the WAM broker mandatory for interactive sign-in on Windows, MSP and multi-tenant workflows using separate admin accounts, run-as-other-user scenarios, and GDAP sign-ins have degraded or broken outright. A community-built module called MgGraphCommunity provides a WAM-free alternative authentication path that passes a token to the standard Graph cmdlets, preserving existing scripts. Worth evaluating in a non-production tenant if WAM breakage has hit your automation workflows, keeping in mind this is an unofficial module with no Microsoft support commitment.

---

Prefer a copy for later? **[PDF archive of this edition](https://ugurkocde.github.io/IntuneWeekly/editions/2026-08-04/intune-weekly.pdf)** (includes the upcoming-changes timeline).

Never miss an edition: **[subscribe to Intune Weekly on LinkedIn](https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7454605096895746048)**.
