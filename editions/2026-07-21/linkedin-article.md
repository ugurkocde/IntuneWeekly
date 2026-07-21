# Intune Weekly - Edition 13
_Covering July 14 - 20, 2026_

Patch Tuesday critical CVEs, IME sync fixes, EPM logon popups, and BitLocker Dell woes.

**[Subscribe on LinkedIn →](https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7454605096895746048)** to get the next edition every Tuesday

---

## Community shoutout

**[Maxime Guillemin](https://www.linkedin.com/in/maxime-guillemin-526618161/)** _(u/MaximeCloudFlow)_ - _win32-toolkit_
A full packaging and testing suite for Intune Win32 apps, wrapped in a PowerShell module with a text UI. It packages apps straight from the winget catalog, handles custom and manual installers, scaffolds PSAppDeployToolkit v4 so you stop copy-pasting folder structures, tests installs in Windows Sandbox or a Hyper-V backend before Intune ever sees them, and uploads the finished package to Intune via the Graph API. [Read more](https://win32toolkit.com/)

## On the radar this week

- **[July Patch Tuesday: Three Critical Windows CVEs](https://msrc.microsoft.com/update-guide)** _(Microsoft - MSRC)_ - AD DS RCE and MSMQ RCE are high-value lateral movement targets-confirm the July CU is flowing through your Expedite or ring-0 policies now.
- **[EPM Spurious CMD/PowerShell Popups at Logon](https://techcommunity.microsoft.com/t5/microsoft-intune/microsoft-epm-random-cmd-powershell-openconsole-popups/m-p/4538823#M23617)** _(Blog - Discussions)_ - If you're piloting Endpoint Privilege Management, this confirmed logon-time behavior will surface user complaints-scope your elevation rules before broad rollout.
- **[BitLocker Recovery Prompts on ~10% of Dell Desktops](https://www.reddit.com/r/Intune/comments/1uwa02r/anyone_else_deal_with_constant_bitlocker_issues/)** _(Reddit)_ - Post-update and post-power-event BitLocker prompts are hitting Autopilot Dell fleets-audit BIOS versions and confirm recovery keys are escrowed before next Patch Tuesday.
- **[Autopilot 60-Min App Delay Fixed in IME 1.103.101.0](https://www.reddit.com/r/Intune/comments/1uz1xki/autopilot_and_the_60_minute_wait_on_the_required/)** _(Reddit)_ - This widely-felt Autopilot pain point is now resolved-verify newly enrolled devices are on the new IME version and retire any workaround scripts or new-hire guidance.
- **[AutoAcceptSsoPermission Policy Ships in July CU](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/now-available-admin-control-for-sso-prompts-in-windows/ba-p/4534613)** _(Blog - Windows IT Pro)_ - The July KB5101650 CU adds a registry policy to silently accept the SSO consent prompt-validate Settings Catalog deployment now ahead of your next Autopilot wave.

---

## In this edition

**Landing in your tenant soon**

**[Admin Control for Windows SSO Prompts Ships with July 2026 Update](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/now-available-admin-control-for-sso-prompts-in-windows/ba-p/4534613)** _(Microsoft - Learn)_

The July 2026 monthly security update (KB5101650) for Windows 11 24H2 and 25H2 introduces a new `AutoAcceptSsoPermission` registry policy that silently accepts the "Continue to sign in?" SSO consent prompt on managed devices. This eliminates a known friction point during Autopilot ESP and user-driven enrollment flows, and addresses the European regulatory context that originally introduced the prompt. Admins should validate their Intune remediation or Settings Catalog deployment now and confirm the July CU is in scope for their update rings before the next Autopilot wave.

**[Frontline Teams Personal Device Onboarding Wizard Retires Mid-August 2026](https://mc.merill.net/message/MC1430529)** _(Microsoft - Message Center)_

Microsoft is retiring the web-based Frontline Teams Personal Device Onboarding Wizard between mid- and late August 2026. Existing App Protection Policies, Conditional Access, and MFA controls remain intact, but the guided onboarding path for frontline BYOD workers will disappear. Admins running frontline mobile deployments should audit current onboarding documentation and update helpdesk runbooks to route workers through native Teams, Authenticator, and Intune enrollment flows before the August cutoff.

**What shipped**

**[July 2026 MSRC Patch Tuesday: Three Critical Windows CVEs Requiring Intune Update Ring Validation](https://msrc.microsoft.com/update-guide)** _(Microsoft - MSRC)_

This month's security update includes CVE-2026-42982 (Windows Secure Kernel Mode Elevation of Privilege), CVE-2026-49164 (Active Directory Domain Services Remote Code Execution), and CVE-2026-54992 (Microsoft Message Queuing Remote Code Execution), all rated Critical. The AD DS RCE and MSMQ RCE vulnerabilities in particular represent high-value lateral movement targets in managed enterprise environments. Confirm the July CU is flowing through your Expedite or ring-0 policies and verify compliance reporting shows uptake within your SLA window.

**[Improved On-Demand Sync Now Triggers IME Win32 Workloads Immediately](https://www.reddit.com/r/Intune/comments/1uwxds3/the_improved_on_demand_intune_sync_for_windows/)** _(Reddit - r/Intune)_

The Intune remote Sync action has been extended to kick off IME Win32 app workloads in addition to the standard MDM policy check-in, meaning a single Sync button press now addresses both policy and app delivery without waiting for the next scheduled poll. Multiple admins report Win32 apps pushing within seconds of a manual sync. Validate the change in your tenant by syncing a test device and checking IME logs for an immediate Win32 workload trigger; note that PowerShell script and Remediations parity is still rolling out.

**[Autopilot Post-ESP App Delay Resolved in IME 1.103.101.0](https://www.reddit.com/r/Intune/comments/1uz1xki/autopilot_and_the_60_minute_wait_on_the_required/)** _(Reddit - r/Intune)_

IME version 1.103.101.0 introduces an enrollment-completion handover that lets the agent detect when Autopilot ESP has finished and immediately re-trigger the Win32 app workload, eliminating the up-to-60-minute wait that occurred when required apps were still pending after the desktop appeared. This is confirmed by multiple admins and a detailed technical breakdown from Patch My PC. Check your IME version on newly enrolled devices and remove any workaround scripts or user communications telling new hires to "wait an hour" for apps to finish.

**From the field**

**[EPM Causing Spurious CMD, PowerShell, and OpenConsole Windows at Logon](https://techcommunity.microsoft.com/t5/microsoft-intune/microsoft-epm-random-cmd-powershell-openconsole-popups/m-p/4538823#M23617)** _(Blog - Discussions)_

Admins piloting Endpoint Privilege Management are reporting transient CMD, PowerShell, and OpenConsole windows appearing briefly at logon and disappearing automatically, with developer tooling (VS Code terminals, WSL, Windows Terminal, Copilot terminal actions) also affected on some machines. The behaviour is consistently tied to EPM policy evaluation firing at session start. If you are in an EPM pilot, reproduce in a controlled group before broad rollout and review EPM elevation rule scope to minimize unnecessary process invocations at logon.

**[BitLocker Recovery Key Prompts Affecting ~10% of Dell Desktops After Updates or Power Events](https://www.reddit.com/r/Intune/comments/1uwa02r/anyone_else_deal_with_constant_bitlocker_issues/)** _(Reddit - r/Intune)_

Multiple admins with fully Entra-joined Autopilot fleets (notably Dell OptiPlex) report that roughly 10% of devices demand a BitLocker recovery key on reboot following cumulative updates or brief power interruptions, with a clean reboot resolving the prompt each time. Community analysis points to BIOS boot order changes, outdated BIOS firmware ahead of the Secure Boot certificate rotation, and possible interactions with the June CU. Audit Dell BIOS versions across your fleet, ensure TPM PCR binding is configured correctly in your BitLocker policy, and confirm recovery keys are escrowed to Entra before the next Patch Tuesday cycle.

**[win32-toolkit: Community Packaging and Testing Suite for Intune Win32 Apps](https://www.reddit.com/r/Intune/comments/1uz2tmy/introducing_win32toolkit/)** _(Reddit - r/Intune)_

A community-built PowerShell module called win32-toolkit has been released, offering winget-catalog sourcing, custom installer handling, PSAppDeployToolkit v4 scaffolding, Sandbox and Hyper-V testing, and direct Graph API upload to Intune, all wrapped in a text UI. It directly addresses the perennial question of what tooling to use for Win32 packaging in 2026, and received strong community uptake alongside established tools like Patch My PC and PSAppDeployToolkit. Evaluate it in an isolated sandbox tenant before using in production; review the Graph API permissions it requests and confirm they align with your least-privilege app registration standards.

**[Windows Pro-to-Enterprise Subscription Activation Failing on ~2% of Autopilot Devices Despite Valid E5 Licensing](https://www.reddit.com/r/Intune/comments/1uwj3yz/windows_pro_not_upgrading_to_enterprise_via/)** _(Reddit - r/Intune)_

An admin with 1,400 Autopilot devices reports 34 units stuck on Windows Pro despite correct E5 licensing, compliance, and enrollment status, with community consensus pointing to the Windows Store API subscription activation path as the root cause, potentially compounded by secondary Work and School Account registrations or Store-related Conditional Access exclusions. This is a known low-rate failure pattern with multiple community-confirmed root causes rather than a single bug. Run a Intune filter or Graph query to identify devices still reporting Windows Pro SKU, then cross-reference against the Store API connectivity and secondary account status documented in the linked community resources.

---

Prefer a copy for later? **[PDF archive of this edition](https://ugurkocde.github.io/IntuneWeekly/editions/2026-07-21/intune-weekly.pdf)** (includes the upcoming-changes timeline).

Never miss an edition - **[subscribe to Intune Weekly on LinkedIn](https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7454605096895746048)**.
