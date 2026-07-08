# Intune Weekly - Edition 11
_Covering June 30 - July 6, 2026_

KB5095189 breaks Autopilot ESP, ESR moves to Intune, and Intune Suite features finally land in E3/E5.

**[Download the full PDF →](https://ugurkocde.github.io/IntuneWeekly/editions/2026-07-07/intune-weekly.pdf)**

**[Subscribe on LinkedIn →](https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7454605096895746048)** to get the next edition every Tuesday

---

## Community shoutout

**Jason Bergner** - _SilentInstall HQ App_
The go-to reference for silent install switches and detection logic now has a dedicated web app at app.silentinstallhq.com, making it even faster to look up install parameters while packaging Win32 apps. Nearly two decades of packaging knowledge, freely shared with the community. [Read more](https://app.silentinstallhq.com/)

## On the radar this week

- **[KB5095189 Breaks Autopilot ESP - Block Immediately](https://www.reddit.com/r/Intune/comments/1umb0dq/oobe_update_kb5095189_leads_to_enrollment_error/)** _(Reddit)_ - This confirmed bug causes a forced restart during OOBE that interrupts Win32 app installs and produces enrollment error 0x87d1041c on pre-provisioned 24H2 devices - block the update via an update ring until Microsoft issues a fix.
- **[ESR Management Removed from Entra Portal as of July 1](https://learn.microsoft.com/en-us/windows/configuration/windows-backup/catalog-esr?pivots=windows-11)** _(Microsoft - Release Health)_ - Enterprise State Roaming configuration is no longer manageable from the Entra portal and must now be handled via Windows Backup for Organizations policies in Intune - any admin still relying on the old portal has already lost management access.
- **[Intune Suite Now Included in M365 E3/E5 - Activation Rolling Slowly](https://www.reddit.com/r/Intune/comments/1ullejy/intune_suite_features/)** _(Reddit)_ - Advanced capabilities including EPM, Remote Help, Cloud PKI, and Advanced Analytics activated July 1, but many eligible tenants report features still showing as trial/purchase after days or weeks - audit your tenant now and open a support ticket if features haven't appeared.
- **[Windows 11 26H2 Flips Settings Backup On by Default](https://aka.ms/NewResilienceBaseline)** _(Microsoft - Release Health)_ - If your org has left the Windows settings backup policy unconfigured, 26H2 will silently enable it on eligible devices - audit your policy stance before the update reaches your fleet.
- **[June CU KB5060829 Breaking Print for Work - Rollback Is Non-Trivial](https://www.reddit.com/r/Intune/comments/1umba95/intune_roll_back_june_kb5060829_p4w_issue_for/)** _(Reddit)_ - Intune's built-in quality update rollback only removes the most recent CU, so targeted rollback of KB5060829 requires a custom wusa.exe uninstall script packaged as a Win32 app - plan this before mixed patch levels compound the problem.

---

## In this edition

**Landing in your tenant soon**

- [Windows Settings Backup Default-On Arrives with Windows 11 26H2](https://aka.ms/NewResilienceBaseline)
- [New Start Menu Policies Now Rolling Out to Organizations](https://learn.microsoft.com/en-us/windows/configuration/start/policy-settings?tabs=start&pivots=windows-11)

**On the horizon**

- [Windows 11 26H2 Available for Early Validation via Insider Program](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/windows-news-you-can-use-june-2026/ba-p/4532288)

**Action required**

- [ESR Management Has Moved Out of Entra Portal - Action Required Now](https://learn.microsoft.com/en-us/windows/configuration/windows-backup/catalog-esr?pivots=windows-11)
- [OOBE Update KB5095189 Forcing Mid-Flight Restart, Breaking Autopilot ESP](https://www.reddit.com/r/Intune/comments/1umb0dq/oobe_update_kb5095189_leads_to_enrollment_error/)

**What shipped**

- [Advanced Intune Suite Capabilities Now Included in Microsoft 365 E3 and E5](https://techcommunity.microsoft.com/t5/microsoft-intune-blog/advanced-microsoft-intune-capabilities-now-available-in/ba-p/4529335)
- [Enterprise App Management Auto-Updates Reach General Availability in Intune 2606](https://techcommunity.microsoft.com/t5/microsoft-intune-blog/what-s-new-in-microsoft-intune-june/ba-p/4491983)
- [Platform SSO AutoFill Script Closes the Last Passwordless Gap on macOS](https://www.reddit.com/r/Intune/comments/1uknte1/streamlining_macos_security_automatically_enable_autofill_after_platform_sso_registration/)
- [Frontline Mobile Device Migration Guidance: Identity Considerations Published](https://techcommunity.microsoft.com/t5/intune-customer-success/migrating-frontline-mobile-devices-identity-considerations-for/ba-p/4532671)

**From the field**

- [Intune Suite Features Not Yet Appearing in Some Tenants After July 1 Activation](https://www.reddit.com/r/Intune/comments/1ullejy/intune_suite_features/)
- [KB5060829 June CU Breaking P4W - Admins Seeking Targeted Rollback via Intune](https://www.reddit.com/r/Intune/comments/1umba95/intune_roll_back_june_kb5060829_p4w_issue_for/)
- [Windows Hello for Business PIN Failures on Hybrid Joined Devices Running 24H2](https://www.reddit.com/r/sysadmin/comments/1ujihy0/errors_with_pin_login_and_windows_hello_for/)
- [Hosts File Modification via Intune Remediation Failing with Access Denied](https://www.reddit.com/r/Intune/comments/1umgh4q/is_modifying_the_windows_hosts_file_via_intune_remediation_powershell_script_still_supported/)
- [Chrome Auto-Update via Intune Not Installing Without an Active User Session](https://www.reddit.com/r/Intune/comments/1une9t7/auto_update_chrome_via_intune/)
- [EPM Elevation Rules Must Be Pre-Configured - Support Approval Flow Is the JIT Option](https://www.reddit.com/r/sysadmin/comments/1uk10r5/best_way_to_let_intune_users_request_admin_rights/)
- [SilentInstall HQ Launches Dedicated App for Silent Install Parameter Lookups](https://www.reddit.com/r/Intune/comments/1ukwkqg/silentinstall_hq_app/)
- [Adobe Acrobat Updates via PatchMyPC Triggering Repeated Failed Repair Installs](https://www.reddit.com/r/Intune/comments/1uk39u1/adobe_creative_cloud_acrobat_install_and_updates/)
- [EAM Auto-Updates: Required-Only Scope and Catalog Coverage Are Real Caveats](https://www.reddit.com/r/Intune/comments/1up5kcm/intune_eam_autoupdates_are_now_ga/)
- [WSUS-to-WUfB Migration: Preventing Devices from Becoming Unmanaged During Transition](https://www.reddit.com/r/Intune/comments/1ukc2bs/wsus_transition_to_wufb_managed_by_intune_how_to/)
- [macOS OneDrive SharePoint Library Auto-Sync Lacks a Native Intune Policy](https://techcommunity.microsoft.com/t5/microsoft-intune/automatically-sync-sharepoint-document-libraries-on-macos/m-p/4534130#M23569)
- [Autopilot ESP Timing Out on Apps Reporting Status Code 0 - LOB App Culprit](https://www.reddit.com/r/Intune/comments/1um2l89/autopilot_timing_out_during_device_esp/)
- [Purchased Used Laptop Locked to Previous Company's Autopilot - BYPASSNRO Guidance](https://www.reddit.com/r/Intune/comments/1up7piv/bought_a_used_laptop_that_still_has_windows_autopilot/)

---

For the full story on every item, **[download the PDF](https://ugurkocde.github.io/IntuneWeekly/editions/2026-07-07/intune-weekly.pdf)**. The PDF includes the radar, the upcoming-changes timeline, and the full body of each section.

Never miss an edition - **[subscribe to Intune Weekly on LinkedIn](https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7454605096895746048)**.
