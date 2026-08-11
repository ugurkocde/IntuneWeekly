# Intune Weekly - Edition 16
_Covering August 4 - 10, 2026_

MemberOf retirement, macOS 27 DLP prep, passwordless MFA changes, and an Autopilot blocker demand attention.

**[Subscribe on LinkedIn →](https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7454605096895746048)** to get the next edition every Tuesday

---

## On the radar this week

- **[MemberOf rules stop updating November 3](https://mc.merill.net/message/MC1448379)** _(Microsoft - Message Center)_: Dynamic groups left on MemberOf will freeze at their last known membership, which can leave Intune assignments, Conditional Access, and licensing stale.
- **[macOS 27 changes Endpoint DLP behavior](https://mc.merill.net/message/MC1448378)** _(Microsoft - Message Center)_: Users can disable Accessibility permission despite MDM, so update the DLP client and watch for extra browser blocks before the September rollout completes.
- **[Passwordless MFA onboarding gets easier](https://mc.merill.net/message/MC1450134)** _(Microsoft - Message Center)_: Passkeys can become the first MFA method, while Windows Hello for Business and macOS Platform SSO will satisfy more challenges without another credential.
- **[Managed Installer can stall Autopilot ESP](https://www.reddit.com/r/Intune/comments/1vfguwo/autopilot_esp_mandatory_apps_failing_completely/)** _(Reddit)_: Broad Managed Installer targeting can block Win32 app downloads during provisioning, including classic Autopilot flows reported by multiple admins.
- **[OneDrive Photos gets admin controls](https://mc.merill.net/message/RM568931)** _(Microsoft - Roadmap)_: An August control governs personal account sign-in, and September adds an independent uninstall path that leaves OneDrive sync intact.

---

## In this edition

**Landing in your tenant soon**

**[OneDrive Photos Gets Admin Controls and a Clean Uninstall Path](https://mc.merill.net/message/RM568931)** _(Microsoft - Roadmap)_

OneDrive is adding a Windows control in August that governs whether users can sign in to the Photos experience with personal Microsoft accounts. A companion September update will let users uninstall OneDrive Photos without removing OneDrive, interrupting file sync, or deleting files. Review the new policy when it appears and decide whether personal account access belongs on managed Windows devices.

**[OneDrive Changes Its iOS Files Integration This Month](https://mc.merill.net/message/RM568761)** _(Microsoft - Roadmap)_

OneDrive is moving its iOS Files integration to Apple's Replicated File Provider API in August, with clearer upload progress for users. Read-only Shared and Libraries locations will disappear from the Files app as part of the change. Update mobile support guidance and show affected users how to use Add to OneDrive for shared content they still need in Files.

**[Windows 10 Enterprise LTSC 2021 ESU Sales Open September 1](https://aka.ms/Windows10EnterpriseLTSC2021EOS)** _(Microsoft - Release Health)_

Windows 10 Enterprise LTSC 2021 reaches end of support on January 12, 2027, and Microsoft will begin selling Extended Security Updates on September 1, 2026. Devices left on the release after that January date receive no further security updates without ESU. Inventory LTSC 2021 through Intune now, then choose Windows 11 Enterprise LTSC 2024 migration or budget for the paid extension.

**On the horizon**

**[Entra Removes Two Passwordless Onboarding Hurdles This Fall](https://mc.merill.net/message/MC1450134)** _(Microsoft - Message Center)_

Beginning in October, password-only users can register a passkey as their first MFA method instead of registering SMS or voice first. Windows Hello for Business and macOS Platform SSO will also satisfy supported step-up, Authentication Strength, and sign-in frequency challenges without a separate passkey. Review custom Authentication Strength policies and keep a portable recovery method in the onboarding plan because both platform credentials are device-bound.

**[Edge Enhanced Security Mode Plus Targets December](https://mc.merill.net/message/RM566871)** _(Microsoft - Roadmap)_

Enhanced Security Mode Plus will add preset and custom restrictions for selected network protocols, compression behavior, hardware-access web APIs, WebGL, and external protocol launches. The controls are optional and admin-configurable, with general availability scheduled for December 2026. Identify business apps that depend on those browser capabilities and plan a pilot before selecting a restrictive preset.

**Action required**

**[MemberOf Dynamic Rules Stop Updating November 3](https://mc.merill.net/message/MC1448379)** _(Microsoft - Message Center)_

Microsoft will retire the MemberOf operator used by dynamic groups, dynamic administrative units, and entitlement management auto-assignment policies. Any configuration left in place after November 3 freezes at its last known membership, which can leave Intune assignments, Conditional Access targeting, licenses, and administrative scope stale. Export every dynamic rule that contains MemberOf, replace it with supported logic or assigned membership, and validate the resulting membership before the deadline.

**[macOS 27 Lets Users Disable an Accessibility Permission Endpoint DLP Needs](https://mc.merill.net/message/MC1448378)** _(Microsoft - Message Center)_

macOS 27 will let users turn off Accessibility permissions even when MDM deployed them. On affected devices, Endpoint DLP treats Safari, Chrome, and Firefox as unallowed browsers and enforces upload controls regardless of URL, which can create extra blocks and false-positive alerts; Microsoft Edge is unaffected. Validate the MDM plist, upgrade the Endpoint DLP client to 101.26070 or later, and monitor for Accessibility status Off before rollout completes in early September.

**[Edge Stops Running unload Handlers by Default in September](https://mc.merill.net/message/MC1449170)** _(Microsoft - Message Center)_

Starting in early September, Edge pages will no longer run unload event handlers unless the site explicitly permits them through Permissions Policy. Internal sites and WebView2 apps that use unload to save data, release resources, send telemetry, or end sessions can change behavior. Test business-critical apps by September 6, migrate to visibilitychange or pagehide, and use ForcePermissionPolicyUnloadDefaultEnabled only as a temporary bridge.

**What shipped**

**[Microsoft 365 Apps Current Channel Moves to Version 2607](https://learn.microsoft.com/en-us/officeupdates/update-history-microsoft365-apps-by-date)** _(Microsoft - Microsoft 365 Apps)_

Current Channel moved to Version 2607, Build 20228.20158, on August 4. Monthly Enterprise Channel Version 2604 reaches end of service on August 11, while Version 2606 remains supported through October 13. Check Intune update policies and deployment reports for devices still pinned to the expired Monthly Enterprise build.

**From the field**

**[Managed Installer Policy Can Stall Autopilot ESP App Downloads](https://www.reddit.com/r/Intune/comments/1vfguwo/autopilot_esp_mandatory_apps_failing_completely/)** _(Reddit - r/Intune)_

Multiple admins report that a Managed Installer policy assigned before enrollment can leave Enrollment Status Page apps at 0 of 4 with no payload written to the IME Content Incoming folder. Microsoft documents the conflict for Windows Autopilot device preparation, and the new reports show the same InProgressPendingManagedInstaller pattern during classic Autopilot provisioning. Audit App Control for Business Managed Installer assignments and remove broad All Devices targeting from enrollment rings until the combination is validated.

**[Remote Help File Version Does Not Match Its Product Version](https://techcommunity.microsoft.com/t5/microsoft-intune/remotehelp-exe-reports-fileversion-10-4-10008-1000-while-the/m-p/4544708#M23669)** _(Blog - Discussions)_

RemoteHelp.exe reports FileVersion 10.4.10008.1000 while the published product version is 5.2.1037.0. File-version detection rules, supersedence logic, and software inventory that expect the 5.x value can return the wrong result. Use product version or another reliable detection method and audit any Remote Help packaging that compares the file version directly.

**[Intune CNAME Validation Is Failing for Some Working Domains](https://www.reddit.com/r/Intune/comments/1vg7du2/cname_validation_failures_for_enrollment/)** _(Reddit - r/Intune)_

Several admins report that the Intune enrollment CNAME validation page rejects records that previously passed, while enrollment still succeeds in some environments. At least one report includes manual enrollment failure, so the portal result alone cannot distinguish a display problem from broken discovery. Resolve the public record independently and test a real enrollment before deleting or recreating DNS records, then open a service request if discovery also fails.

---

Prefer a copy for later? **[PDF archive of this edition](https://ugurkocde.github.io/IntuneWeekly/editions/2026-08-11/intune-weekly.pdf)** (includes the upcoming-changes timeline).

Never miss an edition: **[subscribe to Intune Weekly on LinkedIn](https://www.linkedin.com/build-relation/newsletter-follow?entityUrn=7454605096895746048)**.
