# Intune Weekly - Edition 13
_Covering July 14 - 20, 2026_

Patch Tuesday critical CVEs, IME sync fixes, and EPM logon popups dominate this week.

**[Subscribe on LinkedIn →](https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7454605096895746048)** to get the next edition every Tuesday

---

## Community shoutout

**[Maxime Guillemin](https://www.linkedin.com/in/maxime-guillemin-526618161/)** _(u/MaximeCloudFlow)_: _win32-toolkit_
A full packaging and testing suite for Intune Win32 apps, wrapped in a PowerShell module with a text UI. It packages apps straight from the winget catalog, handles custom and manual installers, scaffolds PSAppDeployToolkit v4 so you stop copy-pasting folder structures, tests installs in Windows Sandbox or a Hyper-V backend before Intune ever sees them, and uploads the finished package to Intune via the Graph API. [Read more](https://win32toolkit.com/)

## On the radar this week

- **[July Patch Tuesday: Three Critical Windows 10 CVEs](https://msrc.microsoft.com/update-guide)** _(Microsoft - MSRC)_: Two remote code execution vulnerabilities in AD DS and MSMQ make this a high-urgency patch cycle for any environment with domain controllers or MSMQ-enabled servers reachable from managed endpoints.
- **[Admin SSO Prompt Policy Ships in July Security Update](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/now-available-admin-control-for-sso-prompts-in-windows/ba-p/4534613)** _(Blog - Windows IT Pro)_: The new AutoAcceptSsoPermission policy eliminates the disruptive consent dialog during Autopilot provisioning, and the fix is available now in the July CU for 24H2 and 25H2 devices.
- **[IME 1.103.101.0 Closes Autopilot Post-ESP App Gap](https://www.reddit.com/r/Intune/comments/1uz1xki/autopilot_and_the_60_minute_wait_on_the_required/)** _(Reddit)_: Required Win32 apps now install immediately after ESP completes rather than waiting up to an hour, so admins should confirm pilot devices have updated to this IME version before the next provisioning wave.
- **[EPM Spawning Spurious Terminal Windows at User Logon](https://techcommunity.microsoft.com/t5/microsoft-intune/microsoft-epm-random-cmd-powershell-openconsole-popups/m-p/4538823#M23617)** _(Blog - Discussions)_: Organizations piloting Endpoint Privilege Management in developer environments are seeing CMD, PowerShell, and OpenConsole windows flash at logon, with VS Code and WSL also affected, making pre-rollout testing on developer hardware essential.
- **[Pro-to-Enterprise Activation Silently Failing on Some Autopilot Devices](https://www.reddit.com/r/Intune/comments/1uwj3yz/windows_pro_not_upgrading_to_enterprise_via/)** _(Reddit)_: Affected devices report compliant and check in normally while remaining on Windows Pro, so admins should run an OS edition filter on device reports now to catch any units that slipped through unnoticed.

---

## In this edition

**Landing in your tenant soon**

**[Frontline Teams Personal Device Onboarding Wizard Retires Mid-August 2026](https://mc.merill.net/message/MC1430529)** _(Microsoft - Message Center)_

The web-based Frontline Teams Personal Device Onboarding Wizard will be retired between mid and late August 2026, removing the guided setup flow that helped frontline workers configure Teams on personal Android and iOS devices. Existing security controls including MFA, App Protection Policies, and Conditional Access are unaffected, but users will fall back to standard Microsoft Teams, Entra, Intune, and Authenticator onboarding flows. Admins managing frontline BYOD deployments should identify any documentation, helpdesk scripts, or user-facing guides that reference the wizard and update them before the retirement window opens.

**What shipped**

**[Admin Control for Windows SSO Prompts Now Available via July Security Update](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/now-available-admin-control-for-sso-prompts-in-windows/ba-p/4534613)** _(Blog - Windows IT Pro)_

The July 2026 monthly security update (KB5101650) for Windows 11 24H2 and 25H2 introduces a new AutoAcceptSsoPermission registry policy that allows admins to silently accept the Windows SSO consent prompt on managed devices. This eliminates the "Continue to sign in?" dialog that interrupts Autopilot provisioning, confuses users on shared devices, and generates inconsistent sign-in state across otherwise identical endpoints. Admins running Autopilot or frontline device refresh projects should deploy the July CU and configure the policy via Settings Catalog or a Remediation script targeting 24H2 and 25H2 devices.

**[July 2026 Patch Tuesday: Three Critical CVEs Affecting Windows 10 Endpoints](https://msrc.microsoft.com/update-guide)** _(Microsoft - MSRC)_

Microsoft's July 2026 security update includes three critical vulnerabilities: CVE-2026-42982 (Windows Secure Kernel Mode Elevation of Privilege), CVE-2026-49164 (Active Directory Domain Services Remote Code Execution), and CVE-2026-54992 (Microsoft Message Queuing Remote Code Execution), all affecting Windows 10 1607 and 1809. The AD DS and MSMQ RCE vulnerabilities are particularly significant for any environment with domain controllers or MSMQ-enabled servers reachable from managed endpoints. Admins should validate that July CU deployment rings have progressed past pilot, confirm compliance policy minimum build numbers reflect the patched versions, and prioritize any devices still on 1607 or 1809.

**[Improved On-Demand Intune Sync Now Triggers IME Win32 Workloads](https://www.reddit.com/r/Intune/comments/1uwxds3/the_improved_on_demand_intune_sync_for_windows/)** _(Reddit - r/Intune)_

The Intune Sync remote action on Windows devices has been quietly extended to also trigger the Intune Management Extension Win32 app workload, not just the standard MDM policy check-in. Multiple admins report apps pushing immediately after a manual sync that previously required waiting for the hourly IME poll. The Win32 app component is confirmed live; PowerShell scripts and Remediations are expected to follow in the same improvement. Admins troubleshooting stuck Win32 app deployments should test the Sync action before escalating, and update any runbooks that previously advised waiting for the hourly cycle.

**[Autopilot Post-ESP Win32 App Delay Addressed in IME 1.103.101.0](https://www.reddit.com/r/Intune/comments/1uz1xki/autopilot_and_the_60_minute_wait_on_the_required/)** _(Reddit - r/Intune)_

IME version 1.103.101.0 introduces an enrollment-completion handover that lets the agent detect when Autopilot ESP has finished and immediately re-evaluate required Win32 apps, bypassing the standard one-hour polling interval. The fix targets a well-known pain point where devices reached the desktop during provisioning but continued installing required apps silently for up to an hour afterward, creating a confusing first-run experience. Admins should confirm IME has updated to 1.103.101.0 on pilot devices and validate that required app installation completes promptly after the user phase of ESP without manual intervention.

**From the field**

**[EPM Causing Spurious CMD, PowerShell, and OpenConsole Windows at Logon](https://techcommunity.microsoft.com/t5/microsoft-intune/microsoft-epm-random-cmd-powershell-openconsole-popups/m-p/4538823#M23617)** _(Blog - Discussions)_

Multiple organizations piloting Endpoint Privilege Management report that CMD, PowerShell, and OpenConsole windows briefly appear and auto-dismiss shortly after user logon, with developers also seeing interference with VS Code terminal integration, Windows Terminal, and WSL. The behavior appears tied to EPM's process elevation evaluation at logon rather than a user-triggered elevation event. Admins evaluating EPM in environments with developer tooling should test on a representative developer device configuration before broad rollout and capture process creation events to identify which EPM rule or default elevation setting is responsible.

**[win32-toolkit: Open-Source Packaging and Testing Suite for Intune Win32 Apps](https://www.reddit.com/r/Intune/comments/1uz2tmy/introducing_win32toolkit/)** _(Reddit - r/Intune)_

A community-developed PowerShell module called win32-toolkit automates Win32 app packaging from winget or custom installers, scaffolds PSAppDeployToolkit v4 project structures, runs sandbox and Hyper-V based pre-upload testing, and uploads directly to Intune via the Graph API, all from a text-based UI. The project draws strong community interest from admins who currently hand-build PSADT scaffolding for each package. Admins looking to standardize and accelerate their packaging pipeline should review the module and validate it in a non-production tenant before adopting it for regular use.

**[Windows Pro to Enterprise Subscription Activation Silently Failing on Small Device Subsets](https://www.reddit.com/r/Intune/comments/1uwj3yz/windows_pro_not_upgrading_to_enterprise_via/)** _(Reddit - r/Intune)_

An admin with 1,400 Autopilot-enrolled devices reports 34 units stuck on Windows Pro despite correct E5 licensing, full Intune compliance, and no obvious policy gaps, with secondary Work and School Account conflicts and Windows Store API issues cited by the community as the most likely root causes. The failure is silent: affected devices check in normally and show compliant, making them easy to miss without a targeted compliance report filter. Admins should run a device report filtered on OS edition to surface any Pro devices that should be Enterprise, then cross-reference against the known Store API and secondary account scenarios documented in the community.

---

Prefer a copy for later? **[PDF archive of this edition](https://ugurkocde.github.io/IntuneWeekly/editions/2026-07-21/intune-weekly.pdf)** (includes the upcoming-changes timeline).

Never miss an edition: **[subscribe to Intune Weekly on LinkedIn](https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7454605096895746048)**.
