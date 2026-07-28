# Intune Weekly - Edition 14
_Covering July 21 - 27, 2026_

July Patch Tuesday brings four critical RCEs, a CA change breaks MAM flows, and Apple fixes Platform SSO.

**[Subscribe on LinkedIn →](https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7454605096895746048)** to get the next edition every Tuesday

---

## On the radar this week

- **[July Patch Tuesday: Four Critical RCEs Affect Managed Windows Fleets](https://msrc.microsoft.com/update-guide)** _(Microsoft - MSRC)_: CVEs covering Windows Secure Kernel Mode EoP, AD DS RCE, MSMQ RCE, and an Edge Copilot RCE on iOS and Android require you to confirm cumulative update ingestion and Edge version 150.0.4078.96 or later across your fleet this week.
- **[CA Enforcement Change Breaks MAM Flows with App Exclusions](https://www.reddit.com/r/Intune/comments/1v537lm/mam_and_new_conditional_access_behaviour/)** _(Reddit)_: Microsoft's upcoming Conditional Access change evaluates downstream resources instead of excluded client apps, breaking iOS MAM redirect flows, and scoping affected CA policies to Office 365 rather than All Cloud Apps resolves it without weakening enforcement.
- **[Passkey Auto-Enrollment Override Arrives September 1 for SMS and Voice Users](https://www.reddit.com/r/entra/comments/1v7b3so/smsvoice_retirement_and_passkey_registration/)** _(Microsoft - Message Center)_: Any user enabled for SMS or voice MFA will be automatically enabled for passkeys on September 1 and will begin receiving registration prompts, overriding intentional passkey exclusions unless you update your Authentication Methods Policy before the deadline.
- **[LG and ASUS Drivers Silently Push Bundled Apps via Windows Metadata](https://www.reddit.com/r/Intune/comments/1v4c85b/just_a_warning_the_lg_herpes_monitor_app/)** _(Reddit)_: Windows device metadata delivers vendor app installers outside any Intune policy on devices with LG or ASUS hardware connected, and the Device Installation CSP setting blocking automatic app downloads from Windows Update stops this behavior.
- **[Dell Firmware Catalog Lag Exceeds Six Weeks for 5520 Fleet Admins](https://techcommunity.microsoft.com/t5/microsoft-intune/dell-firmware-very-slow-to-appear-in-intune-driver-updates/m-p/4539663#M23622)** _(Blog - Discussions)_: A firmware release from early June 2026 remains absent from the Intune Driver Updates catalog after more than six weeks, leaving Dell 5520 devices exposed to known vulnerabilities with no resolution from Dell or Microsoft yet.

---

## In this edition

**Landing in your tenant soon**

**[Admin Control Over Windows SSO Prompts Now Available via July Patch](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/now-available-admin-control-for-sso-prompts-in-windows/ba-p/4534613)** _(Microsoft - Release Health)_

Starting with the July 2026 monthly security update (KB5101650) for Windows 11 24H2 and 25H2, admins can now automatically accept SSO permission prompts on managed devices via a supported registry setting. This addresses the European regulatory context that triggered unexpected user-facing consent prompts when accessing Microsoft apps and services. Deploy KB5101650 and validate the registry configuration against your sign-in experience requirements before users start filing tickets about unexpected prompts.

**[Passkey Auto-Enrollment Hits Tenants in September for SMS/Voice Users](https://www.reddit.com/r/entra/comments/1v7b3so/smsvoice_retirement_and_passkey_registration/)** _(Microsoft - Message Center)_

On September 1, 2026, any user currently enabled for SMS or voice authentication will be automatically enabled for passkeys in the Entra Authentication Methods Policy. Registration Campaign settings will activate accordingly, and users will start seeing passkey setup prompts. Audit your Authentication Methods Policy now, especially if you have union constraints, shared devices, or have intentionally kept passkeys disabled, because the auto-enablement will override that posture unless you act before the deadline.

**Action required**

**[July 2026 Patch Tuesday Includes Four Critical RCEs and an EoP Affecting Managed Windows Fleets](https://msrc.microsoft.com/update-guide)** _(Microsoft - MSRC)_

This month's security update includes a critical Windows Secure Kernel Mode Elevation of Privilege (CVE-2026-42982), a critical Active Directory Domain Services RCE (CVE-2026-49164), and a critical Microsoft Message Queue RCE, all affecting Windows 10 1607 and 1809. A separate critical RCE affects Microsoft Edge Copilot on iOS and Android (CVE-2026-48561). Validate that your Windows Update rings have ingested the July cumulative update and that Edge for iOS and Android has reached version 150.0.4078.96 or later across your fleet.

**[Conditional Access Enforcement Change Breaks MAM Flows with Resource Exclusions](https://www.reddit.com/r/Intune/comments/1v537lm/mam_and_new_conditional_access_behaviour/)** _(Reddit - r/Intune)_

Microsoft's upcoming CA change evaluates downstream resources (such as Microsoft Graph) rather than only the excluded client app, which breaks MAM-protected flows where iOS apps redirect through an embedded browser to complete sign-in. Multiple admins confirm that switching CA policy scope from "All cloud apps" to "Office 365" resolves the broken redirect without weakening MAM enforcement. If your MAM deployment relies on app exclusions in CA policies targeting all cloud apps, test the Office 365 scope change in a pilot group before the enforcement date.

**What shipped**

**[macOS Tahoe 26.5 Fixes Platform SSO Reregistration Bug, Improves Managed App Updates](https://support.apple.com/en-us/124963)** _(Vendor - Apple)_

macOS Tahoe 26.5 resolves an issue where Platform SSO devices unexpectedly prompted users to reregister, a particularly disruptive failure in Intune-managed fleets that rely on Platform SSO for passwordless authentication. The same release also improves reliability of managed app update offers through self-service. If you paused macOS updates while investigating Platform SSO reregistration complaints, this is the build to validate in a pilot ring before broader deployment.

**[Get-IntuneAssignments v1.1.0 Drops Graph SDK Dependency, Adds App Config Policy Coverage](https://www.reddit.com/r/Intune/comments/1v6xkri/new_release_alert_getintuneassignments_v110_is_out/)** _(Reddit - r/Intune)_

The community tool Get-IntuneAssignments, available on PowerShell Gallery, has updated to v1.1.0 with two significant changes: it no longer requires the heavy Microsoft Graph SDK module, and it now covers App Configuration Policies for managed devices and iOS LoB App Provisioning Configurations. For tenants where pulling assignment data across policy types previously meant chaining multiple Graph SDK calls or clicking through the portal, this makes ad-hoc assignment audits considerably faster. Worth adding to your troubleshooting runbook if you're not already using an assignment visibility tool.

**From the field**

**[LG Monitor Drivers Silently Install Bundled App via Intune-Managed Devices](https://www.reddit.com/r/Intune/comments/1v4c85b/just_a_warning_the_lg_herpes_monitor_app/)** _(Reddit - r/Intune)_

Multiple admins report that Windows devices with LG monitors connected are receiving an LG Monitor app installer automatically, delivered through Windows device metadata rather than any Intune policy. The same behavior is reported for ASUS Armory Crate with ASUS drivers. The Device Installation policy CSP setting "Prevent automatic download of application installation files from Windows Update" (also available as a Group Policy under Computer Configuration > Administrative Templates > System > Device Installation) blocks this behavior. Check your Device Installation policies and validate whether this setting is deployed across your fleet.

**[Dell Firmware Taking 6+ Weeks to Surface in Intune Driver Update Catalog](https://techcommunity.microsoft.com/t5/microsoft-intune/dell-firmware-very-slow-to-appear-in-intune-driver-updates/m-p/4539663#M23622)** _(Blog - Discussions)_

Admins managing Dell 5520 fleets report that a firmware release from early June 2026 still has not appeared in the Intune Driver Updates catalog after more than six weeks, leaving devices exposed to known vulnerabilities. Both Dell Support and Microsoft have been engaged without resolution. If you rely solely on Intune Driver Updates for Dell firmware and have stopped using Dell Command Update to reduce attack surface, verify affected model coverage and consider a temporary exception process for outstanding firmware until the catalog lag is resolved.

**[Autopilot Pre-Provisioning Silently Skips User-Assigned Apps When Group Membership Resolves Late](https://www.reddit.com/r/Intune/comments/1v8okoi/autopilot_pre_prov_not_installing_user_assigned/)** _(Reddit - r/Intune)_

Admins using dynamic Entra groups to scope department-specific apps in pre-provisioning scenarios report that user-assigned apps are unreliable during the technician phase, even when the user is correctly pre-assigned to the Autopilot device. The root cause appears to be timing: dynamic group membership for the assigned user may not be fully resolved when the technician phase polls for user-scoped assignments. Validate group membership resolution time in your tenant and consider static groups for pre-provisioning app assignments until this behavior is addressed.

---

Prefer a copy for later? **[PDF archive of this edition](https://ugurkocde.github.io/IntuneWeekly/editions/2026-07-28/intune-weekly.pdf)** (includes the upcoming-changes timeline).

Never miss an edition: **[subscribe to Intune Weekly on LinkedIn](https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7454605096895746048)**.
