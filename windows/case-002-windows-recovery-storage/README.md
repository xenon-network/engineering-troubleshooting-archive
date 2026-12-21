# Case 002: Windows Recovery Blocked by Storage Failures and Boot Media Problems

**Investigation date:** 26–27.07.2026 (installation phase, section 11); earlier phases: July 2026, exact dates not recorded

**Date resolved:** 27.07.2026

**Replacement drive:** QOPP 128 GB SATA III SSD

**Resolution:** Replaced the failing Kingston SUV400S37120G with a new QOPP SSD. When the first installation USB drive did not make the SSD visible in Windows Setup, a Ventoy USB drive did, and Windows 11 was installed on it.

**Category:** Windows System Recovery / Hardware Troubleshooting / Storage / Boot Configuration

**Status:** Resolved

**Platform:** Windows 10 → Windows 11 25H2 clean installation

**Incident type:** Multi-layer troubleshooting

## Contents

1. [Problem Overview](#1-problem-overview)
2. [Hardware Environment](#2-hardware-environment)
3. [Initial Symptoms](#3-initial-symptoms)
4. [Recovery Attempts](#4-recovery-attempts)
5. [Boot Media and Firmware Troubleshooting](#5-boot-media-and-firmware-troubleshooting)
6. [Storage Diagnostics](#6-storage-diagnostics)
7. [Installation Media Write Failures](#7-installation-media-write-failures)
8. [USB–SATA Adapter Safety Investigation](#8-usbsata-adapter-safety-investigation)
9. [Root Cause Assessment](#9-root-cause-assessment)
10. [Final Decision and Recovery Plan](#10-final-decision-and-recovery-plan)
11. [Installation on the Replacement SSD](#11-installation-on-the-replacement-ssd)
12. [Lessons Learned](#12-lessons-learned)
13. [AI-Assisted Troubleshooting Review](#13-ai-assisted-troubleshooting-review)
14. [Open Questions and Unverified Items](#14-open-questions-and-unverified-items)
15. [Sources](#15-sources)
16. [Conclusion](#16-conclusion)

*Sections 1–10 are carried over from the earlier write-up of this case. The material supplied for the latest update covers section 11 only.*

## 1. Problem Overview

The main desktop computer experienced a Windows system failure during troubleshooting of a corrupted Windows Defender Firewall service.

Attempts to repair the existing Windows installation and recover the operating system were unsuccessful. The system entered boot/recovery loops, and attempts to create installation media using an older HDD and USB–SATA adapter repeatedly failed with Input/Output errors.

The investigation eventually identified serious SMART errors on the existing system SSD. Additional difficulties involved the USB–SATA adapter, boot firmware, installation media, and the availability of usable storage devices.

The objective was to restore a functional Windows installation while preserving data on other drives.

The case ended on 26–27.07.2026 with a clean Windows 11 installation on a replacement SSD. That last step was itself blocked by a new problem: the replacement SSD was not offered by Windows Setup (see [section 11](#11-installation-on-the-replacement-ssd)).

## 2. Hardware Environment

### Main PC

- Motherboard: ASRock B660M-HDV
- CPU: Intel Core i5-12400F
- RAM: 16 GB DDR4
- PSU: Cougar XTC 650W

### Storage devices

| Device        | Model                  | Capacity | Intended role                                | Status during investigation          |
| ------------- | ---------------------- | -------: | -------------------------------------------- | ------------------------------------ |
| SATA3_0       | Kingston SUV400S37120G |   120 GB | System drive                                 | Critical SMART errors                |
| SATA3_1       | WDC WD10SPZX           |     1 TB | Data storage                                 | Data preservation priority           |
| M2_1          | Apacer AS2280P4        |   512 GB | Data storage / potential installation target | Intended to preserve existing data   |
| External SATA | WDC WD3200BPVT         |   320 GB | Temporary installation media                 | SMART passed, but ISO writing failed |
| SATA (port not recorded) | QOPP 128 GB SSD |   128 GB | Replacement system drive | Not offered by Windows Setup at first; used after the installation USB drive was rebuilt with Ventoy |

### Secondary computer

- Acer Aspire E1-531
- Ubuntu environment used for disk diagnostics and installation-media preparation
- USB–SATA adapter: AgeStar
- Adapter connection: USB 2.0
- Adapter power circuitry raised safety concerns during investigation.

### USB flash drives (installation phase)

- 32 GB flash drive: Windows 11 installation medium (first written with Ubuntu Disks, later rebuilt with Ventoy)
- 2 GB flash drive: driver folder (ASRock "SATA Floppy Image")

## 3. Initial Symptoms

The original Windows installation experienced several problems:

- Windows Defender Firewall service (`mpssvc`) failed to start.
- The service was reported in abnormal states, including `START_PENDING`.
- Windows recovery and reset operations failed.
- Attempts to upgrade or reinstall Windows resulted in boot or OOBE loops.
- Recovery error `0xc000000e` appeared during boot attempts.
- The system could not reliably boot from external installation media connected through the AgeStar adapter.

The Firewall issue was the initial trigger for the recovery process, but the investigation expanded into operating-system recovery and storage diagnostics.

## 4. Recovery Attempts

The following operations were attempted during the investigation.

### Windows system repair

- `sfc /scannow`
- `DISM /Online /Cleanup-Image /RestoreHealth`
- `netsh advfirewall reset`
- `netsh int ip reset`
- `netsh winsock reset`

These attempts did not restore the Windows installation to a working state.

### Firewall service recovery

The investigation included:

- Manual recreation of the `mpssvc` service.
- Modification of service registry entries.
- Attempts to correct service dependencies.
- Changes to service security configuration.
- Registry cleanup through recovery environments.

The original Firewall problem remained unresolved.

### Windows recovery

Attempts included:

- Reset this PC using local recovery.
- Reset this PC using cloud recovery.
- Windows 11 Installation Assistant.
- Windows installation ISO.
- OOBE bypass attempts.
- Recovery environment troubleshooting.

Several attempts resulted in reboot loops or unsuccessful recovery.

## 5. Boot Media and Firmware Troubleshooting

The external 320 GB HDD was used as an attempted Windows installation medium.

The HDD was connected to the Acer laptop using the AgeStar USB–SATA adapter.

### Observed problems

- The desktop motherboard did not consistently present the USB-connected HDD as a bootable device.
- The drive was visible in some firmware/storage screens but absent from the expected boot menu.
- Changing CSM and boot settings did not produce a reliable boot result.
- Attempts to boot the prepared installation media resulted in errors or returned to the recovery screen.

The investigation considered possible compatibility problems between the USB–SATA bridge, the motherboard firmware, and the boot format.

These explanations were hypotheses and were not conclusively proven.

## 6. Storage Diagnostics

### Kingston SSD — SUV400S37120G

SMART information showed serious warning signs despite the overall SMART health result reporting `PASSED`.

Recorded values included:

| SMART attribute             |     Recorded value |
| --------------------------- | -----------------: |
| Reallocated Sector Count    |                 38 |
| Reported Uncorrectable      |               1173 |
| ATA Error Count             | Approximately 1172 |
| Power-On Hours              |             52,522 |
| Unexpected Power Loss Count |                466 |
| SSD Life Left               |                 55 |

The SMART error log also contained uncorrectable read errors.

**Assessment:** The drive was not considered reliable for a new operating-system installation or critical data storage.

The overall SMART `PASSED` status did not override the detailed error indicators.

### WDC WD3200BPVT — 320 GB HDD

Recorded diagnostics:

- SMART overall-health: `PASSED`
- Reallocated sectors: 0
- Current pending sectors: 0
- A read test initially achieved approximately 35 MB/s.

However, subsequent attempts to write the Windows ISO to this drive repeatedly failed with Input/Output errors.

This created an important distinction:

> A drive can pass basic SMART checks and read tests while a specific write operation still fails.

The exact cause of the write failures was not conclusively identified.

## 7. Installation Media Write Failures

The Windows ISO was approximately 5.5 GB.

Writing it to the external HDD was attempted using:

- Ubuntu Disks — Restore Disk Image
- `dd` from the Linux terminal

### Recorded failures

One `dd` attempt reported:

```text
1839202304 bytes copied
dd: Input/output error
```

Another attempt failed during image restoration in Ubuntu Disks.

The ISO was therefore not written completely.

A partial image cannot be considered valid installation media.

The failure could have involved the drive, adapter, connection, power delivery, or another hardware/transport issue. The available evidence did not establish one definitive cause.

## 8. USB–SATA Adapter Safety Investigation

The AgeStar adapter raised concerns about its power circuitry, including a Schottky diode identified during the investigation.

The adapter was being used under a cautious rule:

- USB-only power for smaller 2.5-inch drives.
- Avoid using the external power supply until the suspected circuitry issue was investigated.

The Power LED also behaved differently depending on the connected device.

The meaning of the LED colors was not independently verified through manufacturer documentation or electrical measurements. Therefore, the LED behavior should not be treated as a definitive voltage measurement.

The decision was made to replace the adapter rather than rely on a potentially unsafe or unstable device for further installation work.

## 9. Root Cause Assessment

### Confirmed findings

- The existing Kingston system SSD had serious SMART error indicators.
- The Windows installation was not successfully recovered through the attempted repair procedures.
- The external 320 GB HDD's ISO-writing attempts failed.
- The Windows installation media was incomplete after the failed writes.
- The boot process did not reliably recognize or start the prepared external installation media.

### Unconfirmed hypotheses

- USB–SATA adapter instability.
- Power-delivery problems.
- Adapter/controller compatibility.
- Firmware boot compatibility.
- Storage write failures not detected by basic SMART status.

No single cause was proven for every failure.

The incident involved several overlapping problems, and it would be inaccurate to attribute all failures to one component.

## 10. Final Decision and Recovery Plan

The investigation concluded that continuing to use the Kingston SSD as the Windows system drive was not a reliable option.

A new installation approach was selected:

1. Obtain a replacement 2.5-inch SATA SSD.
2. Obtain a dedicated USB flash drive for Windows installation media.
3. Create installation media using a more reliable method.
4. Replace the faulty Kingston SSD in the main PC.
5. Install Windows on the new system drive.
6. Keep the 1 TB HDD and 512 GB M.2 drive untouched during installation.
7. Verify the system boot process and storage health after installation.

At the end of the first recorded investigation, new hardware had reportedly been ordered. The later materials (26–27.07.2026) confirm that the replacement SSD and the USB flash drives were in use, and that Windows 11 was installed on the new SSD. How the plan played out:

| Plan step | Outcome |
|---|---|
| 1. Replacement 2.5-inch SATA SSD | QOPP 128 GB installed; visible in UEFI and `diskpart`, but not offered by Windows Setup at first |
| 2. Dedicated USB flash drive | A 32 GB drive was used; a 2 GB drive held the driver folder |
| 3. More reliable media method | The first method (Ubuntu Disks, Restore Disk Image) failed; Ventoy worked |
| 4. Replace the Kingston SSD | Done: Setup lists the new 119 GB disk as Disk 0 |
| 5. Install Windows on the new drive | Done, after a restart for the wrong language and a later reinstall without a network connection |
| 6. Keep the 1 TB HDD and 512 GB M.2 drive untouched | Setup listed only the new SSD and the Ventoy USB drive, so the data drives were not offered to the installer |
| 7. Verify boot and storage health | Windows installed and was used afterwards (see [Case 003](../case-003-cross-platform-remote-access/)); storage health checks of the new SSD are not recorded |

## 11. Installation on the Replacement SSD

The material for this phase is a chat transcript and 8 screenshots. They cover 26–27.07.2026, when Windows 11 was installed on the replacement SSD. The screenshots are published in [`evidence/`](evidence/). The QR code in the UEFI photo is covered, and user names and host names are omitted.

The transcript has no per-message timestamps, so the steps follow the order of the conversation. Not every message of the investigator survived, so some steps are known only from the assistant's description of them. Each step carries an evidence tag:

| Tag | Meaning |
|---|---|
| `log` | Console output or text pasted by the investigator |
| `screenshot` | One of the published screenshots |
| `reported` | The investigator's own statement, with no log or screenshot behind it |
| `second-hand` | Known only from the assistant's description, or from the earlier write-up of this case |

AI answers are used only where they explain why a step was taken.

### 11.1 Chronology

1. **Starting point.** The new QOPP SSD was installed in the main PC (ASRock B660M-HDV). A 32 GB flash drive held the Windows 11 25H2 ISO (build 26200.6584, English UK), written on the Acer laptop with Ubuntu Disks (Restore Disk Image). `reported`, `second-hand`
2. **Symptom.** The SSD was visible in the ASRock UEFI and in `diskpart`, but Windows Setup did not offer it as an installation target. `diskpart` commands (clean and convert) did not change that. `reported`
3. **Wrong platform.** The investigator looked at ASRock's driver lists. The first lists shown were for AMD boards, and they led the assistant to assume an AMD platform. The investigator corrected this: the board is an Intel B660M-HDV. `screenshot`, `reported`

<details>
<summary>ASRock driver lists for AMD boards that were consulted first</summary>

![ASRock Latest Drivers Update list for AMD boards (X600M-STX R2.0, X600TM-ITX, A620AI WiFi, A620AM Pro RS): AMD chipset and graphics drivers, no SATA Floppy Image](evidence/amd_chipset_drivers.jpg)

![ASRock driver list for AMD boards (X870E Taichi OCF, A620AM-P, A320M): Realtek, AMD chipset, RAIDXpert2 and RAID Preinstall drivers](evidence/sata_floppy_driver_list.jpg)

</details>

4. **UEFI check.** The UEFI Tool tab offered an Easy RAID installer, SSD Secure Erase Tool and NVMe Sanitization Tool. There was no "SATA Mode" option, and CSM was already disabled. The NVMe Sanitization Tool did not work on the drive, which fits a SATA SSD; the assistant had assumed an NVMe drive. `screenshot`, `reported`

![Photo of the ASRock UEFI Tool tab: UEFI Tech Service, Easy RAID Installer, SSD Secure Erase Tool, NVMe Sanitization Tool, Auto Driver Installer and Instant Flash, QR code covered](evidence/bios_or_uefi_mode.jpg)

5. **VMD disabled.** The Intel VMD controller was switched off in UEFI. The SSD still did not appear in Setup. `reported`
6. **Driver download.** The page for the B660M-HDV lists an ASRock "SATA Floppy Image" (version 19.5.5.1052, 1.59 MB) next to the full Intel Rapid Storage Technology driver. The investigator downloaded the floppy image to load it during Setup. `screenshot`, `reported`

![ASRock driver page for the B660M-HDV board, Windows 11 64-bit: SATA Floppy Image ver 19.5.5.1052 (1.59 MB) and Intel Rapid Storage Technology driver ver 19.5.5.1052](evidence/sata_floppy_driver_list2.jpg)

7. **Copying the driver folder.** Pasting the extracted folder onto the Windows flash drive failed with "Permissions do not allow pasting files in this directory". `chmod -R 777` on the mounted volume (label CCCOMA_X64FRE_EN-GB_DV9, the ISO's own label) returned `Read-only file system`: the drive written by Ubuntu Disks was a read-only ISO volume. `screenshot`, `log`

![Ubuntu error dialog: Could not paste files, permissions do not allow pasting files in this directory](evidence/could_not_paste_files.jpg)

8. **Second flash drive.** A 2 GB flash drive was prepared for the driver folder. After formatting it in Ubuntu Disks the file manager no longer listed it. The investigator reported that Disks behaved abnormally and asked for terminal-based methods. `reported`
9. **Boot and driver dialog.** The 32 GB drive was chosen in the UEFI boot menu. In Windows Setup, Load driver found the folder on the 2 GB drive (D:) and listed four Intel RST VMD entries. Installing any of them failed with "A media driver your computer needs is missing". The investigator's first reading was that the PC could not see the two flash drives, although the dialog had just read the second one. `screenshot`, `reported`

![Photo of Windows 11 Setup, Install driver to show hardware: four Intel RST VMD controller entries from the Floppy v19.5.5.1052 VMD folder on D:, and the message that a media driver is missing](evidence/install_driver_to_show_hardware.jpg)

10. **Change of method.** The assistant explained that this message usually means Setup has lost access to the boot flash drive itself (re-plugging it in another port was suggested; the result is not recorded) and recommended Ventoy. The investigator downloaded Ventoy 1.1.16 on the laptop, installed it on the 32 GB flash drive and put the Windows ISO on it as an ordinary file. `screenshot`, `reported`

![Ubuntu Files window showing the unpacked ventoy-1.1.16 folder with VentoyGUI.x86_64 and the Ventoy2Disk scripts](evidence/ventoy_folder_on_linux_ubuntu.jpg)

11. **Result.** Booted from the Ventoy drive, Windows Setup listed the SSD as Disk 0 (119.0 GB) with three partitions: System 200 MB, MSR 16 MB and Primary 119.0 GB (118.9 GB free). The Ventoy drive appeared as Disk 1 (Ventoy 29.3 GB and VTOYEFI 32 MB). `screenshot`

![Photo of Windows 11 Setup, Select location to install: Disk 0 with System 200 MB, MSR 16 MB and Primary 119.0 GB partitions, and Disk 1 partitions Ventoy 29.3 GB and VTOYEFI 32 MB](evidence/location_for_windows_11.jpg)

12. **Installation.** The assistant advised deleting the three partitions of Disk 0 (and leaving Disk 1 alone), then installing into the unallocated space. The next message already reports a completed installation. `reported`, `second-hand`
13. **Wrong language.** The first completed installation turned out to use the wrong interface language, so the installation was restarted from the Ventoy drive. `reported`
14. **Account setup.** A local account was created during setup. The assistant's first method was the `start ms-cxh:localonly` command (Shift+F10), and the investigator reported that method 1 worked. `reported`, `second-hand`
15. **Side issue.** The new installation then had locked Personalization settings. This is unrelated to storage and booting and is not documented here. It led to one more reinstall, this time without a network connection, which is the last step in the transcript. `reported`

### 11.2 What the evidence shows

1. **The installation medium was the variable that mattered (interpretation).** The VMD controller was already off before the driver attempt, and the SSD was missing from Setup when booting the Ubuntu Disks drive. It was present when booting the Ventoy drive. No controlled test separated the two changes, so this is the most likely explanation rather than a proven one.
2. **"A media driver your computer needs is missing" was not about drivers (interpretation).** Setup could read the driver folder on the second flash drive, yet installing from it failed. That fits Setup losing access to a boot medium it could not read reliably.
3. **The Intel RST VMD driver route was not shown to be necessary.** The materials do not say whether the SATA Floppy Image was loaded after the switch to Ventoy.
4. **The new SSD already carried partitions.** Disk 0 showed System, MSR and Primary partitions although the drive was new, which suggests that an earlier installation attempt had already partitioned it. The origin of those partitions is not recorded.
5. **The boot USB drive is listed as a disk.** Its partitions (Ventoy, VTOYEFI) sit next to the target disk in Setup, so the target must be identified by size and name before deleting anything.
6. **The data drives were not exposed to the installer.** Setup listed only the new SSD and the Ventoy drive, so the 1 TB HDD and the 512 GB M.2 drive were not offered. How they were detached is not recorded.
7. **Platform and drive type had to be corrected by the investigator.** The board is an Intel B660M-HDV, not an AMD board, and the earlier write-up records the SSD as SATA III, not NVMe.

## 12. Lessons Learned

### 1. SMART overall status is not sufficient

A drive reporting `PASSED` can still contain serious indicators of degradation.

Individual SMART attributes and error logs must be examined.

### 2. Read and write reliability are different

A successful read test does not prove that a drive can reliably perform a large sustained write operation.

### 3. Installation media must be verified

A partially written ISO is not a valid recovery solution.

Do not proceed to installation until the media creation process completes successfully.

### 4. Separate software and hardware troubleshooting

Repeated Windows repair commands were unlikely to resolve problems caused by a failing storage device or unreliable data connection.

### 5. Preserve data before recovery

When multiple drives are installed, identify them clearly and protect data drives from accidental formatting or partition deletion.

### 6. Do not trust assumptions about firmware

A drive being visible in one BIOS screen does not necessarily mean that it is available as a bootable device.

Boot compatibility must be verified independently.

### 7. Stop repeating failed procedures

After repeated failures with the same hardware configuration, change the diagnostic approach instead of repeating the same write or recovery operation.

### 8. Build installation media with a tool made for it

Writing a Windows ISO as a raw disk image produced a read-only ISO volume that could not take drivers. A tool such as Ventoy gives an ordinary writable drive, and it worked where the first method failed.

### 9. A missing-driver message can be a media problem

"A media driver your computer needs is missing" does not always mean a driver is needed. Test the installation medium before changing firmware settings or loading drivers.

### 10. Use the exact board model

Both the investigator and the assistant first looked at driver lists for the wrong platform. Open the download page of the exact board model before downloading anything.

### 11. Change one variable at a time

VMD, the installation medium and the driver folder were all changed within one session, so the cause could not be separated afterwards. Note the state of each UEFI toggle for every test.

### 12. Identify disks in Setup by size and name

The boot USB drive appears as a disk next to the target disk. Delete partitions only on the disk identified as the target.

### 13. Treat hardware guesses as hypotheses

An NVMe drive and an AMD platform were assumed from a menu entry and a screenshot. Both guesses had to be corrected.

## 13. AI-Assisted Troubleshooting Review

AI was used throughout the investigation to interpret errors, suggest recovery procedures, analyze SMART values, and propose alternative installation methods.

The investigation also demonstrated limitations of AI-assisted troubleshooting:

- Several suggested procedures were repeated despite previous failures.
- Some diagnoses were presented with excessive certainty before sufficient evidence was available.
- Hardware explanations were sometimes inferred without measurements.
- The available hardware inventory was not always considered early enough.
- Some proposed steps were impractical given the user's physical equipment and constraints.
- In the installation phase the assistant assumed an AMD platform from the first screenshots, then an NVMe drive from a UEFI menu entry. The investigator had to correct both.
- The assistant proposed firmware changes and drivers before examining the installation medium. The medium was the thing that changed the outcome.
- The Ventoy result was declared a complete fix at once, although the cause had not been isolated.
- Much of the later conversation moved to Windows licensing and telemetry settings that have nothing to do with the storage problem; that part is left out of this case.

A better troubleshooting process would have been:

1. Inventory all hardware and available installation media.
2. Collect SMART diagnostics from all relevant storage devices.
3. Identify the most reliable available target and installation medium.
4. Protect all data drives.
5. Choose one recovery path based on confirmed evidence.
6. Change the approach when a repeatable failure occurs.
7. Rebuild the installation medium with a different tool before changing firmware settings or loading drivers.

## 14. Open Questions and Unverified Items

- Was the SSD Secure Erase Tool run, and did it change anything?
- Was the SATA Floppy Image ever loaded from the Ventoy drive, or was the SSD visible without it?
- Would the Ubuntu Disks drive have worked in another USB port, or without the second flash drive?
- How did the new SSD get its System, MSR and Primary partitions before this installation?
- Was the health of the new SSD checked after installation?
- The earlier phases (sections 1-10) are not covered by the supplied materials and are not re-verified.

## 15. Sources

- Ventoy, a tool for making bootable USB drives: <https://www.ventoy.net/>
- ASRock, driver download pages for the B660M-HDV board: <https://www.asrock.com/>

Three screenshots show ASRock's support website and are included only to document which lists were consulted; ASRock retains the rights to that content. No text from these sources is reproduced here. The case is written from the investigator's own logs and screenshots.

## 16. Conclusion

This incident was not simply a Windows repair problem.

It became a combined investigation involving:

- Windows system recovery.
- Storage diagnostics.
- Boot configuration.
- Firmware compatibility.
- USB–SATA bridge behavior.
- Installation media reliability.
- Hardware safety.
- Data preservation.

The main engineering lesson is that troubleshooting should follow evidence across layers. When operating-system recovery repeatedly fails, hardware health and the recovery environment itself must be investigated before continuing with software repair procedures.

The case closed on 26–27.07.2026. With the failing drive replaced, the last obstacle turned out to be the installation medium rather than the new SSD or its controller settings: rebuilding the USB drive with Ventoy made the SSD visible, and Windows 11 was installed.

*Revision note: this write-up was revised after re-checking new source materials. The investigation dates, the outcome of the recovery plan and the installation phase were added; the host name was removed. Items the materials do not cover were kept and marked.*
