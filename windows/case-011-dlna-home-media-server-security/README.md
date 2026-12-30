# Case 011: DLNA Home Media Server Security and Network Exposure

## Investigation Date: April 2026 and 31.05.2026

**Status:** Partially resolved

## Overview

This case documents the security investigation of a Home Media Server (HMS) running on Windows and used to stream video content to a DEXP television over the local network.

The investigation focused on DLNA/UPnP media discovery and streaming, HTTP management access, router port forwarding, local network exposure, and the security implications of allowing media devices to communicate across the home network.

The main objective was to retain local media streaming functionality while removing unnecessary external network exposure.

A second session on 31.05.2026 began when a film could not be sent to the TV. Its screenshots show that HMS used port 45397 rather than 8080, was set to add and allow every new device, and held the TV twice, once for each of two LAN subnets. Whether the proposed fix worked is not recorded.

## Hypotheses and Verdicts

| Hypothesis | Origin | Test by the investigator | Verdict | Evidence |
|---|---|---|---|---|
| Port 8080, forwarded on the router, is the HMS port | April write-up | Server settings opened | Not confirmed: HMS showed port 45397 | Section 1 |
| HMS access control limits which LAN devices can use it | Open item of the April write-up | Device and server settings opened | Not as configured: new devices are added and allowed, and the network list is empty | Section 1, step 4 |
| HMS is bound to the wrong network adapter | AI | Server log captured | Not supported: it starts on the LAN address, and also on a VirtualBox adapter | Step 2 |
| HMS 6.03 has a network interface selector | AI, in three places | Tabs opened | Not found on any tab opened | Step 2 |
| Rescanning the media catalogs will help | Investigator | Rescan run | Refuted (reported) | Step 3 |
| The router switches its LAN between the `.0` and `.1` subnets | Investigator | Device list read | Confirmed: devices are listed in both, the TV once in each | Step 4 |
| The grey TV row means HMS has blocked the TV | AI | None; rows compared (`analysis`) | Not supported: every unselected row is grey, the PC's own included | Step 4 |
| The two TV addresses conflict with each other | Investigator | MAC addresses compared | Refuted: one TV, one MAC address, two subnets | Step 4 |
| Removing the stale entry will make sending films work | AI | Fix proposed | Unverified: result not recorded | Step 6 |

Evidence tags: `screenshot`, `reported` (the investigator's statement only). `AI` marks a statement by the assistant and `analysis` an inference made while writing.

## Environment

### Media Server

- Operating System: Windows
- Application: Home Media Server (Домашний медиа-сервер), version 6.03 of 24.03.2023
- Server port: 45397 (settings read on 31.05.2026); the April write-up records an HTTP management interface on TCP port 8080
- Media sharing protocols: DLNA / UPnP / HTTP

### Client Device

- Device: DEXP television
- Connection: Wi-Fi; the PC is on Ethernet, on the same router
- Media access: DLNA media discovery and streaming

### Network Infrastructure

- Router: TP-Link Archer C6
- LAN subnet: `192.168.1.0/24`, at times `192.168.0.0/24` (reported)
- Windows PC: `WINDOWS_PC_IP`; it also has a VirtualBox host-only adapter, `192.168.56.1`
- TV: `TV_IP`
- Router management interface: HTTPS
- Security software: Kaspersky

## Objectives

- Understand how DLNA media streaming works within the local network.
- Determine whether port forwarding is required for local media streaming.
- Investigate the security implications of exposing the HMS HTTP interface.
- Review UPnP and router security settings.
- Remove unnecessary internet-facing access to the media server.
- Understand the difference between local network access and remote internet access.
- Assess the remaining risks from devices inside the home LAN.
- Find out why a film could not be sent to the TV (31.05.2026).

## Initial Configuration

The Home Media Server was running on a Windows PC and sharing media with a DEXP television.

The application used DLNA/UPnP for device discovery and media streaming, with HTTP available for management and related functionality.

A Virtual Server / Port Forwarding rule had been configured on the router:

| Parameter | Configuration |
|---|---|
| External port | 8080 |
| Internal destination | Windows PC |
| Internal port | 8080 |
| Protocol | ALL (TCP and UDP) |
| Purpose | HMS access |

The rule potentially allowed incoming internet traffic to reach the Windows PC on the forwarded port.

However, remote access to the media server was not required.

## Investigation

### 1. Home Media Server Ports and Functionality

`screenshot` HMS is a UPnP, DLNA and HTTP server:

![HMS About window showing version 6.03 of 24.03.2023](evidence/hms_about.jpg)

`screenshot` On 31.05.2026 its server port was 45397, with 45398 for DMR device notifications in Windows service mode. The list of allowed network connections was empty, which the program labels as allowing all:

![HMS General server tab with port 45397, notification port 45398 and an empty list of allowed network connections, computer name redacted](evidence/settings_server_parameters.jpg)

The April write-up gives 8080 as the HTTP interface port. These settings do not confirm it.

### 2. Reviewing the Port Forwarding Rule

The existing router rule forwarded port 8080 to the Windows PC.

Although the rule was technically configured to direct traffic to the HMS host, it was unnecessary for the intended use case.

The media server was only required to serve the television inside the home network.

Keeping the forwarding rule would unnecessarily expose the PC's listening service to incoming connections from outside the LAN.

### Action Taken

The Virtual Server / Port Forwarding rule for HMS was deleted.

The objective was to remove unnecessary internet-facing access without disabling local DLNA media streaming.

_Carried over from the April write-up, not re-verified._ [Case 006](../case-006-home-router-security-hardening/) (June 2026) records the removal of this rule as unconfirmed.

### 3. Session of 31.05.2026: a film could not be sent to the TV

**1. The problem.** `reported` A film could not be sent to the DEXP TV, listed by HMS as "Smart TV" with a four-character suffix.

**2. Looking for a network setting.** `AI` The assistant expected HMS to be bound to the wrong adapter and placed a network interface selector on the General server tab, then on the media resources Scanning tab, then in the top menu. `reported` `screenshot` It was not on the tabs opened.

![HMS Additional server tab with the option to use 0.0.0.0 for UPnP messages unticked and no interface selector](evidence/server_parameters.jpg)

![HMS media resources Scanning tab without any network interface setting](evidence/settings_media_resources.jpg)

`screenshot` The server log shows HMS starting separately on `192.168.56.1` (VirtualBox) and on the LAN address, and one restart later that day on both:

![HMS message log showing the server starting on the VirtualBox and LAN addresses and then restarting](evidence/hms_catalogs.jpg)

**3. Rescan.** `reported` Rescanning the media catalogs did not help.

**4. The device list.** `reported` The router's LAN addresses switch from time to time between `192.168.0.x` and `192.168.1.x`; `.1` was current. `screenshot` HMS held the TV twice, once in each subnet, with one MAC address. "Automatically add new devices" and "Allow access for new devices" were both ticked.

![HMS list of allowed client devices with the TV at two addresses sharing one MAC address, identifiers redacted](evidence/devices_settings.jpg)

`AI` The assistant read the grey TV row as a blocked device and the blue square as a manual block. In the screenshot every unselected row is grey, including the PC's own.

**5. No such checkbox.** `reported` The "Allow access" line the assistant described was not there, and the investigator asked whether the two addresses could conflict.

**6. Identification by MAC address.** `screenshot` The TV's card identified the device by its MAC address:

![HMS client device card set to identify the TV by MAC address, identifiers redacted](evidence/client_device_information.jpg)

`AI` The assistant proposed switching identification to the IP address, deleting the old entry, then switching back. The session ends here.

## Router Security Review

_Carried over from the April write-up, not re-verified._ The last column compares it with [Case 006](../case-006-home-router-security-hardening/) (June 2026), which reviewed the same router.

| Setting | April write-up | Case 006 and 31.05 |
|---|---|---|
| HMS port forwarding (8080, TCP and UDP) | Deleted | Final removal unconfirmed |
| Router UPnP | Disabled | Enabled at first; final state unconfirmed |
| CWMP | Disabled | ACS credentials not changed or disabled; unresolved |
| AP Isolation | Enabled on 2.4 and 5 GHz | Enabled during review. On 31.05 the assistant asked for it to be off; no result recorded |
| DoS Protection (ICMP, UDP, TCP-SYN) | Medium | Medium |
| Router management | HTTPS on the default port, not 8443 | HTTPS on; HTTP and remote management off |

## Security Assessment

### External Exposure

The port-forwarding rule for TCP/UDP port 8080 was unnecessary for the required local streaming functionality.

Removing it reduced the externally reachable attack surface.

Both statements depend on the removal, which [Case 006](../case-006-home-router-security-hardening/) leaves unconfirmed. Port 8080 is also not the port HMS showed on 31.05, so what the rule reached is open.

### Local Network Exposure

On 31.05 HMS placed no effective limit on devices inside the LAN:

- `screenshot` A new device is added to the list and allowed automatically (step 4).
- `screenshot` The list of allowed network connections was empty (section 1).
- `screenshot` Besides the TV and the PC itself, three other Android devices were already listed (step 4).
- `analysis` The server also started on the VirtualBox host-only address, so virtual machines on that network can reach it.
- `screenshot` The media catalogs include a user folder with several subfolders, not one dedicated media directory. That window is not published because it shows folder and file names.

## Kaspersky and Router Management HTTPS

_Carried over from the April write-up, not re-verified._

A separate issue was encountered when accessing the TP-Link router's HTTPS management interface.

The router used a certificate that Kaspersky did not recognize as trusted, resulting in a browser security warning.

The Kaspersky configuration reviewed included:

- DNS over HTTPS (DoH): enabled.
- Secure connection scanning: configured to check connections when requested by protection components.
- Certificate store: Windows certificate store.
- SSL 2.0: blocked.

The proposed resolution was to add the local router management address to Kaspersky's trusted-address configuration rather than disabling protection globally.

This was a router-management HTTPS issue and was not directly caused by DLNA streaming.

## Outcome

- April: the forwarding rule for port 8080 was recorded as deleted and router UPnP as disabled. [Case 006](../case-006-home-router-security-hardening/) leaves both unconfirmed.
- 31.05: HMS listened on 45397, was set to admit every new device and held the TV twice after the LAN subnet had changed. Whether a film could be sent after the proposed changes is not recorded.

## Open Questions

- Do the router's Virtual Servers and UPnP pages match the April write-up? This settles the disagreement with [Case 006](../case-006-home-router-security-hardening/).
- What listens on port 8080 on the PC? `netstat -ano` would show it, next to 45397.
- What is the router's WAN address? TP-Link routers can change their own LAN subnet when it collides with the network on the WAN side, which would explain the switching. A private WAN address would also mean that the 8080 rule was reachable from outside only if the upstream device forwarded to it.
- Did identifying the TV by IP address and deleting the stale entry make sending films work?
- Does the TV keep working, with other devices shut out, once "Allow access for new devices" is cleared and the network list is filled?

## Sources

- TP-Link Community, [Archer A64: auto changing LAN IP address](https://community.tp-link.com/en/home/forum/topic/680306) (community forum): the LAN subnet changes on a conflict with the WAN side.

*Revision note: added the 31.05.2026 session with screenshots; corrected the HMS port and the LAN subnet; marked claims that Case 006 records as unconfirmed; removed general explanations, Lessons Learned, Future Work and Conclusion.*
