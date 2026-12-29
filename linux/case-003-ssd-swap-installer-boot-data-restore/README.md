# Case 003: SSD Swap on an Aspire E1-531: Old-Disk Access, Installer Boot and Data Restore

**Investigation date:** 11–14.06.2026
**Status:** Resolved
**Environment:** Acer Aspire E1-531 (Pentium B960); WD3200BPVT 320 GB HDD replaced by a Netac 128 GB SSD; Ubuntu 24.04 to 26.04 LTS; second PC with Windows 10 Pro; AgeStar SATA/IDE USB adapter

## Summary

The backup password was in a file on the HDD just removed for the SSD, and no flash drive larger than 2 GB was at hand. The old disk was readable in Windows until it dropped out (`Read Error #433`). A 40 GB IDE disk filled by copying ISO files did not boot. Ubuntu 26.04 was nevertheless installed on the SSD (the method is not recorded) and the backup restored. Whether the old Firefox profile opened is not confirmed.

> **Adapter safety (added later, reported).** Three drives were connected to the AgeStar adapter in this case. The investigator later concluded that it can pass 12 V to a drive's 5 V supply through a Schottky diode, and reports losing a Kingston 128 GB and a WD 320 GB drive to it. When and how is not part of this case. A WD3200BPVT, the model of this old disk, still passed SMART in [Windows Case 002](../../windows/case-002-windows-recovery-storage/) in July 2026.

## Hypotheses and verdicts

| Hypothesis | Origin | Test by the investigator | Verdict | Evidence |
|---|---|---|---|---|
| A DVD-bay caddy is available for the old disk | AI, from an earlier summary | Checked the hardware | Refuted: the only adapter is the AgeStar USB one | Step 1 |
| Two USB plugs cannot power the 3.5″ Seagate | AI | Connected on USB only | Consistent: beeping, repeated reconnects, no drive (reported) | Step 2 |
| The WD drops out because the USB ports give too little power | AI | None; the laptop was used instead | Unverified: error 433 shows that the device vanished, not why | Step 4 |
| Copying the ISO's files to a FAT32 partition makes the disk bootable | AI | Booted from the Seagate | Refuted: `An operating system wasn't found` | Steps 6, 8 |
| The Travelstar has a mechanical head failure | AI | No further test | Unverified | Step 7 |
| `--allow-downgrade` brings back the old Firefox profile | AI | Result not recorded | Unverified, although the closing AI summary lists it as done | Step 11 |
| The `ppa:tomtomtom` Conky Manager works on Ubuntu 26.04 | AI | `apt` | Refuted: 404, no Release file | Step 12 |

## Chronology

Evidence tags: `log` text pasted into the chat, `screenshot` screenshot or photo, `reported` the investigator's statement only. `AI` marks a statement by the assistant and `analysis` an inference made while writing this case. Steps follow the order of the conversation.

**1. The problem.** `log` The backup password was in a file on the old WD Blue, which had just been removed. `AI` The assistant proposed a DVD-bay caddy, citing an earlier summary. `reported` The only adapter was the AgeStar, which an earlier session had taken for a caddy. This is another detail carried wrongly from one AI conversation to the next, after "SATA-only" in [Lubuntu Case 001](../../lubuntu/case-001-legacy-IDE-drive-USB-adapter-Lubuntu-installer/) and "X11" in [Case 002](../case-002-stuck-removal-firefox-profile/).

![AgeStar adapter face with 2.5 inch IDE, SATA and 3.5 inch IDE port labels](evidence/age_star.jpg)

![WD Blue 320 GB WD3200BPVT label rated 5 V 0.55 A, serial numbers and codes redacted](evidence/320GBWD3200BPVT.jpg)

**2. The Seagate on Windows.** `reported` The 40 GB Seagate, on USB power only, beeped and kept reconnecting. The adapter's power LED was on, and no drive appeared in Explorer.

**3. The old disk in DiskInternals Linux Reader.** `screenshot` The WD was listed with its 297.59 GB Linux volume. A disk of the Windows PC was opened first by mistake.

![DiskInternals Linux Reader listing the WD3200BPVT and a 297.59 GB Linux volume, serial numbers redacted](evidence/disk_internals_linux_reader.jpg)

**4. The disk drops out.** `screenshot` The WD then disappeared from the list.

![DiskInternals drive list without the WD3200BPVT, serial numbers redacted](evidence/my_comp_volumes.jpg)

A Quick Partition Recovery stopped with `Read Error (#433): Указано несуществующее устройство` (a device which does not exist was specified). `AI` The assistant blamed USB power and advised against further reads in Windows.

![Read Error 433 for the WD3200BPVT saying a nonexistent device was specified, serial number redacted](evidence/read_error_433.jpg)

**5. A plan without a flash drive.** `reported` The flash drives held 2 GB at most. The plan became: refit the WD and read the password from the old system, and turn the Seagate into the installer.

**6. Preparing the Seagate.** `log` Windows showed it as drives G: and F:. Without Rufus, `diskpart` was used, and `format fs=fat32 quick` on the whole disk failed. `AI` The assistant advised a 32,000 MB partition and then copying the ISO's files onto it with Explorer.

**7. The old system again.** `log` Ubuntu 24.04 was running once more, with two disks on the adapter at the same time. `reported` The Hitachi Travelstar was not detected and scraped as if something inside were knocking. `AI` The assistant diagnosed a head failure.

**8. Boot attempt.** `screenshot` With the SSD fitted, the boot menu listed the Seagate and the SSD.

![Acer boot manager listing USB HDD ST340014A and Netac SSD 128GB](evidence/boot_manager.jpg)

Booting the Seagate ended with `An operating system wasn't found`. `AI` The assistant put this down to the manual copy and proposed Ventoy.

![Boot screen reporting that an operating system was not found](evidence/OS_was_not_found.jpg)

**9. Installation.** `reported` Ubuntu 26.04 was installed on the SSD and ran noticeably faster. How the installer was booted is not recorded.

**10. Restore.** `screenshot` A Déjà Dup restore to the original locations ended with `Failed to restore`. `AI` The assistant proposed restoring into a separate folder. `reported` The restore was then completed. `analysis` The password had therefore been recovered.

![Restore browser showing Failed to restore above the backed-up home folders](evidence/restore_files.jpg)

**11. Firefox.** `AI` The assistant had the backed-up profile folder copied into the Snap Firefox directory. `screenshot` Firefox showed `Profile Missing`.

![Firefox Profile Missing dialog](evidence/profile_missing.jpg)

`AI` Next it proposed registering the folder in the Profile Manager. `screenshot` The following dialog reported an older Firefox version.

![Firefox dialog saying an older version was launched, terminal user names redacted](evidence/launched_older_firefox_version.jpg)

`AI` The assistant gave `firefox --allow-downgrade`. The next message was about something else. The assistant's closing summary still lists the profile as imported, and TRIM as enabled, although neither is confirmed in the session.

**12. Monitoring tools.** `log` `conky-manager` could not be located, and `apt update` rejected its PPA. `reported` Astra Monitor was installed instead and works.

## Key outputs

```text
DISKPART> format fs=fat32 quick
Ошибка службы виртуальных дисков:
Размер тома слишком велик.
```

The message reads: virtual disk service error, the volume size is too big.

```text
Err:8 https://ppa.launchpadcontent.net/tomtomtom/conky-manager/ubuntu resolute Release
 404 Not Found
Error: The repository 'https://ppa.launchpadcontent.net/tomtomtom/conky-manager/ubuntu resolute Release' does not have a Release file.
```

## Open questions

- How was the installer finally booted?
- Did the old profile open after `--allow-downgrade`?
- When was the restored backup made? If before 16.05.2026, it may still hold the profile lost in [Case 002](../case-002-stuck-removal-firefox-profile/).

[Windows Case 003](../../windows/case-003-cross-platform-remote-access/) records this laptop on Ubuntu 26.04 on 29.07.2026 and its clean reinstall with 24.04.4.
