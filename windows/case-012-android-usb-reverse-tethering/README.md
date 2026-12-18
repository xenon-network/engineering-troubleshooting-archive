# Case 012: Reverse USB Tethering

## Investigation Date: 09-10.08.2026

*Why a phone could not get Internet from a wired PC over a USB cable, and why the usual workaround could not even be installed.*

| Field | Value |
|---|---|
| **Investigation date** | **2026-08-09** (single session; console timestamps 18:43–18:48, phone screenshots 20:42–20:43, local time, time zone not recorded) |
| Write-up date | 2026-12-09 |
| Status | **Unresolved**: the recorded session ends before the phone received Internet over USB |
| Goal | Share a PC’s wired Internet connection with an Android phone through a USB cable, i.e. the opposite of ordinary USB tethering |
| PC | Windows 11 Enterprise (in-box RNDIS driver 10.0.26100.1), wired Intel I219-V Ethernet behind a router, local administrator rights |
| Phone | Xiaomi Redmi 9, Android 10, MIUI 12.0.4.0 |
| Tools involved | Windows Internet Connection Sharing (ICS), ADB (platform-tools), Gnirehtet, Shizuku, SAI, Total Commander |
| Emphasis | What the investigator did, observed and measured on their own devices. AI assistant output is referenced only where it explains why a step was taken |

> [!NOTE]
> Personal and device-identifying data (serial number, local folder names, MAC and IPv6 addresses, LAN addresses, usage counters) were removed or generalized. See [Privacy and redaction notes](#privacy-and-redaction-notes).

## Contents

- [Summary](#summary)
- [Goal and constraints](#goal-and-constraints)
- [Setup](#setup)
- [Evidence collected](#evidence-collected)
- [Investigation timeline](#investigation-timeline)
- [Findings](#findings)
- [Open questions](#open-questions)
- [Suggested next steps](#suggested-next-steps)
- [Lessons learned](#lessons-learned)
- [Role of the AI assistant](#role-of-the-ai-assistant)
- [Privacy and redaction notes](#privacy-and-redaction-notes)
- [References](#references)
- [Appendix A: sanitized console excerpts](#appendix-a-sanitized-console-excerpts)
- [Appendix B: developer options inventory](#appendix-b-developer-options-inventory)

## Summary

A Windows 11 PC with a wired connection was supposed to give Internet to an Android phone over USB, with Wi-Fi and mobile data switched off on the phone. The investigation went through two stages.

1. **Native route (USB tethering + Windows ICS).** Windows detected the phone as a network adapter and sharing was switched on, yet the phone never loaded a web page. Changing the network profile and the adapter’s addressing made no difference.
2. **Workaround route (Gnirehtet).** This needs a small client APK on the phone. *Every* installation path failed with `INSTALL_FAILED_USER_RESTRICTED`: plain and session-mode ADB installs, and installs from the phone itself. The block survived clearing the Security app’s data, a factory reset and, as reported, enabling MIUI’s “Install via USB” and “USB debugging (Security settings)” switches.

What did work: installing Shizuku from Google Play and starting its service through ADB. The last recorded step, authorizing Total Commander inside Shizuku, has no recorded outcome.

## Goal and constraints

- **Goal:** give the phone Internet through the PC’s wired connection, over USB only.
- **Test method used throughout:** Wi-Fi and mobile data off on the phone, then load a page in Firefox. A second test (comparing the public IP seen by the PC and by the phone) was proposed, but no result was recorded.
- **Stated constraints:** administrator rights available on the PC; at first a preference not to install extra programs. This was relaxed once the native route failed.
- **Not attempted:** rooting, bootloader unlocking, custom ROMs (OEM unlocking was off in the screenshots).

Legend for the evidence column in the tables below:

| Tag | Meaning |
|---|---|
| `log` | Console output pasted into the chat |
| `screenshot` | One of the 20 screenshots |
| `reported` | The investigator’s own statement, with no log or screenshot behind it |
| `second-hand` | Content of a text attachment that is not available; known only from how it was described later |

## Setup

```text
Internet ── Router ──(Ethernet, DHCP)── PC: Windows 11 ──(USB cable)── Phone: Redmi 9
                                         │                              │
                          ICS source: "Ethernet"            appears on the PC as "Ethernet 2"
                                                            (Remote NDIS based Internet Sharing Device)

During tests: phone Wi-Fi OFF, phone mobile data OFF, test page opened in Firefox
```

## Evidence collected

The source material is a chat export with pasted console output (not published) and 20 screenshots, published in [`evidence/`](evidence/). Hardware identifiers (MAC and IPv6 addresses, LAN addresses) and the wired adapter’s traffic total are covered by black boxes.

### Windows-side screenshots (8)

| File | What it shows | Why it matters |
|---|---|---|
| `Windows_preferences.jpg` | Settings → Network & internet: only the wired adapter, Connected, Private profile | The phone was not visible as a network device at this point |
| `ethernet_properties.jpg` | Wired adapter properties with the **Networking** tab only | No **Sharing** tab, so ICS could not be enabled at that moment |
| `network_connections.jpg` | Network Connections: wired adapter “Network, Shared”; second adapter “Unidentified network” (Remote NDIS based Internet Sharing) | ICS on and the phone adapter present |
| `network_internet.jpg` | Wired adapter Connected / Private; “Ethernet 2” **No internet**, Public, under 1 MB of data in 30 days | Practically no traffic ever passed through the phone adapter |
| `network_internet2.jpg` | Same pair, but the wired adapter is now Public | Result of the profile-toggle experiment |
| `private_network.jpg` | Wired adapter details: Private profile, DHCP, 1 Gbps link (identifiers withheld) | LAN side was healthy |
| `unidentified_network.jpg` | Phone adapter: ICS default 192.168.137.1/24, no gateway, 425 Mbps, in-box driver 10.0.26100.1 (MAC withheld) | PC side configured the way ICS designs it |
| `unidentified_network2.jpg` | Phone adapter with a manual address in the router’s subnet; gateway and DNS set to the PC’s own LAN address (addresses generalized) | The investigator’s own addressing experiment |

Screenshots, in the same order as the table:

![Settings, Network & internet: only the wired adapter is listed, connected, Private profile](evidence/Windows_preferences.jpg)

![Wired adapter properties with only the Networking tab and no Sharing tab](evidence/ethernet_properties.jpg)

![Network Connections: wired adapter Network, Shared; Ethernet 2 an unidentified network on a Remote NDIS adapter](evidence/network_connections.jpg)

![Settings: wired adapter connected on a Private network; Ethernet 2 on a Public network with no internet and under 1 MB of data in 30 days](evidence/network_internet.jpg)

![Settings: wired adapter now on a Public network; Ethernet 2 still without internet](evidence/network_internet2.jpg)

![Wired adapter details: Private profile, automatic DHCP, 1 Gbps link, addresses covered](evidence/private_network.jpg)

![Phone adapter on the PC: ICS default address 192.168.137.1, mask 255.255.255.0, no gateway, Remote NDIS driver, IPv6 and MAC covered](evidence/unidentified_network.jpg)

![Phone adapter with a manual address in the router subnet and the PC LAN address as gateway and DNS, values covered](evidence/unidentified_network2.jpg)

### Phone-side screenshots (12)

`developer_options.jpg` and `developer_options2.jpg` … `developer_options12.jpg` capture the **entire** Developer options page, scrolled from top to bottom (the unnumbered file is the bottom of the page). They were taken at 20:42–20:43 to show exactly which switches exist and what state they were in. The relevant states are listed in [Appendix B](#appendix-b-developer-options-inventory).

<details>
<summary>All 12 phone screenshots, in scroll order (top to bottom)</summary>

![Developer options, top of the page: Developer options on, OEM unlocking off](evidence/developer_options2.jpg)

![Developer options: USB debugging on, Install via USB off](evidence/developer_options3.jpg)

![Developer options: USB debugging (Security settings) off, Verify apps over USB on](evidence/developer_options4.jpg)

![Developer options: logger settings, feature flags, start of the Networking section](evidence/developer_options5.jpg)

![Developer options: Wi-Fi options, tethering hardware acceleration on, default USB configuration](evidence/developer_options6.jpg)

![Developer options: Bluetooth audio options](evidence/developer_options7.jpg)

![Developer options: input and drawing options](evidence/developer_options8.jpg)

![Developer options: animation scales, display cutout, hardware accelerated rendering](evidence/developer_options9.jpg)

![Developer options: rendering, media and monitoring options](evidence/developer_options10.jpg)

![Developer options: power monitor and app options](evidence/developer_options11.jpg)

![Developer options: app options down to Bubbles](evidence/developer_options12.jpg)

![Developer options, bottom of the page: autofill, theming, high-risk features notice](evidence/developer_options.jpg)

</details>

### Attachments referenced but not in the archive

`apk_installation_failed.txt` and a second text file holding a package list and further command output. Only what was echoed in the chat is used here, and anything known only from a later description is tagged `second-hand`.

## Investigation timeline

### Phase 1: native route (USB tethering + Windows ICS)

1. The phone was connected by USB, USB tethering was switched on, and ICS was set up on the PC’s wired adapter following the standard recipe.
2. **Test:** Wi-Fi and mobile data off, page load in Firefox. The page did not load.
3. The first screenshots showed no **Sharing** tab and no phone adapter in Windows.
4. Later the phone appeared as **Ethernet 2** (“Remote NDIS based Internet Sharing Device”) and the wired adapter showed “Network, Shared”. Ethernet 2 stayed on “Unidentified network / No internet”, and Firefox still loaded nothing.
5. The network profile was toggled between Private and Public, and both states were captured.
6. The phone adapter’s addressing was edited by hand into the router’s subnet, with the PC’s LAN address as gateway and DNS. This was captured as “phone network from PC”. Still no Internet. The investigator noted the constraint at this point: settings can be edited, but no extra programs are wanted.

Adapter states observed on the PC:

| Situation | Wired adapter | Phone adapter (“Ethernet 2”) |
|---|---|---|
| Before the phone adapter appeared | Connected, Private; no Sharing tab | not present |
| ICS on, phone adapter present | “Network, Shared” | “Unidentified network”; static 192.168.137.1/24 (ICS default), no gateway; **No internet**; Public profile |
| Profile experiment | Private ↔ Public (both captured) | still No internet |
| Manual addressing experiment | unchanged | manual 192.168.1.x/24; gateway and DNS = the PC’s LAN address; still No internet |

Result: the PC side looked correct, and the phone never gained connectivity.

### Phase 2: pivot to Gnirehtet and the first blocker

Gnirehtet was downloaded and unpacked on the PC. `gnirehtet run` started its relay server (port 31416) but could not install its client on the phone:

- `INSTALL_FAILED_USER_RESTRICTED: Install canceled by user` `log`
- About 61 seconds passed between the install attempt and the error, and the run was stopped by hand roughly five minutes after it started. The log does not show whether a prompt appeared on the phone. `log`
- On stop, Android reported that the Gnirehtet activity “does not exist”, confirming that the client was not on the phone. `log`
- The investigator reported that APK installs on this phone had already been failing “by the same issue” earlier, including installs from the phone itself. `reported`

The investigator then re-prioritized explicitly: **fix the APK installation failure first, because it is abnormal, and only then return to the Internet transfer.** The rest of the session follows that decision.

### Phase 3: chasing `INSTALL_FAILED_USER_RESTRICTED`

#### 3a. ADB install variants

| # | Attempt | Evidence | Result |
|---|---|---|---|
| 1 | `adb devices` | `log` | Phone listed as `device` (authorized), so the ADB link itself was healthy |
| 2 | `adb install -r -d gnirehtet.apk` | `log` | `INSTALL_FAILED_USER_RESTRICTED` |
| 3 | `adb install -r -g gnirehtet.apk` | `log` | Security exception: the shell lacks `INSTALL_GRANT_RUNTIME_PERMISSIONS` |
| 4 | `adb shell pm install` from `/data/local/tmp`, first before and then after `adb push` | `log` | Before the push: “Can’t open file”. After pushing 23,904 bytes: `INSTALL_FAILED_USER_RESTRICTED` |
| 5 | Session mode: `pm install-create`, `install-write`, `install-commit` | `log` | create OK, write OK (all 23,904 bytes streamed), **commit refused** with `INSTALL_FAILED_USER_RESTRICTED` |
| 6 | `adb shell settings put global adb_install_only_user_allowed 0` | `log` | Permission denial: needs `WRITE_SECURE_SETTINGS` |
| 7 | Further commands from an attached log (permission reset, package compile) | `second-hand` | Reported as: reset denied for lack of permission; compile reported Success; the install still failed at once with the same error |

#### 3b. Checks and resets on the phone

| Attempt | Evidence | Result |
|---|---|---|
| Install an APK from the phone itself (browser / file manager) | `reported` | Also fails: apps cannot be installed “even on my phone itself” |
| Security app: clear data | `reported` | No change |
| Package Installer app: clear data | `reported` | App not found under that name in the app list |
| Look for “Turn on MIUI optimization” | `screenshot`, `reported` | Findable by name in the settings search, but tapping the result only opens Developer options without jumping to it, and the toggle is absent from all 12 screenshots |
| Full factory reset, developer options re-initialized | `reported` | APKs still cannot be installed. The Google “finish setup” offer shown after the wipe was dismissed and could not be found again |
| Clear data: Google Play services, Package Installer (both entries), Google Play Store | `reported` | No change. The investigator asked whether any of these could be reinstalled |
| Audit of the “Install unknown apps” permission | `reported` | Allowed for Firefox and Package Installer only; no other app listed |
| Package list exported from the phone | `second-hand` | Reported to contain Google Play services and three installer/security packages: `com.miui.global.packageinstaller`, `com.google.android.packageinstaller`, `com.lbe.security.miui` |

### Phase 4: workarounds that avoid the system installer

| Step | Evidence | Result |
|---|---|---|
| Install SAI (Split APKs Installer) and try an app-store APK through it | `reported` | `INSTALL_FAILED_VERIFICATION_FAILURE: FAILED_VERIFICATION_FAILURE_MIUI`, “the same error with all APKs” |
| Pause Play Protect for one day; run two ADB commands that switch off verifier settings | `reported` | Reported as completed |
| Enable “Install via USB” and “USB debugging (Security settings)” | `reported` | Reported as enabled, yet ADB installs **still** returned `INSTALL_FAILED_USER_RESTRICTED` |
| Install Shizuku from Google Play, because ADB installs were still blocked | `reported` | Worked |
| Start the Shizuku service through ADB, trying three paths for its start script | `log` | `/sdcard/...`: no such file. `/data/user/0/...`: permission denied. `/storage/emulated/0/Android/data/...`: **started** (`starter exit with 0`). The working path was found by trial |
| Two Shizuku-based command-line installs of the Gnirehtet APK | `log` | One command not found; the other `Aborted` twice with no interaction. A second APK was not in the work folder, so its push failed |
| Authorize Total Commander in Shizuku (the investigator’s own idea) | `reported` | Done. The install result is **not recorded** |

## Findings

1. **The PC side of ICS behaved as designed (observed).** The wired adapter showed “Network, Shared”. The phone adapter carried ICS’s default 192.168.137.1/24 with no gateway, which Windows labels “Unidentified network”; that label is normal for the private side of ICS. Yet the phone loaded nothing, and Windows counted under 1 MB on that adapter in 30 days.
2. **PC-side tweaks changed nothing (observed).** Neither the Private/Public switch nor manual addressing in the router’s subnet produced Internet on the phone.
3. **The phone side is the missing piece (interpretation).** Windows names the adapter “Remote NDIS based Internet Sharing Device”: the phone presents itself as the Internet *source*. Stock USB tethering is built for phone → PC, so nothing on the phone consumes the PC’s connection. Reverse tethering needs a client on the phone (Gnirehtet creates a VPN there), which is why the investigation turned into an APK-installation problem. Still to verify: the phone-side address of its USB interface.
4. **The install block is a policy gate, not a transfer problem (observed).** `adb push` worked and all 23,904 bytes were streamed in session mode. Only the commit step was refused, so the ADB link, authorization and storage are fine.
5. **The block is specific to sideloading (observed).** Shizuku installed from Google Play without error, while Firefox and Package Installer held the “unknown apps” permission and local installs still failed. SAI reported a MIUI verification failure for every APK, which puts a MIUI verifier or security layer in the path.
6. **The block outlived the obvious fixes (reported).** Wiping the Security app’s data, a factory reset, enabling both MIUI switches, pausing Play Protect and switching off verifier settings did not lift it.
7. **Switch state is unreliable or was misremembered (observed).** In the 20:42 screenshots both “Install via USB” and “USB debugging (Security settings)” are **Off** ([`developer_options3.jpg`](evidence/developer_options3.jpg), [`developer_options4.jpg`](evidence/developer_options4.jpg)), although the investigator had stated that the former was enabled earlier. A reset or the Security app data wipe may have reverted them (unverified; the log does not say whether the screenshots predate the factory reset).
8. **The same error class is known for Gnirehtet on Redmi phones (background).** A public Gnirehtet issue reports the identical failure on a Redmi device, and community answers tie it to MIUI’s “Install via USB” gate, which is reported to need a signed-in Mi account and connectivity. Here the failure persisted even after the switches were reportedly enabled, so another cause may be involved.
9. **Shell-level access is obtainable (observed).** The Shizuku service started through ADB, so ADB access is not the obstacle. The specific Shizuku-based installs tried still failed or aborted.

## Open questions

- Which component actually returns `INSTALL_FAILED_USER_RESTRICTED`: the MIUI security layer, a user restriction or profile, or an account-bound switch? No phone log (logcat) was captured.
- Did the phone show a confirmation dialog during `adb install`, given the roughly 61-second delay?
- Did the two MIUI switches stay on between attempts, and was a Mi account sign-in needed to enable them?
- Would Gnirehtet work end to end once its client is installed? It was never tested.
- What was the result of the Total Commander + Shizuku idea?
- What would the public-IP comparison between PC and phone have shown?

## Suggested next steps

These are suggestions from the write-up, not steps that were performed.

- [ ] Photograph the state of “USB debugging”, “Install via USB” and “USB debugging (Security settings)” right before each install attempt.
- [ ] Keep the phone unlocked and watch its screen during `adb install`; note any dialog and its countdown.
- [ ] Capture the phone log around a failed attempt: `adb logcat -c`, run the install, then `adb logcat -d`, and search the output for the denial reason.
- [ ] Check for restrictions and extra profiles: `adb shell pm list users` and `adb shell dumpsys user`.
- [ ] Verify the prerequisites for the two MIUI switches (account sign-in, connectivity) and record whether they were met.
- [ ] With USB tethering on, read the phone-side USB interface address (`adb shell ip addr`) and compare it with the PC’s 192.168.137.1/24.
- [ ] Finish the Total Commander + Shizuku experiment and log the result.
- [ ] Once any APK installs: `gnirehtet run`, accept the VPN prompt, repeat the Wi-Fi-off / mobile-data-off page test, then compare the public IP seen by PC and phone.
- [ ] If the block persists, try another cable and port and review “Default USB configuration”.

## Lessons learned

1. Define a pass/fail test up front (Wi-Fi and mobile data off, then a page load) and repeat it after every change.
2. Screenshot the state of every relevant switch, with the status-bar clock visible, right before each attempt. The 20:42 screenshots contradicted an earlier statement.
3. Keep raw console output. Each error string points at a different gate: `INSTALL_FAILED_USER_RESTRICTED`, `WRITE_SECURE_SETTINGS`, `FAILED_VERIFICATION_FAILURE_MIUI`.
4. Separate the layers. Networking (ICS) and app installation were independent problems, and fixing the abnormal one first was the right call.
5. Do not assume stock USB tethering works in reverse; it needs a client on the phone.
6. MIUI stacks several independent gates (Install via USB, USB debugging (Security settings), Verify apps over USB, MIUI optimization, Security app scanning, Play Protect), and resets can revert them.
7. Treat suggested commands as hypotheses: read the error message and check what it says is missing.

## Role of the AI assistant

- A chat assistant supplied most of the hypotheses and command suggestions. Every outcome recorded here comes from the investigator’s own tests.
- Several suggested commands failed outright (wrong paths, a missing class or command, missing permissions), and the working Shizuku start-script path was found by the investigator through trial.
- Some claims were contradicted by the evidence. For example, enabling the two MIUI switches was presented as the fix for ADB installs, yet the error persisted afterwards.
- The pass/fail test suggested at the start (radios off, load a page) was sound and is kept.

## Privacy and redaction notes

Removed or generalized before publishing:

- the phone’s ADB serial number
- local folder names and user-specific paths (shown as `platform-tools>`)
- MAC addresses and IPv6 link-local addresses (covered by black boxes in the published screenshots)
- router and PC LAN addresses (shown as `192.168.1.x`); Windows’ own ICS default `192.168.137.x` is kept because it is not specific to this setup
- the ADB install-session ID and the random install path of the Shizuku app
- the monthly traffic total of the wired adapter (also covered in the screenshots)
- the name of the app store used in the install tests

No account names, e-mail addresses or phone numbers appear in the source material. The screenshots in `evidence/` are copies with sensitive values covered by solid black boxes; the original, unredacted images are not published.

## References

- Gnirehtet, reverse tethering for Android: <https://github.com/Genymobile/gnirehtet>
- Gnirehtet issue #514, the same `INSTALL_FAILED_USER_RESTRICTED` error on a Redmi device: <https://github.com/Genymobile/gnirehtet/issues/514>
- Stack Overflow, “Android Studio: Failure [INSTALL_FAILED_USER_RESTRICTED]” (answers on MIUI’s “Install via USB”, Mi account and MIUI optimization): <https://stackoverflow.com/questions/40534271/android-studio-failure-install-failed-user-restricted>
- Shizuku: <https://github.com/RikkaApps/Shizuku>

## Appendix A: sanitized console excerpts

Abridged. Identifiers are replaced by placeholders.

<details>
<summary>A1. First <code>gnirehtet run</code> (2026-08-09)</summary>

```text
platform-tools> gnirehtet run
2026-08-09 18:43:25.079 INFO Main: Checking gnirehtet client...
2026-08-09 18:43:25.079 INFO Main: Starting relay server on port 31416...
2026-08-09 18:43:25.188 INFO Relay: Relay server started
2026-08-09 18:43:25.190 INFO Main: Installing gnirehtet client...
Performing Streamed Install
adb.exe: failed to install gnirehtet.apk: Failure [INSTALL_FAILED_USER_RESTRICTED: Install canceled by user]
2026-08-09 18:44:26.735 ERROR Main: Cannot start client: Command adb ["install", "-r", "gnirehtet.apk"] returned with value 1
2026-08-09 18:48:15.381 INFO Main: Interrupted
2026-08-09 18:48:15.381 INFO Main: Stopping client...
Starting: Intent { act=com.genymobile.gnirehtet.STOP cmp=com.genymobile.gnirehtet/.GnirehtetActivity }
Error type 3
Error: Activity class {com.genymobile.gnirehtet/com.genymobile.gnirehtet.GnirehtetActivity} does not exist.
```

</details>

<details>
<summary>A2. Session-mode install and the settings write</summary>

```text
platform-tools> adb devices
List of devices attached
<DEVICE_SERIAL>    device

platform-tools> adb push gnirehtet.apk /data/local/tmp/
gnirehtet.apk: 1 file pushed, 0 skipped. (23904 bytes)

platform-tools> adb shell pm install-create -r -d
Success: created install session [<SESSION_ID>]

platform-tools> adb shell pm install-write <SESSION_ID> base /data/local/tmp/gnirehtet.apk
Success: streamed 23904 bytes

platform-tools> adb shell pm install-commit <SESSION_ID>
Failure [INSTALL_FAILED_USER_RESTRICTED: Install canceled by user]

platform-tools> adb shell settings put global adb_install_only_user_allowed 0
Security exception: Permission denial: writing to settings requires:android.permission.WRITE_SECURE_SETTINGS
```

</details>

<details>
<summary>A3. The <code>-g</code> flag</summary>

```text
platform-tools> adb install -r -g gnirehtet.apk
Performing Streamed Install
adb.exe: failed to install gnirehtet.apk: Security exception: You need the android.permission.INSTALL_GRANT_RUNTIME_PERMISSIONS permission to use the PackageManager.INSTALL_GRANT_RUNTIME_PERMISSIONS flag
```

</details>

<details>
<summary>A4. Starting Shizuku through ADB: three path variants</summary>

```text
platform-tools> adb shell sh /sdcard/Android/data/moe.shizuku.privileged.api/start.sh
sh: /sdcard/Android/data/moe.shizuku.privileged.api/start.sh: No such file or directory

platform-tools> adb shell sh /data/user/0/moe.shizuku.privileged.api/start.sh
sh: /data/user/0/moe.shizuku.privileged.api/start.sh: Permission denied

platform-tools> adb shell sh /storage/emulated/0/Android/data/moe.shizuku.privileged.api/start.sh
info: start.sh begin
info: attempt to copy starter from /storage/emulated/0/Android/data/moe.shizuku.privileged.api/starter to /data/local/tmp/shizuku_starter
info: exec /data/local/tmp/shizuku_starter
info: starter begin
info: killing old process...
info: apk path is /data/app/moe.shizuku.privileged.api-<random>/base.apk
info: starting server...
info: shizuku_starter exit with 0
```

</details>

<details>
<summary>A5. Shizuku-based install attempts</summary>

```text
platform-tools> adb push <second-app>.apk /data/local/tmp/
adb: error: cannot stat '<second-app>.apk': No such file or directory

platform-tools> adb shell com.android.internal.os.RuntimeInit /data/local/tmp/shizuku_starter install /data/local/tmp/gnirehtet.apk
/system/bin/sh: com.android.internal.os.RuntimeInit: inaccessible or not found

platform-tools> adb shell CLASSPATH=<shizuku base.apk path> app_process /system/bin moe.shizuku.server.ShizukuShellEnvironment pm install -r -d /data/local/tmp/gnirehtet.apk
Aborted
```

</details>

## Appendix B: developer options inventory

States as captured in the 12 phone screenshots (20:42–20:43). The log does not say whether they were taken before or after the factory reset.

| Setting (as labelled) | State |
|---|---|
| Developer options | On |
| USB debugging | On |
| **Install via USB** | **Off** |
| **USB debugging (Security settings)** | **Off** |
| Verify apps over USB | On |
| Verify bytecode of debuggable apps | On |
| Revoke USB debugging authorizations | Menu item present |
| Default USB configuration | Menu item present (value not shown) |
| Tethering hardware acceleration | On |
| Mobile data always active | Off |
| OEM unlocking | Off |
| Mi Unlock status | Menu item present |
| Select debug app / Select mock location app | None set |
| Notify about high-risk features | On |
| Reset to default values (Autofill section) | Present |
| Turn on MIUI optimization | **Not present** in any of the 12 screenshots |

Proof for the two Off switches: [Install via USB](evidence/developer_options3.jpg) and [USB debugging (Security settings)](evidence/developer_options4.jpg).
