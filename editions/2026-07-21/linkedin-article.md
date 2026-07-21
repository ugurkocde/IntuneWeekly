# Intune Weekly - Edition 13
_Covering July 14 - 20, 2026_

Patch Tuesday brings three critical CVEs, IME drops the 60-min Autopilot delay, and EPM pilots hit popup bugs

**[Subscribe on LinkedIn →](https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7454605096895746048)** to get the next edition every Tuesday

---

## Community shoutout

**[Maxime Guillemin](https://www.linkedin.com/in/maxime-guillemin-526618161/)** _(u/MaximeCloudFlow)_: _win32-toolkit_
A full packaging and testing suite for Intune Win32 apps, wrapped in a PowerShell module with a text UI. It packages apps straight from the winget catalog, handles custom and manual installers, scaffolds PSAppDeployToolkit v4 so you stop copy-pasting folder structures, tests installs in Windows Sandbox or a Hyper-V backend before Intune ever sees them, and uploads the finished package to Intune via the Graph API. [Read more](https://win32toolkit.com/)

## On the radar this week

- **[Patch Tuesday: Three Critical CVEs on Windows 10 1607 and 1809](https://msrc.microsoft.com/update-guide)** _(Microsoft - MSRC)_: All three vulnerabilities include an EoP and two RCEs affecting Windows 10 LTSC builds, so admins should verify this month's cumulative update has landed on every affected device via Intune compliance reports before end of week.
- **[IME 1.103.101.0 Removes Post-ESP 60-Minute App Delay](https://patchmypc.com/blog/autopilot-required-apps-no-longer-need-to-wait-60-minutes/)** _(Reddit)_: Freshly Autopilot-enrolled devices running this IME version should receive Win32 apps immediately after ESP completes, so verify the IME version on new enrollments and retire any runbook steps that tell technicians to wait an hour.
- **[EPM Pilot Spawning Transient CMD and PowerShell Windows at Logon](https://techcommunity.microsoft.com/t5/microsoft-intune/microsoft-epm-random-cmd-powershell-openconsole-popups/m-p/4538823#M23617)** _(Blog - Discussions)_: Multiple admins have reproduced the issue and Microsoft has not yet confirmed a fix, so any EPM pilot targeting developer workstations should be paused or scoped tightly until diagnostic logs are collected and a support case is open.
- **[BitLocker Recovery Loop on Dell Optiplex After Cumulative Updates](https://www.reddit.com/r/Intune/comments/1uwa02r/anyone_else_deal_with_constant_bitlocker_issues/)** _(Reddit)_: Roughly 10% of affected Autopilot-enrolled Optiplex desktops are hitting the recovery screen after this week's patch cycle, and outdated BIOS combined with a pending Secure Boot certificate refresh are the likely causes admins should check now.
- **[Windows Pro-to-Enterprise Upgrade Silently Failing on Autopilot Devices](https://www.reddit.com/r/Intune/comments/1uwj3yz/windows_pro_not_upgrading_to_enterprise_via/)** _(Reddit)_: 34 of 1,400 Autopilot devices remained on Windows Pro despite valid M365 E5 licenses, so pull an OS edition report in Intune this week to identify any devices that have not stepped up and investigate Store API connectivity on those machines.

---

## In this edition

**Landing in your tenant soon**

**[Admin SSO prompt suppression ships with July 2026 Windows update](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/now-available-admin-control-for-sso-prompts-in-windows/ba-p/4534613)** _(Microsoft - Learn)_

The July 2026 monthly security update (KB5101650) for Windows 11 24H2 and 25H2 adds a registry-backed policy that lets admins auto-accept the Windows SSO permission prompt on managed devices. Without it, users can make different choices on identical devices during Autopilot, generating inconsistent states and support noise. Deploy the update and configure the `AutoAcceptSsoPermission` policy via Settings Catalog or a Remediation script; verify on a pilot ring before broad rollout.

**[Frontline Teams personal device onboarding wizard retires mid-August 2026](https://mc.merill.net/message/MC1430529)** _(Microsoft - Message Center)_

The web-based Frontline Teams Personal Device Onboarding Wizard retires in mid-August and is fully gone by late August. Existing app protection policies, Conditional Access, and MFA rules carry over unchanged. If your frontline BYOD onboarding docs or helpdesk guides reference the wizard, update them before retirement and confirm your alternative Intune-based enrollment flow works end to end.

**On the horizon**

**[Windows Server 2022 leaves mainstream support October 13, 2026](https://learn.microsoft.com/en-us/lifecycle/products/windows-server-2022)** _(Microsoft - Release Health)_

Mainstream support ends October 13, 2026, after which the OS moves to extended support with security-only patches through October 2031. No Intune management capability is lost, but any Intune-managed Server 2022 workloads running dev or test pipelines that depend on non-security fixes will stop receiving them. Start upgrade planning to Windows Server 2025 now if full mainstream support matters to your team.

**Action required**

**[July 2026 MSRC Patch Tuesday: three critical CVEs targeting Windows 10 1607 and 1809](https://msrc.microsoft.com/update-guide)** _(Microsoft - MSRC)_

Three critical vulnerabilities this cycle: CVE-2026-42982 (Secure Kernel Mode EoP), CVE-2026-49164 (Active Directory Domain Services RCE), and CVE-2026-54992 (MSMQ RCE). All three affect Windows 10 1607 and 1809 builds. Validate that your Intune Windows Update rings have deployed this month's cumulative update and check compliance reports for any devices on affected builds that have not yet received it.

**What shipped**

**[Improved on-demand Sync now triggers IME workloads, not just MDM check-in](https://patchmypc.com/blog/inside-the-improved-on-demand-sync-for-windows-devices/)** _(Blog - Windows IT Pro)_

The Intune Sync remote action has been extended: in addition to triggering the standard MDM policy check-in, it now kicks off IME workloads including Win32 app installs, PowerShell scripts, and Remediations. The Win32 app portion is already live. If you have runbooks or support procedures that say "wait up to an hour after sync for apps to appear," update them, and test the new behaviour on a device before relying on it in production.

**[IME 1.103.101.0 removes the post-ESP 60-minute app delay in Autopilot](https://patchmypc.com/blog/autopilot-required-apps-no-longer-need-to-wait-60-minutes/)** _(Reddit - r/Intune)_

IME 1.103.101.0 introduces an enrollment-completion handover that lets IME detect when Autopilot ESP has finished and immediately retrigger the Win32 app workload instead of waiting for the normal hourly poll. The hourly timer still exists as a fallback, but new enrollments should no longer require the "just wait an hour" conversation. Confirm the IME version on freshly enrolled devices to verify the fix is in place.

**From the field**

**[EPM pilot producing random CMD, PowerShell, and OpenConsole windows at logon](https://techcommunity.microsoft.com/t5/microsoft-intune/microsoft-epm-random-cmd-powershell-openconsole-popups/m-p/4538823#M23617)** _(Blog - Discussions)_

Multiple admins testing Endpoint Privilege Management report transient CMD, PowerShell, and OpenConsole windows appearing briefly after logon and then closing, with developer tools such as VS Code terminal integration and WSL also affected. No confirmed fix from Microsoft yet. If you are piloting EPM, scope the pilot carefully to developer workstations and collect IME and EPM diagnostic logs before opening a support case.

**[win32-toolkit: open-source packaging and Sandbox testing suite for Intune](https://www.reddit.com/r/Intune/comments/1uz2tmy/introducing_win32toolkit/)** _(Reddit - r/Intune)_

A community-built PowerShell module that packages apps from winget or custom installers, scaffolds PSAppDeployToolkit v4, tests in Windows Sandbox or a Hyper-V backend, and uploads directly to Intune via Graph API. Early community feedback is positive, particularly for teams that repeatedly rebuild the same PSADT folder structure. Worth evaluating in a dev tenant before using against production; review the source before granting Graph upload permissions.

**[Recurring BitLocker recovery prompts on Dell Optiplex after updates or power events](https://www.reddit.com/r/Intune/comments/1uwa02r/anyone_else_deal_with_constant_bitlocker_issues/)** _(Reddit - r/Intune)_

Several admins report that roughly 10% of Autopilot-enrolled Dell Optiplex desktops on Windows 11 hit the BitLocker recovery screen after cumulative updates or power interruptions, with a simple reboot clearing the prompt. Community responses point to outdated Dell BIOS and the pending Secure Boot certificate refresh as likely root causes. Check BIOS versions and Secure Boot certificate status on affected models before the next patch cycle.

**[Windows Pro to Enterprise upgrade silently failing on a subset of Autopilot devices](https://www.reddit.com/r/Intune/comments/1uwj3yz/windows_pro_not_upgrading_to_enterprise_via/)** _(Reddit - r/Intune)_

An admin with 1,400 Autopilot-enrolled devices found 34 stuck on Windows Pro despite valid M365 E5 licensing and full compliance. Community consensus points to the Windows Store API and subscription activation path, with secondary accounts or Conditional Access changes as contributing factors. Pull a report filtered by OS edition in Intune and investigate Store API connectivity and secondary work accounts on any devices that have not stepped up.

---

Prefer a copy for later? **[PDF archive of this edition](https://ugurkocde.github.io/IntuneWeekly/editions/2026-07-21/intune-weekly.pdf)** (includes the upcoming-changes timeline).

Never miss an edition: **[subscribe to Intune Weekly on LinkedIn](https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7454605096895746048)**.
