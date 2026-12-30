# Case 001: Legacy IDE Drive on a USB Adapter as a Lubuntu Installer

**Investigation date:** 06–09.05.2026 (sessions 06–07.05 and 07–09.05)
**Status:** Partially resolved
**Environment:** Acer Aspire E1-531 (Pentium B960, 8 GB RAM, 320 GB HDD); Ubuntu 24.04.2 with an LXQt (Lubuntu) session, X11; AgeStar SATA/IDE USB adapter; Seagate ST340014A 40 GB (3.5″ IDE)

## Summary

A clean Lubuntu install was planned to relieve CPU spikes. With only 2 GB flash drives available, a 40 GB IDE disk was to become the installer. The assistant repeatedly called the USB adapter SATA-only; the port labels and the disk appearing as `/dev/sdb` showed otherwise. The disk passed SMART, but writing the ISO stopped at `Device or resource busy`, and Lubuntu was not installed in these sessions.

> **Adapter safety (added later, reported).** The investigator later concluded that this adapter can pass 12 V to a drive's 5 V supply through a Schottky diode, and reports losing two drives to it (a Kingston 128 GB and a WD 320 GB). No measurement and no record of those failures is part of this case. A 3.5″ drive uses 5 V as well as 12 V (this Seagate: +5 V 0.72 A, +12 V 0.35 A), so needing 12 V does not by itself make a drive safe on this adapter. The diode concern is also recorded in [Windows Case 002](../../windows/case-002-windows-recovery-storage/).

## Hypotheses and verdicts

| Hypothesis | Origin | Test by the investigator | Verdict | Evidence |
|---|---|---|---|---|
| The adapter is SATA-only, so the 40 GB IDE drives cannot be connected to it | AI | The Seagate was connected and powered | Refuted | Ports labelled `2.5″ IDE` and `3.5″/5.25″ IDE`; `/dev/sdb` appeared (steps 2, 6) |
| The Seagate needs an external 12 V supply to be detected | AI | A 12 V supply was added | Unverified: the label requires +12 V, but the first `lsblk` afterwards still showed no disk, and what changed before the second is not recorded | Step 6 |
| The CRC errors and ATA error log show that the adapter or cable is failing | AI | `smartctl -a` | Not supported for this session: the logged errors date from 6688 h and 9609 h of power-on time, and the drive was at 9800 h | Step 7 |
| The drive still holds an old Linux live layout with persistence | AI | TestDisk analysis | Confirmed by a `casper-rw` partition; consistent with the earlier use for an OS reinstall (reported) | Steps 3, 9 |
| The failed mounts show that the filesystem is damaged or missing | AI | Read-only mounts forced as NTFS and ext4 | Not supported: TestDisk lists partition 1 as FAT32, which neither type mounts; no FAT or automatic mount was tried | Step 9 |
| A clean Lubuntu will definitely be faster than LXQt on top of Ubuntu | AI | Install not reached | Unverified | Step 10 |
| SDDM is lighter than GDM3 and will suit this CPU | AI | SDDM installed | Refuted by observation: slower than GDM3 (reported, not timed) | Step 11 |

## Chronology

Evidence tags: `log` text pasted into the chat, `screenshot` screenshot or photo, `reported` the investigator's statement only, `second-hand` known only from the assistant's text. `AI` marks a statement by the assistant. Photos are undated and sit where the hardware or error is discussed.

### Session 1, 06–07.05.2026

**1. Starting point.** `reported` `log` CPU load jumped to 90–100% while RAM was mostly free. The system was Ubuntu 24.04.2 (kernel 6.8.0-101-generic, X11, 7.6 GiB RAM, 2.0 GiB swap) with an LXQt desktop added on top. The process list shows the LXQt session near idle at the moment of capture `screenshot`:

![Process list of the LXQt session with picom, lxqt-powermanagement, xscreensaver and lubuntu-update at near-zero CPU load](evidence/processes.jpg)

**2. Hardware on hand.** `screenshot` The adapter has ports for SATA, 2.5″ IDE and 3.5″/5.25″ IDE, plus a `12V G G 5V` power connector.

![AgeStar adapter face with SATA, 2.5 inch IDE and 3.5 inch IDE port labels, next to the Seagate drive, power LED lit](evidence/age_star_connected.jpg)

<details>
<summary>Drive labels: Seagate ST340014A and Hitachi Travelstar IC25N040ATMR04-0</summary>

![Seagate Barracuda 7200.7 40 GB label showing 5 V 0.72 A and 12 V 0.35 A, serial number and barcodes redacted](evidence/seagate_drive.jpg)

![Hitachi Travelstar 40 GB ATA/IDE label showing 5 V 1.0 A and jumper table, serial numbers and stickers redacted](evidence/travelstar_drive.jpg)

</details>

`AI` Judging by one photo, the assistant called the adapter SATA-only and advised against connecting either IDE disk. The AI-written summary that opened session 2 repeated the claim and asked the next assistant to treat the investigator as someone who connects incompatible plugs.

**3. First connection.** `reported` With both USB plugs in the laptop, nothing burned or shorted. A similar combination had already been used for an OS reinstall.

**4. Bent pin.** `reported` One slightly bent pin was noticed on the disk, and the disk was disconnected. Whether the pin was straightened is not recorded.

### Session 2, 07–09.05.2026

**5. No device.** `log` `smartctl` was not installed. After installing `smartmontools`, it answered `Smartctl open device: /dev/sdb failed: No such device`.

**6. 12 V supply.** `reported` A 12 V supply was connected to the adapter. `log` The next `lsblk` still listed no external disk (only `sda`, the DVD drive, zram and Snap loop devices). A later one showed `sdb 37,3G`. What changed between the two is not recorded.

**7. SMART.** `log` The drive identified itself as ST340014A and passed: no reallocated, pending or offline-uncorrectable sectors, 9800 power-on hours, 17 UDMA CRC errors, 24 ATA errors. A `Read SMART Thresholds failed: Connection timed out` message was also seen. `AI` The assistant concluded that the adapter or cable was at fault.

**8. Installer plan.** `reported` The only flash drives were 2 GB, too small for the ISO, and no image writer application was found. `AI` The assistant proposed writing the installer to the Seagate instead.

**9. Old partitions.** `reported` Files did not mount the disk. `screenshot` Disks showed two partitions with unknown contents.

![GNOME Disks showing the 40 GB device as /dev/sdb with a 31 GB and an 8.6 GB partition, both of unknown type](evidence/40GB_block_device.jpg)

`log` Forced NTFS and ext4 mounts of `sdb1` failed. TestDisk then listed FAT32 and Linux `casper-rw` partitions with `Structure: Ok`. Its sector count for partition 1 matches the Disks size to the byte (61 386 048 × 512 = 31 429 656 576). No file listing is recorded.

**10. Image write.** `screenshot` `lubuntu-24.04.3-desktop-amd64.iso` was selected in Disks, Restore Disk Image, with `/dev/sdb` as the target (`AI` the assistant had named 24.04.4).

![Restore Disk Image dialog set to write lubuntu-24.04.3-desktop-amd64.iso, 3.4 GB, to the 40 GB block device](evidence/restore_disk_image.jpg)

`second-hand` The write failed with `Error opening device /dev/sdb: Device or resource busy (udisks-error-quark, 0)`. No successful retry is recorded.

**11. Display manager.** `reported` SDDM was installed and was slower than GDM3 (not timed). The investigator stayed on Ubuntu instead of moving to Lubuntu.

## Key outputs

Partitions as listed by `lsblk` (excerpt):

```text
sdb 8:16 0 37,3G 0 disk
├─sdb1 8:17 0 29,3G 0 part
└─sdb2 8:18 0 8G 0 part
```

`sudo smartctl -a /dev/sdb` (excerpt):

```text
Device Model: ST340014A
SMART overall-health self-assessment test result: PASSED
ID# ATTRIBUTE_NAME FLAG VALUE WORST THRESH TYPE UPDATED WHEN_FAILED RAW_VALUE
 5 Reallocated_Sector_Ct 0x0033 100 100 --- Pre-fail Always - 0
 9 Power_On_Hours 0x0032 089 089 --- Old_age Always - 9800
12 Power_Cycle_Count 0x0032 098 098 --- Old_age Always - 2942
197 Current_Pending_Sector 0x0012 100 100 --- Old_age Always - 0
198 Offline_Uncorrectable 0x0010 100 100 --- Old_age Offline - 0
199 UDMA_CRC_Error_Count 0x003e 200 194 --- Old_age Always - 17
ATA Error Count: 24 (device log contains only the most recent five errors)
Error 24 occurred at disk power-on lifetime: 9609 hours (400 days + 9 hours)
 84 51 01 00 00 00 e0 Error: ICRC, ABRT 1 sectors at LBA = 0x00000000 = 0
Error 20 occurred at disk power-on lifetime: 6688 hours (278 days + 16 hours)
 84 51 01 56 52 1b e0 Error: ICRC, ABRT 1 sectors at LBA = 0x001b5256 = 1790550
```

Mount attempts:

```text
$ sudo mount -t ntfs-3g /dev/sdb1 /mnt/check_disk -o ro
NTFS signature is missing.
Failed to mount '/dev/sdb1': Invalid argument
$ sudo mount -t ext4 /dev/sdb1 /mnt/check_disk -o ro
mount: /mnt/check_disk: wrong fs type, bad option, bad superblock on /dev/sdb1, missing codepage or helper program, or other error.
```

TestDisk 7.1:

```text
Disk /dev/sdb - 40 GB / 37 GiB - CHS 38166 64 32
 Partition Start End Size in sect
* FAT32 LBA 1 0 1 29974 41 32 61386048
>P Linux 29974 42 1 38166 41 32 16777216
[casper-rw]
```

## Open questions

- What made the disk appear between the two `lsblk` runs: the 12 V supply, reseating, the ON/OFF switch or another USB port?
- Do the FAT32 and `casper-rw` partitions hold readable files? No listing was recorded before the image write was attempted.

The same Seagate was reused as a boot disk a month later: see [Linux Case 003](../../linux/case-003-ssd-swap-installer-boot-data-restore/).
