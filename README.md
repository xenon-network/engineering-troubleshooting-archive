# Engineering Troubleshooting Archive

A collection of real-world IT troubleshooting investigations,
technical experiments, system failures, and lessons learned.

This repository documents problems encountered while working
with Windows, Linux, networking, hardware, and IT infrastructure.

Not every investigation resulted in a confirmed solution.
Unresolved cases are documented to preserve diagnostic evidence,
tested approaches, limitations, and lessons learned.

## Areas of Investigation

- Windows system administration and recovery
- Linux system administration
- Network troubleshooting and routing
- VPN and overlay networks
- Firewall configuration
- Storage and hardware diagnostics
- Home lab infrastructure

## Case Index

### Windows

| ID | Investigation | Area | Status |
|----|--------------|------|--------|
| 001 | [Windows Defender Firewall Service Failure](windows/case-001-firewall-recovery/) | Windows | Resolved (OS reinstall) |
| 002 | [Windows Recovery Blocked by Storage Failures and Boot Media Problems](windows/case-002-windows-recovery-storage/) | Hardware | Resolved |
| 003 | [Cross-Platform Remote Access and File Sharing Between Windows and Ubuntu](windows/case-003-cross-platform-remote-access/) | Networking | Resolved |
| 004 | [ZeroTier Remote Access to a Home LAN: Windows Subnet Routing Troubleshooting](windows/case-004-zerotier-subnet-routing/) | Networking | Unresolved |
| 005 | [Home Network Design and VLAN Configuration in Cisco Packet Tracer](windows/case-005-packet-tracer-home-network/) | Networking | Partially completed |
| 006 | [Home Router Security Hardening and Exposure Assessment](windows/case-006-home-router-security-hardening/) | Networking | TBD |
| 007 | [Netmiko Network Automation: Connection Failures and Simulator Limitations](windows/case-007-netmiko-packet-tracer-connectivity/) | Networking | TBD |
| 008 | [Windows User Accounts and NTFS Permissions](windows/case-008-windows-user-accounts-ntfs-permissions/) | Windows | Partially resolved |
| 009 | [WSL, VS Code, and C++ Development Environment](windows/case-009-wsl-vscode-cpp-development-environment/) | Windows | TBD |
| 010 | [Remote Access Solutions Under Network Restrictions](windows/case-010-remote-access-under-network-restrictions/) | Networking | Unresolved |
| 011 | [DLNA Home Media Server Security and Network Exposure](windows/case-011-dlna-home-media-server-security/) | Networking | Partially resolved |
| 012 | [Android USB Reverse Tethering (Windows 11 + Redmi 9)](windows/case-012-android-usb-reverse-tethering/) | Networking | Unresolved |
| 013 | [Recreating Legion's Voice from Mass Effect for a Text-to-Speech Script](windows/case-013-legion-voice-recreation/) | Windows | Unresolved |

### Linux

| ID | Investigation | Area | Status |
|----|--------------|------|--------|
| 001 | [Home Network Performance Troubleshooting](linux/case-001-home-network-performance-troubleshooting/) | Networking | TBD |
| 002 | [Removing Snap on Ubuntu 24.04: A Stuck Removal and a Firefox Profile That Did Not Move](linux/case-002-stuck-removal-firefox-profile/) | Linux | Partially resolved |
| 003 | [SSD Swap on an Aspire E1-531: Old-Disk Access, Installer Boot and Data Restore](linux/case-003-ssd-swap-installer-boot-data-restore/) | Hardware | Resolved |

### Lubuntu

| ID | Investigation | Area | Status |
|----|--------------|------|--------|
| 001 | [Legacy IDE Drive on a USB Adapter as a Lubuntu Installer](lubuntu/case-001-legacy-IDE-drive-USB-adapter-Lubuntu-installer/) | Hardware | Partially resolved |

## Documentation Principles

Each investigation attempts to document:

- Problem description
- Environment
- Symptoms and error messages
- Initial hypotheses
- Troubleshooting steps
- Test results
- Failed approaches
- Confirmed findings
- Unresolved questions
- Lessons learned

The purpose of this archive is to preserve practical
engineering experience and make it useful to others
facing similar technical problems.

## Disclaimer

Commands and procedures documented here are historical
records of troubleshooting attempts, not universal repair instructions.

Always verify commands and assess risks before applying
them to your own system.
