# Case 003: Cross-Platform Remote Access and File Sharing Between Windows and Ubuntu

**Investigation date:** 29–31.07.2026 (times are local; time zone not recorded)  
**Status:** Resolved with limitations (see [Final Result](#11-final-result))  
**Environment:** Windows 11 Pro 25H2 and Ubuntu Linux (26.04 LTS at first, then a clean install of 24.04.4 LTS)  
**Case type:** Network configuration, remote desktop, host firewall, SMB file sharing, cross-platform administration

## Contents

1. [Problem Overview](#1-problem-overview)
2. [Hardware and Network Environment](#2-hardware-and-network-environment)
3. [Initial Objectives](#3-initial-objectives)
4. [Evidence and Conventions](#4-evidence-and-conventions)
5. [Investigation Chronology](#5-investigation-chronology)
6. [SMB File Sharing](#6-smb-file-sharing)
7. [Key Findings](#7-key-findings)
8. [Final Remote Access Configuration](#8-final-remote-access-configuration)
9. [Firewall and Network Configuration](#9-firewall-and-network-configuration)
10. [Failed and Abandoned Approaches](#10-failed-and-abandoned-approaches)
11. [Final Result](#11-final-result)
12. [Lessons Learned](#12-lessons-learned)
13. [AI-Assisted Troubleshooting Review](#13-ai-assisted-troubleshooting-review)
14. [Open Questions and Unverified Items](#14-open-questions-and-unverified-items)
15. [Sources](#15-sources)
16. [Conclusion](#16-conclusion)

## 1. Problem Overview

The objective was to establish reliable bidirectional file sharing and remote desktop access between two computers running different operating systems:

- a Windows 11 PC, wired, protected by the SimpleWall firewall
- an Ubuntu Linux laptop (Acer Aspire E1-531)

The goal was to remotely control either computer from the other, access shared files over the local network, and avoid unnecessary third-party software or unstable configurations.

The work ran over three days and went through three separate problems:

1. **Ubuntu 26.04 LTS had no VNC server to connect to.** Its graphical Remote Desktop settings also disappeared and could not be restored by resets or package reinstalls.
2. **The laptop was reinstalled from scratch** (Ubuntu 24.04.4 LTS), which brought back the Remote Desktop settings, now RDP only.
3. **Windows clients were then blocked on the Windows side** by the default-deny policy of the SimpleWall firewall. This produced `0x204` and “socket access permissions” errors although Ubuntu was reachable.

The final setup gave working remote desktop access in both directions, with the limitations listed in [Final Result](#11-final-result).

## 2. Hardware and Network Environment

### Windows PC

- Operating system: Windows 11 Pro 25H2 (read from a screenshot that is not published)
- Network: wired Ethernet, DHCP, `192.168.1.x`
- Remote desktop software: TightVNC Server; the built-in Remote Desktop Connection (`mstsc`) as RDP client
- Firewall: SimpleWall 3.9.1, default-deny, per-application whitelist

### Ubuntu laptop

- Hardware: Acer Aspire E1-531, Intel Pentium B960, 8 GB RAM, Intel HD Graphics 2000, 128 GB disk, firmware V2.13
- First installation: Ubuntu 26.04 LTS, GNOME 50, Wayland
- After the clean reinstall: Ubuntu 24.04.4 LTS, GNOME 46, Wayland, kernel 7.0.0-28-generic

![System Details of the laptop: Acer Aspire E1-531, 8 GiB, Pentium B960, Intel HD Graphics 2000, Ubuntu 24.04.4 LTS, GNOME 46, Wayland](evidence/system_details.jpg)

- Network: wired Ethernet, DHCP, `192.168.1.x`. The address changed after the reinstall, so earlier connection targets stopped being valid. Wi-Fi was not used on 24.04: the `broadcom-sta-dkms` package could not be built for the new kernel (dpkg error in the investigator’s log).
- Display manager: GDM by default. LightDM was installed during the work and by 31.07.2026 was the active display manager.

*Exact IP addresses, host names and user names are omitted on purpose. Both machines were on the same `192.168.1.0/24` network.*

## 3. Initial Objectives

The required functionality was:

1. Access Windows files from Ubuntu and vice versa using SMB.
2. Remotely control Ubuntu from Windows.
3. Remotely control Windows from Ubuntu.
4. Maintain access without repeatedly starting remote desktop servers manually.
5. Avoid unnecessary third-party applications and conflicting services.
6. Preserve the normal local desktop environment.

## 4. Evidence and Conventions

This case is reconstructed from a chat transcript with pasted console output and from 30 screenshots. 26 screenshots are published in [`evidence/`](evidence/). Host names, user names, passwords and LAN addresses are omitted or covered by black boxes. Four screenshots belong to a Windows licensing side issue that is unrelated to remote access. They are not published, and that side issue is not documented here.

Not every message of the investigator survived in the transcript, so some steps are known only from the assistant’s description of them. Each step in the chronology carries an evidence tag:

| Tag | Meaning |
|---|---|
| `log` | Console output or text pasted by the investigator |
| `screenshot` | One of the published screenshots |
| `reported` | The investigator’s own statement, with no log or screenshot behind it |
| `second-hand` | Known only from the assistant’s description of the investigator’s output, or from the earlier write-up of this case |

AI answers are used only where they explain why a step was taken.

## 5. Investigation Chronology

Time anchors found in the logs and screenshots:

| Date and time | Event | Evidence |
|---|---|---|
| 29.07.2026 08:26 | GNOME Remote Desktop user service running on Ubuntu 26.04 LTS | `log` |
| 29.07.2026 08:43 | Service restarted after the port setting | `log` |
| 29.07.2026 11:15 | System Details report: Ubuntu 26.04 LTS, GNOME 50, Wayland | `log` |
| 29–30.07.2026 | Clean installation of Ubuntu 24.04.4 LTS (exact time not recorded) | `screenshot`, `reported` |
| 30.07.2026 15:58 | SimpleWall: TightVNC Server (`tvnserver.exe`) is the most recently active app with internet access | `screenshot` |
| 31.07.2026 00:44–00:47 | Manual `startxfce4` attempts fail with “Another session manager is already running” | `log` |
| 31.07.2026 01:17 | Xfce desktop visible through TightVNC Viewer | `screenshot` |
| 31.07.2026 01:19 | The laptop’s own GNOME desktop | `screenshot` |

### Phase 1: 29.07.2026, Ubuntu 26.04 LTS, no VNC server to connect to

1. **Starting point.** The investigator tried to enable GNOME’s built-in VNC with `gsettings` (`enable true`, `port 5900`, `auth-method 'vnc'`, `password …`) and restarted the user service `gnome-remote-desktop`, which had been running since 08:26. `log`
2. **Settings rejected.** `auth-method 'vnc'` returned `The provided value is outside of the valid range`, the `password` key returned `No such key`, and a later `encryption` key did not exist either. The `grdctl vnc …` commands printed only usage text. `log`
3. **First connection tests from Windows.** TightVNC Viewer to port 5900 on the laptop failed with `No connection could be made because the target machine actively refused it`. Microsoft’s Windows App failed the same way (error `0x204`). `screenshot`, `reported`

![TightVNC Viewer: the target machine actively refused the connection on port 5900, laptop address covered](evidence/tightvnc_viewer_error.jpg)

4. **Is anything listening?** On the laptop, `ss -tlnp | grep 5900` printed nothing, and `grdctl status` and `grdctl --help` listed only RDP: the VNC backend was not there at all. “Actively refused” was therefore the correct reading, not a network fault. `log`
5. **SSH tunnel attempt.** `ssh -L 5900:127.0.0.1:5900 <user>@<ubuntu-ip>` from Windows ended with `Connection timed out` on port 22. TightVNC Viewer pointed at `127.0.0.1:5900` then answered `Sorry, loopback connections are not enabled`. That wording belongs to a TightVNC *server*, so the viewer had reached the TightVNC Server on the Windows PC itself: the tunnel never existed. `log`, `screenshot`

![TightVNC Viewer at 127.0.0.1:5900: authentication reason, loopback connections are not enabled](evidence/tightvnc_viewer_authentication_error.jpg)

6. **RDP as an alternative.** `grdctl rdp set-credentials` failed with `Cannot create an item in a locked collection` (the login keyring was locked). `set-auth-methods credentials` succeeded, and `mstsc` still failed with error `0x904`. `log`, `reported`
7. **Regroup.** The investigator concluded that the real problem was the missing graphical **Remote Desktop** settings, and asked how to restore them and how to switch the display manager from GDM to LightDM. `reported`

### Phase 2: 29.07.2026, xRDP, session switching and a damaged desktop

1. **xRDP.** xRDP and LightDM were installed (`apt install xrdp`, `adduser xrdp ssl-cert`, `ufw allow 3389/tcp`, `systemctl restart xrdp`). The laptop was rebooted and the physical session logged out before each test. `log`, `reported`
2. **Login failure.** The xRDP login window appeared, but with the user name typed with a capital first letter its “Connection Log” ended with `User does not exist, or could not be authenticated`. The investigator suspected case sensitivity. The log does not show a retry with the lower-case name. `screenshot`, `reported`

![xRDP Connection Log: login request fails with “User does not exist, or could not be authenticated”, user name covered](evidence/connection_log.jpg)

3. **Cleanup.** xRDP was purged (`apt purge xrdp xorgxrdp`), `gnome-remote-desktop` and `gnome-control-center` were reinstalled, `gdm3` was reconfigured and the system updated. The Remote Desktop settings still did not appear: Settings → System listed Secure Shell but no Remote Desktop. `log`, `reported`, `screenshot`

![Ubuntu 26.04 Settings, System page: Region & Language, Date & Time, Users, Secure Shell, About, and no Remote Desktop item](evidence/system_settings.jpg)

4. **x11vnc.** x11vnc was installed, but its systemd user service file was empty and connections were still refused. The investigator noticed that the laptop had two network interfaces (Ethernet and Wi-Fi) with different addresses. `log`, `reported`
5. **Xfce session.** To get an X11 desktop, the investigator tried other sessions at the login screen. The selector offered Default Xsession, Ubuntu, Xfce Session and Xfce Session (Wayland); Default Xsession just returned to the lock screen. `screenshot`, `reported`

![Photo of the laptop login screen: session selector with Default Xsession, Ubuntu, Xfce Session and Xfce Session (Wayland)](evidence/ubuntu_sessions.jpg)

6. **Side effects.** After switching back to the “Ubuntu” session the desktop looked different: the Files icon changed and other icons did too. light-locker and File Roller crashed. The investigator reinstalled `ubuntu-desktop`, `gnome-control-center`, `gnome-shell-extension-ubuntu-dock`, `gnome-shell-ubuntu-extensions` and `ubuntu-settings`. After a reboot the Remote Desktop setting was still missing. `screenshot`, `reported`, `log`

![Ubuntu dock after the Xfce packages were installed: Firefox, Files with a changed icon, App Center, System Monitor, Text Editor, Trash](evidence/app_bar.jpg)

<details>
<summary>Crash dialogs seen after the session switch (light-locker, File Roller)</summary>

![Dialog: the application light-locker has stopped unexpectedly](evidence/light_locker_error.jpg)

![Dialog: the application File Roller has closed unexpectedly](evidence/file_roller_error.jpg)

</details>

### Phase 3: 29–30.07.2026, more resets, then a clean reinstall

1. **More resets.** Further resets were suggested: `dconf` and `gsettings` resets, purging `light-locker`, `xfce4-session` and `xfconf`, keyring and certificate cleanup, restarting `accounts-daemon` and `gdm3`. The investigator’s `groups` output showed that the `remote` group named in one suggestion does not exist. System updates were applied as well (“Updated Ubuntu – does not help”). The Remote Desktop item stayed missing throughout. `reported`, `second-hand`
2. **Decision.** The investigator wrote: “I need only to restore my Remote Desktop tab in settings. Do I need to reinstall Ubuntu completely?” and decided to reinstall. `reported`
3. **Reinstall.** A clean Ubuntu 24.04 LTS was installed from USB instead of 26.04 again. Secure Boot and boot-mode settings had to be sorted out first, and the investigator also asked how to keep the new system from upgrading to a newer release. `reported`, `second-hand`
4. **After the reinstall.** The System Details screenshot in [section 2](#2-hardware-and-network-environment) confirms Ubuntu 24.04.4 LTS. The laptop got a new LAN address, and the Wi-Fi driver package failed to build, so the work continued over wired Ethernet. `screenshot`, `log`

### Phase 4: 30.07.2026, Ubuntu 24.04, RDP available but Windows cannot connect

1. **x11vnc again, and a port objection.** On the fresh system x11vnc was prepared once more (a password file was created). The investigator objected that port 5900 is already used by TightVNC Server on the Windows PC for the Ubuntu → Windows direction, and asked for a different port; the Ubuntu side was moved to 5901. `log`, `reported`
2. **Every spelling of the target failed.** TightVNC Viewer on Windows to the laptop returned `An attempt was made to access a socket in a way forbidden by its access permissions` for the host alone and for `::5901`, `:5901`, `::5900` and `:5900`. `screenshot`, `reported`

![TightVNC Viewer: an attempt was made to access a socket in a way forbidden by its access permissions, host only, address covered](evidence/tightvnc_viewer_error2.jpg)

![TightVNC Viewer: the same socket permission error for target ::5901, address covered](evidence/tightvnc_viewer_error3.jpg)

![TightVNC Viewer: the same socket permission error for target ::5900, address covered](evidence/tightvnc_viewer_error4.jpg)

3. **“There is no VNC settings in Ubuntu settings.”** The investigator found that the Ubuntu 24.04 Remote Desktop panel offered only RDP: **Desktop Sharing** on port 3390 (shares the existing session) and **Remote Login** on port 3389 (separate login). The credential user name was shown with different capitalization in the two tabs (names covered in the screenshots). `screenshot`, `reported`

![Ubuntu 24.04 Remote Desktop, Desktop Sharing tab: RDP on port 3390, host name, user name and password covered](evidence/desktop_sharing.jpg)

![Ubuntu 24.04 Remote Desktop, Remote Login tab: RDP on port 3389, host name, user name and password covered](evidence/remote_login.jpg)

4. **RDP from Windows.** `mstsc` to port 3390 failed with `0x204`. `reported`
5. **Checks on the laptop.** `sudo ufw status` returned `inactive`. After `apt install iproute2`, `ss -tlnp` was run (the assistant described the output as `gnome-remote-desktop` listening on `*:3389` and `*:3390`). Ports 3389 and 3390 were opened with `ufw allow` anyway. So the laptop side was open and the failures were produced on the Windows side. `log`, `second-hand`
6. **Looking at the Windows firewall.** SimpleWall was running with filters enabled in its default-deny mode: an application has no network access unless it is allowed. `mstsc.exe` was not in the list of apps with internet access, although the built-in system rules for RDP and SMB were enabled. `screenshot`, `second-hand`

![SimpleWall Apps tab: apps with and without internet access; TightVNC Server (tvnserver.exe) allowed, last active 30.07.2026 15:58; two rows and an installer name covered](evidence/simple_wall_internet_access_list.jpg)

![SimpleWall System rules tab: enabled rules include RDP inbound and outbound and SMB inbound and outbound](evidence/simple_wall_system_rules.jpg)

7. **Creating the rule.** The investigator could not find `mstsc.exe` through SimpleWall’s search and used the Create rule (+) dialog. By the investigator’s own account a global rule was created “by ignorance”: with no application selected in the dialog, a rule applies to all applications. The User rules tab then showed an enabled allow rule for `mstsc.exe`. `screenshot`, `reported`

<details>
<summary>SimpleWall Create rule dialog: General, Rule and Apps tabs</summary>

![SimpleWall create-rule dialog, General tab: protocol Any, direction Outbound, action Allow](evidence/simple_wall_add_rule.jpg)

![SimpleWall create-rule dialog, Rule tab: empty remote and local rule lists](evidence/simple_wall_add_rule2.jpg)

![SimpleWall create-rule dialog, Apps tab: list of applications with none selected](evidence/simple_wall_add_rule3.jpg)

</details>

![SimpleWall User rules tab: enabled allow rule for mstsc.exe](evidence/simple_wall_user_rules.jpg)

8. **What is not documented.** The rule that finally let TightVNC Viewer out is not shown in the materials. By 31.07.2026 01:17 the viewer connected successfully (Phase 5), so something in SimpleWall had changed in between: a rule for the viewer, or the unscoped allow rule from step 7. This was not verified.

### Phase 5: 31.07.2026, TightVNC Server on Ubuntu and a virtual Xfce desktop

1. **Tutorial setup.** Following a third-party tutorial (see [Sources](#15-sources)), TightVNC Server (`tightvncserver` 1:1.3.10-8) was set up on Ubuntu with an Xfce start script in `~/.vnc/xstartup`. `vncserver` created display `:1`, which listens on TCP 5901. `log`
2. **Start script run by hand.** Running the start script in a terminal inside the existing session produced `X server already running on display :0` and `Another session manager is already running` (00:44:53 and 00:47:26). The script belongs to the VNC server, not to the running GNOME session. `log`
3. **LightDM.** The investigator noted that the graphical manager was now LightDM. `reported`
4. **First connection.** TightVNC Viewer to `<ubuntu-ip>::5901` (two colons, as the dialog’s own hint says) connected, but showed a gray screen with an X pointer instead of a desktop. `screenshot`, `reported`

![New TightVNC Connection dialog: remote host with ::5901 appended, address covered; hint about appending a port after two colons](evidence/new_tightvnc_connection.jpg)

5. **Authentication.** After the start script was corrected the viewer reached the security check and answered `Authentication failed`; the VNC password was reset with `vncpasswd`. `second-hand`
6. **Result.** The Xfce desktop appeared in the viewer at 01:17 while the laptop’s own screen showed the GNOME desktop at 01:19. VNC therefore gave a separate virtual desktop, not the physical screen. `screenshot`

![Xfce desktop seen through TightVNC Viewer on 31.07.2026 at 01:17, user name covered](evidence/some_manager_desktop.jpg)

![The laptop’s own GNOME desktop on 31.07.2026 at 01:19](evidence/default_manager_desktop.jpg)

7. **Crash dialogs inside the virtual desktop.** light-locker and xiccd crashed in the VNC session. The crash report named light-locker 1.8.0-3ubuntu3 (SIGTRAP in `g_type_create_instance()`). `screenshot`

<details>
<summary>Crash dialogs in the VNC session (light-locker, xiccd)</summary>

![Dialog in the VNC session: the application light-locker has stopped unexpectedly](evidence/app_error.jpg)

![Crash report details for light-locker 1.8.0-3ubuntu3: SIGTRAP in g_type_create_instance](evidence/app_error2.jpg)

![Dialog: the application xiccd has closed unexpectedly](evidence/app_error3.jpg)

</details>

8. **RDP under LightDM and Xorg.** `mstsc` to the Remote Login port 3389 connected without locking the laptop’s own session, but the mouse pointer disappeared on the laptop’s screen. Port 3390 timed out with `0x204`. `second-hand`
9. **Remaining wish.** The investigator wanted to watch and control the real screen at the same time, “as in Remmina”. The assistant suggested RustDesk or AnyDesk. The transcript does not show whether either was installed. `second-hand`

A separate problem, locked Windows Personalization settings, was worked on in parallel. It is unrelated to remote access and is not documented here.

## 6. SMB File Sharing

Bidirectional SMB file sharing was configured between the computers. The earlier write-up of this case recorded stable access to shared folders in both directions:

- Windows → Ubuntu
- Ubuntu → Windows

SMB was used for file access independently of the remote desktop configuration.

*The supplied materials for this update do not cover SMB. This section is kept from the earlier write-up and is not re-verified.*

## 7. Key Findings

### 7.1 What the errors meant in this case

| Message or code | Where it appeared | Meaning here |
|---|---|---|
| `No connection could be made because the target machine actively refused it` | TightVNC Viewer, port 5900, Ubuntu 26.04 | The laptop was reachable, but nothing listened on 5900: there was no VNC server |
| `Sorry, loopback connections are not enabled` | TightVNC Viewer, `127.0.0.1:5900` | An answer from the TightVNC Server on the Windows PC itself; the SSH tunnel did not exist |
| `Connection timed out` | `ssh` to port 22 of the laptop | No SSH server answered |
| `User does not exist, or could not be authenticated` | xRDP login window | Wrong user name; the investigator suspected case sensitivity |
| `Cannot create an item in a locked collection` | `grdctl rdp set-credentials` | The login keyring was locked, so RDP credentials could not be stored |
| `0x204` | `mstsc`, Ubuntu 24.04, port 3390 | The connection could not be established, although the laptop’s ports were open |
| `An attempt was made to access a socket in a way forbidden by its access permissions` | TightVNC Viewer, Ubuntu 24.04, every target spelling | Raised on the Windows side before any traffic left the PC; consistent with the SimpleWall default-deny policy (interpretation) |

### 7.2 Built-in remote desktop on Ubuntu

- On Ubuntu 26.04 `grdctl` offered only RDP commands and nothing listened on 5900, so the earlier assumption that the built-in server could serve VNC on port 5900 did not hold in this setup.
- On Ubuntu 24.04 the Remote Desktop panel is RDP only: Desktop Sharing on 3390 and Remote Login on 3389. The investigator confirmed that there is no VNC setting.
- VNC on Ubuntu therefore needs a separate server (here TightVNC Server), and it serves its own virtual desktop on display `:1`, port 5901.

### 7.3 Desktop environment and session effects

- Selecting an Xfce session, installing LightDM and Xfce-related packages on a GNOME system changed the look of the desktop and caused application crashes.
- The Remote Desktop settings never returned through resets and package reinstalls. A clean reinstall was the only step that restored them.
- With LightDM the session runs on Xorg, and the behavior of RDP changed (pointer hidden on the physical screen, port 3390 timing out), according to the assistant’s description.

### 7.4 The Windows host firewall

SimpleWall runs as a per-application whitelist. With the laptop side open (UFW inactive, ports listening), Windows clients still failed until an allow rule existed. A rule created with no application selected applies to all applications, which defeats the whitelist.

### 7.5 User name case

xRDP rejected the user name typed with a capital first letter, and the two Remote Desktop tabs showed the same credential user name with different capitalization. Linux user names are case-sensitive.

### 7.6 Port planning

Port 5900 was already used by TightVNC Server on the Windows PC (Ubuntu → Windows), so the Ubuntu VNC server needed a different port, 5901. TightVNC Viewer expects the form `host::port`.

## 8. Final Remote Access Configuration

The final configuration used different remote desktop software depending on the direction of the connection.

### Windows → Ubuntu

**A. TightVNC (separate virtual desktop)**

- Server: `tightvncserver` on Ubuntu, started manually with `vncserver`, display `:1`
- Desktop: Xfce, started from `~/.vnc/xstartup`
- Client: TightVNC Viewer on Windows
- Port: `5901`
- Connection target: `<ubuntu-ip>::5901`
- Requirement on Windows: the viewer must be allowed to connect outward in SimpleWall

**B. RDP (built-in GNOME Remote Desktop)**

- Server: Ubuntu 24.04 Settings → Remote Desktop (Desktop Sharing on 3390, Remote Login on 3389)
- Client: `mstsc` on Windows
- Requirement on Windows: an allow rule for `mstsc.exe` in SimpleWall
- Limitation: under LightDM and Xorg the pointer disappeared on the laptop’s screen and port 3390 timed out (`second-hand`)

### Ubuntu → Windows

- Server: TightVNC Server on Windows
- Client: Remmina on Ubuntu
- Port: `5900`
- Connection target: `<windows-ip>:5900`

TightVNC Server on Windows is visible in the SimpleWall list with network activity on 30.07.2026. Remmina itself is not shown in the supplied materials, so this direction rests on the earlier write-up (`second-hand`).

## 9. Firewall and Network Configuration

### Ubuntu

- UFW was **inactive** on Ubuntu 24.04 (`sudo ufw status`).
- On Ubuntu 26.04 the rule `sudo ufw allow 3389/tcp` was added for xRDP. On 24.04 ports 3389 and 3390 were opened with `ufw allow` as well.
- Listening services were checked with `ss -tlnp`.

### Windows

- SimpleWall 3.9.1 filters outbound traffic per application.
- An allow rule for `mstsc.exe` was added under User rules. The rule for the VNC viewer is not documented.

### Ports used

| Port | Machine | Purpose |
|---|---|---|
| 5900 | Windows | TightVNC Server (Ubuntu → Windows) |
| 5901 | Ubuntu | TightVNC Server, display `:1` (Windows → Ubuntu) |
| 3389 | Ubuntu 24.04 | GNOME Remote Desktop, Remote Login |
| 3390 | Ubuntu 24.04 | GNOME Remote Desktop, Desktop Sharing |
| 22 | Ubuntu | Nothing listening (SSH tunnel attempt failed) |

The distinction between a firewall rule and an active listening service was an important part of the process. Opening a port does not guarantee a connection: a compatible server must be listening, and the client machine’s own firewall must let the client out.

## 10. Failed and Abandoned Approaches

The following approaches were tested and not retained:

- GNOME’s built-in VNC through `gsettings` and `grdctl` (no VNC backend on 26.04)
- An SSH tunnel to the VNC port (no SSH server)
- GNOME RDP on 26.04 (locked keyring, `0x904`)
- xRDP (login failure with the capitalized user name; later purged)
- x11vnc, on 26.04 and again on 24.04 (empty service file, refused connections, port 5900 conflict)
- Switching to Xfce sessions and LightDM to obtain an X11 desktop (side effects, crashes)
- Repeated resets and package reinstalls to restore the Remote Desktop panel on 26.04
- Using Windows App and `mstsc` as VNC clients (they speak RDP only)
- Running the Xfce start script by hand inside the existing session

Listed in the earlier write-up but not covered by the supplied materials: RemoteRipple, and TigerVNC with Xfce.

## 11. Final Result

| Function | Connection | Software | Status |
|---|---|---|---|
| File sharing | Windows ↔ Ubuntu | SMB | Working (earlier write-up, not re-verified) |
| Remote desktop | Windows → Ubuntu | TightVNC Viewer → TightVNC Server (virtual Xfce desktop, port 5901) | Working; separate desktop, not the physical screen |
| Remote desktop | Windows → Ubuntu | `mstsc` → GNOME Remote Desktop (RDP, 3389/3390) | Partial: connects on 3389 with a hidden pointer on the laptop; 3390 timed out under LightDM |
| Remote desktop | Ubuntu → Windows | Remmina → TightVNC Server (port 5900) | Working (earlier write-up) |

Limitations at the end of the recorded session:

- The Ubuntu VNC server is started manually; no autostart was configured, so objective 4 is only partly met.
- The investigator’s wish to observe and control the physical screen at the same time was not met.
- Objective 6 (keep the local desktop) was not met: a clean reinstall was needed, and LightDM plus Xfce are now installed.

## 12. Lessons Learned

### Protocol compatibility matters

A remote desktop client cannot necessarily connect to every remote desktop server. RDP and VNC are different protocols. A connection failure does not automatically mean the server is offline or the firewall is blocking traffic.

### Read the error text

“Actively refused”, “forbidden by its access permissions”, `0x204`, “authentication failed” and “user does not exist” each point to a different layer: no listener, a local block, an unreachable port, a wrong password and a wrong name.

### Check the client machine’s firewall too

A default-deny firewall on the Windows side blocks the client programs even when the Ubuntu side is fully open. A rule without an application selected applies to every application.

### Avoid running multiple remote desktop implementations simultaneously

Installing and configuring several servers introduces conflicts involving display sessions, ports, authentication, desktop environments, startup processes and network interfaces. A simpler configuration is easier to diagnose and maintain.

### Verify the listening service before changing the firewall

Check whether a service is running and listening on the expected port before repeatedly modifying firewall rules.

### Separate file sharing from remote control

SMB provides file access, while VNC or RDP provides interactive desktop control. Troubleshooting one service should not alter the other.

### Be cautious when launching alternate desktop environments

Selecting an Xfce session or installing LightDM on a GNOME system changed the desktop and the remote desktop behavior, and the damage could not be undone by resets. Understand what a session or display manager change does before making it.

### Keep a timestamped record

Console timestamps and screenshot clocks were the only way to put the steps back in order afterwards.

## 13. AI-Assisted Troubleshooting Review

AI assistance was used extensively to explore configurations and troubleshoot connection failures. The investigator’s own tests repeatedly corrected it:

- A built-in VNC server was described as available on Ubuntu 24.04. The investigator checked the Settings panel and found RDP only.
- The `forbidden by its access permissions` error was first explained as a protocol or port problem. The cause was on the Windows side, found by looking at the SimpleWall screenshots.
- Broad reset commands did not restore the Remote Desktop panel, and several added side effects.
- The invisible pointer under RDP was attributed to the laptop’s old graphics chip. This was not tested.

The investigation demonstrated the importance of:

- Verifying commands against actual system output
- Confirming which service is running and on which port
- Checking the protocol supported by the client
- Avoiding claims that a solution is guaranteed
- Reconsidering assumptions when repeated steps do not change the outcome
- Removing abandoned configurations rather than leaving multiple competing services installed

## 14. Open Questions and Unverified Items

- Which SimpleWall rule allowed TightVNC Viewer to connect?
- Would xRDP have worked with the lower-case user name?
- Does the Ubuntu VNC server need an autostart service, and was one added?
- Was RustDesk or AnyDesk adopted for watching and controlling the real screen?
- The Remmina → TightVNC Server direction and SMB are documented only in the earlier write-up.
- The 24.04 `ss -tlnp` output and the RDP behavior under LightDM are known only from the assistant’s description.

## 15. Sources

- TightVNC and SimpleWall are the tools under test. SimpleWall project page: <https://www.simplewall.org/>
- The Ubuntu VNC setup followed a third-party tutorial: <https://www.socketxp.com/iot/remotely-connect-linux-desktop-gui-via-vnc-from-windows/>

No text from these sources is reproduced here. The case is written from the investigator’s own logs and screenshots.

## 16. Conclusion

A functional cross-platform administration setup was established between Windows 11 and Ubuntu Linux, but not by the route first assumed. Ubuntu’s built-in remote desktop turned out to be RDP only, VNC needed a separate server that serves a virtual desktop, and the decisive obstacle on the Windows side was a default-deny firewall that blocked the client programs.

The main technical lesson is that successful remote access depends on the correct combination of server, client, protocol, port, authentication, desktop session and the firewalls on **both** machines, not simply opening a port.

This case documents the troubleshooting process, the abandoned approaches and the final working configuration as a practical cross-platform networking and administration project.

*Revision note: this write-up was revised after re-checking the source materials. The investigation dates, the Ubuntu version history, the final configuration and the role of the Windows firewall were corrected or added. Items the materials do not cover were kept and marked.*
