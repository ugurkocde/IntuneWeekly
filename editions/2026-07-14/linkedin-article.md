# Intune Weekly - Edition 12
_Covering July 7 - 13, 2026_

RBAC scoped permissions go GA, community tools explode, and Android CA bug bites fully managed devices.

**[Download the full PDF →](https://ugurkocde.github.io/IntuneWeekly/editions/2026-07-14/intune-weekly.pdf)**

**[Subscribe on LinkedIn →](https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7454605096895746048)** to get the next edition every Tuesday

---

## On the radar this week

- **[Scoped RBAC Permissions Going GA - Run Assessment Report First](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/in-development)** _(Microsoft - In Development)_ - This will become the default for all tenants and can silently break existing delegated admin access; run the Permissions Assessment Report under Tenant administration > Roles > Settings before it lands.
- **[Android Fully Managed Devices Lose Corporate Status After AD Password Change](https://techcommunity.microsoft.com/t5/microsoft-intune/android-fully-managed-devices-treated-as-personal-after-ad/m-p/4536270#M23591)** _(Reddit)_ - Conditional Access begins blocking Outlook and Teams on affected devices within one to three days of an AD password change, with no confirmed fix or Microsoft acknowledgment yet - assess your exposure now.
- **[Per-User MFA Silently Breaks Platform SSO on macOS](https://www.reddit.com/r/Intune/comments/1ur8f4m/psso_macs_and_mfa/)** _(Reddit)_ - If you are rolling out or have deployed Platform SSO and also have per-user MFA enabled in Entra, PSSO will fail non-obviously; disable per-user MFA and enforce via Conditional Access instead.
- **[Account Protection Replace Policy Removes Entra Local Admin Role](https://www.reddit.com/r/Intune/comments/1ur09j9/help_intune_account_protection_policy_broke_entra/)** _(Reddit)_ - Using the Replace option in Account Protection policies silently strips the Entra Joined Device Local Admin role from the local Administrators group; explicitly add the role SID to the policy to remediate.
- **[Apple ADE Enrollment Failing on Dynamic Group Race Condition](https://www.reddit.com/r/Intune/comments/1us53s4/apple_devices_can_no_longer_enroll_successfully/)** _(Reddit)_ - Dynamic device groups that populate too slowly before enrollment completes leave devices stuck in a not-evaluated compliance state; switch to static groups or enrollment-time grouping as a workaround.

---

## In this edition

**Landing in your tenant soon**

- [Scoped RBAC Permissions Moving to General Availability - Will Become Default for All Tenants](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/in-development)
- [Outlook Mobile and Mac Gain Centralized Diagnostics Visibility Control via Cloud Policy](https://mc.merill.net/message/MC1423109)

**On the horizon**

- [Samsung Knox E-FOTA Integration Brings Firmware Management Directly into Intune Admin Center](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/in-development)
- [Windows Registry Data Coming to the Properties Catalog for Device Inventory](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/in-development)
- [Mark Windows Devices Noncompliant When Prohibited Local AI Agents Are Detected](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/in-development)
- [Device Association for Windows Autopilot Device Preparation Adds TPM-Backed Hardware Attestation](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/in-development)
- [Multi-Device App Inventory Queries via KQL Coming to Advanced Analytics](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/in-development)
- [Improved On-Demand Sync for Windows Devices to Trigger Full Cross-Workload Synchronization](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/in-development)
- [Certificate Connector Health Monitoring Gets New Failure Signals in Admin Center](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/in-development)
- [Enforce Routes Support for iOS/iPadOS and macOS VPN Profiles to Prevent VPN De-Cloaking](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/in-development)
- [Disable MAC Address Randomization Setting Coming to macOS Wi-Fi Profiles](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/in-development)
- [New Microsoft Defender Antivirus Updates Template for Linux Adds Auto-Update Channel Controls](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/in-development)
- [Audit Mode Added to Linux Defender Antivirus Template for Threat Visibility Without Remediation](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/in-development)
- [Regional Microsoft Store Support Enables Deployment of Non-US Catalog Apps](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/in-development)

**What shipped**

- [Multiple Managed Accounts Now Supported in Microsoft Outlook for iOS via Intune MAM](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/whats-new)
- [Large Wave of Previously In-Development Features Removed from the In-Development List](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/in-development)
- [Microsoft Publishes Patch Strategy Guidance Aligned to AI-Accelerated Vulnerability Pace](https://techcommunity.microsoft.com/t5/intune-customer-success/build-a-patch-strategy-for-today-s-threat-pace-with-microsoft/ba-p/4535115)
- [Windows Monthly Update Servicing Explained in New IT Pro Blog Post](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/understanding-windows-monthly-updates-servicing-explained/ba-p/4532290)

**From the field**

- [SwitchHunt: Browser-Based Tool Finds Silent Install Switches for Windows Installers Locally](https://www.reddit.com/r/Intune/comments/1urxb00/browserbased_silent_install_switch_finder_for/)
- [Intune Preflight: Community Tool Simulates Full Merged Policy Baseline Before Deployment](https://www.reddit.com/r/Intune/comments/1ur0oud/new_tool_intune_preflight_simulate_your_endpoints/)
- [TenuVault TUI: Open-Source Terminal App for Intune Policy Backup, Drift Detection, and Cross-Tenant Sync](https://www.reddit.com/r/Intune/comments/1usu6go/i_built_an_opensource_localfirst_tool_to_backup/)
- [CMTrace Open v1.4.0: Green Success Severity for CCM Type=0, Error Navigation, and Teams MSIX Log Collection](https://www.reddit.com/r/Intune/comments/1uviesf/cmtrace_open_v140_ccm_type0_now_shows_as_a_green/)
- [Android Fully Managed Devices Flagged as Non-Corporate by Conditional Access After AD Password Change](https://techcommunity.microsoft.com/t5/microsoft-intune/android-fully-managed-devices-treated-as-personal-after-ad/m-p/4536270#M23591)
- [Per-User MFA Breaks Platform SSO on macOS - Conditional Access Enforcement Required Instead](https://www.reddit.com/r/Intune/comments/1ur8f4m/psso_macs_and_mfa/)
- [Autopilot ESP Triggers "Device Will Reboot in 10 Min" Popup with No Obvious Policy Source](https://www.reddit.com/r/Intune/comments/1uw4588/autopilot_your_device_will_reboot_in_10_min_popup/)
- [Intune Account Protection "Replace" Policy Removes Entra Joined Device Local Admin Role from Administrators Group](https://www.reddit.com/r/Intune/comments/1ur09j9/help_intune_account_protection_policy_broke_entra/)
- [Apple ADE Enrollment Failing Due to Dynamic Group Timing Race Condition](https://www.reddit.com/r/Intune/comments/1us53s4/apple_devices_can_no_longer_enroll_successfully/)
- [Entra Group SIDs Do Not Resolve at Login Time on Entra-Joined Devices for Allow Local Log On Policy](https://www.reddit.com/r/Intune/comments/1urs71x/can_i_restrict_windows_login_to_only_users_in_an/)
- [Hybrid Autopilot Widely Discouraged by Community; Cloud Kerberos Trust + Entra Join Recommended](https://www.reddit.com/r/Intune/comments/1uqisex/best_solution_for_implementing_hybrid_user_driven/)
- [DFS Namespace Resolution Fails on Entra-Joined Devices Despite Working Direct UNC Paths](https://www.reddit.com/r/sysadmin/comments/1uuiib7/dfs_namespace_entra_joined_devices/)
- [Granting a Third-Party AI ITSM Platform Broad Read/Write Access to Entra and Intune Raises Serious Concern](https://www.reddit.com/r/sysadmin/comments/1uwcfnv/the_slop_has_arrived_wish_me_luck/)
- [Open Package Manifest (OPM) Introduced in PacKit 3.0 to Standardize Intune Win32 Packaging Metadata](https://www.reddit.com/r/Intune/comments/1uw2hay/the_open_package_manifest_its_time_to_own_your/)
- [Windows Office Hours Live Chat Event: July 16, 2026](https://techcommunity.microsoft.com/event/windowsevents/windows-office-hours-july-16-2026/4529243)

---

For the full story on every item, **[download the PDF](https://ugurkocde.github.io/IntuneWeekly/editions/2026-07-14/intune-weekly.pdf)**. The PDF includes the radar, the upcoming-changes timeline, and the full body of each section.

Never miss an edition - **[subscribe to Intune Weekly on LinkedIn](https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7454605096895746048)**.
