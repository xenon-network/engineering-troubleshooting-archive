# Case 005: Home Network Design and VLAN Configuration in Cisco Packet Tracer

**Investigation date:** 24–28.06.2026 (four sessions: 24.06, 24–26.06, 26–27.06 and 27–28.06)

**Status:** Partially completed

## Contents

- [Overview](#overview)
- [Objectives](#objectives)
- [Environment](#environment)
- [1. Initial Topology Design](#1-initial-topology-design)
- [2. VLAN Configuration](#2-vlan-configuration)
- [3. Router-on-a-Stick Configuration](#3-router-on-a-stick-configuration)
- [4. End-Device Addressing](#4-end-device-addressing)
- [5. Wireless Network Experiments](#5-wireless-network-experiments)
- [6. DHCP and Network Addressing](#6-dhcp-and-network-addressing)
- [7. Network Automation Exploration](#7-network-automation-exploration)
- [8. Challenges and Troubleshooting](#8-challenges-and-troubleshooting)
- [9. Investigation Chronology](#9-investigation-chronology)
- [10. Project Status](#10-project-status)
- [11. Lessons Learned](#11-lessons-learned)
- [12. AI-Assisted Troubleshooting Review](#12-ai-assisted-troubleshooting-review)
- [13. Open Questions and Unverified Items](#13-open-questions-and-unverified-items)
- [Conclusion](#conclusion)
- [Future Work](#future-work)
- [Sources](#sources)

*Sections 1–8 keep the earlier write-up, supplemented with evidence from the latest material. Section 9 is rebuilt from four chat transcripts and 44 screenshots, which are published in [`evidence/`](evidence/).*

## Overview

This case documents the initial development of a simulated home network in Cisco Packet Tracer, including physical topology design, switch configuration, VLAN fundamentals, router subinterfaces, and attempts to expand the lab toward DHCP, wireless connectivity, and network automation.

The project was intended to reproduce a home network in a controlled simulation while introducing enterprise networking concepts such as VLAN segmentation, 802.1Q trunking, routing, and network device management.

The lab was partially completed. Basic topology construction and initial VLAN/router configuration were performed, but end-to-end connectivity testing and several planned features remained unfinished.

The later material (24–28.06.2026) shows how far the lab went. VLAN 10 and VLAN 20 were created, the switch trunk and the router subinterfaces were configured, and the Main PC pinged its gateway with no loss. A wireless laptop was added, and the router was replaced with a Cisco 819HGW that has a built-in access point. By the last session the Main PC reported a working ping to the wireless laptop. DHCP verification and the Netmiko automation were still not documented as finished. See [Investigation Chronology](#9-investigation-chronology).

All device names and IP addresses in this case are Packet Tracer lab values, not addresses of a real network.

---

## Objectives

- Build a simulated home network topology.
- Understand the relationship between routers, switches, and end devices.
- Configure switch access ports and VLANs.
- Introduce 802.1Q trunking.
- Configure router subinterfaces using Router-on-a-Stick.
- Understand broadcast domains and IP addressing.
- Explore DHCP and wireless connectivity.
- Investigate the limitations of Packet Tracer as a simulation environment.
- Explore the possibility of automating network device configuration using Python.

---

## Environment

| Component | Description |
|---|---|
| Simulator | Cisco Packet Tracer |
| Router | Home-Gateway: Cisco 2911 at first, replaced by a Cisco 819HGW (router with a built-in access point) in the last session |
| Switch | Home-Switch (named Summer-Home-Switch in the Packet Tracer file; Catalyst 2960-24TT) |
| End devices | Main PC, a wired laptop (Acer-Aspire-wire) and a wireless laptop (Acer-Aspire-wireless); smartphones are named in the earlier write-up but do not appear in the supplied material |
| Configuration interface | Cisco-style CLI and graphical device interfaces |
| Network design | Home network with potential VLAN segmentation |
| Access point experiment | Meraki MX65W security appliance used as a Wi-Fi access point, later replaced by the 819HGW |
| Lab addressing | VLAN 10: 192.168.10.0/24, VLAN 20: 192.168.20.0/24, router-to-Meraki link: 192.168.30.0/24, built-in access point subnet: 10.10.10.0/29 |

The lab used simulated equipment rather than physical networking hardware.

---

## 1. Initial Topology Design

The first topology contained:

- One router
- One switch
- Two wired end devices
- Additional wireless devices planned for later stages

The intended physical architecture was:

```text
                    ┌───────────────┐
                    │ Home-Gateway  │
                    │    Router     │
                    └───────┬───────┘
                            │
                       Trunk Link
                            │
                    ┌───────┴───────┐
                    │ Home-Switch   │
                    └───────┬───────┘
                            │
                 ┌──────────┴──────────┐
                 │                     │
              Main PC               Laptop
```

During topology review, a direct connection between the main PC and router was identified as inconsistent with the intended switched architecture.

The topology was adjusted so that the end devices connected to the switch, while the router used a single physical connection to the switch for the planned VLAN configuration.

The first topology screenshot shows the Cisco 2911 router, the 2960-24TT switch and one PC. The router-switch link is still down (red triangles) until the router's physical interface is enabled.

![First topology: Cisco 2911 router Home-Gateway, 2960-24TT switch Summer-Home-Switch and one PC, with red triangles on the router-switch link](evidence/cpt_the_first_lan_scheme.jpg)

### Design principle

In a Router-on-a-Stick architecture, multiple VLANs share a physical router connection through logical subinterfaces. The switch-to-router connection therefore needs to carry traffic for multiple VLANs.

---

## 2. VLAN Configuration

The initial VLAN exercise focused on creating VLAN 10 and assigning an access port.

Example configuration:

```cisco
enable
configure terminal

vlan 10
 name Engineering
exit

interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 no shutdown
exit

end
write memory
```

The switch was subsequently configured with a trunk link intended to connect to the router.

The switch CLI screenshot shows the VLAN table still at its defaults (VLAN 1 only), two `hostname` commands rejected with `% Invalid input detected` because they were typed in privileged mode instead of configuration mode, and then `switchport mode trunk` on GigabitEthernet0/1.

![Switch CLI: default VLAN table, hostname commands rejected in privileged mode, trunk mode set on GigabitEthernet0/1](evidence/summer_home_switch_cli.jpg)

A later `show interface trunk` shows the trunk working with VLANs 1, 10 and 20 active and forwarding.

![Switch output of show interface trunk: Gig0/1 trunking with 802.1q, VLANs 1, 10 and 20 active and forwarding](evidence/sh_int_trunk.jpg)

### VLAN concepts explored

- VLANs create separate Layer 2 broadcast domains.
- Access ports normally belong to a single VLAN.
- Trunk ports carry traffic for multiple VLANs.
- VLAN IDs identify logically separated networks.
- VLAN segmentation is independent of whether devices use similar IP address patterns.

An important conceptual question during the lab was whether VLANs were necessary when devices appeared to use addresses from the same IP subnet.

This led to examining the distinction between:

- Layer 2 segmentation
- Layer 3 addressing
- Broadcast domains
- Routing between networks

VLANs are not simply a method of assigning different IP address ranges. They provide logical separation at Layer 2, while IP addressing and routing operate at Layer 3.

---

## 3. Router-on-a-Stick Configuration

The router was configured with a logical subinterface on its physical GigabitEthernet interface.

Example configuration:

```cisco
enable
configure terminal

interface GigabitEthernet0/0
 no shutdown
exit

interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address <VLAN10_GATEWAY> <SUBNET_MASK>
exit

end
```

The subinterface was intended to serve as the default gateway for devices belonging to VLAN 10.

The configuration introduced the following concepts:

- Physical interfaces
- Logical subinterfaces
- IEEE 802.1Q VLAN tagging
- Gateway addresses
- Router-on-a-Stick
- Interface status verification

The router's interface configuration was inspected using:

```cisco
show ip interface brief
```

The output showed the configured subinterface and its operational status during the lab.

In the lab the subinterface GigabitEthernet0/0.10 carried `encapsulation dot1Q 10` and the address 192.168.10.1/24. The screenshot also shows the prompt still reading `Router#` although the device was displayed as Home-Gateway.

![Router CLI: subinterface GigabitEthernet0/0.10 with dot1Q 10 and 192.168.10.1/24, then show ip int br, prompt still Router#](evidence/home_gateway_cli_tab.jpg)

---

## 4. End-Device Addressing

The next planned step was to configure an end device in the same VLAN as the router subinterface.

The intended configuration consisted of:

- An IPv4 address from the VLAN subnet
- A subnet mask
- The router subinterface address as the default gateway

Example:

```text
IPv4 Address:      <PC_ADDRESS>
Subnet Mask:       <SUBNET_MASK>
Default Gateway:    <VLAN10_GATEWAY>
```

The purpose was to establish basic Layer 3 communication between the PC and its default gateway.

### Planned verification

```text
ping <VLAN10_GATEWAY>
```

The first ping from the PC to the gateway returned `Request timed out`, and the earlier write-up could not confirm a successful end-to-end ping. The later material does confirm one: the Main PC answered `ping 192.168.10.1` with four replies and no loss (screenshot in [section 9](#9-investigation-chronology), Phase 4).

Example of end-device addressing from the lab: the wireless interface of the laptop Acer-Aspire set statically for VLAN 20.

![Laptop Acer-Aspire, Desktop tab, IP Configuration: Wireless0 set statically to 192.168.20.10/24 with gateway 192.168.20.1](evidence/acer_aspire_desktop_tab.jpg)

---

## 5. Wireless Network Experiments

The project was also expanded toward wireless connectivity.

Experiments involved:

- Wireless interface configuration
- SSID configuration
- Wireless authentication settings
- DHCP versus static addressing
- Connecting simulated laptops and smartphones
- Router GUI configuration

Some wireless configuration attempts encountered limitations or inconsistencies in the Packet Tracer environment.

In particular, configuration options available through a device's GUI were not necessarily available through its CLI.

Wireless connection attempts also involved troubleshooting devices that retained automatically assigned addresses instead of receiving the intended network configuration.

### Observation

Packet Tracer models different device types with different levels of functionality. A configuration procedure that works for one simulated device may not be supported by another.

The simulator should not automatically be treated as equivalent to the behavior of real Cisco hardware.

The later material shows how this played out. The laptop first needed a wireless module (WPC300N) added in its Physical tab. An access point was then modeled with a Meraki MX65W security appliance, and finally replaced by a Cisco 819HGW with a built-in access point (see [section 9](#9-investigation-chronology)).

<details>
<summary>Laptop Physical tab: module list used to add the wireless module</summary>

![Laptop Physical tab: module list with WPC300N highlighted and its 2.4 GHz wireless description](evidence/acer_aspire_phys_config.jpg)

![Laptop Physical tab: module list with PT-LAPTOP-NM-1AM selected and its description](evidence/acer_aspire_physical_config.jpg)

</details>

![Meraki MX65W Security Appliance0, Config tab, Internet 2 port settings](evidence/security_appliance0_config_tab.jpg)

---

## 6. DHCP and Network Addressing

DHCP configuration was considered as a way to automate address assignment for network clients.

The planned configuration included:

- DHCP address pools
- Network and subnet mask
- Default gateway option
- Automatic IP assignment to end devices
- DHCP lease verification

A DHCP-related verification command discussed during the project was:

```cisco
show ip dhcp binding
```

The lab also explored changing addressing schemes to make the simulated environment more representative of the existing home network.

However, the DHCP implementation and complete client verification were not confirmed as finished in the available progress record.

The later material adds detail. DHCP pools were proposed (`MERAKI_WAN`, then `VLAN_20_WIRELESS`; the investigator reported configuring all steps of the second one), but `ipconfig /release` followed by `ipconfig /renew` on a laptop returned `DHCP request failed`. The wireless laptop later received `10.10.10.3` automatically, which the assistant attributed to the built-in access point of the 819HGW rather than to any pool configured on the router (see Challenge 9). A `show ip dhcp binding` result is not documented, so DHCP verification remains unconfirmed.

![Laptop command prompt: ipconfig /release followed by ipconfig /renew returning DHCP request failed](evidence/dhcp_request_failed.jpg)

---

## 7. Network Automation Exploration

The project was extended beyond manual configuration into Python network automation.

Netmiko was introduced as a possible tool for connecting to network devices and executing commands programmatically.

A read-only command was selected as an initial automation target:

```python
show running-config
```

The intended workflow was:

1. Establish a connection to the network device.
2. Authenticate.
3. Execute a read-only command.
4. Collect the output.
5. Display or save the result.

The automation attempt encountered connection problems, including connection refusal and timeout errors.

The investigation raised questions about:

- Device reachability
- Management interfaces
- Telnet availability
- VTY configuration
- Simulation limitations
- Differences between simulated devices and real hardware

The automation experiment was not considered successfully completed.

The material supplied for the latest update contains no Netmiko run; the assistant offered Python and Netmiko as a next step several times, and the investigator continued with manual configuration. The automation attempts are documented in [Case 007](../case-007-netmiko-packet-tracer-connectivity/).

---

## 8. Challenges and Troubleshooting

### Challenge 1 — Physical topology inconsistencies

**Problem:** The original diagram did not fully match the intended switched network architecture.

**Investigation:** The connections were reviewed before proceeding with logical configuration.

**Action:** The design was adjusted to place end devices behind the switch and use the router connection for the planned VLAN architecture.

**Lesson:** Validate the physical or simulated topology before troubleshooting higher network layers.

---

### Challenge 2 — Understanding VLANs versus IP subnets

**Problem:** The purpose of VLANs was questioned when devices appeared to have addresses from similar IP ranges.

**Investigation:** Layer 2 segmentation and Layer 3 addressing were examined separately.

**Outcome:** This became an important conceptual learning point in the project. VLAN configuration should be driven by the segmentation design, not merely by changing the third octet of an IP address.

---

### Challenge 3 — CLI and GUI capability differences

**Problem:** Some wireless configuration commands were unavailable on the simulated devices.

**Investigation:** Device-specific GUI and CLI capabilities were compared.

**Outcome:** The lab demonstrated that Packet Tracer device models have different supported feature sets.

**Lesson:** Confirm the capabilities of the selected simulated device before assuming that a configuration command is supported.

---

### Challenge 4 — Wireless connectivity and addressing

**Problem:** Wireless clients did not consistently obtain the expected network addresses.

**Investigation:** SSID settings, authentication, interface configuration, connection behavior, and addressing were examined.

**Outcome:** The wireless portion remained incomplete in the documented progress.

**Lesson:** Troubleshoot connectivity in layers rather than assuming an IP configuration issue is necessarily the root cause.

---

### Challenge 5 — Network automation connection failures

**Problem:** Python-based management connections did not successfully communicate with the simulated router.

**Investigation:** Connection errors and the differences between simulated device management and real network devices were examined.

**Outcome:** The automation workflow remained experimental.

**Lesson:** A successful automation script requires a reachable management plane, supported protocols, correct credentials, and a compatible target device.

---

### Challenge 6 — The embedded access point could not be reached by session

**Problem:** On the Cisco 819HGW, `service-module wlan-ap 0 session` ended with `Connection refused by remote host`, `clear line 2` was rejected, and the status command for the access point was not supported. At one point the investigator ended up inside the access point console (prompt `ap>`) and asked how to leave it.

**Investigation:** The interface `wlan-ap0` and the switch port `Wlan-GigabitEthernet0` were toggled with `shutdown` and `no shutdown`, and a power-cycle of the router from the Physical tab was suggested.

**Outcome:** The session never opened. It turned out not to be needed, because the access point answered DHCP with its factory defaults (Challenge 9).

**Lesson:** A simulated device can expose an embedded module in name only. Check what the model supports before building a plan around it.

![819HGW CLI: service-module wlan-ap 0 session refused by remote host, clear line 2 rejected, wlan-ap0 interface message](evidence/819HGW_cli_snapshot.jpg)

---

### Challenge 7 — Commands that the simulated 819HGW does not accept

**Problem:** Several commands from generic IOS recipes returned `% Invalid input detected at '^' marker`: `bridge-group 1` on `Wlan-GigabitEthernet0`, `ip helper-address` on the same port, `state active` under `vlan 20`, and `clear line 2`.

**Investigation:** Each rejection was captured in a screenshot and the configuration was changed instead of repeating the command.

**Outcome:** The router model has a trimmed command set; a built-in switch port behaves as a Layer 2 port, not as a routed interface.

**Lesson:** Look at the prompt and the error marker, then check what the model supports with `?` before following a recipe.

<details>
<summary>The four rejected commands</summary>

![819HGW CLI: bridge-group 1 on Wlan-GigabitEthernet0 rejected with an invalid input marker](evidence/bridge-group_1_invalid_input.jpg)

![819HGW CLI: ip helper-address 192.168.20.1 on Wlan-GigabitEthernet0 rejected](evidence/ip_helper_address_invalid_input.jpg)

![819HGW CLI: vlan 20 followed by state active rejected, after Vlan20 and service dhcp were configured](evidence/state_active_error.jpg)

![819HGW CLI: clear line 2 rejected with an invalid input marker](evidence/clean_line_error.jpg)

</details>

---

### Challenge 8 — The same subnet on an SVI and on a subinterface

**Problem:** Assigning 192.168.20.1/24 to the subinterface `GigabitEthernet0.20` failed with `% 192.168.20.0 overlaps with Vlan20` and `incorrect IP address assignment`, because the interface `Vlan20` already held that network.

**Investigation:** The message named the conflicting interface.

**Outcome:** The address had to be removed from `Vlan20` (and the interface shut down) before the subinterface could take it.

**Lesson:** A network can live on only one interface at a time; remove the old assignment before moving it.

![819HGW CLI: 192.168.20.0 overlaps with Vlan20, GigabitEthernet0.20 incorrect IP address assignment](evidence/overlaps_with_vlan20.jpg)

---

### Challenge 9 — The access point's default subnet

**Problem:** The wireless laptop received `10.10.10.3` by DHCP although no pool for that network existed on the router, and pings between the Main PC and the laptop timed out.

**Investigation:** The investigator noticed the unexpected address. The assistant's explanation was that the embedded Wi-Fi module answers DHCP itself with a factory subnet of 10.10.10.0/24.

**Outcome:** The router was given an interface in that subnet (`interface Vlan1` with `10.10.10.1 255.255.255.248`), `Wlan-GigabitEthernet0` was set to access VLAN 1, and the investigator then reported that `ping 10.10.10.3` from the Main PC worked.

**Lesson:** When a client has an address nobody configured, find out which DHCP server answered before changing the router.

![Main PC command prompt: pings to 192.168.20.10 and 10.10.10.3 time out](evidence/default_subnet_trap.jpg)

---

## 9. Investigation Chronology

This section is rebuilt from four chat transcripts (dated 24.06, 24–26.06, 26–27.06 and 27–28.06.2026) and 44 screenshots. The transcripts have no per-message timestamps, so within each session the steps follow the order of the conversation. Not every message of the investigator survived, so some steps are known only from the assistant's description of them. Each step carries an evidence tag:

| Tag | Meaning |
|---|---|
| `log` | Commands or output pasted into the chat |
| `screenshot` | One of the published screenshots |
| `reported` | The investigator's own statement, with no log or screenshot behind it |
| `second-hand` | Known only from the assistant's description, or from the earlier write-up of this case |

AI answers are used only where they explain why a step was taken.

### Phase 1: 24.06.2026, installation and the first topology

1. Cisco Packet Tracer was installed and started; the login screen and the multi-user prompt appeared. `screenshot`
2. The first topology was built: a Cisco 2911 router named Home-Gateway, a Catalyst 2960-24TT switch named Summer-Home-Switch and a PC. The investigator asked why these two models were chosen, what a copper straight-through cable is and what STP does. `screenshot`, `reported`
3. The router-switch link stayed red until the router's physical interface was enabled with `interface GigabitEthernet0/0` and `no shutdown`. The investigator then reported that all link lights were green. `log`, `reported`

<details>
<summary>Packet Tracer start-up screens</summary>

![Cisco Packet Tracer login screen with the Keep me logged in option and the Worldwide login server](evidence/cpt_login.jpg)

![Cisco Packet Tracer main window with an empty logical workspace and the device palette](evidence/cpt_gui.jpg)

![Cisco Packet Tracer dialog asking whether to run multi-user when the application starts](evidence/multi_user_window.jpg)

</details>

### Phase 2: 24–26.06.2026, VLAN 10 and the first subinterface

1. A Router-on-a-Stick exercise was set up with two networks: VLAN 10 "Engineering" (192.168.10.0/24) and VLAN 20 "Management" (192.168.20.0/24). The investigator asked what the FCS is and wanted to model a home laptop that is connected both by cable and by Wi-Fi. `reported`
2. The Home-Gateway Config tab showed no wireless menu, because a 2911 is a plain router without a Wi-Fi module. `screenshot`

![Home-Gateway Config tab: Global Settings with display name Home-Gateway and hostname Router, no wireless menu](evidence/home_gateway_config_tab.jpg)

3. `show ip interface brief` was run, once mistyped as `sh ip int bf`, which Cisco IOS rejected with `% Invalid input detected at '^' marker`. The output showed GigabitEthernet0/0 up and the other ports down. `screenshot`

![Router CLI: show ip interface brief, then the mistyped sh ip int bf rejected with an invalid input marker](evidence/sh_ip_int_brief.jpg)

4. The subinterface `GigabitEthernet0/0.10` was configured (screenshot in [section 3](#3-router-on-a-stick-configuration)). The investigator noticed that the window said Home-Gateway while the prompt said `Router#`, and asked why; the answer was that the display name and the IOS hostname are different settings (`hostname Home-Gateway`). `screenshot`, `reported`

### Phase 3: 26–27.06.2026, VLANs, failed pings and the wireless laptop

1. The first ping from the PC to 192.168.10.1 returned `Request timed out`. The investigator asked how to find the router's IP address. The checks that followed covered the router interface status, the VLAN on the access port, the trunk, and a missing hostname. `reported`, `second-hand`
2. On the switch, VLAN 10 "Engineering" was created and assigned to FastEthernet0/1, and GigabitEthernet0/1 was set to trunk mode (screenshots in [section 2](#2-vlan-configuration)). `log`, `screenshot`
3. VLAN 20 "Management" was created and assigned to FastEthernet0/2, and the subinterface `GigabitEthernet0/0.20` was set to `encapsulation dot1Q 20` and 192.168.20.1/24. The investigator reported that all of these instructions were completed, yet `ping 192.168.20.10` timed out. `log`, `reported`
4. A topology screenshot showed that the laptop Acer-Aspire was not cabled to anything useful; at one point it was cabled straight to the router. It was moved to the switch port assigned to VLAN 20. `screenshot`, `second-hand`
5. For Wi-Fi the investigator had to find the right wireless module in the laptop's Physical tab (first reported as "can't find the exact module"); the WPC300N was installed. The access point was modeled with a Meraki MX65W security appliance connected to the router. `screenshot`, `reported`
6. The wireless laptop's pings were unreliable: replies from 192.168.20.11 with 25% loss, and complete timeouts for 192.168.20.10. On the router, GigabitEthernet0/2 (the link to the Meraki appliance) was up but had no address; the assistant proposed 192.168.30.1/24 on it and a DHCP pool. `screenshot`, `second-hand`
7. The investigator asked how a DHCP server works and drew a scheme to match every IP address to a device. `reported`

![Router CLI: show ip int br with subinterfaces 0.10 and 0.20 up and GigabitEthernet0/2 up without an address](evidence/cli_pings_fails.jpg)

![Laptop command prompt: ping to 192.168.20.11 with 25 percent loss, then ping to 192.168.20.10 timing out](evidence/wireless_laptop_timeout_cmd.jpg)

<details>
<summary>Topology variants during this session (Acer-Aspire placement, Laptop1, Meraki appliance)</summary>

![Topology with the Acer-Aspire laptop cabled straight to the Home-Gateway router, plus the switch and Main PC](evidence/previous_lan_scheme.jpg)

![Topology with a Meraki MX65W appliance, Laptop1 and Acer-Aspire added; the Laptop1 cable to the router shows red triangles](evidence/lan_scheme_with_added_laptop1.jpg)

![Topology with Meraki MX65W, 2911 router, switch, Laptop1 and Main PC, all links green, Acer-Aspire attached wirelessly](evidence/all_links_are_green.jpg)

![Topology with Meraki MX65W Security Appliance0, 2911 Home-Gateway, Summer-Home-Switch, Laptop1, Main PC and a wireless Acer-Aspire](evidence/lan_scheme.jpg)

![Topology with Meraki MX65W, 2911 Home-Gateway, switch, Acer-Aspire-wire, Main PC and Acer-Aspire-wireless on the Meraki appliance](evidence/lan_scheme_cisco.jpg)

![Topology with a red triangle on the Meraki appliance link and the Acer-Aspire laptop not connected](evidence/request_timed_out_Meraki-MX65W.jpg)

![The same topology during the ping to 192.168.20.10 that timed out](evidence/request_timed_out_ping_192_168_20_10.jpg)

</details>

### Phase 4: 27–28.06.2026, replacing the devices with an 819HGW

1. The investigator stated the real design goal: "I have one router which can give out Ethernet and Wi-Fi simultaneously. Router should be gateway of all my LAN." The assistant pointed to the 819HGW in the router list, and the 2911 and the Meraki appliance were replaced. `reported`, `screenshot`
2. After the replacement the wireless link appeared and the links turned green, but the router-switch link went down repeatedly (red triangles) until `no shutdown` was applied to the router's GigabitEthernet0 port. `screenshot`, `second-hand`
3. The embedded access point and several IOS commands could not be used as expected (Challenges 6 and 7). The investigator reported `I configured all, but the ping 192.168.20.10 timed out from Main PC to Acer-Aspire-wireless`. `reported`
4. The investigator noticed that the wireless laptop had been given `10.10.10.3` by DHCP, although the router's pools served other networks (Challenge 9). The assistant's fix for the address conflict between `Vlan20` and the `GigabitEthernet0.20` subinterface was to clear the old address first (Challenge 8). `reported`, `second-hand`
5. The router's interfaces at this stage: GigabitEthernet0.1 with 10.10.10.1, 0.10 with 192.168.10.1 and 0.20 with 192.168.20.1 up, Vlan1 and Vlan20 administratively down. `screenshot`

![819HGW CLI: show ip int br with GigabitEthernet0.1 10.10.10.1, 0.10 192.168.10.1 and 0.20 192.168.20.1 up, Vlan1 and Vlan20 administratively down](evidence/show_ip_int_brief.jpg)

6. Test results from the Main PC: a ping to its own gateway 192.168.10.1 returned four replies with no loss, while pings to 10.10.10.3 and 10.10.10.1 still timed out. The wireless laptop showed 10.10.10.3 with mask 255.255.255.248 and gateway 10.10.10.1. `screenshot`

![Main PC command prompt: ping 192.168.10.1 returns four replies, ping 10.10.10.3 times out](evidence/perfect_ping_to_own_gateway.jpg)

![Wireless laptop ipconfig: Wireless0 with 10.10.10.3, mask 255.255.255.248 and gateway 10.10.10.1](evidence/ipconfig.jpg)

7. The final arrangement was `interface Vlan1` with `10.10.10.1 255.255.255.248`, `Wlan-GigabitEthernet0` as an access port in VLAN 1, and the subinterface for VLAN 10 on 192.168.10.1/24. The investigator then reported that `ping 10.10.10.3` from the Main PC worked and asked to update the scheme with the SVI. No screenshot of the successful reply is in the material. `reported`
8. The investigator redrew the logical scheme by hand three times to match addresses and ports to devices (the drawings below), and asked whether the scheme was correct. The assistant's next suggestions were NAT/PAT and a Python script. `screenshot`, `second-hand`

![Topology with the 819HGW, switch, Acer-Aspire-wire, Main PC and Acer-Aspire-wireless: all links green](evidence/phys_layer_is_fully_operational.jpg)

<details>
<summary>Hand-drawn logical schemes</summary>

![Hand-drawn logical scheme: wireless laptop 10.10.10.3 on Gi0.1, subinterfaces Gi0.10 192.168.10.1 and Gi0.20 192.168.20.1, trunk to the switch, Main PC 192.168.10.10](evidence/lan_scheme2.jpg)

![Second hand-drawn scheme with Acer-Aspire-wire 192.168.20.10 and Main PC 192.168.10.10 behind the trunk](evidence/lan_scheme3.jpg)

![Third hand-drawn scheme adding the Wlan-Gi0 port of the Home-Gateway and the wireless laptop 10.10.10.3](evidence/lan_scheme4.jpg)

</details>

<details>
<summary>Other topology variants and failed pings in this session</summary>

![Packet Tracer router palette: PT8200, 4331, 4321, IR8340, 1941, 2901, 2911, 819IOX, 819HGW and 829](evidence/router_list.jpg)

![Topology after replacing the router with an 819HGW named Home-Gateway; the wireless laptop is not attached yet](evidence/lan_scheme_cisco2.jpg)

![Topology with the 819HGW and a dashed wireless link to Acer-Aspire-wireless; red triangle on the switch link](evidence/lan_scheme_cisco3.jpg)

![Topology with the 819HGW, switch, wired laptop, Main PC and wireless laptop, all links green](evidence/lan_scheme_cisco4.jpg)

![Topology with the 819HGW and a red triangle on the router-switch link again](evidence/lan_scheme_cisco5.jpg)

![Main PC command prompt: ping 10.10.10.3 times out three times](evidence/ping_10_10_10_3.jpg)

![Main PC command prompt: ping 10.10.10.3 and ping 10.10.10.1 both time out](evidence/10_10_10_1_ping.jpg)

</details>

Each transcript opens with a long personal background prompt. It is not part of this case and is not reproduced here.

---

## 10. Project Status

| Milestone | Status | Evidence |
|---|---|---|
| Packet Tracer installation | Completed | `screenshot` |
| Initial topology construction | Completed | `screenshot` |
| Device cabling | Completed | `screenshot` (all links green) |
| Router CLI navigation | Completed | `log`, `screenshot` |
| Physical router interface activation | Completed | `log`, `screenshot` |
| VLAN 10 creation | Completed | `log`, `screenshot` |
| Access port assignment | Completed | `log` |
| Router subinterface creation | Completed | `screenshot` |
| 802.1Q encapsulation | Completed | `screenshot` |
| Router subinterface IP configuration | Completed | `screenshot` |
| Trunk configuration | Completed, trunking confirmed | `screenshot` (`show interface trunk`) |
| Full end-to-end gateway ping verification | Confirmed: Main PC to 192.168.10.1, 0% loss | `screenshot` |
| VLAN 20 implementation | Completed on the switch and the router | `log`, `screenshot` |
| Inter-VLAN routing verification | Reported working in the last session; no screenshot of the successful reply | `reported` |
| Complete DHCP implementation and validation | Not confirmed (pools created, `DHCP request failed` seen, no `show ip dhcp binding` result) | `screenshot`, `reported` |
| Wireless connectivity | Working at the end with the 819HGW (link up, laptop addressed); successful ping reported | `screenshot`, `reported` |
| Netmiko automation | Not covered by the supplied material (earlier write-up: experimental / incomplete; see Case 007) | `second-hand` |

---

## 11. Lessons Learned

1. A network topology should be validated before configuration begins.
2. Access ports and trunk ports serve different purposes.
3. VLANs separate Layer 2 broadcast domains.
4. IP addressing and VLAN membership are related but distinct concepts.
5. Router subinterfaces allow multiple logical networks to share one physical router connection.
6. Configuration commands should be verified with operational output rather than assumed successful.
7. Packet Tracer has device-specific limitations.
8. GUI and CLI functionality may differ between simulated devices.
9. Network automation depends on management-plane connectivity, not just the correctness of Python code.
10. In troubleshooting, planned, attempted, and verified actions must be documented separately.
11. Read the CLI prompt before typing: commands typed in the wrong mode return `% Invalid input detected`.
12. The name shown on a Packet Tracer device is not its IOS hostname; the two are set separately.
13. Check `show ip interface brief` first when a gateway ping fails: a shut-down or unaddressed interface looks like a routing problem.
14. A simulated router model has a trimmed command set; test a command's support with `?` before building a plan on it.
15. One IP network can be assigned to only one interface; remove the old assignment before moving it.
16. When a client holds an address nobody configured, find out which DHCP server answered before changing the router.
17. Save a screenshot of every successful test, not only of the failures; the final success here is documented by a statement alone.

---

## 12. AI-Assisted Troubleshooting Review

AI assistance was used throughout the sessions to explain concepts and propose commands. The investigator's own tests set the limits of what worked:

- Several proposed commands were not supported by the simulated 819HGW (`bridge-group`, `state active`, `ip helper-address` on a switch port, `clear line`, the access point session), and each failure had to be found by trying it.
- Competing suggestions for the same network (an SVI, a subinterface, a bridge group) clashed and produced the address overlap error.
- The built-in DHCP behavior was found because the investigator noticed an address that did not belong to any configured pool, not from the assistant's plan.
- The assistant repeatedly proposed Python automation and NAT as next steps before basic connectivity was confirmed with a screenshot.
- The assistant also reminded the investigator to remove sensitive values before sharing screenshots; the lab contains no real addresses or credentials.

---

## 13. Open Questions and Unverified Items

- The successful `ping 10.10.10.3` from the Main PC is documented only by the investigator's statement.
- Was the wired laptop (192.168.20.10, VLAN 20) reachable at the end? The material does not say.
- Which SSID and authentication settings did the 819HGW access point use? They are not documented.
- Was `show ip dhcp binding` ever run on the router with the wireless laptop in it?
- The Packet Tracer project file is not part of the supplied material, so the final saved configuration cannot be checked.
- The Netmiko automation is not covered here; see [Case 007](../case-007-netmiko-packet-tracer-connectivity/).

---

## Conclusion

This project established the foundation for a more advanced network engineering lab.

The work covered initial topology design, switch configuration, VLAN concepts, trunking, router subinterfaces, addressing, and introductory network automation.

By the last recorded session the Main PC reached its gateway with no loss and the investigator reported a working ping to the wireless laptop, but the complete network was not verified end to end (DHCP and the wired VLAN 20 laptop were not shown working). The project provided practical experience with Cisco-style CLI configuration, with the limits of simulated devices, and with reading error messages one layer at a time.

The next stage is to save the working topology and its configurations, document every successful test with a screenshot, verify DHCP and inter-VLAN routing, and only then introduce more advanced automation.

---

## Future Work

- Capture and archive proof of the working ping from the Main PC to the wireless laptop (`ping 10.10.10.3`).
- Add additional VLANs with a clearly defined segmentation purpose.
- Verify inter-VLAN routing between VLAN 10, VLAN 20 and the access point subnet.
- Configure and verify DHCP.
- Test wireless connectivity using supported Packet Tracer devices.
- Capture and inspect ARP and DHCP traffic using Simulation Mode.
- Verify the network using `show vlan brief`, `show interfaces trunk`, and `show ip interface brief`.
- Explore Python automation against a supported network emulator or lab environment.
- Document the final topology and configuration files.

---

## Sources

- Cisco Packet Tracer, Cisco Networking Academy: <https://www.netacad.com/cisco-packet-tracer>

No text from outside sources is reproduced here. The case is written from the investigator's own transcripts and screenshots. The screenshots show Cisco Packet Tracer and its device icons, which belong to Cisco.

---

*Documentation note: This case records the work and learning process based on the available project history. Unverified connectivity and unfinished configurations are intentionally not presented as successful outcomes.*

*Revision note: this write-up was revised after re-checking new source material. The investigation dates, the chronology, the project status and the later challenges were added; planned, attempted and verified actions remain marked separately.*
